# Phase 7 · Lesson 3 — Grouping, Aggregates & Unions

> **Phase 7 — Query Builder & SQL** · Estimated time: **4 hours**

## Learning Objectives

- [ ] Use the five core aggregates (`COUNT`, `SUM`, `AVG`, `MIN`, `MAX`) directly and inside grouped queries
- [ ] Explain the logical query pipeline and why `HAVING` exists separately from `WHERE`
- [ ] Group by one or many columns and combine grouping with joins safely
- [ ] Merge result sets with `UNION` vs `UNION ALL` and know the de-duplication cost
- [ ] Apply window functions (`ROW_NUMBER`, `RANK`, `PARTITION BY`) via `selectRaw` for per-group rankings
- [ ] Build real reporting queries: headcount by department, monthly payroll totals, latest salary per employee

## Why This Topic Exists

Transactional code asks "what is this row?"; management asks "what do all the rows say?". Headcount per department, payroll cost per month, top spender per region — these questions are aggregations, and they belong in the database, which can crunch millions of rows through indexes and hash tables in milliseconds. Pulling rows into PHP and looping with `->groupBy()->map()` on a Collection recomputes, slowly and at high memory cost, what SQL does natively.

`GROUP BY` collapses rows into buckets; aggregates summarize each bucket; `HAVING` filters buckets after they exist; `UNION` stitches separate result sets into one; window functions answer the questions grouping cannot — "rank *within* each group without collapsing the rows". Every enterprise dashboard you will ever build is a composition of these five ideas.

## Theory

### 1. The Logical Query Pipeline

SQL executes in a fixed logical order — not the order you write it. This single diagram explains most grouping errors:

```
FROM / JOIN        assemble source rows
   │
WHERE              filter individual ROWS      (no aggregates allowed here)
   │
GROUP BY           collapse rows into buckets
   │
Aggregates         COUNT/SUM/AVG/MIN/MAX computed per bucket
   │
HAVING             filter whole BUCKETS        (aggregates allowed here)
   │
SELECT             pick/derive output columns  (aliases born here)
   │
ORDER BY           sort final rows             (aliases usable here)
   │
LIMIT/OFFSET       trim the output
```

`WHERE` runs before groups exist — so it cannot see `COUNT(*)`. `HAVING` runs after — so it can. Filtering in `WHERE` when possible is cheaper: rows discarded early are never grouped at all.

### 2. Plain Aggregates

```sql
SELECT COUNT(*)            FROM employees WHERE status = 'active';
SELECT COUNT(DISTINCT department_id) FROM employees;
SELECT SUM(base_salary)    FROM employees WHERE department_id = 4;
SELECT AVG(base_salary)    FROM employees;
SELECT MIN(hired_at), MAX(hired_at) FROM employees;
```

```php
DB::table('employees')->where('status', 'active')->count();
DB::table('employees')->distinct()->count('department_id');
DB::table('employees')->where('department_id', 4)->sum('base_salary');
DB::table('employees')->avg('base_salary');
DB::table('employees')->min('hired_at');
DB::table('employees')->max('hired_at');

// Existence checks — cheaper than count() > 0
DB::table('employees')->where('email', $email)->exists();
DB::table('employees')->where('email', $email)->doesntExist();
```

Aggregate NULL semantics matter in payroll code: `COUNT(*)` counts rows; `COUNT(col)` and `SUM/AVG/MIN/MAX` skip NULLs; `SUM` over zero rows returns `NULL`, not `0` — wrap with `COALESCE(SUM(amount), 0)` when feeding invoices.

### 3. GROUP BY

Every selected column must be either grouped or aggregated — MySQL (with default `ONLY_FULL_GROUP_BY`) and Postgres both reject anything else.

```sql
-- Headcount by department
SELECT department_id, COUNT(*) AS headcount
FROM employees
WHERE status = 'active'
GROUP BY department_id;

-- Multi-column grouping: cost per department per employment type
SELECT department_id, employment_type,
       COUNT(*) AS headcount, SUM(base_salary) AS payroll_cost
FROM employees
GROUP BY department_id, employment_type;
```

```php
DB::table('employees')
    ->select('department_id', DB::raw('COUNT(*) as headcount'))
    ->where('status', 'active')
    ->groupBy('department_id')
    ->get();

DB::table('employees')
    ->select('department_id', 'employment_type',
        DB::raw('COUNT(*) as headcount'),
        DB::raw('SUM(base_salary) as payroll_cost'))
    ->groupBy('department_id', 'employment_type')
    ->get();
```

Grouping with a join — resolve the department name, group by both id and name (Postgres requires it; it also keeps `ONLY_FULL_GROUP_BY` happy):

```sql
SELECT d.id, d.name, COUNT(e.id) AS headcount
FROM departments d
LEFT JOIN employees e ON e.department_id = d.id AND e.status = 'active'
GROUP BY d.id, d.name
ORDER BY headcount DESC;
```

```php
DB::table('departments as d')
    ->leftJoin('employees as e', fn ($j) =>
        $j->on('e.department_id', '=', 'd.id')->where('e.status', 'active'))
    ->select('d.id', 'd.name', DB::raw('COUNT(e.id) as headcount'))
    ->groupBy('d.id', 'd.name')
    ->orderByDesc('headcount')
    ->get();
```

Note `COUNT(e.id)`, not `COUNT(*)`: with a LEFT join, `COUNT(*)` counts the NULL-extended row and reports empty departments as 1 instead of 0.

### 4. HAVING vs WHERE

```sql
-- Departments whose ACTIVE headcount exceeds 50
SELECT department_id, COUNT(*) AS headcount
FROM employees
WHERE status = 'active'          -- row filter: runs BEFORE grouping
GROUP BY department_id
HAVING COUNT(*) > 50;            -- bucket filter: runs AFTER aggregation
```

```php
DB::table('employees')
    ->select('department_id', DB::raw('COUNT(*) as headcount'))
    ->where('status', 'active')
    ->groupBy('department_id')
    ->having('headcount', '>', 50)          // MySQL allows the alias
    ->get();

// Portable across engines: repeat the aggregate
DB::table('employees')
    ->select('department_id', DB::raw('COUNT(*) as headcount'))
    ->where('status', 'active')
    ->groupBy('department_id')
    ->havingRaw('COUNT(*) > ?', [50])
    ->get();
```

Rule of thumb: if the condition references an aggregate, it must be `HAVING`; everything else belongs in `WHERE`. A row condition placed in `HAVING` still works on MySQL but forces the engine to group rows it could have discarded — measurable waste on large tables. `havingBetween('headcount', [10, 50])` also exists.

### 5. UNION and UNION ALL

`UNION` appends result sets vertically and **de-duplicates** (implicit sort/hash); `UNION ALL` appends as-is and is much cheaper. Column count and compatible types must match across queries; ordering applies to the combined result.

```sql
-- One activity feed from two tables
(SELECT id, 'leave_request' AS type, created_at FROM leave_requests WHERE employee_id = 7)
UNION ALL
(SELECT id, 'expense_claim' AS type, created_at FROM expense_claims WHERE employee_id = 7)
ORDER BY created_at DESC
LIMIT 20;
```

```php
$leaves = DB::table('leave_requests')
    ->select('id', DB::raw("'leave_request' as type"), 'created_at')
    ->where('employee_id', 7);

$feed = DB::table('expense_claims')
    ->select('id', DB::raw("'expense_claim' as type"), 'created_at')
    ->where('employee_id', 7)
    ->unionAll($leaves)
    ->orderByDesc('created_at')
    ->limit(20)
    ->get();
```

Use `->union($other)` only when duplicates are actually possible *and* unwanted — on big sets the de-dup pass is a hidden sort of the entire combined result. A discriminator column (`type` above) is the standard way to know which source each row came from.

### 6. Window Functions — Ranking Without Collapsing

`GROUP BY` collapses each bucket to one row. Window functions compute per-bucket values while **keeping every row**: "rank salaries within each department", "latest salary record per employee". Available in MySQL 8+ and Postgres; the Query Builder expresses them through `selectRaw`.

```
GROUP BY  : 1000 rows ──▶ 12 buckets ──▶ 12 rows out
WINDOW    : 1000 rows ──▶ 1000 rows out, each annotated with
            a value computed over its PARTITION (bucket)
```

```sql
-- Salary rank inside each department
SELECT id, department_id, base_salary,
       ROW_NUMBER() OVER (PARTITION BY department_id ORDER BY base_salary DESC) AS rn,
       RANK()       OVER (PARTITION BY department_id ORDER BY base_salary DESC) AS rnk
FROM employees;
```

`ROW_NUMBER` numbers 1,2,3… breaking ties arbitrarily; `RANK` gives ties the same number and skips (1,1,3); `DENSE_RANK` gives ties the same number without gaps (1,1,2).

**Latest salary per employee** — the canonical "top 1 per group" pattern, done by wrapping the windowed query as a derived table and filtering `rn = 1`:

```sql
SELECT t.employee_id, t.amount, t.effective_from
FROM (
    SELECT employee_id, amount, effective_from,
           ROW_NUMBER() OVER (PARTITION BY employee_id ORDER BY effective_from DESC) AS rn
    FROM salaries
) t
WHERE t.rn = 1;
```

```php
$ranked = DB::table('salaries')->selectRaw(
    'employee_id, amount, effective_from,
     ROW_NUMBER() OVER (PARTITION BY employee_id ORDER BY effective_from DESC) as rn'
);

$latest = DB::query()          // derived-table FROM
    ->fromSub($ranked, 't')
    ->where('t.rn', 1)
    ->select('t.employee_id', 't.amount', 't.effective_from')
    ->get();
```

The `WHERE rn = 1` cannot live in the inner query — window functions are evaluated after `WHERE` — which is why the wrap is mandatory. Aggregates can also run as windows without collapsing: `SUM(amount) OVER (PARTITION BY employee_id ORDER BY effective_from)` yields a running total per employee.

### 7. Practical Reporting Queries

**Monthly payroll totals for the current year:**

```sql
SELECT DATE_FORMAT(pay_date, '%Y-%m') AS month,
       COUNT(DISTINCT employee_id)    AS employees_paid,
       COALESCE(SUM(net_amount), 0)   AS total_paid
FROM payslips
WHERE pay_date >= '2026-01-01' AND pay_date < '2027-01-01'
GROUP BY DATE_FORMAT(pay_date, '%Y-%m')
ORDER BY month;
```

```php
DB::table('payslips')
    ->selectRaw("DATE_FORMAT(pay_date, '%Y-%m') as month")
    ->selectRaw('COUNT(DISTINCT employee_id) as employees_paid')
    ->selectRaw('COALESCE(SUM(net_amount), 0) as total_paid')
    ->whereBetween('pay_date', ['2026-01-01', '2026-12-31'])
    ->groupBy('month')
    ->orderBy('month')
    ->get();
```

(Postgres: swap `DATE_FORMAT` for `to_char(pay_date, 'YYYY-MM')` or `date_trunc('month', pay_date)` — a good place for a small dialect helper.)

**Leave-utilization by department with a threshold:**

```php
DB::table('leave_requests as lr')
    ->join('employees as e', 'e.id', '=', 'lr.employee_id')
    ->join('departments as d', 'd.id', '=', 'e.department_id')
    ->where('lr.status', 'approved')
    ->whereYear('lr.start_date', 2026)
    ->select('d.name', DB::raw('SUM(lr.days) as days_taken'),
             DB::raw('ROUND(AVG(lr.days), 1) as avg_per_request'))
    ->groupBy('d.id', 'd.name')
    ->havingRaw('SUM(lr.days) > ?', [200])
    ->orderByDesc('days_taken')
    ->get();
```

## Real-World Use Cases

| Scenario | Technique |
|---|---|
| HRMS dashboard: active headcount per department, per location | `GROUP BY` over a join, `COUNT(e.id)` with LEFT join for zeros |
| Payroll: monthly gross/net totals for finance reconciliation | Date-bucketed `GROUP BY` + `SUM` + `COALESCE` |
| ERP: monthly revenue with invoice counts and average order value | `SUM`, `COUNT`, `AVG` in one grouped pass |
| CRM: sales-rep leaderboard with ties handled fairly | `RANK() OVER (ORDER BY SUM(amount) DESC)` |
| SaaS: current plan per tenant from an append-only subscriptions table | `ROW_NUMBER() OVER (PARTITION BY tenant_id ORDER BY created_at DESC)` + `rn = 1` |
| Unified audit timeline across module-specific event tables | `UNION ALL` with a discriminator column |
| Attendance: employees exceeding 3 late marks in a month | `GROUP BY employee_id HAVING COUNT(*) > 3` |

## Best Practices

| Practice | Reason |
|---|---|
| Filter in `WHERE`, reserve `HAVING` for aggregate conditions | Rows dropped early are never grouped — less work |
| `COALESCE` every `SUM`/`AVG` that can see zero rows | `NULL` propagates into invoice math and Blade output |
| Group by the id *and* the display column (`d.id, d.name`) | Portable to Postgres; correct even with duplicate names |
| Default to `UNION ALL`; opt into `UNION` deliberately | De-duplication is a hidden sort of the combined set |
| Use `COUNT(right_table.id)` after LEFT joins | `COUNT(*)` reports 1 for empty groups |
| Keep window functions in named scopes/query classes | `selectRaw` blocks read poorly scattered through controllers |
| Snapshot heavy aggregates into summary tables for dashboards | Recomputing monthly payroll on every page load does not scale |
| Add `withCount`/`withSum` only for per-model needs; grouped builder queries for reports | Right tool per shape of output |

## Common Mistakes

**Selecting ungrouped, unaggregated columns:**

```php
// ❌ Fails with ONLY_FULL_GROUP_BY (and on Postgres): which employee's name?
DB::table('employees')
    ->select('name', 'department_id', DB::raw('COUNT(*) as c'))
    ->groupBy('department_id')->get();

// ✅ Every column grouped or aggregated
DB::table('employees')
    ->select('department_id', DB::raw('COUNT(*) as c'), DB::raw('MAX(name) as sample_name'))
    ->groupBy('department_id')->get();
```

**Aggregate condition in WHERE:**

```php
// ❌ Invalid SQL — aggregates cannot appear in WHERE
DB::table('leave_requests')->whereRaw('COUNT(*) > 3')->groupBy('employee_id')->get();

// ✅ HAVING filters the buckets
DB::table('leave_requests')
    ->select('employee_id', DB::raw('COUNT(*) as requests'))
    ->groupBy('employee_id')
    ->havingRaw('COUNT(*) > ?', [3])
    ->get();
```

**Aggregating in PHP instead of SQL:**

```php
// ❌ Loads 500k payslips into memory to add three numbers per month
$totals = DB::table('payslips')->get()->groupBy(fn ($p) => substr($p->pay_date, 0, 7))
    ->map(fn ($g) => $g->sum('net_amount'));

// ✅ Twelve rows come back, not half a million
DB::table('payslips')
    ->selectRaw("DATE_FORMAT(pay_date, '%Y-%m') as month, SUM(net_amount) as total")
    ->groupBy('month')->get();
```

**UNION with mismatched column lists:**

```php
// ❌ Different column counts/order — error or silently misaligned data
$a = DB::table('leave_requests')->select('id', 'created_at', 'status');
$b = DB::table('expense_claims')->select('id', 'amount');

// ✅ Identical arity and order, padded with literals where needed
$a = DB::table('leave_requests')->select('id', 'created_at', DB::raw("'leave' as type"));
$b = DB::table('expense_claims')->select('id', 'created_at', DB::raw("'expense' as type"));
$a->unionAll($b)->orderByDesc('created_at')->get();
```

**Filtering a window function in the same SELECT:**

```php
// ❌ "rn" does not exist yet at WHERE time
DB::table('salaries')
    ->selectRaw('*, ROW_NUMBER() OVER (PARTITION BY employee_id ORDER BY effective_from DESC) as rn')
    ->where('rn', 1)->get();

// ✅ Wrap as a derived table, then filter
$ranked = DB::table('salaries')
    ->selectRaw('*, ROW_NUMBER() OVER (PARTITION BY employee_id ORDER BY effective_from DESC) as rn');
DB::query()->fromSub($ranked, 't')->where('t.rn', 1)->get();
```

## Performance Considerations

- **Grouping wants indexes on the grouped columns.** `GROUP BY department_id` over an index on `(status, department_id)` with `WHERE status = 'active'` can aggregate from the index alone — no table reads.
- **`HAVING` cannot use indexes** — it runs on materialized buckets. Push every non-aggregate predicate into `WHERE`.
- **`UNION` vs `UNION ALL` is a real cost cliff:** de-duplicating two 1M-row sets means sorting/hashing 2M rows. Measure before accepting `UNION`.
- **`COUNT(DISTINCT x)` is far heavier than `COUNT(x)`** — it builds a per-group set. For approximate dashboard tiles, a cached or snapshotted value beats recomputing.
- **Window functions sort each partition.** An index matching `(partition_col, order_col)` (e.g. `(employee_id, effective_from)`) lets the engine skip the sort.
- **Paginating grouped queries:** `paginate()` wraps your grouped query in a COUNT subquery — correct but expensive; prefer `simplePaginate` or a summary table for very large report grids.
- Pre-aggregate into `report_daily_headcounts`-style snapshot tables via scheduled jobs when dashboards are hit thousands of times a day.

## Security Considerations

- `selectRaw`/`havingRaw`/`groupByRaw` are raw SQL surfaces: never interpolate request input into them — pass values as bindings (`havingRaw('SUM(days) > ?', [$max])`) and allowlist any dynamic column or bucket expression.
- Aggregates can leak data through inference: an endpoint exposing `AVG(base_salary)` per department reveals an individual's salary when headcount is 1. Suppress or floor small groups (`HAVING COUNT(*) >= 5`) in analytics APIs.
- Tenant-scope both branches of every UNION — one unscoped branch merges another tenant's rows into the feed, and the discriminator column will not save you.
- Grouped exports (CSV dashboards) still traverse authorization: aggregate endpoints need the same policy checks as row endpoints; "it's only totals" is how salary data escapes.

## Hands-On Exercises

1. **Aggregate warm-up.** For a seeded `employees` table: total active headcount, distinct departments in use, min/avg/max salary, and the earliest hire date — each as one builder call, with the raw SQL written above it.
2. **Headcount matrix.** Produce department x employment-type headcounts including zero rows for empty departments (LEFT join + `COUNT(e.id)`), sorted by department name. Verify the empty department appears.
3. **Late-arrival policy.** From `attendances (employee_id, work_date, minutes_late)`, list employees with more than 3 late marks (minutes_late > 15) in June 2026 — filters split correctly between WHERE and HAVING. Explain why each predicate lives where it does.
4. **Unified activity feed.** Merge `leave_requests`, `expense_claims`, and `timesheet_submissions` into one paginated feed with `UNION ALL`, a `type` discriminator, and stable ordering (`created_at desc, id desc`). Then swap to `UNION` and measure the timing difference on 100k+ rows.
5. **Latest salary per employee.** Implement with `ROW_NUMBER() OVER (PARTITION BY ...)` wrapped in `fromSub`, then again with a `MAX(effective_from)` joinSub, and compare `EXPLAIN` for both on 1M salary rows.

## Mini Project

**Build: HR Analytics Snapshot Endpoint**

`GET /api/reports/hr-snapshot?year=2026` returning one JSON payload for the executive dashboard.

Requirements:

- [ ] `headcount_by_department`: every department incl. empty ones, active only
- [ ] `payroll_by_month`: 12 buckets, `COALESCE`d to 0 for months with no payslips
- [ ] `top_earner_per_department`: window function, ties broken by earliest hire
- [ ] `activity_feed`: last 20 events UNION ALLed from three module tables
- [ ] `attrition`: leavers per month with a `HAVING` filter hiding months of zero attrition
- [ ] All queries in a dedicated `HrSnapshotReport` query class, none in the controller
- [ ] Feature tests assert bucket counts and the zero-month coalescing
- [ ] Response cached for 10 minutes; cache key includes tenant id and year

## Enterprise Project Example

ERP module: **finance month-end close report** — revenue, receipts, and outstanding balance per month, plus each customer's rank by yearly revenue.

```sql
-- Ranked customers by 2026 revenue, with running yearly total
SELECT c.id, c.name,
       SUM(i.total)                                        AS revenue,
       RANK() OVER (ORDER BY SUM(i.total) DESC)            AS revenue_rank,
       SUM(SUM(i.total)) OVER (ORDER BY SUM(i.total) DESC) AS running_total
FROM invoices i
JOIN customers c ON c.id = i.customer_id
WHERE i.tenant_id = ? AND i.status = 'paid'
  AND i.issued_at >= '2026-01-01' AND i.issued_at < '2027-01-01'
GROUP BY c.id, c.name;
```

```php
final class MonthEndCloseReport
{
    public function customerRanking(int $tenantId, int $year): Collection
    {
        return DB::table('invoices as i')
            ->join('customers as c', 'c.id', '=', 'i.customer_id')
            ->where('i.tenant_id', $tenantId)
            ->where('i.status', 'paid')
            ->whereBetween('i.issued_at', ["{$year}-01-01", "{$year}-12-31"])
            ->groupBy('c.id', 'c.name')
            ->select('c.id', 'c.name')
            ->selectRaw('SUM(i.total) as revenue')
            ->selectRaw('RANK() OVER (ORDER BY SUM(i.total) DESC) as revenue_rank')
            ->get();
    }

    public function monthlyTotals(int $tenantId, int $year): Collection
    {
        return DB::table('invoices')
            ->where('tenant_id', $tenantId)
            ->whereBetween('issued_at', ["{$year}-01-01", "{$year}-12-31"])
            ->selectRaw("DATE_FORMAT(issued_at, '%Y-%m') as month")
            ->selectRaw('COUNT(*) as invoices')
            ->selectRaw("COALESCE(SUM(CASE WHEN status = 'paid' THEN total END), 0) as collected")
            ->selectRaw("COALESCE(SUM(CASE WHEN status = 'open' THEN total END), 0) as outstanding")
            ->groupBy('month')
            ->orderBy('month')
            ->get();
    }
}
```

The `SUM(CASE WHEN ...)` pattern (conditional aggregation) computes several filtered totals in a single table pass — the difference between one query and four on a 10M-row invoices table.

## Interview Questions

1. **WHERE vs HAVING?** WHERE filters rows before grouping and can use indexes; HAVING filters groups after aggregation and is the only place aggregate conditions may live.
2. **Why does `SELECT name ... GROUP BY department_id` fail?** `name` is neither grouped nor aggregated, so its value per bucket is ambiguous; `ONLY_FULL_GROUP_BY` (and Postgres always) rejects it.
3. **`COUNT(*)` vs `COUNT(col)` vs `COUNT(DISTINCT col)`?** Rows in the group; non-NULL values of `col`; unique non-NULL values. After a LEFT join, `COUNT(right.id)` is what makes empty groups report 0.
4. **UNION vs UNION ALL — default choice and why?** UNION ALL: it just concatenates. UNION adds a de-duplication pass (sort/hash of the full combined set) that is usually unnecessary and always expensive.
5. **ROW_NUMBER vs RANK vs DENSE_RANK?** 1,2,3 with arbitrary tie order; ties share a number then skip (1,1,3); ties share without gaps (1,1,2). Use ROW_NUMBER for top-1-per-group, RANK for leaderboards.
6. **How do you get "latest row per group" efficiently?** Window: `ROW_NUMBER() OVER (PARTITION BY key ORDER BY ts DESC)` wrapped in a derived table with `rn = 1`; or a `MAX(ts)` grouped subquery joined back. Index `(key, ts)` either way.
7. **Why can't you filter a window function in WHERE?** Windows are evaluated after WHERE in the logical pipeline; the value does not exist yet. Wrap the query (`fromSub`/CTE) and filter the outer layer.
8. **What is conditional aggregation and when is it a win?** `SUM(CASE WHEN cond THEN col END)` computes multiple filtered totals in one scan — replaces N near-identical queries on large fact tables.

## Laravel Documentation References

- https://laravel.com/docs/12.x/queries#aggregates — count, sum, avg, min, max, exists
- https://laravel.com/docs/12.x/queries#grouping — groupBy, having, havingRaw, havingBetween
- https://laravel.com/docs/12.x/queries#unions — union, unionAll
- https://laravel.com/docs/12.x/queries#raw-expressions — selectRaw for window functions
- https://laravel.com/docs/12.x/eloquent-relationships#aggregating-related-models — withCount, withSum

## Additional Resources

- Book: *SQL for Data Analysis* — Cathy Tanimura (O'Reilly), window-function chapters
- Article: MySQL 8.4 Reference — "Window Functions"; PostgreSQL docs — "Window Functions" tutorial
- Article: "Conditional aggregates" — Modern SQL (modern-sql.com/feature/filter)
- Video: Laracasts — "Eloquent Performance Patterns": dynamic relationships via subqueries
- Package: `staudenmeir/laravel-cte` when windowed queries outgrow selectRaw (see Lesson 4 for CTEs)
- Tool: `spatie/laravel-query-builder` for safely exposing filter/sort on report endpoints
