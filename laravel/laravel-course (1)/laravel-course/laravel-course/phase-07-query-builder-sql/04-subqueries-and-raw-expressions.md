# Phase 7 · Lesson 4 — Subqueries & Raw Expressions

> **Phase 7 — Query Builder & SQL** · Estimated time: **4 hours**

## Learning Objectives

- [ ] Place subqueries in every position SQL allows: SELECT list (`addSelect`), WHERE (`whereIn`/`whereExists`), ORDER BY, and FROM (`fromSub`)
- [ ] Use Eloquent's subquery helpers to attach related values without joins or eager loading
- [ ] Write `selectRaw`, `whereRaw`, `havingRaw`, `orderByRaw`, and `DB::raw` with correct parameter binding — and never with string interpolation
- [ ] Decide deliberately when raw SQL is the right call versus builder methods
- [ ] Read and write CTEs (`WITH`), including a recursive CTE for org hierarchies

## Why This Topic Exists

Joins answer "combine these tables side by side". Subqueries answer a different shape of question: "for each row, look something up" (scalar subquery), "restrict to rows that appear in this other set" (`IN`/`EXISTS`), or "treat this query's result as a table" (derived tables, CTEs). Many reporting problems — latest salary per employee, tenants above a usage threshold, sorting companies by their newest order — are one short subquery, or an ugly join plus GROUP BY without one.

Raw expressions exist because no builder covers all of SQL: window functions, `CASE` expressions, dialect functions (`DATE_FORMAT`, `to_char`), JSON operators. Laravel's escape hatches (`selectRaw`, `whereRaw`, `DB::raw`) hand you raw SQL power *with* parameter binding — and with the responsibility to never concatenate input. This lesson draws that line precisely, because "we needed one raw query" is the opening sentence of most SQL-injection postmortems.

## Theory

### 1. Where a Subquery Can Live

```
SELECT (SELECT ...)          ← scalar subquery: one value per outer row
FROM   (SELECT ...) AS t     ← derived table: query result used as a table
WHERE  col IN (SELECT ...)   ← membership test
WHERE  EXISTS (SELECT ...)   ← correlated existence test
ORDER BY (SELECT ...)        ← sort by a looked-up value
WITH t AS (SELECT ...)       ← CTE: named, readable derived table
```

### 2. SELECT Subqueries — addSelect

Attach one looked-up value per row. The subquery must return a single column and at most one row per outer row.

```sql
-- Each employee with their current salary (latest effective_from)
SELECT e.id, e.name,
       (SELECT s.amount FROM salaries s
        WHERE s.employee_id = e.id
        ORDER BY s.effective_from DESC LIMIT 1) AS current_salary
FROM employees e;
```

```php
DB::table('employees as e')
    ->select('e.id', 'e.name')
    ->addSelect(['current_salary' => DB::table('salaries as s')
        ->select('s.amount')
        ->whereColumn('s.employee_id', 'e.id')
        ->orderByDesc('s.effective_from')
        ->limit(1),
    ])
    ->get();
```

The `whereColumn` against the outer alias makes it a **correlated** subquery — re-evaluated per employee (efficient with an index on `salaries (employee_id, effective_from)`). Eloquent accepts the identical pattern:

```php
Employee::query()
    ->addSelect(['current_salary' => Salary::select('amount')
        ->whereColumn('employee_id', 'employees.id')
        ->latest('effective_from')
        ->take(1),
    ])
    ->withCasts(['current_salary' => 'decimal:2'])
    ->get();
```

### 3. WHERE Subqueries — whereIn and whereExists

```sql
-- Employees in departments located in Berlin (membership)
SELECT * FROM employees
WHERE department_id IN (SELECT id FROM departments WHERE city = 'Berlin');

-- Customers with at least one overdue invoice (correlated existence)
SELECT * FROM customers c
WHERE EXISTS (
    SELECT 1 FROM invoices i
    WHERE i.customer_id = c.id AND i.status = 'overdue'
);
```

```php
DB::table('employees')->whereIn('department_id', function ($q) {
    $q->select('id')->from('departments')->where('city', 'Berlin');
})->get();

DB::table('customers as c')->whereExists(function ($q) {
    $q->select(DB::raw(1))->from('invoices as i')
      ->whereColumn('i.customer_id', 'c.id')
      ->where('i.status', 'overdue');
})->get();
```

Choosing between them:

| Situation | Prefer |
|---|---|
| Small, uncorrelated id set | `whereIn` + subquery |
| Correlated check against a large table | `whereExists` (stops at first match) |
| Negation with nullable subquery column | `whereNotExists` — `NOT IN` returns **no rows** if the subquery yields a single NULL |

Modern MySQL and Postgres often rewrite `IN` to a semi-join anyway; the NULL trap on `NOT IN` is the reason to standardize on `whereNotExists` for negation.

### 4. ORDER BY and FROM Subqueries

```sql
-- Companies sorted by their most recent order date
SELECT * FROM companies c
ORDER BY (SELECT MAX(o.placed_at) FROM orders o WHERE o.company_id = c.id) DESC;

-- Derived table: average of per-department salary averages
SELECT AVG(t.dept_avg) AS company_avg
FROM (
    SELECT department_id, AVG(base_salary) AS dept_avg
    FROM employees GROUP BY department_id
) t;
```

```php
DB::table('companies as c')
    ->orderByDesc(
        DB::table('orders as o')->select(DB::raw('MAX(o.placed_at)'))
            ->whereColumn('o.company_id', 'c.id')
    )
    ->get();

$deptAvgs = DB::table('employees')
    ->select('department_id', DB::raw('AVG(base_salary) as dept_avg'))
    ->groupBy('department_id');

DB::query()->fromSub($deptAvgs, 't')
    ->selectRaw('AVG(t.dept_avg) as company_avg')
    ->first();
```

`fromSub` is also how you filter on window-function output (`rn = 1`), as covered in Lesson 3 — the derived table is the general tool for "query the result of a query".

### 5. Eloquent Subquery Helpers

Eloquent accepts a query anywhere it accepts a column-ish value, which enables "dynamic attributes from related tables" without joins:

```php
// Sort employees by their latest review score
Employee::orderByDesc(
    PerformanceReview::select('score')
        ->whereColumn('employee_id', 'employees.id')
        ->latest('reviewed_at')
        ->take(1)
)->get();

// whereIn with an Eloquent subquery
LeaveRequest::whereIn('employee_id',
    Employee::select('id')->where('department_id', $deptId)
)->get();

// Aggregate helpers that compile to subqueries under the hood
Department::withCount('employees')                       // employees_count
    ->withSum('employees as payroll', 'base_salary')     // payroll
    ->withExists('employees as has_staff')               // has_staff (bool)
    ->get();
```

These keep pagination clean (no fan-out), keep models hydrated normally, and move per-row lookups into one SQL statement instead of N+1 relationship loads.

### 6. Raw Expressions — The Escape Hatches, Bound Safely

Every raw method accepts a `$bindings` array. The **only** rule that matters: *values go in bindings, never in the string*. Identifiers (columns/tables) can never be bound — they must come from your code or an allowlist.

```sql
SELECT name, base_salary * 12 AS annual FROM employees
WHERE JSON_EXTRACT(meta, '$.badge_id') = ? AND hired_at > ?;
```

```php
// selectRaw — computed columns, CASE, window functions
DB::table('employees')
    ->selectRaw('name, base_salary * 12 as annual')
    ->selectRaw("CASE WHEN status = ? THEN 'yes' ELSE 'no' END as is_active", ['active'])
    ->get();

// whereRaw / orWhereRaw — dialect functions with bindings
DB::table('employees')
    ->whereRaw("JSON_EXTRACT(meta, '$.badge_id') = ?", [$badgeId])
    ->whereRaw('hired_at > ?', [$since])
    ->get();

// orderByRaw — expression ordering
DB::table('leave_requests')
    ->orderByRaw("FIELD(status, 'pending', 'approved', 'rejected')")
    ->get();

// DB::raw — an expression object usable wherever a column is expected
DB::table('payslips')
    ->select('employee_id', DB::raw('SUM(net_amount) as total'))
    ->groupBy('employee_id')
    ->get();
```

Laravel 10+ also ships injection-resistant convenience wrappers worth preferring over hand-rolled strings: `whereJsonContains`, `whereJsonLength`, `whereFullText`, and `orderByRaw` alternatives like `inRandomOrder`.

**The binding boundary, visualized:**

```
"... WHERE hired_at > ?"   +   [$since]     ← SQL text (static)  +  data (bound)
        compiled once              sent separately via PDO — never parsed as SQL

"... WHERE hired_at > '{$since}'"            ← data spliced INTO SQL text
        one crafted value rewrites your query = SQL injection
```

### 7. When Raw SQL Is the Right Call

Legitimate reasons — each still uses bindings:

1. **Window functions and CASE expressions** — no first-class builder API.
2. **Dialect-specific functions** — `DATE_FORMAT`/`to_char`, fulltext relevance scores, JSON path operators.
3. **Performance-critical statements** where you must control the exact SQL shape (e.g. forcing a derived-table plan).
4. **Whole statements** via `DB::select('...', [...])` for complex read-only reports — often clearer than 40 chained builder calls:

```php
$rows = DB::select('
    SELECT d.name, COUNT(e.id) AS headcount
    FROM departments d
    LEFT JOIN employees e ON e.department_id = d.id AND e.status = ?
    WHERE d.tenant_id = ?
    GROUP BY d.id, d.name
', ['active', $tenantId]);
```

Bad reasons: not knowing the builder method exists (check first — `whereBetween`, `whereJsonContains`, `upsert` cover more than people think), or "raw is faster" (compiled SQL is identical; the builder's overhead is microseconds of PHP).

### 8. CTEs — WITH Queries, Including Recursion

A CTE names a subquery so the main statement reads top-down. Vanilla builder support requires raw SQL or the `staudenmeir/laravel-cte` package.

```sql
WITH dept_costs AS (
    SELECT department_id, SUM(base_salary) AS cost
    FROM employees GROUP BY department_id
)
SELECT d.name, dc.cost
FROM dept_costs dc
JOIN departments d ON d.id = dc.department_id
WHERE dc.cost > 1000000;
```

Recursive CTEs walk unbounded hierarchies — the org chart problem self-joins cannot solve:

```sql
WITH RECURSIVE org AS (
    SELECT id, name, manager_id, 0 AS depth
    FROM employees WHERE id = ?                     -- anchor: the CEO or any root
    UNION ALL
    SELECT e.id, e.name, e.manager_id, org.depth + 1
    FROM employees e
    JOIN org ON e.manager_id = org.id               -- recursive step
)
SELECT * FROM org ORDER BY depth;
```

```php
$tree = DB::select('
    WITH RECURSIVE org AS (
        SELECT id, name, manager_id, 0 AS depth FROM employees WHERE id = ?
        UNION ALL
        SELECT e.id, e.name, e.manager_id, org.depth + 1
        FROM employees e JOIN org ON e.manager_id = org.id
    )
    SELECT * FROM org ORDER BY depth
', [$rootId]);
```

Guard recursion with a depth cap (`WHERE org.depth < 20`) in user-facing paths — cyclic data (an employee managing their own manager) otherwise loops until the engine's recursion limit aborts the query.

## Real-World Use Cases

| Scenario | Technique |
|---|---|
| HRMS grid: each employee with current salary and latest review score | Two `addSelect` scalar subqueries, indexed on `(employee_id, effective_from)` |
| SaaS admin: tenants whose storage usage exceeds their plan quota | `whereRaw('usage_bytes > quota_bytes')`? No — `whereColumn`; raw only for the % math |
| CRM: contacts with no activity in 90 days (churn risk list) | `whereNotExists` correlated on `contact_id` + date bound |
| ERP: sort suppliers by their most recent delivery date | `orderByDesc(subquery)` — no join, no fan-out, pagination stays correct |
| Org chart API: full reporting chain under any manager | Recursive CTE with depth cap |
| Finance: statement mixing MySQL `DATE_FORMAT` buckets and CASE totals | `selectRaw` with bindings inside a query class |

## Best Practices

| Practice | Reason |
|---|---|
| Index the correlation columns of every correlated subquery | The subquery runs once per outer row — un-indexed means N scans |
| Standardize on `whereNotExists` over `whereNotIn` + subquery | `NOT IN` with a NULL in the set returns zero rows, silently |
| Keep raw fragments as short as possible — one expression, not a whole clause chain | Small raw islands stay reviewable and portable |
| Put every raw string in a query class or scope, never inline in controllers | One audit surface for injection review |
| Pass values via the bindings array of `*Raw` methods — no exceptions | The habit is the defense; "just this once" is how injection ships |
| Add `LIMIT 1` to scalar subqueries even when logically unique | A data bug returning 2 rows becomes a loud SQL error, not a random value |
| Cap recursive CTE depth in user-facing endpoints | Cyclic data must fail fast, not spin |
| Comment the dialect when using engine-specific functions | The Postgres migration will find these lines |

## Common Mistakes

**Interpolating input into raw SQL:**

```php
// ❌ SQL injection — $status comes from the request
DB::table('employees')->whereRaw("status = '{$status}'")->get();

// ✅ Bind it (or better: this needs no raw at all)
DB::table('employees')->whereRaw('status = ?', [$status])->get();
DB::table('employees')->where('status', $status)->get();
```

**`whereNotIn` against a nullable column:**

```php
// ❌ If any employee has manager_id NULL, this returns ZERO rows
DB::table('employees')->whereNotIn('id',
    DB::table('employees')->select('manager_id'))->get();

// ✅ NULL-safe anti-join
DB::table('employees as e')->whereNotExists(function ($q) {
    $q->select(DB::raw(1))->from('employees as m')
      ->whereColumn('m.manager_id', 'e.id');
})->get();
```

**Scalar subquery that can return multiple rows:**

```php
// ❌ Two salary rows with the same effective_from → "subquery returns more than 1 row"
->addSelect(['current_salary' => DB::table('salaries')
    ->select('amount')->whereColumn('employee_id', 'employees.id')
    ->orderByDesc('effective_from')])

// ✅ Deterministic tie-break + LIMIT 1
->addSelect(['current_salary' => DB::table('salaries')
    ->select('amount')->whereColumn('employee_id', 'employees.id')
    ->orderByDesc('effective_from')->orderByDesc('id')->limit(1)])
```

**N+1 lookups instead of one subquery:**

```php
// ❌ One query per employee for the latest review
$employees = Employee::all();
foreach ($employees as $e) {
    $e->latest_score = PerformanceReview::where('employee_id', $e->id)
        ->latest('reviewed_at')->value('score');
}

// ✅ One statement via addSelect
$employees = Employee::addSelect(['latest_score' => PerformanceReview::select('score')
    ->whereColumn('employee_id', 'employees.id')
    ->latest('reviewed_at')->take(1)])->get();
```

**DB::raw output treated as escaped anywhere else:**

```php
// ❌ DB::raw is NOT an escaping function — this is still injection
$col = DB::raw($request->input('sort'));
DB::table('employees')->orderBy($col)->get();

// ✅ Allowlist the identifier, then it needs no raw at all
$sort = in_array($request->input('sort'), ['name', 'hired_at'], true)
    ? $request->input('sort') : 'name';
DB::table('employees')->orderBy($sort)->get();
```

## Performance Considerations

- **Correlated subqueries execute per outer row.** With an index on the correlation key they are effectively an index lookup per row — often *faster* than a join + GROUP BY for "latest per row" on paginated lists (25 lookups vs aggregating a whole table). Without the index they are a disaster. Measure with `EXPLAIN`.
- **`EXISTS` short-circuits** on the first matching row; `IN` may materialize the whole subquery set. For "has at least one X" checks against large child tables, `whereExists` wins.
- **Derived tables (`fromSub`) may materialize** to a temp table on MySQL when they contain `GROUP BY`/`LIMIT`/window functions — fine, but remember the temp result has no indexes unless MySQL adds one for the join (`auto_key`).
- **MySQL 8 CTEs are inlined or materialized at the optimizer's discretion; Postgres 12+ inlines unless `MATERIALIZED` is forced.** A CTE referenced twice is usually materialized once — a win over repeating the subquery.
- **`SELECT`-list subqueries multiply:** four `addSelect` lookups on a 100-row page = 400 index probes — fine; on a 100k-row export — switch to `joinSub` pre-aggregation.
- Recursive CTE cost scales with tree size, not table size, when `manager_id` is indexed — indexing the recursion key is mandatory.

## Security Considerations

- **Bindings protect values; nothing protects identifiers.** Any dynamic column/table/direction must come from a hardcoded allowlist. This includes `orderByRaw`, `groupByRaw`, and JSON paths.
- **`DB::raw()` performs zero escaping** — treat every `raw*` call in code review as a potential injection site; grep for `Raw(` and `DB::raw` in CI and require bindings or literals only.
- **Second-order injection is real:** a value stored safely can be interpolated unsafely later (`whereRaw("name = '{$row->name}'")`). Bind on every use, not just at the request boundary.
- **Subqueries inherit no tenant scope.** An `addSelect` against `salaries` inside a tenant app must repeat the `tenant_id` predicate — global scopes only apply when the subquery is built from the Eloquent model, not `DB::table`.
- Recursive CTEs on user-supplied roots can traverse rows the user may not see — apply the same authorization predicate inside the anchor *and* the recursive member.

## Hands-On Exercises

1. **Subquery positions drill.** For the salaries schema, write four queries — scalar `addSelect` (current salary), `whereIn` (employees in Berlin departments), `whereExists` (customers with overdue invoices), `fromSub` (average of department averages) — each with the raw SQL above the builder code.
2. **NULL trap demo.** Seed `employees` with one `manager_id = NULL`. Show `whereNotIn('id', select manager_id)` returning zero rows, then fix with `whereNotExists`. Write two sentences on why SQL three-valued logic causes this.
3. **Sort by related value.** Paginate companies ordered by most recent order date using an ORDER BY subquery; prove with `toRawSql()` that no join fan-out occurs and page counts stay correct.
4. **Raw with bindings.** Build a leave report using `selectRaw` with a `CASE WHEN` bucketing days into `short/medium/long`, a `whereRaw` date function, and `orderByRaw('FIELD(...)')` — every dynamic value bound, every identifier hardcoded.
5. **Recursive org chart.** Write the recursive CTE returning everyone under a given manager with depth, cap depth at 10, and expose it as `GET /api/employees/{id}/reports`. Include a test with a cyclic `manager_id` fixture proving the cap works.

## Mini Project

**Build: Churn-Risk & Compensation Insight Screen**

One Inertia page for HR leadership backed by a single `CompensationInsightQuery` class.

Requirements:

- [ ] Employee list with `current_salary` and `latest_review_score` via `addSelect` subqueries
- [ ] Filter: "no review in N months" implemented with `whereNotExists` (N request-bound)
- [ ] Sort options: name, current_salary (subquery sort), latest_review_score — allowlisted
- [ ] Salary-band summary via `fromSub` over a windowed NTILE(4) quartile query
- [ ] Reporting-chain drawer powered by the recursive CTE endpoint
- [ ] Zero raw strings outside the query class; CI grep guard for `DB::raw` elsewhere
- [ ] Pest tests: NULL-manager fixture, tie-break determinism, binding of every filter

## Enterprise Project Example

Multi-tenant SaaS billing: **dunning candidates** — tenants whose latest invoice is overdue AND who have no open support escalation, sorted by outstanding amount.

```sql
SELECT t.id, t.name,
       (SELECT i.total - COALESCE(i.paid_amount, 0) FROM invoices i
        WHERE i.tenant_id = t.id ORDER BY i.issued_at DESC LIMIT 1) AS latest_balance
FROM tenants t
WHERE EXISTS (
    SELECT 1 FROM invoices i
    WHERE i.tenant_id = t.id AND i.status = 'overdue'
      AND i.issued_at = (SELECT MAX(i2.issued_at) FROM invoices i2 WHERE i2.tenant_id = t.id)
)
AND NOT EXISTS (
    SELECT 1 FROM support_escalations se
    WHERE se.tenant_id = t.id AND se.status = 'open' AND se.type = 'billing'
)
ORDER BY latest_balance DESC;
```

```php
final class DunningCandidatesQuery
{
    public function get(): Collection
    {
        $latestIssued = DB::table('invoices as i2')
            ->select(DB::raw('MAX(i2.issued_at)'))
            ->whereColumn('i2.tenant_id', 't.id');

        return DB::table('tenants as t')
            ->select('t.id', 't.name')
            ->addSelect(['latest_balance' => DB::table('invoices as i')
                ->selectRaw('i.total - COALESCE(i.paid_amount, 0)')
                ->whereColumn('i.tenant_id', 't.id')
                ->orderByDesc('i.issued_at')->orderByDesc('i.id')->limit(1),
            ])
            ->whereExists(fn ($q) => $q->select(DB::raw(1))->from('invoices as i')
                ->whereColumn('i.tenant_id', 't.id')
                ->where('i.status', 'overdue')
                ->where('i.issued_at', $latestIssued))
            ->whereNotExists(fn ($q) => $q->select(DB::raw(1))->from('support_escalations as se')
                ->whereColumn('se.tenant_id', 't.id')
                ->where('se.status', 'open')->where('se.type', 'billing'))
            ->orderByDesc('latest_balance')
            ->get();
    }
}
```

Every business rule ("latest invoice", "no open escalation") is one named subquery — reviewable line by line, and the whole decision runs in a single statement instead of three queries per tenant.

## Interview Questions

1. **Correlated vs uncorrelated subquery?** Uncorrelated runs once, independent of the outer query; correlated references outer columns and is evaluated per outer row (needs an index on the correlation key).
2. **Why prefer `NOT EXISTS` over `NOT IN` with a subquery?** If the subquery returns any NULL, `NOT IN` evaluates to unknown for every row and the query returns nothing. `NOT EXISTS` ignores NULLs and states intent.
3. **What does `addSelect` with an array-keyed query do?** Compiles a scalar subquery aliased to the key — one extra column per row, no join, no fan-out, pagination-safe.
4. **Is `whereRaw('status = ?', [$s])` injection-safe? And `whereRaw("status = '$s'")`?** The first yes — the value travels as a PDO binding. The second no — the value is part of the SQL text and can rewrite the statement.
5. **Can you bind a column name as a parameter?** No. Bindings are data only; the SQL text is compiled before data arrives. Dynamic identifiers require an application-side allowlist.
6. **When is raw SQL the right engineering choice?** Window functions, CASE, dialect functions, and complex read-only reports where one readable statement beats dozens of chained calls — always with bindings, centralized in query classes.
7. **What is a CTE and when does it beat a derived table?** A named `WITH` subquery. Wins on readability, on reuse (referenced twice, materialized once), and it is the only way to express recursion.
8. **How do you fetch "the latest child row per parent" and what are the two main strategies?** Scalar/`addSelect` subquery with ORDER BY + LIMIT 1 (great for paginated lists), or window `ROW_NUMBER` in a derived table filtered to `rn = 1` (great for full-set exports). Both need `(parent_id, ordering_col)` indexed.

## Laravel Documentation References

- https://laravel.com/docs/12.x/queries#subquery-where-clauses — whereIn/whereExists subqueries
- https://laravel.com/docs/12.x/queries#advanced-subqueries — subquery selects and ordering
- https://laravel.com/docs/12.x/queries#raw-expressions — DB::raw, selectRaw, whereRaw, orderByRaw
- https://laravel.com/docs/12.x/eloquent#advanced-subqueries — Eloquent subquery selects/ordering
- https://laravel.com/docs/12.x/database#running-queries — DB::select with bindings

## Additional Resources

- Article: "Dynamic relationships in Laravel using subqueries" — Jonathan Reinink & Mohamed Said
- Book: *SQL Performance Explained* — Markus Winand (correlated subquery and index chapters)
- Site: modern-sql.com — "WITH: Organize Complex Queries" and recursive CTE articles
- Docs: MySQL 8.4 "Derived Tables" & "WITH (Common Table Expressions)"; PostgreSQL "WITH Queries"
- Package: `staudenmeir/laravel-cte` — builder-native `withExpression()` / `withRecursiveExpression()`
- Video: Laracasts — "Eloquent Performance Patterns" (subquery episodes)
