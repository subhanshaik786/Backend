# Phase 2 · Lesson 3 — Resource Routes & Route Model Binding

> **Phase 2 — Routing** · Estimated time: **4 hours**

## Learning Objectives

- [ ] Generate full, partial, nested, and shallow resource routes and know what each produces
- [ ] Use `apiResource` for JSON endpoints without create/edit forms
- [ ] Apply implicit and explicit route model binding, including custom keys
- [ ] Scope child bindings to their parent for nested resources
- [ ] Bind soft-deleted models with `withTrashed()` and PHP enums with implicit enum binding
- [ ] Recognize when model binding hurts: authorization ordering and query cost

## Why This Topic Exists

CRUD is 80% of enterprise application surface area. Employees, departments, invoices, leave requests — each needs the same seven operations, and hand-writing seven routes per resource across 40 resources produces 280 lines of near-identical code with 280 chances for inconsistency. `Route::resource` compresses the convention into one line.

Model binding attacks the other repetition: the first three lines of every `show`/`update`/`destroy` method used to be "find the model or 404." Binding moves that into the router — and, crucially for multi-tenant systems, *scoped* binding moves "verify this child belongs to that parent" into the router too, closing a whole class of insecure-direct-object-reference (IDOR) bugs.

But convenience has edges. Binding runs database queries before your authorization logic by default, and misused nested bindings can double query counts. This lesson covers both the power and the sharp edges.

## Theory

### 1. Full Resource Routes

```php
Route::resource('employees', EmployeeController::class);
```

One line produces seven routes:

| Verb | URI | Action | Route Name |
|---|---|---|---|
| GET | `/employees` | index | employees.index |
| GET | `/employees/create` | create | employees.create |
| POST | `/employees` | store | employees.store |
| GET | `/employees/{employee}` | show | employees.show |
| GET | `/employees/{employee}/edit` | edit | employees.edit |
| PUT/PATCH | `/employees/{employee}` | update | employees.update |
| DELETE | `/employees/{employee}` | destroy | employees.destroy |

`php artisan make:controller EmployeeController --resource --model=Employee` scaffolds the matching controller.

### 2. Partial and API Resources

Never expose actions you have not implemented:

```php
// Whitelist
Route::resource('invoices', InvoiceController::class)->only(['index', 'show']);

// Blacklist — HRMS rule: employees are deactivated, never deleted
Route::resource('employees', EmployeeController::class)->except(['destroy']);

// API resources drop create/edit (no HTML forms in an API) → 5 routes
Route::apiResource('leave-requests', Api\LeaveRequestController::class);

// Bulk registration
Route::apiResources([
    'employees'   => Api\EmployeeController::class,
    'departments' => Api\DepartmentController::class,
]);
```

Useful modifiers:

```php
Route::resource('departments', DepartmentController::class)
    ->names('org.departments')                    // rename the route-name family
    ->parameters(['departments' => 'department']) // control the parameter name
    ->missing(fn (Request $request) =>            // custom 404 behavior (web UX)
        redirect()->route('departments.index')->with('error', 'Department not found.'));
```

### 3. Nested and Shallow Resources

Nesting expresses ownership in the URI:

```php
Route::resource('departments.employees', DepartmentEmployeeController::class);
// GET /departments/{department}/employees/{employee} → departments.employees.show
```

Full nesting makes *every* URI carry the parent — verbose once you have a unique child id. **Shallow nesting** keeps the parent only where it adds information (index/create/store) and drops it where the child id is sufficient:

```php
Route::resource('departments.employees', DepartmentEmployeeController::class)->shallow();
```

| Verb | URI | Name |
|---|---|---|
| GET | `/departments/{department}/employees` | departments.employees.index |
| GET | `/departments/{department}/employees/create` | departments.employees.create |
| POST | `/departments/{department}/employees` | departments.employees.store |
| GET | `/employees/{employee}` | employees.show |
| GET | `/employees/{employee}/edit` | employees.edit |
| PUT/PATCH | `/employees/{employee}` | employees.update |
| DELETE | `/employees/{employee}` | employees.destroy |

Rule of thumb: **one level of nesting maximum.** `/tenants/{tenant}/departments/{department}/employees/{employee}` is a smell — the tenant belongs in the subdomain, and the department is derivable from the employee.

### 4. Implicit Route Model Binding

Type-hint a model whose variable name matches the route parameter and Laravel injects the found model — or throws a 404 before your code runs:

```php
Route::get('/employees/{employee}', [EmployeeController::class, 'show']);

public function show(Employee $employee): Response
{
    // $employee is already loaded; ModelNotFoundException → 404 handled it
    return Inertia::render('Employees/Show', ['employee' => $employee]);
}
```

**Custom keys** — bind by something other than the primary key:

```php
// Per-route: /invoices/INV-2026-000123
Route::get('/invoices/{invoice:number}', [InvoiceController::class, 'show']);

// Model-wide: every {tenant} binds by slug
final class Tenant extends Model
{
    public function getRouteKeyName(): string
    {
        return 'subdomain';
    }
}
```

Custom-keyed columns **must be indexed** (ideally unique) — the router queries them on every request.

### 5. Scoped Bindings for Nested Resources

The IDOR trap: `/departments/5/employees/1042` — by default Laravel resolves *each* binding independently. Employee 1042 loads even if it belongs to department 9. Scoped binding forces the child to be queried **through the parent's relationship**:

```php
// Automatic scoping when the child uses a custom key
Route::get('/departments/{department}/employees/{employee:employee_code}', ...);

// Explicit scoping regardless of key
Route::resource('departments.employees', DepartmentEmployeeController::class)
    ->scoped();

Route::get('/departments/{department}/employees/{employee}', ...)
    ->scopeBindings();
```

Scoped resolution runs roughly:

```
1. SELECT * FROM departments WHERE id = 5           → $department
2. $department->employees()->findOrFail(1042)       → 404 if not in department 5
   (relationship name inferred from the parameter: "employee" → employees())
```

Wrong-parent access becomes a 404 — indistinguishable from "does not exist," which is exactly what you want.

### 6. Soft-Deleted Models and `withTrashed()`

Implicit binding excludes soft-deleted rows — a 404 for a trashed invoice. Admin screens that must show archived records opt in per route:

```php
Route::get('/admin/invoices/{invoice}', [Admin\InvoiceController::class, 'show'])
    ->withTrashed();

// Restore endpoints are the canonical use case
Route::post('/admin/employees/{employee}/restore', [Admin\EmployeeController::class, 'restore'])
    ->withTrashed()
    ->name('admin.employees.restore');
```

Do not apply `withTrashed()` to public-facing routes: "deleted means gone" is usually part of the business contract.

### 7. Enum Binding

A backed enum type-hint constrains the segment to valid enum values — invalid values 404 at the router:

```php
enum LeaveStatus: string
{
    case Pending  = 'pending';
    case Approved = 'approved';
    case Rejected = 'rejected';
}

Route::get('/leave-requests/status/{status}', [LeaveRequestController::class, 'byStatus']);

public function byStatus(LeaveStatus $status): Response
{
    return Inertia::render('Leave/Index', [
        'requests' => LeaveRequest::where('status', $status)->paginate(25),
    ]);
    // /leave-requests/status/approved → LeaveStatus::Approved
    // /leave-requests/status/bogus    → 404, controller never runs
}
```

### 8. Explicit Binding and Custom Resolution

When resolution needs logic (multiple lookup strategies, tenant scoping baked in), register it in `AppServiceProvider::boot()`:

```php
// Simple explicit mapping
Route::model('employee', Employee::class);

// Full custom resolution: accept id OR employee code, always tenant-scoped
Route::bind('employee', function (string $value) {
    return Employee::query()
        ->where('tenant_id', app(Tenant::class)->id)
        ->where(fn ($q) => $q->where('id', $value)->orWhere('employee_code', $value))
        ->firstOrFail();
});
```

Alternatively, override `resolveRouteBinding(mixed $value, ?string $field)` on the model itself. Prefer route-level tools first; `Route::bind` is global and easy to forget about.

### 9. When Binding Hurts

**Authorization ordering.** Binding queries the database in middleware (`SubstituteBindings`), which by default runs *before* your controller's authorization:

```
Request → auth → SubstituteBindings (DB query!) → controller → authorize()
```

Consequences: (a) you pay a query even for requests that will be denied; (b) existence is revealed before authorization runs — a 404 vs 403 difference an attacker can measure; (c) route-level `can:` middleware needs the model, so Laravel intentionally orders `SubstituteBindings` first — but if you write custom middleware expecting the model, ordering bites back.

Mitigation: policies + `can:` middleware pair naturally with binding (`->middleware('can:view,invoice')`), and return 404 instead of 403 for cross-tenant probes (`Response::denyAsNotFound()` in policies).

**Query cost.** Every bound parameter is one query. `/departments/{department}/employees/{employee}` = two queries before your code runs; scoped bindings join through relations. For hot endpoints:

```php
// ❌ Binding loads the full Invoice row just so we can re-query with relations
public function show(Invoice $invoice) {
    $invoice->load(['lines.product', 'customer', 'payments']);
}

// ✅ For heavy aggregates, take the raw id and build one intentional query
Route::get('/invoices/{invoiceId}/analytics', [InvoiceAnalyticsController::class, 'show'])
    ->whereNumber('invoiceId');

public function show(int $invoiceId) {
    $invoice = Invoice::with(['lines.product', 'customer', 'payments'])
        ->withSum('payments', 'amount')
        ->findOrFail($invoiceId);
}
```

Binding is a default, not a law. Skip it when the resolution query would be discarded, when you need `with()`/aggregates anyway, or when a service layer owns the lookup.

## Real-World Use Cases

| Scenario | Feature applied |
|---|---|
| ERP invoices addressed by business number `INV-2026-000123` | Custom binding key `{invoice:number}` on a unique-indexed column |
| HRMS department → employee drill-down | Shallow nested resource + `scoped()` to block cross-department IDOR |
| Admin "recycle bin" restoring deactivated employees | `withTrashed()` on the restore route only |
| CRM pipeline filters `/deals/stage/{stage}` | Enum binding — invalid stages 404 without touching the controller |
| Multi-tenant SaaS where every URL id must stay in-tenant | `Route::bind` / `resolveRouteBinding` adding the tenant scope centrally |
| Public API exposing ULIDs instead of sequential ids | `getRouteKeyName()` returning `ulid` — no enumeration |

## Best Practices

| Practice | Rationale |
|---|---|
| Always use `only()`/`except()` on resources | Exposing unimplemented actions is dead attack surface |
| Prefer `apiResource` for JSON controllers | `create`/`edit` routes returning 500s confuse API consumers |
| Nest one level max, use `shallow()` | Short URLs, fewer bindings, fewer queries |
| Always `scoped()` (or `scopeBindings()`) on nested params | Router-level IDOR protection beats per-controller checks |
| Unique index every custom binding key | The router queries it on every request |
| Keep `withTrashed()` off public routes | Soft-deletion semantics are a business rule, not a default |
| Use policies + `can:` middleware with bindings | Authorization co-located with resolution, consistent 403/404 behavior |
| Verify generated routes with `route:list` after resource changes | `only`/`except`/`shallow` mistakes are silent otherwise |

## Common Mistakes

**Nested binding without scoping (IDOR):**

```php
// ❌ /departments/5/employees/1042 loads employee 1042 from ANY department
Route::resource('departments.employees', DepartmentEmployeeController::class);

// ✅ Child resolved through the parent relationship — wrong parent → 404
Route::resource('departments.employees', DepartmentEmployeeController::class)->scoped();
```

**Parameter/argument name mismatch silently skipping binding:**

```php
// ❌ Route says {employee}; argument named $user → no binding, $user is the raw string
Route::get('/employees/{employee}', [EmployeeController::class, 'show']);
public function show(Employee $user) { /* $user was never bound */ }

// ✅ Names must match
public function show(Employee $employee) { /* bound */ }
```

**Re-querying a model you already bound:**

```php
// ❌ Two queries for the same row
public function show(Invoice $invoice)
{
    $invoice = Invoice::with('lines')->findOrFail($invoice->id);
}

// ✅ Lazy-eager load onto the bound instance
public function show(Invoice $invoice)
{
    $invoice->load('lines.product');
}
```

**Custom key without an index:**

```php
// ❌ {invoice:number} with no index = full table scan per request
Route::get('/invoices/{invoice:number}', [InvoiceController::class, 'show']);

// ✅ Migration guarantees the lookup is indexed
$table->string('number')->unique();
```

**`apiResource` when you only serve two actions:**

```php
// ❌ Publishes store/update/destroy nobody implemented (500s or worse)
Route::apiResource('reports', ReportController::class);

// ✅
Route::apiResource('reports', ReportController::class)->only(['index', 'show']);
```

## Performance Considerations

- **Each binding = one query.** Two bound parameters on a hot endpoint at 200 req/s is 400 extra queries/s. Constrain (`whereNumber`) so garbage never reaches the DB, and drop binding where you build a custom query anyway.
- **Scoped bindings query through the relationship** — ensure the child's foreign key (`employees.department_id`) is indexed, or scoping becomes a scan.
- **`getRouteKeyName()` applies everywhere the model binds.** Binding by a ULID column? Index it once, benefit everywhere; forget the index and every module pays.
- **`missing()` redirects are cheap; exceptions are not free.** For APIs, letting `ModelNotFoundException` bubble to the handler is fine; avoid catching and re-throwing in controllers.
- **Route caching works with resources and bindings** — resource registration expands at cache time, so the one-liner costs nothing at runtime.

## Security Considerations

- **Scoped binding is an IDOR control.** Treat missing `scoped()` on nested tenant/org resources as a security bug in code review, not a style nit.
- **404 over 403 for cross-boundary probes.** Policies can respond with `Response::denyAsNotFound()` so an attacker cannot distinguish "exists but forbidden" from "absent."
- **Sequential ids leak volume and enable enumeration.** `/invoices/10452` tells competitors your invoice count; bind by ULID/UUID or business number for exposed resources.
- **`withTrashed()` widens the accessible dataset** — pair it with strict authorization (admin-only middleware/policies).
- **Binding happens before controller authorization** — an unauthorized user can still trigger the lookup query. Use `can:` route middleware so authorization runs immediately after binding, and never put side effects in `resolveRouteBinding`.
- **Enum binding doubles as input whitelisting** — prefer it over raw string parameters + in-controller validation for status/type segments.

## Hands-On Exercises

1. **Resource audit.** Register `Route::resource('projects', ProjectController::class)`, run `route:list --path=projects`, then trim with `only(['index','show','store'])` and diff the output. Explain what attack surface disappeared.
2. **Business-key binding.** Give `Invoice` a unique `number` column, bind `/invoices/{invoice:number}`, and prove via the query log that the lookup uses the index. Then set `getRouteKeyName()` and show every invoice route now accepts numbers.
3. **Shallow + scoped.** Build `departments.employees` shallow and scoped. Write two feature tests: (a) `/departments/1/employees` lists only department 1; (b) requesting a child under the wrong parent yields 404.
4. **Trash handling.** Soft-delete an `Employee`, confirm the public profile 404s, then build an admin restore route with `withTrashed()` and a policy restricting it to HR admins.
5. **Binding vs manual benchmark.** For an invoice analytics endpoint needing `with()` + `withSum()`, implement once with binding + `load()` and once with a raw id + a single query. Compare query counts with Telescope and write one paragraph on which you would ship.

## Mini Project

**ERP mini-module: Departments & Employees with safe URLs.**

Requirements checklist:

- [ ] `departments` full resource; `employees` nested under departments, `shallow()` + `scoped()`
- [ ] `Employee` binds by `employee_code` (unique-indexed) everywhere via `getRouteKeyName()`
- [ ] `/employees/status/{status}` uses an `EmploymentStatus` string enum binding
- [ ] Admin-only restore route using `withTrashed()`; public routes never see trashed rows
- [ ] Policies wired via `can:` middleware; cross-department access returns 404 (denyAsNotFound)
- [ ] Feature tests: expected route count for departments, IDOR test passes, enum 404 test passes
- [ ] `route:list --except-vendor` output stable and reviewed

## Enterprise Project Example

The HRMS leave module combines everything in this lesson:

```php
// routes/modules/leave.php
Route::middleware(['auth', 'employee.active'])->group(function () {

    // Employee self-service
    Route::resource('leave-requests', LeaveRequestController::class)
        ->only(['index', 'create', 'store', 'show']);

    // Manager drill-down: department → its leave requests (shallow + scoped kills IDOR)
    Route::resource('departments.leave-requests', DepartmentLeaveController::class)
        ->only(['index', 'show'])
        ->shallow()
        ->scoped()
        ->middleware('can:manage,department');

    // Status filter via enum binding
    Route::get('/leave-requests/status/{status}', [LeaveRequestController::class, 'byStatus'])
        ->name('leave-requests.by-status');

    // HR admin recycle bin
    Route::post('/admin/leave-requests/{leaveRequest}/restore',
            [Admin\LeaveRequestController::class, 'restore'])
        ->withTrashed()
        ->middleware('role:hr-admin')
        ->name('admin.leave-requests.restore');
});
```

Schema sketch: `leave_requests(id, employee_id FK→employees, status enum, starts_on, ends_on, deleted_at)`; `employees(id, employee_code unique, department_id FK→departments, tenant_id)`. The pen-test finding that motivated `scoped()`: a manager changed the department id in the URL and read another department's leave request. After `scoped()`, the identical request 404s — verified by a regression test that lives next to the route file.

## Interview Questions

1. **What does `Route::resource` generate, and how does `apiResource` differ?**
   Seven conventional routes (index, create, store, show, edit, update, destroy). `apiResource` drops the HTML-form routes `create` and `edit`, leaving five; `only`/`except` filter either variant further.

2. **Explain shallow nesting and why it exists.**
   Child collection routes keep the parent prefix (`/departments/{department}/employees`), but member routes drop it (`/employees/{employee}`) because a unique child id needs no parent context. Shorter URLs, one fewer binding query, no duplicate URIs for the same resource.

3. **How does implicit binding resolve a model, and what happens on failure?**
   The `SubstituteBindings` middleware matches type-hinted, name-matched parameters, queries by the route key (default: primary key), and throws `ModelNotFoundException` → 404 before the controller executes.

4. **What is scoped binding and what vulnerability does it prevent?**
   Child bindings resolve through the parent's Eloquent relationship (`$department->employees()->findOrFail(...)`) instead of independently. It prevents IDOR — accessing a child via the wrong parent — turning such requests into 404s.

5. **How do you bind soft-deleted models?**
   Chain `->withTrashed()` on the route so the binding query drops the SoftDeletes global scope. Typically reserved for admin show/restore endpoints.

6. **How does enum binding behave with an invalid value?**
   The segment is matched against the backed enum's cases (via `tryFrom`); no match → 404 without invoking the controller, so the enum doubles as a whitelist.

7. **When would you avoid model binding?**
   When the endpoint needs a custom query anyway (eager loads/aggregates) making the binding query redundant, on extremely hot paths where the extra query matters, or when a service layer owns resolution (multi-key lookup, caching).

8. **Why is binding order a security consideration?**
   The binding query runs before controller authorization, so resource existence is confirmed before permissions are checked. Mitigate with `can:` middleware right after binding and `denyAsNotFound` responses for cross-tenant denials.

## Laravel Documentation References

- [Controllers — Resource Controllers](https://laravel.com/docs/12.x/controllers#resource-controllers)
- [Controllers — Shallow Nesting](https://laravel.com/docs/12.x/controllers#shallow-nesting)
- [Routing — Route Model Binding](https://laravel.com/docs/12.x/routing#route-model-binding)
- [Routing — Customizing the Key](https://laravel.com/docs/12.x/routing#customizing-the-key)
- [Routing — Scoped Bindings](https://laravel.com/docs/12.x/routing#implicit-model-binding-scoping)
- [Routing — Soft Deleted Models](https://laravel.com/docs/12.x/routing#implicit-soft-deleted-models)
- [Routing — Implicit Enum Binding](https://laravel.com/docs/12.x/routing#implicit-enum-binding)
- [Authorization — Policies](https://laravel.com/docs/12.x/authorization)

## Additional Resources

- **Article:** "Cruddy by Design" — Adam Wathan (Laracon talk + writeup) on modeling everything as resources
- **Package:** [spatie/laravel-sluggable](https://github.com/spatie/laravel-sluggable) — slug generation for custom route keys
- **Article:** OWASP — Insecure Direct Object Reference (IDOR) prevention cheat sheet
- **Video:** Laracasts — "Route Model Binding" and "Nested Resources" episodes
- **Book:** *Laravel: Up & Running* (Matt Stauffer) — resource controller conventions chapter
