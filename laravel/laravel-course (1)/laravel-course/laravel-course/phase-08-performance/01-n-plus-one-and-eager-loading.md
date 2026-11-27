# Phase 8 · Lesson 1 — The N+1 Problem & Eager Loading

> **Phase 8 — Performance** · Estimated time: **4 hours**

## Learning Objectives

- [ ] Explain exactly why lazy loading causes N+1 queries and read the proof in a query log
- [ ] Use `with()` for nested, constrained, and column-limited eager loading
- [ ] Use `load()` / `loadMissing()` for lazy eager loading after models are retrieved
- [ ] Enable `preventLazyLoading()` strict mode so N+1 regressions fail loudly in dev/CI
- [ ] Replace whole-relation loading with `withCount()`, `withSum()`, `withExists()` aggregates
- [ ] Detect N+1 problems with Debugbar, Telescope, and the raw query log

## Why This Topic Exists

Eloquent relationships are lazy by default: accessing `$employee->department` when it was never loaded silently runs a query. That convenience is the single most common cause of slow Laravel pages in production. A page that renders 100 employees and touches one relation per row runs 101 queries instead of 2. It feels fine with 10 seed rows on localhost and collapses with 5,000 rows and 40 concurrent users. The fix is cheap — the hard part is *seeing* the problem before your users do, which is why this lesson spends as much time on detection and guardrails as on `with()` itself.

## Theory

### 1. Anatomy of an N+1

```php
// Controller — looks innocent
$employees = Employee::all();                 // Query 1

// Blade / Inertia payload building
foreach ($employees as $employee) {
    echo $employee->department->name;         // Query 2..N+1 (one per employee)
}
```

The query log tells the real story:

```sql
select * from employees;                                  -- 1 query
select * from departments where id = 12 limit 1;          -- ×100
select * from departments where id = 7  limit 1;
select * from departments where id = 12 limit 1;          -- duplicates, not even cached
```

**Before: 1 + N = 101 queries, ~840 ms · After eager loading: 2 queries, ~35 ms** (100 employees, remote MySQL with ~7 ms round-trip). The killer is not MySQL work — each query is trivially indexed — it is 101 network round-trips executed serially.

```
Lazy (N+1)                          Eager (2 queries)
──────────────                      ─────────────────
App ──q──▶ DB   employees           App ──q──▶ DB  employees
App ──q──▶ DB   dept #12            App ──q──▶ DB  departments WHERE id IN (…)
App ──q──▶ DB   dept #7                 (Eloquent stitches in PHP memory)
App ──q──▶ DB   dept #12
   … ×100 round-trips …
```

### 2. Eager loading with `with()`

```php
$employees = Employee::with('department')->get();
// select * from employees
// select * from departments where id in (12, 7, 3, ...)
```

**Nested relations** use dot notation; each level adds exactly one query:

```php
// Employee → Department → CostCenter, plus Employee → Manager
$employees = Employee::with(['department.costCenter', 'manager'])->get();
// 4 queries total, regardless of row count
```

**Constrained eager loading** filters the *related* rows without filtering parents:

```php
$employees = Employee::with(['leaveRequests' => function ($query) {
    $query->where('status', 'approved')
          ->whereYear('starts_at', now()->year)
          ->orderByDesc('starts_at');
}])->get();
```

Note: constraining the relation does **not** remove employees with zero approved requests — use `whereHas()` for that:

```php
Employee::whereHas('leaveRequests', fn ($q) => $q->where('status', 'pending'))
    ->with(['leaveRequests' => fn ($q) => $q->where('status', 'pending')])
    ->get();
```

**Selecting specific columns** cuts payload size dramatically on wide tables:

```php
Employee::with('department:id,name,code')->get();
// You MUST include the key Eloquent joins on (id here; also the FK on the owning side).
```

Forgetting the join key is the classic failure: `with('department:name')` yields `department === null` on every model because Eloquent cannot match rows.

### 3. Lazy eager loading — `load()` and `loadMissing()`

Use when you already hold a collection (e.g., branching logic decides what the response needs):

```php
$employees = Employee::where('department_id', $deptId)->get();

if ($request->boolean('include_compensation')) {
    $employees->load('salaryRecords');            // always queries
}

$employees->loadMissing('department');            // queries only if not already loaded
```

`loadMissing()` is the safe default inside shared code paths (API resources, exporters) that may receive models that were — or were not — eager-loaded upstream. It is per-relation idempotent, so it never doubles queries.

Constrained variants work identically:

```php
$employees->load(['leaveRequests' => fn ($q) => $q->where('status', 'pending')]);
```

Caveat: `load()` on a model retrieved *inside a loop* is still N+1 — lazy eager loading only helps when called once on a whole collection.

### 4. Strict mode — make N+1 a bug, not a slowdown

```php
// app/Providers/AppServiceProvider.php
use Illuminate\Database\Eloquent\Model;

public function boot(): void
{
    Model::preventLazyLoading(! $this->app->isProduction());

    // Optional: log instead of throw (useful in staging)
    Model::handleLazyLoadingViolationUsing(function ($model, $relation) {
        report(new LazyLoadingViolationException($model, $relation));
    });
}
```

With strict mode on, `$employee->department` without prior eager loading throws `LazyLoadingViolationException` naming the model and relation. Run your test suite with it enabled and N+1 regressions fail CI instead of shipping. Pair it with the other guardrails:

```php
Model::preventSilentlyDiscardingAttributes(! $this->app->isProduction());
Model::preventAccessingMissingAttributes(! $this->app->isProduction());
// or all three at once:
Model::shouldBeStrict(! $this->app->isProduction());
```

### 5. Aggregates: `withCount`, `withSum`, `withAvg`, `withExists`

If the page only shows a number, never hydrate the relation:

```php
// ❌ Loads potentially thousands of LeaveRequest models per employee into memory
$employees = Employee::with('leaveRequests')->get();
$days = $employees->first()->leaveRequests->sum('days');

// ✅ One query with correlated subselects; zero related models hydrated
$employees = Employee::query()
    ->withCount(['leaveRequests as pending_leave_count' => fn ($q) => $q->where('status', 'pending')])
    ->withSum('leaveRequests as approved_days', 'days')
    ->withExists('disciplinaryActions as has_disciplinary_record')
    ->get();

$employees->first()->pending_leave_count;   // int
$employees->first()->approved_days;         // numeric|null — guard with ?? 0
```

Collection equivalents exist for already-loaded sets: `$employees->loadCount('leaveRequests')`.

### 6. Automatic eager loading and `$with` considerations

```php
class Employee extends Model
{
    protected $with = ['department'];   // eager loads on EVERY query for this model
}
```

Use `$with` sparingly: it is invisible at call sites, taxes queries that never touch the relation, and cascades (if Department also has `$with`, you pay that too). Prefer explicit `with()` per use case; use `without('department')` to opt out when you must. Laravel 12.8+ also offers `Model::automaticallyEagerLoadRelationships()`, which converts would-be lazy loads on collections into batched loads — a useful safety net, but treat it as mitigation, not a substitute for explicit loading, since it hides intent and can mask genuinely wasteful access patterns.

### 7. Detecting N+1

**Raw query log** — dependency-free, works anywhere:

```php
DB::enableQueryLog();
// ... execute the suspect code path ...
logger()->info('queries', ['count' => count(DB::getQueryLog()), 'log' => DB::getQueryLog()]);
```

Or listen globally in a dev provider:

```php
DB::listen(function ($query) {
    if ($query->time > 100) {
        logger()->warning('Slow query', ['sql' => $query->sql, 'ms' => $query->time]);
    }
});
```

**Laravel Debugbar** (`barryvdh/laravel-debugbar`) — shows per-request query count, duplicates highlighted, timeline. A request with 300 queries where 280 are `select * from departments where id = ?` is an instant diagnosis. Note: Debugbar's toolbar targets Blade; with Inertia use its AJAX handler or Telescope.

**Laravel Telescope** — records queries per request in production-like environments; the "duplicate" badge on the Queries tab is your N+1 signal. Gate it to internal users and sample in production.

**Tests** — assert query budgets on hot endpoints:

```php
public function test_employee_index_query_budget(): void
{
    Employee::factory()->count(50)->create();
    DB::enableQueryLog();
    $this->getJson('/api/employees')->assertOk();
    $this->assertLessThanOrEqual(6, count(DB::getQueryLog()));
}
```

## Real-World Use Cases

- **HRMS employee directory** — 2,000 employees with department, manager, and pending-leave badge per row: naive rendering is 6,001 queries; `with(['department:id,name', 'manager:id,name'])` plus `withCount()` makes it 4.
- **ERP invoice listing** — invoices with customer name, line-item count, and total: `withCount('lines')` + `withSum('lines', 'amount')` avoids hydrating 50 lines × 100 invoices = 5,000 models per page view.
- **CRM account timeline** — account → contacts → recent activities uses nested constrained eager loading (`contacts.activities` limited to last 30 days) instead of loading full activity history.
- **Multi-tenant SaaS admin** — tenant list with user counts and last-invoice date: `withCount('users')` + `withMax('invoices', 'issued_at')` keeps the superadmin dashboard at 3 queries across 10,000 tenants (paginated).
- **Payroll run preview** — for each employee show salary components: eager load `salaryComponents` once for the batch rather than per-employee inside the calculation loop.

## Best Practices

| Practice | Why |
|---|---|
| Enable `Model::shouldBeStrict()` outside production | Turns silent N+1 into a thrown exception in dev/CI |
| Eager load explicitly at the call site, not via `$with` | Query cost is visible where the data is used |
| Always include FK/PK when using `relation:col1,col2` | Missing keys silently produce `null` relations |
| Use `withCount`/`withSum` when only aggregates are displayed | Avoids hydrating thousands of related models |
| Use `loadMissing()` in shared serialization code | Idempotent; safe whether or not caller eager-loaded |
| Add query-count assertions to tests for hot endpoints | Locks in the fix; regression fails CI |
| Match eager loads to what API Resources actually serialize | Prevents both N+1 and over-fetching |
| Review Telescope/Debugbar duplicates weekly on key routes | Duplicated identical queries are the N+1 fingerprint |

## Common Mistakes

**Lazy loading inside a Blade/Inertia loop**

```php
// ❌ 1 + N queries
$invoices = Invoice::latest()->take(100)->get();
// view: $invoice->customer->name

// ✅ 2 queries
$invoices = Invoice::with('customer:id,name')->latest()->take(100)->get();
```

**Dropping the foreign key when limiting columns**

```php
// ❌ department is always null — Eloquent can't match without the key
Employee::with('department:name')->get();

// ✅ include the related table's primary key
Employee::with('department:id,name')->get();
```

**Loading a whole relation just to count it**

```php
// ❌ hydrates every LeaveRequest model
$count = $employee->leaveRequests()->get()->count();

// ✅ SQL COUNT, no hydration
$count = $employee->leaveRequests()->count();             // single model
$employees = Employee::withCount('leaveRequests')->get(); // per-row in lists
```

**Constrained `with()` used as a filter on parents**

```php
// ❌ still returns employees with no pending requests (relation just comes back empty)
Employee::with(['leaveRequests' => fn ($q) => $q->where('status', 'pending')])->get();

// ✅ whereHas filters parents; with() shapes what's loaded
Employee::whereHas('leaveRequests', fn ($q) => $q->where('status', 'pending'))
    ->with(['leaveRequests' => fn ($q) => $q->where('status', 'pending')])
    ->get();
```

**Calling `load()` per model in a loop**

```php
// ❌ N+1 wearing an eager-loading costume
foreach ($employees as $employee) {
    $employee->load('department');
}

// ✅ one batched load on the collection
$employees->load('department');
```

## Performance Considerations

- **Round-trips dominate.** 101 × 7 ms network latency ≈ 700 ms of pure waiting even if every query executes in under 1 ms. Eager loading collapses that to 2 round-trips: measured **~840 ms → ~35 ms** on a 100-row employee index against a remote database.
- **Eager loading is not free.** `with('leaveRequests')` on 1,000 employees averaging 40 requests each hydrates 40,000 models (~80–150 MB). If you only need numbers, `withCount`/`withSum` keeps memory flat (**~150 MB → ~12 MB** in that scenario).
- **`whereIn` size**: eager loading generates `where id in (...)` with one binding per parent. Fine at pagination scale (15–100); at 10k+ parents combine with chunking (Lesson 2).
- **Column selection compounds**: `employees` tables in HRMS are wide (photo paths, JSON metadata). `with('department:id,name')` plus `select()` on the parent can cut transferred bytes by 90%+.
- **Duplicate-query caching is not a thing** in Eloquent: lazy loading the same `department id = 12` fifty times runs fifty queries. Only eager loading (or your own keyed cache) deduplicates.
- Aggregate subqueries (`withCount`) execute as correlated subselects per row — ensure the FK columns are indexed or the "fixed" version can still be slow on large tables.

## Security Considerations

- **Over-fetching leaks data.** `with('salaryRecords')` on an endpoint serialized with `toArray()` exposes compensation to anyone who can call the route. Always pair eager loading with API Resources (or `$hidden`) so loaded ≠ exposed.
- **Constrained eager loading is not authorization.** `with(['leaveRequests' => fn ($q) => $q->where('employee_id', auth()->id())])` filters display, but the parent query must still be tenant/owner-scoped (global scopes, policies) — otherwise changing an ID in the URL walks the org chart.
- **Column selection reduces blast radius**: `with('user:id,name')` guarantees `password`, `remember_token`, and MFA secrets never leave the database for that code path, even if a serializer misbehaves.
- **Multi-tenant**: eager-loaded relations bypass your global scopes if the relation model lacks the tenant scope. Every related model in a tenant app needs the scope, not just the aggregate roots.
- Query logs and Debugbar/Telescope capture bindings (names, salaries, national IDs). Never enable them for real users in production; Telescope should be behind a gate and pruned aggressively.

## Hands-On Exercises

1. **See it break.** Seed 200 employees across 8 departments. Render an index that prints each employee's department name. Use `DB::enableQueryLog()` to capture the query count, then fix it with `with()` and capture again. Record before/after counts.
2. **Strict mode sweep.** Enable `Model::shouldBeStrict()` in `AppServiceProvider`, run your whole test suite, and fix every `LazyLoadingViolationException` using the cheapest correct tool (`with`, `loadMissing`, or `withCount`).
3. **Nested + constrained.** Build a department detail page showing: department → employees (active only, `id,name,job_title` columns) → each employee's pending leave requests. Target: exactly 3 queries regardless of employee count. Prove it with a query-budget test.
4. **Aggregate refactor.** Take a CRM dashboard that loads `Account::with('contacts.activities')` to display counts and last-activity dates. Rewrite with `withCount`/`withMax`; measure memory with `memory_get_peak_usage()` before and after at 500 accounts.
5. **Detection tooling.** Install Debugbar and Telescope. Introduce a deliberate N+1, and document how each tool surfaces it (query count, duplicate markers, timeline). Then write a CI test that would have caught it.

## Mini Project

**"Team Workload Board"** — a single Inertia page for managers.

Requirements checklist:

- [ ] Lists all direct reports with name, job title, department name
- [ ] Shows per-employee: open task count, pending leave-request count, hours logged this month (sum)
- [ ] Shows each employee's 3 most recent activities (constrained eager load with a mapped subset)
- [ ] Entire page executes ≤ 6 queries at any team size — proven by a Pest test with `DB::enableQueryLog()`
- [ ] `Model::shouldBeStrict()` enabled in dev; page throws zero lazy-loading violations
- [ ] API Resource layer ensures salary fields are never serialized even if loaded

## Enterprise Project Example

HRMS leave-management module — the approvals inbox every manager opens daily.

```php
// Schema (simplified)
// employees:      id, department_id, manager_id, name, job_title, hired_at
// departments:    id, cost_center_id, name, code
// leave_requests: id, employee_id, approver_id, type, status, starts_at, ends_at, days
//   index: (approver_id, status), (employee_id, status)

class LeaveApprovalController extends Controller
{
    public function index(Request $request): Response
    {
        $pending = LeaveRequest::query()
            ->where('approver_id', $request->user()->employee_id)
            ->where('status', 'pending')
            ->with([
                'employee:id,name,job_title,department_id',
                'employee.department:id,name',
            ])
            // Balance context without loading full history:
            ->withSum(['employeeApprovedLeaves as days_taken_ytd' => fn ($q) =>
                $q->whereYear('starts_at', now()->year)], 'days')
            ->orderBy('starts_at')
            ->paginate(25);

        return Inertia::render('Leave/Approvals', [
            'requests' => LeaveRequestResource::collection($pending),
        ]);
    }
}
```

Before this refactor the inbox lazy-loaded `employee`, `employee.department`, and computed YTD days per row: **1 + 25×3 = 76 queries, ~420 ms**. After: **4 queries, ~28 ms**, and the query-budget test in `tests/Feature/LeaveApprovalTest.php` pins it there.

## Interview Questions

1. **What is the N+1 problem?** One query fetches N parent rows, then one additional query runs per row to fetch a relation — 1+N total. Caused by Eloquent's default lazy loading inside loops/serialization.
2. **Difference between `with()` and `load()`?** `with()` is set on the query before execution; `load()` runs after you already have models (lazy eager loading). `loadMissing()` additionally skips relations already loaded.
3. **Why can `with('department:name')` return null relations?** Column-limited eager loads must include the keys used to match rows (related PK, and the FK for the relation type); without them Eloquent can't stitch children to parents.
4. **How do you make N+1 fail in development?** `Model::preventLazyLoading(!app()->isProduction())` (or `shouldBeStrict()`) in a service provider — lazy loads then throw `LazyLoadingViolationException`.
5. **When is eager loading the wrong fix?** When you only need aggregates (`withCount`/`withSum`), when the related set is huge (chunk or subquery instead), or when a join/subselect can produce the value without hydrating models.
6. **Does `whereHas` eager load the relation?** No — it only filters parents via an EXISTS subquery. Displaying the relation still requires `with()`; the two are commonly paired.
7. **How would you detect an N+1 that shipped to production?** Telescope query panel (duplicate badges), slow-request traces in APM, MySQL general log patterns of repeated identical statements with different bindings; then reproduce locally with Debugbar and lock in a query-count test.
8. **What's the tradeoff of `protected $with` on a model?** Convenience vs. hidden cost: every query pays for the relation whether used or not, cost is invisible at call sites, and nested `$with` chains compound. Explicit per-callsite `with()` is preferred in large apps.

## Laravel Documentation References

- https://laravel.com/docs/12.x/eloquent-relationships#eager-loading
- https://laravel.com/docs/12.x/eloquent-relationships#constraining-eager-loads
- https://laravel.com/docs/12.x/eloquent-relationships#lazy-eager-loading
- https://laravel.com/docs/12.x/eloquent-relationships#preventing-lazy-loading
- https://laravel.com/docs/12.x/eloquent-relationships#counting-related-models
- https://laravel.com/docs/12.x/eloquent-relationships#aggregating-related-models
- https://laravel.com/docs/12.x/telescope
- https://laravel.com/docs/12.x/database#listening-for-query-events

## Additional Resources

- Package: `barryvdh/laravel-debugbar` — per-request query inspection with duplicate detection
- Package: `laravel/telescope` — request/query/exception recording for dev and staging
- Package: `beyondcode/laravel-query-detector` — flags N+1 automatically during development
- Article: "Eloquent performance" series on laravel-news.com — practical eager-loading patterns
- Video course: Jonathan Reinink, "Eloquent Performance Patterns" — the definitive deep dive on subquery-based alternatives to eager loading
- Book: *High Performance MySQL* (O'Reilly) — for understanding why round-trips and indexes dominate
