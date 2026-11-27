# Phase 10 · Lesson 1 — Validation Architecture & Form Requests

> **Phase 10 — Validation** · Estimated time: **4 hours**

## Learning Objectives

- [ ] Decide where validation belongs in a layered Laravel application
- [ ] Use inline `$request->validate()` and know when to graduate to Form Requests
- [ ] Build Form Requests with `authorize()`, `rules()`, `messages()`, `attributes()`, and `prepareForValidation()`
- [ ] Apply the essential rule set by category: strings, numbers, dates, booleans, arrays, database rules
- [ ] Scope `exists`/`unique` correctly, including ignoring the current model on update
- [ ] Control failure behavior with `bail` and `stopOnFirstFailure`
- [ ] Handle error bags correctly in both Blade and Inertia + Vue 3

## Why This Topic Exists

Every request field is untrusted input — from users who make mistakes and from attackers who don't. Validation is the boundary that converts "whatever arrived over HTTP" into "data the rest of the app may assume is well-formed." When that boundary is fuzzy — some rules in controllers, some in the front end only, some nowhere — you get corrupted data (negative salaries, orphaned department IDs), security holes, and duplicated rule definitions that drift apart. Laravel's answer is a declarative rule engine plus Form Requests as the standard container, so the boundary is explicit, testable, and lives in exactly one place per operation.

## Theory

### 1. Where validation belongs

```
HTTP Request
   │
   ▼
FormRequest ── authorize() ──▶ 403 if the actor may not attempt this
   │           rules()     ──▶ 422 (or redirect) if the INPUT is malformed
   ▼
Controller ── hands validated() data to…
   │
   ▼
Service / Action ── enforces BUSINESS rules (leave balance sufficient,
   │                invoice not already posted) → domain exceptions
   ▼
Database ── last line: NOT NULL, FKs, unique indexes
```

The layering rule: **Form Requests validate input shape and request-level integrity; services enforce business invariants; the database backstops both.** Client-side (Vue) validation is UX only — it reduces round-trips, it protects nothing. Anything the front end checks, the back end must check again.

### 2. Inline `validate()` vs Form Requests

Inline works and is fine for small, single-use cases:

```php
public function store(Request $request)
{
    $validated = $request->validate([
        'name'  => ['required', 'string', 'max:120'],
        'email' => ['required', 'email', 'unique:employees,email'],
    ]);

    Employee::create($validated);
}
```

On failure Laravel throws `ValidationException`: web requests redirect back with errors + old input; JSON requests get a 422. You never write that branching yourself.

Graduate to a **Form Request** when rules exceed a few lines, are reused, need authorization, or need preparation/normalization:

```php
php artisan make:request StoreLeaveRequestRequest
```

```php
class StoreLeaveRequestRequest extends FormRequest
{
    public function authorize(): bool
    {
        // May this actor ATTEMPT the operation? (403 on false)
        return $this->user()->can('create', [LeaveRequest::class, $this->employee()]);
    }

    public function rules(): array
    {
        return [
            'employee_id' => ['required', 'integer',
                Rule::exists('employees', 'id')->where('tenant_id', $this->user()->tenant_id)],
            'type'        => ['required', Rule::enum(LeaveType::class)],
            'starts_at'   => ['required', 'date', 'after_or_equal:today'],
            'ends_at'     => ['required', 'date', 'after_or_equal:starts_at'],
            'reason'      => ['nullable', 'string', 'max:1000'],
            'half_day'    => ['sometimes', 'boolean'],
        ];
    }

    protected function prepareForValidation(): void
    {
        // Normalize BEFORE rules run — trim, coerce, derive
        $this->merge([
            'half_day' => $this->boolean('half_day'),
        ]);
    }

    public function messages(): array
    {
        return [
            'ends_at.after_or_equal' => 'The end date must not be before the start date.',
        ];
    }

    public function attributes(): array
    {
        return ['starts_at' => 'start date', 'ends_at' => 'end date'];
    }
}
```

```php
public function store(StoreLeaveRequestRequest $request)
{
    // Reaching this line means: authorized AND valid.
    $leave = $this->leaveService->submit($request->validated());

    return redirect()->route('leave.show', $leave);
}
```

Prefer `$request->validated()` (only what rules covered) over `$request->all()` — it is your mass-assignment safety companion. `$request->safe()->only([...])` / `->except([...])` give finer slices.

### 3. Essential rules by category

**Strings**

```php
'name'     => ['required', 'string', 'max:120'],
'code'     => ['required', 'string', 'size:6', 'alpha_num:ascii'],
'email'    => ['required', 'string', 'email:rfc,dns', 'max:254'],
'website'  => ['nullable', 'url:https'],
'phone'    => ['nullable', 'string', 'regex:/^\+?[0-9\s\-()]{7,20}$/'],
'notes'    => ['nullable', 'string', 'max:5000'],
'status'   => ['required', 'in:draft,submitted,approved'],   // or Rule::enum(Status::class)
'uuid_ref' => ['required', 'uuid'],
```

Notes: `string` alone permits `''`? No — `required` rejects empty strings; `nullable` permits `null` but not malformed values. Always cap `max:` on every string — unbounded text is a storage and abuse vector.

**Numbers**

```php
'quantity'    => ['required', 'integer', 'min:1', 'max:10000'],
'unit_price'  => ['required', 'decimal:0,2', 'min:0'],          // up to 2 decimal places
'discount'    => ['required', 'numeric', 'between:0,100'],
'salary'      => ['required', 'integer', 'min:0', 'max_digits:9'],  // store cents as int
'employee_id' => ['required', 'integer', 'gt:0'],
```

`integer` accepts numeric strings ("42") because HTTP is stringly-typed; combine with `$request->integer('quantity')` or casts when consuming. `gt:`/`gte:`/`lt:`/`lte:` also compare against *other fields*: `'max_amount' => ['gte:min_amount']`.

**Dates**

```php
'hired_at'   => ['required', 'date'],
'starts_at'  => ['required', 'date', 'after_or_equal:today'],
'ends_at'    => ['required', 'date', 'after:starts_at', 'before:'.now()->addYear()->toDateString()],
'period'     => ['required', 'date_format:Y-m'],
'expires_at' => ['nullable', 'date', 'after:now'],
```

`date` accepts anything `strtotime` parses; when the format is contractual (APIs, imports) pin it with `date_format:`. Comparison rules (`after`, `before_or_equal`, …) accept either a field name or a parseable date string.

**Booleans**

```php
'is_active'      => ['required', 'boolean'],   // true/false/1/0/"1"/"0"
'accepts_terms'  => ['accepted'],              // must be affirmatively on (checkboxes)
'notify_manager' => ['sometimes', 'boolean'],  // validate only if present
'requires_badge' => ['required_if:location,onsite', 'boolean'],
```

HTML checkboxes are *absent* when unchecked — `sometimes` or `prepareForValidation()` with `$this->boolean()` handles that reality.

**Arrays**

```php
'skills'          => ['required', 'array', 'min:1', 'max:20'],
'skills.*'        => ['string', 'max:50', 'distinct'],
'department_ids'  => ['required', 'array'],
'department_ids.*'=> ['integer', Rule::exists('departments', 'id')],
'metadata'        => ['nullable', 'array:source,campaign'],   // ONLY these keys allowed
```

Rule of thumb: always validate both the array container (type, size bounds) and its elements (`.*`). Lesson 2 goes deep on nested structures.

**Database rules — `exists` and `unique`**

```php
// exists: the FK must reference a real, in-scope row
'department_id' => ['required', Rule::exists('departments', 'id')
    ->where('tenant_id', $this->user()->tenant_id)
    ->whereNull('archived_at')],

// unique on create — scoped to tenant, ignoring soft-deleted rows
'email' => ['required', 'email', Rule::unique('employees', 'email')
    ->where('tenant_id', $this->user()->tenant_id)
    ->whereNull('deleted_at')],
```

**Unique on update — the ignore pattern.** Without it, saving an employee unchanged fails because their own row "already uses" the email:

```php
class UpdateEmployeeRequest extends FormRequest
{
    public function rules(): array
    {
        return [
            'email' => ['required', 'email',
                Rule::unique('employees', 'email')
                    ->ignore($this->route('employee'))          // pass the MODEL or id
                    ->where('tenant_id', $this->user()->tenant_id)],
        ];
    }
}
```

Security note: **never pass raw request input to `ignore()`** (`->ignore($request->input('id'))`) — an attacker supplies someone else's id and bypasses uniqueness. Use route-bound models or trusted values only. A DB unique index remains the final race-condition-proof guarantee; the rule exists for friendly errors, the index for correctness.

### 4. Stopping early — `bail` and `stopOnFirstFailure`

```php
// bail: stop running FURTHER RULES ON THIS FIELD after the first failure
'email' => ['bail', 'required', 'email', 'unique:employees,email'],
// without bail: a malformed email still triggers the unique DB query — wasted work
```

`bail` is per-field. To stop the entire validation at the first failed field:

```php
protected $stopOnFirstFailure = true;   // on the FormRequest
// or: Validator::make($data, $rules)->stopOnFirstFailure()->validate();
```

Use `bail` routinely in front of expensive rules (`unique`, `exists`, custom DB-checking rules). Use `stopOnFirstFailure` sparingly — users prefer seeing all their mistakes at once; it fits machine-to-machine imports where the first error aborts anyway.

### 5. Error bags in Blade and Inertia

**Blade** — `$errors` (a `ViewErrorBag`) is always available:

```blade
@error('email')
    <p class="text-red-600 text-sm">{{ $message }}</p>
@enderror

<input name="email" value="{{ old('email') }}"
       class="@error('email') border-red-500 @enderror">

{{-- Named bags when two forms share a page --}}
{{-- validateWithBag('createDepartment', ...) in the controller --}}
@error('name', 'createDepartment') <p>{{ $message }}</p> @enderror
```

**Inertia + Vue 3** — errors arrive as a plain object shared via the `errors` page prop; `useForm` wires it all:

```vue
<script setup>
import { useForm } from '@inertiajs/vue3'

const form = useForm({
    employee_id: null,
    type: 'annual',
    starts_at: '',
    ends_at: '',
    reason: '',
})

function submit() {
    form.post(route('leave.store'), {
        onSuccess: () => form.reset('reason'),
    })
}
</script>

<template>
    <form @submit.prevent="submit">
        <input v-model="form.starts_at" type="date" />
        <p v-if="form.errors.starts_at" class="text-red-600 text-sm">
            {{ form.errors.starts_at }}
        </p>

        <button :disabled="form.processing">Submit</button>
    </form>
</template>
```

Key differences from Blade: Inertia flattens each field to its **first** error message (string, not array); nested/array fields arrive as dotted keys (`lines.2.qty`), so read them via `form.errors['lines.2.qty']`. Old input isn't needed — the Vue component still holds its state after the 422 round-trip. Named error bags surface as `errors.createDepartment.name` scoping when configured.

## Real-World Use Cases

- **HRMS leave submission** — `StoreLeaveRequestRequest` validates dates, enum type, tenant-scoped `employee_id`; the service layer separately enforces "sufficient balance" and "no overlap" (business rules, Lesson 2 makes overlap a custom rule).
- **ERP supplier onboarding** — tax-number `regex` + tenant-scoped `unique`, IBAN format checks, `exists` on payment-terms — with `bail` so the DB rules only run on well-formed values.
- **CRM inline lead editing** — dozens of small PATCHes share one `UpdateLeadRequest` using `sometimes` so partial payloads validate only what they send.
- **Employee profile update** — the canonical `unique(...)->ignore($employee)` case for email and national-ID fields, tenant-scoped, ignoring soft-deleted rows.
- **SaaS workspace settings** — one settings screen posts to multiple endpoints; named error bags keep the "rename workspace" errors from lighting up the "invite member" form.

## Best Practices

| Practice | Why |
|---|---|
| One Form Request per operation (Store*/Update*), not per model | Create vs update rules always diverge (ignore, sometimes) |
| Consume `validated()`/`safe()`, never `all()`, after validation | Unvalidated fields must not reach `create()`/`fill()` |
| Scope every `exists`/`unique` to the tenant in multi-tenant apps | Unscoped rules leak cross-tenant existence and block reuse |
| `bail` before `unique`/`exists`/custom DB rules | Skips pointless queries on malformed input |
| Normalize in `prepareForValidation()`, not in controllers | One normalization point; rules see canonical input |
| Cap `max:` on all strings and `max:`/`max_digits:` on numbers | Bounds are both data hygiene and abuse limits |
| Keep business invariants in services, not rule closures | Balance checks belong with domain logic and its tests |
| Pair `unique` rules with real DB unique indexes | The rule is race-prone; the index is the guarantee |
| Test Form Requests via HTTP feature tests hitting real endpoints | Verifies rules, messages, redirects/422s, and auth together |

## Common Mistakes

**Passing `all()` to create after validating**

```php
// ❌ validated, then ignored the result — extra fields ride along into fill()
$request->validate(['name' => 'required']);
Department::create($request->all());

// ✅ only rule-covered fields
$data = $request->validate(['name' => ['required', 'string', 'max:120']]);
Department::create($data);
```

**Unscoped unique in a multi-tenant table**

```php
// ❌ tenant B can't use an email tenant A used; also leaks that it exists
'email' => ['required', 'email', 'unique:employees,email'],

// ✅ uniqueness within the tenant, skipping soft-deleted
'email' => ['required', 'email', Rule::unique('employees', 'email')
    ->where('tenant_id', $this->user()->tenant_id)
    ->whereNull('deleted_at')],
```

**Update form fails on unchanged unique field**

```php
// ❌ the employee's own row triggers the collision
'email' => ['required', 'email', Rule::unique('employees', 'email')],

// ✅ ignore the current model (from route binding — never from request input)
'email' => ['required', 'email',
    Rule::unique('employees', 'email')->ignore($this->route('employee'))],
```

**`nullable` missing on optional fields**

```php
// ❌ optional field with a null value fails 'date'
'terminated_at' => ['date'],

// ✅ explicitly optional
'terminated_at' => ['nullable', 'date'],
```

**Authorization logic inside `rules()`**

```php
// ❌ silently produces confusing 422s for permission problems
public function rules(): array
{
    return $this->user()->isManager() ? $this->managerRules() : [];
}

// ✅ permission concerns live in authorize() (→ 403), rules stay about input
public function authorize(): bool
{
    return $this->user()->can('update', $this->route('employee'));
}
```

## Performance Considerations

- `unique`/`exists` each run a real query per request — `bail` prevents them on already-invalid fields, and the referenced columns must be indexed (they are queries like any other; an unindexed `exists` on a 5M-row table adds ~200 ms to every submit).
- `email:dns` performs live DNS lookups — fine for signup flows, wrong for high-volume APIs and flaky in CI; prefer `email:rfc` there.
- Validation runs before controller code: a heavy Form Request *is* your endpoint's floor latency. Keep rule closures free of unbatched queries (a closure querying per array element is an N+1 inside validation).
- `stopOnFirstFailure` genuinely reduces work on large rule sets for machine clients; humans get better UX from full error lists — choose per audience.
- Massive array payloads (10k invoice lines) make even cheap per-element rules add up; cap array sizes (`max:`) and push truly huge imports to queued, chunked validation (Lesson 2/3).

## Security Considerations

- **Server-side validation is the only validation.** Vue checks are UX; anyone with curl bypasses them. Every rule that matters must exist in the Form Request.
- **Validation feeds mass-assignment safety**: `validated()` + `$fillable` together ensure attacker-added fields (`role`, `salary_cents`, `tenant_id`) neither pass rules nor reach the model.
- **`ignore()` with user input is an IDOR**: `Rule::unique(...)->ignore($request->id)` lets an attacker name a victim's id and duplicate their unique value. Only route-bound models/trusted ids.
- **Unscoped `exists` is an authorization leak**: `exists:employees,id` accepts *any* tenant's employee — scope with `->where('tenant_id', ...)` or the rule itself becomes the cross-tenant reference vector.
- **Enumeration via error messages**: "email already taken" on login-adjacent flows confirms account existence. On sensitive surfaces, prefer generic messaging and uniform timing.
- **Regex rules can be ReDoS vectors**: catastrophic backtracking on attacker-supplied strings pegs a CPU. Keep patterns simple/anchored, cap input length *before* the regex rule runs (`max` first in the rule array).
- **Authorize in `authorize()`**: returning `true` unconditionally and "checking later" is how unprotected endpoints ship. The Form Request is the earliest reliable gate — use it.

## Hands-On Exercises

1. **Inline → Form Request refactor.** Take a `DepartmentController::store` with inline validation and extract `StoreDepartmentRequest` with `authorize()`, custom messages, and attributes. Feature-test both the 403 and 422 paths.
2. **Full rule tour.** Build `StoreEmployeeRequest` covering all five categories: name/email/phone (strings), salary in cents (integer bounds), hired_at/probation_ends_at (date comparisons), is_remote (boolean via checkbox), skills[] (array + distinct), department_id (tenant-scoped exists). Write a Pest dataset test iterating valid/invalid payloads.
3. **The update-ignore kata.** Implement `UpdateEmployeeRequest` with tenant-scoped `unique` on email and national_id ignoring the current route model. Prove with tests: unchanged submit passes; colliding with another employee fails; soft-deleted employee's email is reusable.
4. **bail benchmarking.** Add `DB::enableQueryLog()` to a test posting a malformed email to a rule set with and without `bail` before `unique`. Assert the DB query count differs; write one sentence in the test name explaining why.
5. **Dual-form error bags.** Build one Inertia settings page with two forms (rename workspace, invite member) posting to different endpoints with named error bags; show each form only renders its own errors.

## Mini Project

**"Department & Position Management"** — a small HRMS admin module done strictly by the book.

Requirements checklist:

- [ ] CRUD for departments (name, code, cost_center, parent_department_id) and positions (title, grade, department_id, min/max salary)
- [ ] Store/Update Form Requests per entity; zero inline validation in controllers
- [ ] `code` unique per tenant; update requests use `ignore()` on the route model
- [ ] `parent_department_id` exists-scoped to tenant and must not equal the department's own id (`different` / closure)
- [ ] `max_salary` `gte:min_salary`; salaries stored as integer cents with `max_digits`
- [ ] `prepareForValidation()` uppercases `code` and trims names
- [ ] Inertia + Vue 3 forms via `useForm`, field-level errors, disabled submit while `processing`
- [ ] Feature tests: happy paths, each failing rule (assert `assertInvalid(['field'])`), 403 for non-admins, tenant isolation of unique/exists

## Enterprise Project Example

Invoice creation in an ERP — the Form Request as the boundary in front of a domain service.

```php
// invoices: id, tenant_id, customer_id, number, status, issue_date, due_date, currency
//   unique index: (tenant_id, number)

class StoreInvoiceRequest extends FormRequest
{
    public function authorize(): bool
    {
        return $this->user()->can('create', Invoice::class);
    }

    protected function prepareForValidation(): void
    {
        $this->merge([
            'number'   => strtoupper(trim((string) $this->input('number'))),
            'currency' => strtoupper((string) $this->input('currency', 'USD')),
        ]);
    }

    public function rules(): array
    {
        $tenantId = $this->user()->tenant_id;

        return [
            'customer_id' => ['bail', 'required', 'integer',
                Rule::exists('customers', 'id')
                    ->where('tenant_id', $tenantId)
                    ->where('status', 'active')],
            'number'      => ['bail', 'required', 'string', 'max:32', 'regex:/^INV-\d{4}-\d{5}$/',
                Rule::unique('invoices', 'number')->where('tenant_id', $tenantId)],
            'issue_date'  => ['required', 'date', 'before_or_equal:today'],
            'due_date'    => ['required', 'date', 'after_or_equal:issue_date'],
            'currency'    => ['required', 'size:3', Rule::in(['USD', 'EUR', 'GBP', 'INR'])],
            'notes'       => ['nullable', 'string', 'max:2000'],
            // line items validated in depth in Lesson 2
        ];
    }

    public function attributes(): array
    {
        return ['customer_id' => 'customer', 'number' => 'invoice number'];
    }
}

class InvoiceController extends Controller
{
    public function store(StoreInvoiceRequest $request, CreateInvoice $action)
    {
        // Business rules (credit limit, open-period check) live in the action —
        // it throws domain exceptions rendered separately from 422s.
        $invoice = $action->handle($request->user()->tenant, $request->validated());

        return redirect()->route('invoices.show', $invoice)
            ->with('success', "Invoice {$invoice->number} created.");
    }
}
```

The `(tenant_id, number)` unique index backstops the `unique` rule against double-submit races; the request normalizes the number before matching; and the controller stays two lines because both gates (403/422) fired before it ran.

## Interview Questions

1. **What are the layers of validation in a well-structured Laravel app?** Client-side (UX only) → Form Request (input shape, request integrity, authorization to attempt) → service/domain (business invariants) → database constraints (final guarantee). Each layer assumes the outer ones can be bypassed.
2. **`authorize()` vs a rule check — where does each belong?** `authorize()` answers "may this actor attempt this operation" and yields 403. Rules answer "is this input well-formed/consistent" and yield 422. Mixing them produces wrong status codes and confusing UX.
3. **How does `unique` ignoring work on update, and what's the security trap?** `Rule::unique(...)->ignore($model)` excludes the current row from the collision check so unchanged values pass. The trap: passing request input to `ignore()` lets attackers exclude arbitrary rows — use route-bound models only.
4. **What does `bail` do, and how is it different from `stopOnFirstFailure`?** `bail` stops evaluating remaining rules *for that one field* after its first failure (e.g., skip the `unique` query on malformed email). `stopOnFirstFailure` aborts the entire validator after the first failed field.
5. **Difference between `nullable`, `sometimes`, and `present`?** `nullable`: field may be null; other rules skip null. `sometimes`: apply rules only if the key exists in the payload (PATCH semantics). `present`: key must exist but may be empty. They compose: `['sometimes', 'nullable', 'date']`.
6. **How do validation errors reach an Inertia + Vue form?** The 422 redirects back; Inertia shares the session errors as the `errors` prop; `useForm` maps them to `form.errors.field` (first message per field, dotted keys for nested). No manual 422 handling in the component.
7. **Why keep DB unique indexes when you have `unique` rules?** The rule is check-then-act — two concurrent requests can both pass before either inserts. The index makes the second insert fail atomically; the rule exists for friendly errors, not for correctness.
8. **When is inline `validate()` acceptable?** Small, single-use, non-reused rule sets without authorization or normalization needs — internal tools, simple filters. The moment rules are shared, conditional, or the controller grows, extract a Form Request.

## Laravel Documentation References

- https://laravel.com/docs/12.x/validation
- https://laravel.com/docs/12.x/validation#form-request-validation
- https://laravel.com/docs/12.x/validation#available-validation-rules
- https://laravel.com/docs/12.x/validation#rule-unique
- https://laravel.com/docs/12.x/validation#rule-exists
- https://laravel.com/docs/12.x/validation#customizing-the-error-messages
- https://laravel.com/docs/12.x/validation#named-error-bags
- https://laravel.com/docs/12.x/eloquent#mass-assignment
- https://inertiajs.com/validation (Inertia error handling)

## Additional Resources

- Inertia.js docs: "Forms" and "Validation" — `useForm` patterns used throughout this phase
- Article: "Wild validation techniques" and Form Request deep dives on laravel-news.com
- Package: `spatie/laravel-data` — DTOs with validation, an alternative request-object style for larger teams
- Video: Laracasts "Laravel Validation" path — rule-by-rule walkthroughs
- Book: *Domain Modeling Made Functional* (Wlaschin) — the "parse, don't validate" mindset behind good boundaries
- OWASP Input Validation Cheat Sheet — the security framing for every rule you write
