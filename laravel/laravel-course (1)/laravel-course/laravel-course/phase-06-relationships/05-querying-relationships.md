# Phase 6 · Lesson 5 — Querying Relationships

> **Phase 6 — Eloquent Relationships** · Estimated time: **5 hours**

## Learning Objectives

- [ ] Filter parents by relationship existence with `has`, `whereHas`, `orWhereHas`, `whereDoesntHave`
- [ ] Combine filtering and eager loading in one pass with `withWhereHas`
- [ ] Aggregate related data without loading it: `withCount`, `withSum`, `withAvg`, `withExists`
- [ ] Constrain eager loads and load nested paths (`department.manager.user`)
- [ ] Query polymorphic parents with `whereHasMorph`
- [ ] Order parent result sets by related values using correlated subqueries
- [ ] Assemble a production dashboard query with a strict query budget

## Why This Topic Exists

Defining relationships gets you traversal. Real screens need *filtering and sorting across* them: "departments that have pending leave requests", "employees without a signed contract", "customers ordered by their latest invoice date", "tenants with overdue invoices, with the count shown". Done naively, each of these becomes load-everything-and-filter-in-PHP — memory-hungry, slow, and unpaginatable, because the database never saw the condition.

Eloquent's relationship query API (`whereHas`, `withCount`, aggregate subqueries) pushes those conditions into SQL where they belong. This lesson is the difference between a dashboard that runs 4 queries and one that runs 4,000 — the single most common performance review finding in Laravel codebases.

## Theory

### 1. Existence queries: `has` and `whereHas`

```php
// Departments that have at least one employee
Department::has('employees')->get();

// ...at least 10 employees
Department::has('employees', '>=', 10)->get();

// Nested existence: departments with employees who have pending leave
Department::has('employees.leaveRequests')->get();

// Existence with conditions on the related rows
Department::whereHas('employees', function (Builder $query) {
    $query->where('status', 'active')
          ->where('salary', '>', 100_000);
})->get();

// Shorthand for a single condition (Laravel 12)
Department::whereRelation('employees', 'status', 'active')->get();
```

Generated SQL is a correlated `WHERE EXISTS` subquery:

```sql
select * from departments
where exists (
    select 1 from employees
    where employees.department_id = departments.id
      and status = 'active' and salary > 100000
)
```

`EXISTS` short-circuits on the first matching row — usually faster than a `JOIN ... GROUP BY` equivalent and never duplicates parent rows.

### 2. `orWhereHas`, `whereDoesntHave`, and combining predicates

```php
// Employees with pending leave OR an expiring contract
Employee::query()
    ->whereHas('leaveRequests', fn (Builder $q) => $q->where('status', 'pending'))
    ->orWhereHas('contracts', fn (Builder $q) =>
        $q->where('status', 'active')
          ->whereBetween('ends_at', [now(), now()->addDays(30)]))
    ->get();

// Absence: employees with NO contract at all (onboarding gap report)
Employee::doesntHave('contracts')->get();

// Conditional absence: employees with no ACTIVE contract
Employee::whereDoesntHave('contracts', fn (Builder $q) =>
    $q->where('status', 'active'))->get();
```

**Grouping warning:** `orWhereHas` joins the outer WHERE with `OR`. Combined with other filters, wrap in a closure to control precedence:

```php
Employee::where('tenant_id', $tenantId)
    ->where(function (Builder $query) {
        $query->whereHas('leaveRequests', fn ($q) => $q->where('status', 'pending'))
              ->orWhereHas('contracts', fn ($q) => $q->where('status', 'expiring'));
    })
    ->get();
// Without the closure, the tenant filter would only bind to the first branch. Tenant leak.
```

### 3. Filter + eager load together: `withWhereHas`

`whereHas` filters parents but loads nothing. `with` loads but does not filter. Using both with the same closure duplicates logic; forgetting one causes bugs. `withWhereHas` does both from one closure:

```php
// Departments that have high earners — AND only those employees loaded
$departments = Department::withWhereHas('employees', fn ($q) =>
    $q->where('salary', '>', 100_000))->get();

foreach ($departments as $department) {
    // $department->employees contains ONLY the >100k employees
}
```

Equivalent long form:

```php
Department::whereHas('employees', $filter)->with(['employees' => $filter])->get();
```

Remember the loaded collection is *constrained* — code downstream must not assume `$department->employees` is the full roster.

### 4. Aggregates without loading: `withCount`, `withSum`, `withAvg`, `withExists`

```php
$departments = Department::query()
    ->withCount('employees')                                   // employees_count
    ->withCount(['employees as active_employees_count' => fn ($q) =>
        $q->where('status', 'active')])
    ->withSum('employees as total_payroll', 'salary')          // total_payroll
    ->withAvg('employees as avg_salary', 'salary')             // avg_salary
    ->withExists(['employees as has_vacancies' => fn ($q) =>
        $q->where('status', 'vacancy')])                       // boolean-ish
    ->get();

$departments->first()->total_payroll; // aggregate as a plain attribute
```

Each aggregate is a correlated subquery in the SELECT list — one query total, no related models hydrated. Also available after the fact on loaded models: `$department->loadCount('employees')`.

`withMin` / `withMax` complete the family. All accept the `relation as alias` syntax; always alias when adding constraints, or two constrained counts on the same relation will collide.

### 5. Constraining and nesting eager loads

```php
// Constrain what gets loaded (does NOT filter parents)
Employee::with(['leaveRequests' => fn ($q) =>
    $q->where('status', 'pending')->latest('starts_on')])->get();

// Select only needed columns — FK columns are mandatory or matching breaks
Employee::with('department:id,name')->get(['id', 'first_name', 'department_id']);

// Nested paths, dot notation
LeaveRequest::with('employee.department.manager.user')->get();

// Nested with constraints at each level
Invoice::with([
    'customer:id,name,region_id',
    'customer.region:id,name',
    'lines' => fn ($q) => $q->orderBy('position'),
])->get();
```

`department.manager.user` walks: LeaveRequest → Employee (belongsTo) → Department (belongsTo) → Employee manager (belongsTo) → User (hasOne). Eloquent runs one query per *segment*, not per row — 5 queries for the whole page regardless of row count.

```
Query plan for LeaveRequest::with('employee.department.manager.user'):
  Q1: leave_requests (page)
  Q2: employees      WHERE id IN (...employee_ids from Q1)
  Q3: departments    WHERE id IN (...department_ids from Q2)
  Q4: employees      WHERE id IN (...manager_ids from Q3)
  Q5: users          WHERE employee_id IN (...ids from Q4)
```

### 6. Querying morphs: `whereHasMorph`

Existence queries against a `morphTo` must know which parent tables to probe:

```php
// Comments on invoices or leave requests matching a condition
Comment::whereHasMorph(
    'commentable',
    [Invoice::class, LeaveRequest::class],
    function (Builder $query, string $type) {
        // $type tells you which parent this branch targets
        match ($type) {
            Invoice::class      => $query->where('status', 'overdue'),
            LeaveRequest::class => $query->where('status', 'pending'),
        };
    }
)->get();

// All mapped types (use sparingly — one EXISTS branch per type)
Comment::whereHasMorph('commentable', '*', fn ($q) =>
    $q->where('created_at', '>', now()->subWeek()))->get();

// Absence works too
Comment::whereDoesntHaveMorph('commentable', [Invoice::class], fn ($q) =>
    $q->where('status', 'paid'))->get();
```

Each listed type compiles to its own `(commentable_type = ? AND EXISTS (...))` branch OR-ed together. With `enforceMorphMap` active the bound type values are your aliases.

### 7. Ordering by relationship values — subqueries

You cannot `orderBy('relation.column')`. The idiomatic tool is a correlated subquery in the ORDER BY / SELECT:

```php
// Employees ordered by their latest contract start date
Employee::orderByDesc(
    Contract::select('starts_at')
        ->whereColumn('contracts.employee_id', 'employees.id')
        ->latest('starts_at')
        ->limit(1)
)->get();

// Customers with their latest invoice date as a selectable, sortable column
Customer::query()
    ->addSelect(['latest_invoice_on' => Invoice::select('issued_on')
        ->whereColumn('invoices.customer_id', 'customers.id')
        ->latest('issued_on')
        ->limit(1)])
    ->orderByDesc('latest_invoice_on')
    ->paginate(25);

// Ordering by an aggregate is simpler — reuse withCount/withSum aliases
Department::withSum('employees as total_payroll', 'salary')
    ->orderByDesc('total_payroll')
    ->get();
```

The `addSelect` pattern keeps everything in one query and the alias participates in pagination correctly — the standard replacement for "sort this column" over a joined value. For `belongsTo` ordering (sort employees by department name), a `join` + `orderBy('departments.name')` is also legitimate; prefer the subquery when duplicate-row fan-out is a risk.

## Real-World Use Cases

| Scenario | Technique |
|---|---|
| HRMS: "departments with pending approvals" filter chip | `whereHas('employees.leaveRequests', status=pending)` + `withCount` for the badge |
| HRMS: onboarding gap report (no active contract) | `whereDoesntHave('contracts', active)` |
| ERP: customer list sorted by last purchase | `addSelect` latest-invoice subquery + `orderByDesc` |
| ERP: supplier scorecard tiles | `withCount`, `withAvg('shipments as avg_lead_days', ...)` in one query |
| CRM: accounts with open deals above $50k, deals shown inline | `withWhereHas('deals', amount>50k, stage=open)` |
| SaaS: tenant health dashboard | `withCount('users')`, `withExists('invoices as has_overdue', overdue)` |
| SaaS: moderation queue over morphs | `whereHasMorph('commentable', [...], per-type rules)` |

## Best Practices

| Practice | Why |
|---|---|
| Decide per query: filter parents (`whereHas`), shape children (`with` closure), or both (`withWhereHas`) | The three do different jobs; mixing them up causes silent wrong results |
| Wrap `orWhereHas` chains in a `where(function ...)` group | Unscoped OR branches bypass tenant/status filters — correctness and security |
| Alias every constrained aggregate | `employees as active_employees_count` — collisions and unreadable attributes otherwise |
| Prefer `withCount`/`withExists` over loading relations to count/check | Orders of magnitude less memory and I/O |
| Keep FK/PK columns in any `select()` used with eager loading | Missing keys silently produce empty relations |
| List explicit types in `whereHasMorph`; avoid `'*'` on hot paths | Each type adds a query branch |
| Extract recurring relationship predicates into query scopes | `scopeWithPendingApprovals` reads better and centralizes the rule |
| Put a query-count assertion on every dashboard endpoint | The regression you catch is the 4,000-query incident you skip |

## Common Mistakes

**Filtering in PHP after loading everything** ❌

```php
$departments = Department::with('employees')->get()
    ->filter(fn ($d) => $d->employees->where('status', 'active')->isNotEmpty()); // ❌
```

✅

```php
$departments = Department::whereHas('employees', fn ($q) =>
    $q->where('status', 'active'))->get();
```

**Assuming `whereHas` loads the relation** ❌

```php
$departments = Department::whereHas('employees', $highEarners)->get();
$departments->first()->employees; // ❌ lazy-loads ALL employees, unfiltered
```

✅

```php
$departments = Department::withWhereHas('employees', $highEarners)->get();
```

**Ungrouped `orWhereHas` leaking scope** ❌

```php
Employee::where('tenant_id', $tenantId)
    ->whereHas('leaveRequests', $pending)
    ->orWhereHas('contracts', $expiring) // ❌ OR escapes the tenant filter
    ->get();
```

✅

```php
Employee::where('tenant_id', $tenantId)
    ->where(fn ($q) => $q->whereHas('leaveRequests', $pending)
                         ->orWhereHas('contracts', $expiring))
    ->get();
```

**Counting by loading** ❌

```php
$count = $department->employees->count(); // ❌ hydrates the whole roster
```

✅

```php
$count = $department->employees()->count();          // one COUNT(*) query
// or, for lists: Department::withCount('employees')
```

**Dropping FKs from a constrained select** ❌

```php
Employee::with('department')->get(['id', 'first_name']); // ❌ department is null
```

✅

```php
Employee::with('department:id,name')->get(['id', 'first_name', 'department_id']);
```

**Ordering by a relation via join with fan-out** ❌

```php
Customer::join('invoices', 'invoices.customer_id', '=', 'customers.id')
    ->orderByDesc('invoices.issued_on')->get(); // ❌ duplicate customers per invoice
```

✅

```php
Customer::orderByDesc(Invoice::select('issued_on')
    ->whereColumn('invoices.customer_id', 'customers.id')
    ->latest('issued_on')->limit(1))->get();
```

## Performance Considerations

- **`whereHas` compiles to correlated `EXISTS`** — efficient with an index on the child FK plus filtered columns (`(department_id, status)`). On very large tables, compare `EXISTS` vs. a `whereIn(select ...)` rewrite with `EXPLAIN`; optimizers occasionally prefer one dramatically.
- **Every aggregate = one subquery in the SELECT list.** Eight `withCount`s on one list view is eight correlated subqueries per row. Fine at hundreds of rows; at tens of thousands, precompute into summary columns/tables refreshed by jobs.
- **Nested eager loads are one query per segment** — cheap. The trap is *width*: `with('employees')` on all departments loads every employee to display a count. Aggregate instead.
- **`whereHasMorph` cost is linear in the type list.** Three types = three EXISTS branches. Keep the list tight; never `'*'` inside a request loop.
- **Constrained eager loads don't reduce the parent query cost** — `with(['employees' => ...])` still runs one child query; the constraint just shrinks the payload. Good for memory, neutral for query count.
- **Paginate with subquery ordering, not PHP sorting.** `->get()->sortBy(...)->forPage(...)` reads the whole table; the `addSelect` + `orderBy` form lets `LIMIT/OFFSET` (or cursors) work.
- **Cursor pagination + subquery order columns:** include the alias in the cursor columns and ensure determinism (add `id` as a tiebreaker).

## Security Considerations

- **Ungrouped `orWhereHas` is a data-leak vector, not just a logic bug.** Any OR branch appended after a tenant/ownership filter widens the result set beyond it. Code-review rule: every `orWhere*` must live inside a `where(function ...)` group, and multi-tenant test suites must include a cross-tenant assertion on each filtered endpoint.
- **Relationship filters do not authorize.** `whereHas('employees', ...)` proves existence, not the caller's right to see those employees. Pair list filters with policies and with global scopes (tenant, department visibility) on both parent and child models.
- **Never interpolate client input into relation paths or aggregate aliases.** A dynamic `->withCount($request->input('metric'))` is an injection surface (column/relation name injection). Whitelist: `in_array($metric, ['employees', 'leaveRequests'], true)`.
- **Aggregates leak through small groups.** `withAvg('employees as avg_salary', 'salary')` on a two-person department effectively discloses individual salaries. Apply minimum-group-size suppression in HR analytics endpoints.
- **`whereHasMorph('*')` probes every mapped model** — including ones the caller should not know exist. Explicit type lists double as an authorization boundary.

## Hands-On Exercises

1. **Existence basics:** Using the Phase 6 schema, write queries for: departments with ≥ 5 active employees; employees with no leave requests this year; employees with a pending request OR an expiring contract (properly grouped). Dump SQL for each and identify the `EXISTS` clauses.
2. **Aggregate board:** Produce a single-query department list with: `employees_count`, `active_employees_count`, `total_payroll`, `avg_salary`, and `has_vacancies`. Assert query count == 1 and snapshot the SQL.
3. **withWhereHas:** Build "departments with high earners, showing only those earners" twice — once with `whereHas`+`with` (duplicated closure), once with `withWhereHas`. Write a test proving the loaded collections are constrained identically.
4. **Morph queue:** Seed comments on invoices and leave requests. Build the moderation query: comments on overdue invoices or pending leave requests, newest first, with `commentable` eager loaded via `morphWith` constraints. Assert per-type branch behavior.
5. **Subquery ordering:** Implement the customer list ordered by `latest_invoice_on` using `addSelect`, paginated with cursor pagination and an `id` tiebreaker. Prove stability by paging through seeded data with duplicate dates and asserting no skipped/duplicated rows.

## Mini Project

**HR Operations Dashboard** — one Inertia page, strict query budget.

Requirements checklist:

- [ ] Header tiles: total employees, employees on leave today, departments with vacancies, payroll total — one query via aggregates on a single base query where possible
- [ ] Department table: name, active headcount, payroll sum, pending approvals count, "has expiring contracts" flag — `withCount`/`withSum`/`withExists` only, no child rows loaded
- [ ] Filter chips: "has pending approvals" (`whereHas`), "understaffed" (`has('employees', '<', 3)`), combinable with search — all grouped correctly under the tenant scope
- [ ] Employee drawer: on expand, load that department's flagged employees with their pending requests (`withWhereHas`, lazy endpoint)
- [ ] Sort options: by payroll (aggregate alias) and by newest hire (subquery order)
- [ ] Test suite: query-count budget per endpoint (page ≤ 5 queries), cross-tenant leak test for every filter combination, SQL snapshot for the main table query

## Enterprise Project Example

Tenant health report in a multi-tenant SaaS — the account-management screen that decides renewal outreach. One query, every technique from this lesson:

```
+---------+       +-------+       +----------+      +----------------+
| tenants |1----N | users |       | invoices |      | leave_requests |
+---------+       +-------+       +----------+      +----------------+
| id      |       | id    |       | id       |      | ...            |
| name    |       | tenant_id     | tenant_id|      (other modules    |
| plan    |       | last_seen_at  | total_cents      hang off users)  |
+---------+       +-------+       | status   |
     |1                           | due_on   |
     +----------------------N-----+----------+
```

```php
$tenants = Tenant::query()
    ->withCount('users')
    ->withCount(['users as active_users_count' => fn ($q) =>
        $q->where('last_seen_at', '>=', now()->subDays(30))])
    ->withSum(['invoices as open_balance_cents' => fn ($q) =>
        $q->whereIn('status', ['sent', 'overdue'])], 'total_cents')
    ->withExists(['invoices as has_overdue' => fn ($q) =>
        $q->where('status', 'overdue')->where('due_on', '<', now())])
    ->addSelect(['last_invoice_on' => Invoice::select('due_on')
        ->whereColumn('invoices.tenant_id', 'tenants.id')
        ->latest('due_on')
        ->limit(1)])
    ->whereHas('users') // exclude empty shells
    ->orderByDesc('open_balance_cents')
    ->paginate(50);
```

Account managers sort and filter this list all day; because every column is a subquery alias, pagination, sorting, and CSV export all run inside the same single SELECT. The naive version of this screen — loading users and invoices per tenant — was a real 12-second page; this form renders in under 100 ms on the same data.

## Interview Questions

1. **What SQL does `whereHas` generate, and why is that shape useful?**
   A correlated `WHERE EXISTS (subquery)` against the related table. `EXISTS` short-circuits on the first match and cannot duplicate parent rows, unlike a join.

2. **`has('employees', '>=', 10)` vs `whereHas('employees', ...)` — difference?**
   `has` filters on the count of related rows (optionally with an operator); `whereHas` filters on the existence of related rows matching arbitrary conditions. They can be combined via `whereHas`'s count-aware variants.

3. **What problem does `withWhereHas` solve?**
   Filtering parents by a condition AND eager loading only the matching children, from one closure — replacing the duplicated-closure `whereHas` + constrained `with` pattern and preventing drift between the two.

4. **Why is an ungrouped `orWhereHas` dangerous?**
   It attaches to the outer WHERE with `OR`, so prior constraints (tenant scoping, status filters) no longer bind the OR branch — a correctness bug that in multi-tenant systems becomes a data leak.

5. **How do `withCount` and friends avoid loading related models?**
   Each aggregate is added as a correlated subquery in the SELECT list, so the database returns scalars as extra columns on the parent row — one query, no child hydration.

6. **Why does `whereHasMorph` need an explicit list of types?**
   A `morphTo` can point at any table; the query must know which tables to probe, and it compiles one type-check + EXISTS branch per listed type. `'*'` expands to all mapped types at linear cost.

7. **How do you sort parents by a related column, and why not a join?**
   A correlated subquery in `orderBy`/`addSelect` (`limit(1)` on the related row). A join risks row fan-out (duplicate parents when multiple children match) and complicates pagination; the subquery keeps one row per parent.

8. **A list page selects specific columns and eager loads, but relations come back null. Why?**
   The `select()` omitted the foreign/local keys Eloquent needs to match related rows to parents. Constrained selects must always include the join keys on both sides.

## Laravel Documentation References

- https://laravel.com/docs/12.x/eloquent-relationships#querying-relationship-existence
- https://laravel.com/docs/12.x/eloquent-relationships#querying-relationship-absence
- https://laravel.com/docs/12.x/eloquent-relationships#querying-morph-to-relationships
- https://laravel.com/docs/12.x/eloquent-relationships#counting-related-models
- https://laravel.com/docs/12.x/eloquent-relationships#other-aggregate-functions
- https://laravel.com/docs/12.x/eloquent-relationships#constraining-eager-loads
- https://laravel.com/docs/12.x/eloquent-relationships#nested-eager-loading
- https://laravel.com/docs/12.x/queries#subquery-selects

## Additional Resources

- **Course:** *Eloquent Performance Patterns* (Jonathan Reinink) — the definitive treatment of subquery ordering, aggregate columns, and query budgets
- **Video:** Laracasts — *Eloquent Relationships*: querying and constraining episodes
- **Article:** Jonathan Reinink — "Ordering database queries by relationship columns in Laravel"
- **Package:** `beyondcode/laravel-query-detector` — N+1 detection while building dashboards
- **Package:** `barryvdh/laravel-debugbar` — per-request query inspection during development
- **Book:** *High Performance MySQL* (Schwartz et al.) — EXISTS vs JOIN semantics and correlated subquery planning
