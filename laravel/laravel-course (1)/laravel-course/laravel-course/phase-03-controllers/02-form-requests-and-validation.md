# Phase 3 · Lesson 2 — Form Requests & Validation

> **Phase 3 — Controllers** · Estimated time: **4 hours**

## Learning Objectives

- [ ] Move all input validation into Form Request classes
- [ ] Use `authorize()`, `rules()`, `prepareForValidation()`, and `passedValidation()` at the right moments
- [ ] Customize messages and attribute names for business-friendly errors
- [ ] Explain the difference between `validated()` and `safe()` and use each correctly
- [ ] Build API controllers with `apiResource`, a consistent JSON error shape, and correct 422 handling
- [ ] Organize controllers and requests in large applications without namespace chaos

## Why This Topic Exists

Unvalidated input is the root of most application security advisories and half of all data-quality incidents. Laravel's validator is excellent, but *where* validation lives determines whether it is enforced consistently: inline `$request->validate()` calls scattered through controllers drift apart, get copy-pasted with subtle differences, and bloat methods.

Form Requests give validation a home: one class per write operation, discoverable by name, injected by the container, executed *before* the controller method runs. The controller can no longer forget to validate — an invalid request never reaches it. The same class carries authorization, input normalization, and error language, making the HTTP boundary fully declarative.

For APIs the stakes double: mobile apps and integration partners depend on a *stable, documented* error shape. "Sometimes HTML, sometimes JSON, keys vary by endpoint" is how you burn partner goodwill. This lesson locks down the 422 contract.

## Theory

### 1. The Validation Flow

```
POST /leave-requests
        │
        ▼
 Route middleware (auth, tenant, throttle…)
        │
        ▼
 Controller method signature seen: StoreLeaveRequestRequest
        │
        ▼
┌─ FormRequest lifecycle ────────────────────────────────┐
│ 1. Container builds request, injects route/user context │
│ 2. authorize()            ── false → 403 (stops here)   │
│ 3. prepareForValidation() ── normalize/merge input      │
│ 4. rules() + validator run                              │
│    ├─ fails → ValidationException                       │
│    │   ├─ web/Inertia: 302 back + errors in session     │
│    │   └─ API (expectsJson): 422 JSON {message, errors} │
│    └─ passes                                            │
│ 5. passedValidation()     ── post-processing hook       │
└────────────────────────────────────────────────────────┘
        │
        ▼
 Controller method body runs — input is guaranteed valid
```

The controller body executes only on the happy path. Both failure modes (403, 422/302) are produced by the framework before your first line runs.

### 2. A Production Form Request

```bash
php artisan make:request StoreLeaveRequestRequest
```

```php
namespace App\Http\Requests\Leave;

use App\Enums\LeaveType;
use App\Models\LeaveRequest;
use Illuminate\Foundation\Http\FormRequest;
use Illuminate\Validation\Rule;

final class StoreLeaveRequestRequest extends FormRequest
{
    public function authorize(): bool
    {
        // Request-level gate: can this user attempt this operation at all?
        return $this->user()->can('create', LeaveRequest::class);
    }

    public function rules(): array
    {
        return [
            'type'       => ['required', Rule::enum(LeaveType::class)],
            'starts_on'  => ['required', 'date', 'after_or_equal:today'],
            'ends_on'    => ['required', 'date', 'after_or_equal:starts_on'],
            'reason'     => ['nullable', 'string', 'max:500'],
            'half_day'   => ['sometimes', 'boolean'],
            'approver_id' => [
                'required',
                Rule::exists('employees', 'id')->where(
                    fn ($q) => $q->where('tenant_id', $this->user()->tenant_id)
                                 ->where('is_manager', true),
                ),
            ],
        ];
    }
}
```

Key points:

- Rules are **arrays, not pipe strings** — pipes break on regex rules and read worse in diffs.
- `Rule::exists()->where(...)` scopes the existence check to the tenant — an `exists:employees,id` without scoping quietly accepts another tenant's manager id.
- `Rule::enum()` ties validation to the same enum the model casts to: one source of truth.

### 3. `prepareForValidation()` and `passedValidation()`

`prepareForValidation()` runs **before** rules — normalize input so rules stay simple:

```php
protected function prepareForValidation(): void
{
    $this->merge([
        // UI sends "17 Aug 2026"; rules want ISO dates
        'starts_on' => $this->normalizeDate($this->input('starts_on')),
        'ends_on'   => $this->normalizeDate($this->input('ends_on')),
        // Checkbox absent = false, not missing
        'half_day'  => $this->boolean('half_day'),
        // Employee code typed with stray whitespace/case
        'employee_code' => str($this->input('employee_code', ''))->trim()->upper()->toString(),
    ]);
}
```

`passedValidation()` runs **after** success — derive values the controller/action needs but users never send:

```php
protected function passedValidation(): void
{
    $this->replace([
        ...$this->validated(),
        'days' => $this->date('starts_on')->diffInWeekdays($this->date('ends_on')) + 1,
    ]);
}
```

Never put business side effects (DB writes, events) in either hook — they are input shaping only.

### 4. Custom Messages and Attributes

Error text is UI copy. "The starts on field is required" reads like a robot wrote it:

```php
public function messages(): array
{
    return [
        'starts_on.after_or_equal' => 'Leave cannot start in the past.',
        'ends_on.after_or_equal'   => 'The end date must be on or after the start date.',
        'approver_id.exists'       => 'The selected approver is not a manager in your organization.',
    ];
}

public function attributes(): array
{
    return [
        'starts_on' => 'start date',
        'ends_on'   => 'end date',
    ];
    // Unmapped rules now read: "The start date field is required."
}
```

For localized apps, point messages at translation keys (`__('validation.leave.starts_in_past')`) instead of literals.

### 5. `validated()` vs `safe()`

Both expose **only** the input that passed validation — never the raw request. They differ in return type and ergonomics:

```php
// validated(): plain array of everything that passed
$data = $request->validated();                 // ['type' => ..., 'starts_on' => ...]
$type = $request->validated('type');           // single key
$type = $request->validated('type', 'annual'); // with default

// safe(): ValidatedInput object — filter before use
$request->safe()->only(['starts_on', 'ends_on']);   // subset as array
$request->safe()->except(['reason']);
$request->safe()->missing('half_day');
$request->safe()->merge(['requested_by' => $request->user()->id])->all();

// safe() supports property access and iteration
$request->safe()->starts_on;
```

Doctrine: **`$request->validated()` is the only thing a controller hands to an action.** `$request->all()` and `$request->input()` for write data are banned in code review — they bypass the whitelist and reintroduce mass-assignment risk. Use `safe()->only()` when one request feeds multiple consumers (e.g., invoice fields vs. line-item fields).

Nested/array input passes through validated keys too:

```php
'lines'              => ['required', 'array', 'min:1'],
'lines.*.product_id' => ['required', Rule::exists('products', 'id')],
'lines.*.quantity'   => ['required', 'integer', 'min:1', 'max:10000'],
// validated()['lines'] contains ONLY product_id + quantity per row — unknown keys dropped
```

### 6. API Controllers: `apiResource` and the 422 Contract

```php
// routes/api.php
Route::middleware('auth:sanctum')->prefix('v1')->group(function () {
    Route::apiResource('leave-requests', Api\V1\LeaveRequestController::class);
});
```

```php
namespace App\Http\Controllers\Api\V1;

final class LeaveRequestController extends Controller
{
    public function store(StoreLeaveRequestRequest $request, SubmitLeaveRequest $action): JsonResponse
    {
        $leaveRequest = $action->handle($request->validated(), $request->user()->employee);

        return LeaveRequestResource::make($leaveRequest)
            ->response()
            ->setStatusCode(201);
    }

    public function destroy(LeaveRequest $leaveRequest): Response
    {
        $this->authorize('delete', $leaveRequest);
        $leaveRequest->delete();

        return response()->noContent();   // 204
    }
}
```

When validation fails and the client sends `Accept: application/json`, Laravel automatically responds:

```json
HTTP/1.1 422 Unprocessable Entity
{
    "message": "Leave cannot start in the past. (and 1 more error)",
    "errors": {
        "starts_on": ["Leave cannot start in the past."],
        "lines.0.quantity": ["The quantity must be at least 1."]
    }
}
```

Rules for a stable API error contract:

- **Document this exact shape** (`message` + `errors` keyed by dot-notated field) in your API docs; every 422 in the app then looks identical for free.
- **Force JSON for API routes** regardless of sloppy clients: `$middleware->api(prepend: [ForceJsonResponse::class])` — a tiny middleware setting `Accept: application/json` — so no partner ever receives a redirect from `/api/*`.
- Keep the shape for other errors symmetrical: 401 `{"message": "Unauthenticated."}`, 403, 404, 429 all return `message`-bearing JSON via the exception handler.
- Custom shapes (error codes, docs links) belong in `bootstrap/app.php` `withExceptions()` — override rendering of `ValidationException` once, never per controller.

### 7. Organizing Controllers in Large Apps

Two viable layouts; pick one and be consistent.

**Nested namespaces by interface + module** (this course's choice):

```
app/Http/Controllers/
├── Web/
│   ├── Leave/        LeaveRequestController, ApproveLeaveRequestController
│   ├── Payroll/      PayrollRunController, PayslipController
│   └── Admin/        TenantController, AuditLogController
├── Api/V1/
│   ├── Leave/        LeaveRequestController
│   └── Payroll/      PayslipController
app/Http/Requests/
├── Leave/            StoreLeaveRequestRequest, UpdateLeaveRequestRequest
└── Payroll/          RunPayrollRequest
```

Pros: familiar, tooling-friendly, interface (Web/Api/V1) is explicit. Cons: one feature's files spread across `Controllers/`, `Requests/`, `Actions/`, `Models/`.

**Feature folders (modules)** — everything for a bounded context together:

```
app/Modules/Leave/
├── Http/Controllers/  Http/Requests/
├── Actions/  Models/  Policies/
└── routes.php
app/Modules/Payroll/
└── …same shape
```

Pros: team ownership maps to directories; a module is reviewable and extractable. Cons: departs from Laravel defaults — requires composer autoload discipline, custom stubs, and route registration per module. Choose modules when multiple teams own distinct domains; stay with nested namespaces below ~4 teams / ~40 controllers. **Do not mix layouts** — a half-migrated structure is worse than either.

Route files split either way (as in Phase 2): `routes/modules/leave.php` loaded from `routes/web.php`, or per-module `routes.php` registered by a module service provider.

## Real-World Use Cases

| Scenario | Technique |
|---|---|
| HRMS leave form with locale date formats and checkboxes | `prepareForValidation()` normalizing dates and booleans |
| ERP invoice with 200 line items | Array rules (`lines.*.…`) + `safe()->only()` splitting header vs lines |
| CRM lead import API used by three partners | Forced-JSON middleware + documented `{message, errors}` 422 shape |
| Tenant admin inviting users — only in-tenant roles selectable | `Rule::exists()->where(tenant_id)` scoping |
| Same "create employee" rules for web UI and API v1 | One `StoreEmployeeRequest` injected into both controllers |
| Compliance requirement: human-readable error language in 3 locales | `attributes()` + translation-key messages |

## Best Practices

| Practice | Rationale |
|---|---|
| One FormRequest per write endpoint (Store…/Update…) | Update rules always drift from store rules eventually |
| `authorize()` for coarse ability; record-level checks in policies | Keeps 403 semantics predictable; policies are testable in isolation |
| Array-syntax rules, `Rule::` objects over strings | Survives regex/commas, IDE-navigable |
| Scope every `exists`/`unique` to the tenant | Cross-tenant reference bugs are silent data corruption |
| Only `validated()`/`safe()` cross the controller boundary | Raw input never reaches actions or models |
| Keep `prepareForValidation()` deterministic and side-effect free | Hooks that write to DB or dispatch events are landmines |
| Document the 422 shape in your API reference | Partners code against it; stability is a feature |
| Feature-test the FormRequest through the endpoint, not in isolation | Auth + normalization + rules verified together, as deployed |

## Common Mistakes

**Validating, then using raw input anyway:**

```php
// ❌ Validation ran, then you ignored its output — unvalidated keys flow through
$request->validate(['name' => 'required']);
Employee::create($request->all());

// ✅ Only what passed
Employee::create($request->validated());
```

**`authorize()` returning true "temporarily":**

```php
// ❌ Ships to production, becomes permanent
public function authorize(): bool { return true; }

// ✅ Either a real check, or an explicit comment + route middleware doing the job
public function authorize(): bool
{
    return $this->user()->can('update', $this->route('invoice'));
}
```

**Unique rule that fails on update:**

```php
// ❌ Editing an employee trips on their own email
'email' => ['required', 'email', 'unique:employees,email'],

// ✅ Ignore the bound record (UpdateEmployeeRequest)
'email' => [
    'required', 'email',
    Rule::unique('employees', 'email')->ignore($this->route('employee')),
],
```

**Business side effects inside the request class:**

```php
// ❌ A validator that writes rows — invisible to anyone reading the controller
protected function passedValidation(): void
{
    AuditLog::create(['action' => 'leave.attempt', ...]);
}

// ✅ Side effects live in the action (or listeners); hooks only shape input
```

**Per-controller try/catch for validation:**

```php
// ❌ Re-implements framework behavior, inconsistently
try {
    $data = $request->validate([...]);
} catch (ValidationException $e) {
    return response()->json(['errs' => $e->errors()], 400);   // wrong code, wrong shape
}

// ✅ Let ValidationException bubble: Laravel returns the standard 422 automatically
$data = $request->validated();
```

## Performance Considerations

- **`exists`/`unique` rules are queries.** An invoice with 200 lines and `lines.*.product_id => exists` fires up to 200 lookups. Batch instead: validate the array shape, then one `whereIn` check in the action (or a custom rule doing a single query and diffing ids).
- **`bail` stops per-field rule evaluation at the first failure** — put cheap rules first (`required`, `integer`) and expensive ones (`exists`, custom API-calling rules) last.
- **`prepareForValidation()` runs on every request** — no HTTP calls or heavy parsing there; keep normalization to string/date munging.
- **Authorization before validation is a feature:** a 403 costs nothing; rules (and their queries) never run for unauthorized callers.
- **Large payloads:** cap array sizes (`'lines' => 'max:500'`) so validation time and memory stay bounded against hostile 50MB JSON bodies (also cap at nginx/`post_max_size`).

## Security Considerations

- **FormRequests are your mass-assignment firewall.** `validated()` is a whitelist; `$fillable` is defense-in-depth behind it, not a substitute.
- **`authorize()` closes the missing-authorization class of bugs** — an endpoint whose request class demands an ability cannot be accidentally exposed by a route-middleware refactor.
- **Scope `exists` to the tenant** or attackers submit other tenants' ids for approvers, departments, projects — referential integrity is not authorization.
- **Never echo submitted values in custom messages** (`"Value :input is invalid"`) on fields later rendered as HTML — validation messages are output too.
- **422 responses enumerate field names** — that is by design for your own clients, but avoid confirming existence of secret fields ("the admin_override field is invalid") by validating unknown keys; prohibit extras where it matters (`Rule::prohibited()`).
- **File uploads validate type and size in rules** (`'avatar' => ['file', 'image', 'max:2048']`) before anything touches storage.

## Hands-On Exercises

1. **Extract to FormRequest.** Take a controller using inline `$request->validate()` for employee creation, generate `StoreEmployeeRequest`, move rules + add `authorize()`, and re-run the existing feature tests unchanged.
2. **Normalization pipeline.** Build `StoreInvoiceRequest` accepting `amount` as "1,250.50", dates as "d/m/Y", and a `currency` checkbox — normalize all three in `prepareForValidation()` so rules validate clean values. Prove with tests for each dirty input.
3. **Update vs store.** Create `UpdateEmployeeRequest` with `Rule::unique()->ignore()` and `sometimes` semantics for PATCH. Test that an employee can save their own unchanged email but not a colleague's.
4. **422 contract test.** For `POST /api/v1/leave-requests`, write a Pest test asserting: status 422, top-level `message`, `errors.starts_on` array, and `Content-Type: application/json` even when the client omits the Accept header (via your ForceJsonResponse middleware).
5. **Batch-validated lines.** Replace `lines.*.product_id => exists` with a custom rule that runs a single `whereIn` query and reports per-index errors (`lines.3.product_id`). Verify query count with Telescope drops from N to 1.

## Mini Project

**"Leave request intake, both interfaces":** the same domain operation exposed to web (Inertia) and API v1.

Requirements checklist:

- [ ] `StoreLeaveRequestRequest` with `authorize()`, enum + date + tenant-scoped rules, normalization, custom messages/attributes
- [ ] Web controller returns Inertia redirect with flash; API controller returns 201 + resource
- [ ] Both controllers pass only `validated()` to a shared `SubmitLeaveRequest` action
- [ ] `ForceJsonResponse` middleware on the api group; fallback and errors all JSON
- [ ] Documented 422 example committed to `docs/api/errors.md`
- [ ] Tests: 403 (unauthorized), 422 (each rule), 201/302 happy paths, cross-tenant approver rejected
- [ ] `php artisan route:list` shows only intended endpoints (`apiResource ... ->only(...)`)

## Enterprise Project Example

The ERP invoicing module shows the full pattern under load. Schema: `invoices(id, tenant_id, customer_id, number unique, status, total_cents)`, `invoice_lines(id, invoice_id, product_id, quantity, unit_price_cents)`.

```php
// app/Http/Requests/Invoices/StoreInvoiceRequest.php
final class StoreInvoiceRequest extends FormRequest
{
    public function authorize(): bool
    {
        return $this->user()->can('create', Invoice::class);
    }

    protected function prepareForValidation(): void
    {
        $this->merge([
            'issued_on' => $this->normalizeDate($this->input('issued_on')),
        ]);
    }

    public function rules(): array
    {
        $tenantId = $this->user()->tenant_id;

        return [
            'customer_id' => ['required',
                Rule::exists('customers', 'id')->where('tenant_id', $tenantId)],
            'issued_on'   => ['required', 'date'],
            'due_on'      => ['required', 'date', 'after_or_equal:issued_on'],
            'lines'       => ['required', 'array', 'min:1', 'max:500'],
            'lines.*.product_id' => ['required', 'integer'],
            'lines.*.quantity'   => ['required', 'integer', 'min:1', 'max:10000'],
            'lines'       => [new AllProductsBelongToTenant($tenantId)],  // single-query batch check
        ];
    }
}
```

```php
// Web + API controllers share the action; each shapes its own response
// app/Http/Controllers/Api/V1/InvoiceController.php
public function store(StoreInvoiceRequest $request, CreateInvoice $action): JsonResponse
{
    $invoice = $action->handle(
        header: $request->safe()->except('lines'),
        lines:  $request->safe()->only('lines')['lines'],
        tenant: $request->user()->tenant,
    );

    return InvoiceResource::make($invoice)->response()->setStatusCode(201);
}
```

A partner integration once sent `"quantity": "10 pcs"` for thousands of invoices; every request failed with the documented 422 shape, their retry queue surfaced `errors["lines.17.quantity"]` verbatim in their logs, and they fixed the bug without a single support call. That is what a stable validation contract buys.

## Interview Questions

1. **Walk through the FormRequest lifecycle.**
   Container instantiation with route/user context → `authorize()` (false → 403) → `prepareForValidation()` → `rules()` evaluated by the validator (failure → `ValidationException` → 302-with-session-errors for web or 422 JSON for `expectsJson`) → `passedValidation()` → controller runs with guaranteed-valid input.

2. **`validated()` vs `safe()` — when each?**
   Both return only validated input. `validated()` gives a plain array (optionally one key with default) — the default hand-off to actions. `safe()` returns a `ValidatedInput` object with `only`/`except`/`merge`/`missing` and property access — use when subdividing input for multiple consumers.

3. **Where do `authorize()` checks end and policy checks begin?**
   `authorize()` answers "may this user attempt this operation" and often *delegates to* a policy (`$this->user()->can(...)`). Record-level rules stay in policies so they're reusable from controllers, actions, and Blade/Inertia checks; the request just invokes them early for a pre-validation 403.

4. **What does Laravel return for failed API validation, and how do you customize it globally?**
   422 with `{"message": "...", "errors": {"field": ["msg", ...]}}` when the request expects JSON. Customize once by overriding `ValidationException` rendering in `bootstrap/app.php` `withExceptions()` — never per controller.

5. **Why is `unique` on update a classic bug, and the fix?**
   The record's own current value collides with itself. `Rule::unique(...)->ignore($this->route('employee'))` excludes the bound model's id from the check.

6. **How do you validate an array of line items efficiently?**
   Shape rules (`lines => array|min|max`, `lines.*.quantity => integer|min`) plus a custom rule or post-validation `whereIn` performing one batched existence/ownership query instead of N `exists` lookups, reporting errors with per-index keys.

7. **What belongs in `prepareForValidation()` and what is forbidden there?**
   Input normalization only: merging defaults, casting checkbox booleans, canonicalizing dates/codes. Forbidden: DB writes, events, HTTP calls, anything non-deterministic — it runs before validation on every request, including invalid ones.

8. **Nested namespaces vs feature folders — how do you choose?**
   Nested namespaces (Controllers/Web|Api/Module) keep Laravel defaults and tooling — right for small-to-mid teams. Feature folders group a bounded context's controllers/requests/actions/models per module — right when several teams own separate domains and need directory-level ownership. Consistency beats either choice; mixing them is the failure mode.

## Laravel Documentation References

- [Validation](https://laravel.com/docs/12.x/validation)
- [Validation — Form Request Validation](https://laravel.com/docs/12.x/validation#form-request-validation)
- [Validation — Preparing Input for Validation](https://laravel.com/docs/12.x/validation#preparing-input-for-validation)
- [Validation — Working with Validated Input](https://laravel.com/docs/12.x/validation#working-with-validated-input)
- [Validation — Custom Messages](https://laravel.com/docs/12.x/validation#customizing-the-error-messages)
- [Validation — Rule::unique / ignore](https://laravel.com/docs/12.x/validation#rule-unique)
- [Controllers — API Resource Routes](https://laravel.com/docs/12.x/controllers#api-resource-routes)
- [Eloquent — API Resources](https://laravel.com/docs/12.x/eloquent-resources)
- [Errors — Exception Handling](https://laravel.com/docs/12.x/errors)

## Additional Resources

- **Article:** "Form Request Validation Deep Dive" — Laravel News (laravel-news.com) recurring validation coverage
- **Book:** *Battle Ready Laravel* (Ash Allen) — validation and request-layer hardening chapters
- **Package:** [spatie/laravel-data](https://github.com/spatie/laravel-data) — DTOs with validation, a next step beyond validated arrays
- **Video:** Laracasts — "Form Request Objects" and "API Error Handling" episodes
- **Reference:** RFC 9110 §15.5.21 — 422 Unprocessable Content semantics
