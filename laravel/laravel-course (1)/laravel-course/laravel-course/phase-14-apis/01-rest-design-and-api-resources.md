# Phase 14 · Lesson 1 — REST Design & API Resources

> **Phase 14 — REST APIs** · Estimated time: **4 hours**

## Learning Objectives

- [ ] Design REST endpoints around resources, HTTP verbs, and correct status codes
- [ ] Apply enterprise URL naming conventions consistently across a large API surface
- [ ] Build `JsonResource` and `ResourceCollection` classes that shape responses deliberately
- [ ] Use `when()`, `whenLoaded()`, `whenCounted()` to prevent N+1 leaks and accidental data exposure
- [ ] Decide between API Resources, Fractal, and raw arrays — and defend the choice
- [ ] Organize resources and controllers into a versioned folder structure
- [ ] Commit to a single, consistent response envelope for the whole API

## Why This Topic Exists

Every enterprise system eventually exposes an API: a mobile app for employees to request leave, a partner integration pulling invoices, a reporting tool reading CRM pipelines. Without a design discipline, each endpoint ends up shaped by whoever wrote it that week — one returns `{"data": ...}`, another returns a bare array, a third returns snake_case here and camelCase there, and one leaks `password_hash` because someone returned `$employee->toArray()`.

REST design gives you a shared contract language (resources, verbs, status codes). Laravel's API Resources give you a transformation layer — a single place where an Eloquent model becomes JSON — so the database schema can evolve without breaking every API consumer, and so what leaves your server is an explicit allowlist, never an accident.

## Theory

### 1. Resources, verbs, and the uniform interface

REST models your domain as **resources** (nouns) manipulated by a small set of **verbs**. You do not invent endpoints like `/getEmployeeList` or `/approveLeave.php`; you expose nouns and let HTTP methods carry the action.

```
Client                         Server
  │  GET /api/v1/employees       │   read collection
  │─────────────────────────────>│
  │  POST /api/v1/employees      │   create
  │─────────────────────────────>│
  │  GET /api/v1/employees/42    │   read one
  │─────────────────────────────>│
  │  PUT/PATCH /employees/42     │   replace / partial update
  │─────────────────────────────>│
  │  DELETE /employees/42        │   delete
  │─────────────────────────────>│
```

Actions that are not CRUD get modeled as **sub-resources or state transitions**, not RPC verbs:

```text
POST   /api/v1/leave-requests/87/approval      # approve (creates an approval)
DELETE /api/v1/leave-requests/87/approval      # revoke approval
POST   /api/v1/invoices/311/payments           # record a payment
POST   /api/v1/employees/42/deactivation       # deactivate
```

This keeps the surface predictable: a new developer can guess 90% of your API from the resource list.

### 2. Status codes — the contract table

| Code | Meaning | When to use |
|------|---------|-------------|
| 200 | OK | Successful GET, PUT/PATCH returning the resource |
| 201 | Created | Successful POST that created a resource (include `Location` header) |
| 202 | Accepted | Work queued (e.g., payroll export job dispatched) |
| 204 | No Content | Successful DELETE, or update with no body |
| 400 | Bad Request | Malformed JSON, invalid query syntax |
| 401 | Unauthorized | Missing/invalid token |
| 403 | Forbidden | Authenticated but not allowed (policy denied) |
| 404 | Not Found | Missing resource — also for resources hidden by tenancy |
| 409 | Conflict | State conflict (approving an already-cancelled leave request) |
| 422 | Unprocessable Entity | Validation failed (Laravel's default for `FormRequest`) |
| 429 | Too Many Requests | Rate limit exceeded |
| 500 | Internal Server Error | Uncaught exception — never leak details |
| 503 | Service Unavailable | Maintenance mode, dependency down |

Enterprise rule: **404 for cross-tenant access, not 403.** Returning 403 for another tenant's invoice confirms the invoice exists — an information leak.

### 3. Naming conventions

| Rule | Wrong | Right |
|------|-------|-------|
| Plural nouns | `/employee/42` | `/employees/42` |
| Kebab-case paths | `/leaveRequests` | `/leave-requests` |
| No verbs in paths | `/employees/42/delete` | `DELETE /employees/42` |
| Nest only one level | `/departments/3/teams/9/members/2` | `/team-members/2` |
| snake_case JSON keys (pick one, stay consistent) | mixed | `hired_at`, `department_id` |
| Filtering via query string | `/employees/active` | `/employees?filter[status]=active` |

Shallow nesting matters: `/departments/3/employees` is fine for "employees of department 3", but once you have the employee ID, address it directly at `/employees/42`.

### 4. JsonResource — the transformation layer

A resource class is the **only** place a model becomes JSON. Generate one per exposed model:

```bash
php artisan make:resource V1/EmployeeResource
php artisan make:resource V1/EmployeeCollection
```

```php
<?php

namespace App\Http\Resources\V1;

use Illuminate\Http\Request;
use Illuminate\Http\Resources\Json\JsonResource;

/** @mixin \App\Models\Employee */
class EmployeeResource extends JsonResource
{
    public function toArray(Request $request): array
    {
        return [
            'id'            => $this->id,
            'employee_code' => $this->employee_code,
            'full_name'     => $this->full_name,
            'email'         => $this->email,
            'status'        => $this->status->value,          // backed enum
            'hired_at'      => $this->hired_at?->toIso8601String(),

            // Only present when the relation was eager-loaded by the controller
            'department'    => new DepartmentResource($this->whenLoaded('department')),
            'manager'       => new EmployeeSummaryResource($this->whenLoaded('manager')),

            // Only present when withCount() was used
            'leave_requests_count' => $this->whenCounted('leaveRequests'),

            // Field-level authorization
            'salary' => $this->when(
                $request->user()?->can('viewSalary', $this->resource),
                fn () => $this->salary,
            ),
        ];
    }
}
```

Key mechanics:

- `whenLoaded('department')` returns a `MissingValue` if the relation is **not** loaded — the key is omitted entirely, and critically, **no lazy query fires**. This is your N+1 firewall: a resource can never trigger a hidden query per row.
- `when($condition, $value)` omits the key when the condition is false — use it for authorization-gated fields like salary.
- `whenCounted()`, `whenAggregated()`, `whenPivotLoaded()` follow the same omit-if-absent pattern.
- The `@mixin` docblock gives IDE completion on `$this->` model attributes.

The controller decides what is loaded; the resource only reflects it:

```php
public function show(Employee $employee): EmployeeResource
{
    $this->authorize('view', $employee);

    return new EmployeeResource(
        $employee->load(['department', 'manager'])->loadCount('leaveRequests')
    );
}
```

### 5. Collections, wrapping, and meta

`EmployeeResource::collection($employees)` returns an anonymous collection. Create a dedicated `ResourceCollection` when the collection itself needs meta:

```php
<?php

namespace App\Http\Resources\V1;

use Illuminate\Http\Request;
use Illuminate\Http\Resources\Json\ResourceCollection;

class EmployeeCollection extends ResourceCollection
{
    public $collects = EmployeeResource::class;

    public function toArray(Request $request): array
    {
        return [
            'data' => $this->collection,
            'meta' => [
                'active_count' => $this->collection->where('status', 'active')->count(),
                'generated_at' => now()->toIso8601String(),
            ],
        ];
    }
}
```

By default Laravel wraps single resources in a `data` key. This is good — keep it. Wrapping gives you a stable place to add `meta` and `links` later without a breaking change. If someone disabled it (`JsonResource::withoutWrapping()`), a future addition of pagination meta becomes a breaking change. Decide once, per API version, and never toggle it.

Paginated responses get `links` and `meta` automatically when you pass a paginator:

```php
return EmployeeResource::collection(
    Employee::with('department')->paginate(25)
);
// => { "data": [...], "links": {...}, "meta": { "current_page": 1, ... } }
```

Add ad-hoc meta with `additional()`:

```php
return EmployeeResource::collection($employees)
    ->additional(['meta' => ['schema_version' => '2026-01']]);
```

### 6. Resources vs Fractal vs raw arrays

| Approach | Pros | Cons | Verdict |
|----------|------|------|---------|
| **API Resources** | First-party, pagination-aware, `whenLoaded` guards, zero deps | Transform logic lives in classes you must keep thin | **Default choice** |
| **Fractal (league/fractal)** | Includes/excludes syntax, serializer strategies (JSON:API) | Extra dependency, parallel abstraction to what Laravel ships, team must learn it | Only if you need strict JSON:API |
| **Raw arrays / `toArray()`** | Fast to write | Leaks hidden fields on model changes, no reuse, no conditional logic, N+1-prone | Never in production APIs |

The decisive argument against raw `$model->toArray()`: adding a column via migration silently adds it to every API response. `$hidden` on the model is a denylist; a resource is an allowlist. Enterprise APIs use allowlists.

### 7. Versioned folder structure

```
app/Http/
├── Controllers/Api/
│   ├── V1/
│   │   ├── EmployeeController.php
│   │   ├── DepartmentController.php
│   │   └── LeaveRequestController.php
│   └── V2/
│       └── EmployeeController.php
├── Resources/
│   ├── V1/
│   │   ├── EmployeeResource.php
│   │   ├── EmployeeSummaryResource.php
│   │   ├── DepartmentResource.php
│   │   └── LeaveRequestResource.php
│   └── V2/
│       └── EmployeeResource.php
└── Requests/Api/V1/
    ├── StoreEmployeeRequest.php
    └── UpdateEmployeeRequest.php
```

```php
// routes/api.php
Route::prefix('v1')
    ->name('api.v1.')
    ->middleware(['auth:sanctum'])
    ->group(base_path('routes/api/v1.php'));
```

Note the `EmployeeSummaryResource`: a slim variant (id, name, code) used when the employee appears **inside** other resources. Full resources embedding full resources recursively is how payloads balloon to megabytes.

### 8. The response envelope decision

Write it down once, in your API guidelines, and enforce it in review:

```json
// Success (single)         // Success (collection)              // Error
{ "data": { ... } }         { "data": [...],                     { "message": "...",
                              "links": { ... },                    "errors": { "field": ["..."] } }
                              "meta":  { ... } }
```

Rules: wrapping stays on; dates are ISO-8601 UTC; IDs are strings if you ever plan ULIDs; enums serialize to their string value; money serializes as `{ "amount": 129900, "currency": "INR" }` in minor units. Consistency here is worth more than any individual clever choice.

## Real-World Use Cases

- **HRMS mobile app**: `GET /api/v1/leave-requests?filter[status]=pending` powers the manager's approval inbox; `EmployeeSummaryResource` embeds requester info without exposing salary or personal data.
- **ERP partner integration**: A logistics partner polls `GET /api/v1/invoices?filter[status]=unpaid`. `InvoiceResource` exposes totals in minor units and omits internal margin fields via allowlisting.
- **CRM reporting**: BI tooling consumes `GET /api/v1/deals` with `whenCounted('activities')` — counts are computed in one query via `withCount`, never per row.
- **Multi-tenant SaaS**: Every resource route is inside tenant middleware; cross-tenant IDs 404. The same `V1` resource classes serve web (Inertia partial reloads via API) and third-party tokens.

## Best Practices

| Practice | Why |
|----------|-----|
| One resource class per exposed model per version | Single transformation point; schema changes don't leak |
| Always `whenLoaded()` for relations | Guarantees resources never trigger queries |
| Summary vs full resource variants | Controls payload depth and size |
| Keep `data` wrapping enabled | Stable envelope; meta/links can be added non-breakingly |
| Return `201` + `Location` on create | Standard client expectations, cache/proxy friendly |
| Use FormRequests for input, Resources for output | Symmetric contract boundaries |
| ISO-8601 UTC dates everywhere | No client-side timezone guessing |
| Type controller return values | Static analysis catches envelope drift |
| Document the envelope in `docs/api-guidelines.md` | New endpoints stay consistent without tribal knowledge |

## Common Mistakes

**Returning models directly**

```php
// ❌ Leaks every column, including ones added by future migrations
public function show(Employee $employee)
{
    return $employee;
}

// ✅ Explicit allowlist through a resource
public function show(Employee $employee): EmployeeResource
{
    return new EmployeeResource($employee->load('department'));
}
```

**Lazy-loading inside a resource (N+1 leak)**

```php
// ❌ Fires one query per employee in a collection of 500
'department' => new DepartmentResource($this->department),

// ✅ Omitted unless the controller eager-loaded it
'department' => new DepartmentResource($this->whenLoaded('department')),
```

**Verb-based routes**

```php
// ❌
Route::post('/leave-requests/approve/{id}', ApproveController::class);

// ✅ State transition as a sub-resource
Route::post('/leave-requests/{leaveRequest}/approval', [LeaveApprovalController::class, 'store']);
```

**Conditional that evaluates eagerly**

```php
// ❌ Salary is read (and may error) even when the user can't view it
'salary' => $this->when($request->user()->can('viewSalary', $this->resource), $this->salary),

// ✅ Closure defers evaluation until the condition passes
'salary' => $this->when($request->user()->can('viewSalary', $this->resource), fn () => $this->salary),
```

**Toggling wrapping mid-project**

```php
// ❌ In AppServiceProvider, breaking every existing consumer
JsonResource::withoutWrapping();

// ✅ Keep wrapping; if a legacy v1 had none, only unwrap inside that version's resources
```

## Performance Considerations

- **Eager-load in the controller, guard in the resource.** `Employee::with(['department', 'manager'])->paginate(25)` plus `whenLoaded()` means a 25-row page costs 3 queries, not 51.
- **Use `withCount()` instead of `->count()` in resources** — one aggregated query versus one per row.
- **Select only needed columns** for large tables: `Employee::select(['id','full_name','email','department_id','status','hired_at'])`. Resources make this safe because missing attributes surface immediately in tests.
- **Summary resources cap payload size.** A 25-employee page embedding full department + manager trees can be 10× larger than needed; summaries keep responses in the low-KB range.
- **`Model::preventLazyLoading(!app()->isProduction())`** in `AppServiceProvider` turns any accidental lazy load into an exception during development and CI.
- Resource transformation is CPU-cheap; the wins are almost always in query count and payload bytes, not in the transformer itself.

## Security Considerations

- **Allowlist output.** Never rely on `$hidden`; the resource is the security boundary for data egress. Fields like `password`, `remember_token`, internal cost fields simply never appear in `toArray()`.
- **Field-level authorization** with `when()` + policies (`viewSalary`, `viewSsn`) — role-dependent payloads from one resource class.
- **Tenancy at the query layer**, not the resource layer: global scopes / scoped bindings ensure other tenants' rows never reach a resource. Cross-tenant lookups return 404.
- **Don't expose auto-increment IDs** if enumeration is a concern — use ULIDs (`HasUlids`) for externally referenced resources like invoices.
- **Route model binding + policies on every endpoint**: `$this->authorize('view', $employee)` before any resource is built.
- Resources also shape **error** payloads indirectly: never let raw exception messages reach the envelope (covered in Lesson 3).

## Hands-On Exercises

1. **Design on paper.** Model the endpoint table (method, path, status codes) for a leave-management module: list/create/show/cancel leave requests, approve/reject as a manager, list an employee's remaining balances. No RPC verbs allowed.
2. **Build `DepartmentResource`** exposing `id`, `name`, `code`, `head` (an `EmployeeSummaryResource` via `whenLoaded`), and `employees_count` via `whenCounted`. Write a Pest test asserting the `head` key is absent when the relation isn't loaded.
3. **Field-level authorization.** Add `salary` and `bank_account_last4` to `EmployeeResource`, gated by an `EmployeePolicy::viewCompensation` policy. Test both an HR user (sees fields) and a peer (keys absent, not null).
4. **N+1 hunt.** Enable `preventLazyLoading`, point an index endpoint at 50 seeded employees, and fix every violation using `with`/`withCount` until the endpoint runs in ≤4 queries.
5. **Version fork.** Create `V2/EmployeeResource` that renames `full_name` → `name` and nests `contact: { email, phone }`. Wire `/api/v2/employees/{id}` alongside v1 and prove both versions pass their own contract tests.

## Mini Project

**Build the read-side API for a Department directory.**

Requirements:

- [ ] `GET /api/v1/departments` — paginated, each row: id, name, code, `employees_count`, head summary
- [ ] `GET /api/v1/departments/{department}` — full resource with `head`, `parent`, and `employees` (summaries)
- [ ] `POST /api/v1/departments` — FormRequest validation, returns 201 + `Location` header
- [ ] All relations behind `whenLoaded`; index endpoint ≤ 4 queries for 100 departments
- [ ] Feature tests asserting the exact JSON structure with `assertJsonStructure` and `assertJsonPath`
- [ ] `docs/api-guidelines.md` recording envelope, date, and naming decisions

## Enterprise Project Example

**HRMS: the LeaveRequest resource graph.**

```php
// Schema sketch
Schema::create('leave_requests', function (Blueprint $table) {
    $table->ulid('id')->primary();
    $table->foreignId('tenant_id')->constrained();
    $table->foreignId('employee_id')->constrained();
    $table->foreignId('leave_type_id')->constrained();
    $table->date('starts_on');
    $table->date('ends_on');
    $table->string('status')->default('pending'); // pending|approved|rejected|cancelled
    $table->foreignId('approved_by')->nullable()->constrained('employees');
    $table->timestamp('approved_at')->nullable();
    $table->text('reason')->nullable();
    $table->timestamps();
    $table->index(['tenant_id', 'status', 'starts_on']);
});
```

```php
class LeaveRequestResource extends JsonResource
{
    public function toArray(Request $request): array
    {
        return [
            'id'          => $this->id,
            'status'      => $this->status->value,
            'starts_on'   => $this->starts_on->toDateString(),
            'ends_on'     => $this->ends_on->toDateString(),
            'days'        => $this->duration_in_days,
            'employee'    => new EmployeeSummaryResource($this->whenLoaded('employee')),
            'leave_type'  => new LeaveTypeResource($this->whenLoaded('leaveType')),
            'approver'    => new EmployeeSummaryResource($this->whenLoaded('approver')),
            'approved_at' => $this->approved_at?->toIso8601String(),
            // Reason visible to owner, approver chain, and HR only
            'reason'      => $this->when(
                $request->user()?->can('viewReason', $this->resource),
                fn () => $this->reason,
            ),
        ];
    }
}
```

The manager inbox endpoint (`GET /api/v1/leave-requests?filter[status]=pending`) eager-loads `employee.department` and `leaveType`, returns 25 per page, and holds at 5 queries regardless of page size — the pattern every list endpoint in the HRMS reuses (formalized in Lesson 2).

## Interview Questions

1. **Why use API Resources instead of returning models?**
   Resources are an explicit allowlist and a stable transformation layer: schema changes don't leak into responses, conditional fields handle authorization, and `whenLoaded` prevents N+1s. Models expose everything not in `$hidden` — a denylist that fails open.

2. **What does `whenLoaded()` actually do?**
   It checks `relationLoaded()` on the model. If the relation isn't loaded it returns a `MissingValue`, which the serializer strips — the key is omitted and no lazy query fires.

3. **When would you return 404 instead of 403?**
   When confirming the resource's existence is itself a leak — cross-tenant access in SaaS, or private resources whose IDs shouldn't be probeable.

4. **PUT vs PATCH?**
   PUT replaces the full representation (idempotent by definition); PATCH applies a partial update. In practice most Laravel APIs accept both on one route and validate `sometimes` rules for PATCH semantics.

5. **How do you avoid breaking consumers when adding pagination meta?**
   Keep `data` wrapping on from day one. Additive keys inside a wrapped envelope (`meta`, `links`) are non-breaking; unwrapped root arrays make any addition a breaking change.

6. **Resource vs Fractal — when does Fractal win?**
   When you must implement strict JSON:API (sparse fieldsets, compound documents) or share transformers with non-Laravel code. Otherwise first-party Resources cover the need without a dependency.

7. **How do you expose an aggregate like `leave_requests_count` efficiently?**
   `->withCount('leaveRequests')` in the query plus `whenCounted('leaveRequests')` in the resource — one aggregated SQL query, key omitted when the count wasn't requested.

8. **Where does field-level security belong?**
   In the resource via `when()` backed by a policy method — the check runs per-response with request context, and the same class serves all roles without duplicating transformers.

## Laravel Documentation References

- [Eloquent: API Resources](https://laravel.com/docs/12.x/eloquent-resources)
- [Routing](https://laravel.com/docs/12.x/routing)
- [Controllers](https://laravel.com/docs/12.x/controllers)
- [Authorization (Policies)](https://laravel.com/docs/12.x/authorization)
- [Eloquent: Relationships — eager loading](https://laravel.com/docs/12.x/eloquent-relationships#eager-loading)
- [Validation (Form Requests)](https://laravel.com/docs/12.x/validation#form-request-validation)

## Additional Resources

- *Build APIs You Won't Hate* — Phil Sturgeon (REST design fundamentals)
- *API Design Patterns* — JJ Geewax (resource modeling, custom methods)
- RFC 9110 — HTTP Semantics (the actual source for verbs/status codes)
- spatie/laravel-data — DTO-based alternative for request/response shaping
- Laracasts: "Build a RESTful API with Laravel" series
- Stripe & GitHub API references — study their envelope/versioning consistency
