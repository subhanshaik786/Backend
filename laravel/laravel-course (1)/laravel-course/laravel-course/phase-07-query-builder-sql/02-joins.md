# Phase 7 · Lesson 2 — Joins

> **Phase 7 — Query Builder & SQL** · Estimated time: **4 hours**

## Learning Objectives

- [ ] Explain what INNER, LEFT, RIGHT, and CROSS joins return, and sketch each from memory
- [ ] Write every join type in raw SQL and the Query Builder, including multi-condition joins
- [ ] Use join closures for compound `ON` clauses and `joinSub` for joining subquery results
- [ ] Model hierarchies with self-joins (employee → manager)
- [ ] Decide when a join beats an Eloquent relationship and when it does not
- [ ] Recognize and fix the two classic join bugs: row fan-out (duplicates) and ambiguous columns

## Why This Topic Exists

Relational data is normalized: an employee row stores a `department_id`, not a department name. Joins are how the database reassembles normalized data into the shape a screen or report needs — in one round trip, using indexes, before the data ever reaches PHP.

Eloquent relationships hide joins behind `with('department')`, which is fine for object graphs but wrong for reporting: eager loading runs extra queries and hydrates models you will flatten anyway. Enterprise dashboards ("headcount with department and manager name", "invoices with customer and outstanding balance") are join queries. Engineers who cannot write joins end up looping over collections in PHP, doing in application memory — slowly, and without indexes — what the database does natively.

## Theory

### 1. The Four Join Types at a Glance

Two tables used throughout: `employees (id, name, department_id, manager_id)` and `departments (id, name)`. Some employees have `department_id = NULL`; one department has no employees.

```
INNER JOIN — only matching pairs        LEFT JOIN — all left + matches
   employees   departments                 employees   departments
  ┌────────┐  ┌────────┐                 ┌████████┐  ┌────────┐
  │    ┌───┼──┼───┐    │                 │████┌───┼──┼───┐    │
  │    │███│  │███│    │                 │████│███│  │███│    │
  │    └───┼──┼───┘    │                 │████└───┼──┼───┘    │
  └────────┘  └────────┘                 └████████┘  └────────┘
  unmatched rows on BOTH                 unmatched employees kept,
  sides are dropped                      department columns = NULL

RIGHT JOIN — all right + matches        CROSS JOIN — every combination
  ┌────────┐  ┌████████┐                 3 employees × 4 quarters
  │    ┌───┼──┼───┐████│                 = 12 rows (no ON clause)
  │    │███│  │███│████│                 ┌───┐   ┌───┐   ┌──────┐
  │    └───┼──┼───┘████│                 │ 3 │ × │ 4 │ = │  12  │
  └────────┘  └████████┘                 └───┘   └───┘   └──────┘
  unmatched departments kept,
  employee columns = NULL
```

Row-level view of the same idea:

```
employees                departments          INNER            LEFT
id name    dept_id       id name              Aya|Eng          Aya |Eng
1  Aya     10            10 Engineering       Ben|Fin          Ben |Fin
2  Ben     20            20 Finance                            Cruz|NULL
3  Cruz    NULL          30 Legal (empty)
```

### 2. INNER JOIN

Returns only rows with a match on both sides. Employees without a department vanish; empty departments vanish.

```sql
SELECT e.id, e.name, d.name AS department
FROM employees e
INNER JOIN departments d ON e.department_id = d.id
WHERE e.status = 'active';
```

```php
DB::table('employees as e')
    ->join('departments as d', 'e.department_id', '=', 'd.id')
    ->where('e.status', 'active')
    ->select('e.id', 'e.name', 'd.name as department')
    ->get();
```

`join()` is INNER by default. Chain more `join()` calls for multi-table queries:

```sql
SELECT e.name, d.name AS department, l.name AS location
FROM employees e
JOIN departments d ON e.department_id = d.id
JOIN locations   l ON d.location_id   = l.id;
```

```php
DB::table('employees as e')
    ->join('departments as d', 'e.department_id', '=', 'd.id')
    ->join('locations as l', 'd.location_id', '=', 'l.id')
    ->select('e.name', 'd.name as department', 'l.name as location')
    ->get();
```

### 3. LEFT JOIN (LEFT OUTER JOIN)

Keeps every left-table row; right-side columns become `NULL` when unmatched. The join for "show all X, with Y if present".

```sql
-- Every employee, with department name when assigned
SELECT e.name, d.name AS department
FROM employees e
LEFT JOIN departments d ON e.department_id = d.id;

-- Anti-join: employees with NO department (the NULL check is the trick)
SELECT e.name
FROM employees e
LEFT JOIN departments d ON e.department_id = d.id
WHERE d.id IS NULL;
```

```php
DB::table('employees as e')
    ->leftJoin('departments as d', 'e.department_id', '=', 'd.id')
    ->select('e.name', 'd.name as department')
    ->get();

DB::table('employees as e')
    ->leftJoin('departments as d', 'e.department_id', '=', 'd.id')
    ->whereNull('d.id')
    ->select('e.name')
    ->get();
```

**Pitfall:** filtering the right table in `WHERE` silently converts a LEFT join back into an INNER join, because `NULL` rows fail the condition. Put right-table filters in the `ON` clause instead:

```sql
-- ❌ Drops employees with no 2026 review — behaves like INNER JOIN
SELECT e.name, r.score FROM employees e
LEFT JOIN reviews r ON r.employee_id = e.id
WHERE r.year = 2026;

-- ✅ Keeps all employees; only the joined review is restricted
SELECT e.name, r.score FROM employees e
LEFT JOIN reviews r ON r.employee_id = e.id AND r.year = 2026;
```

```php
DB::table('employees as e')
    ->leftJoin('reviews as r', function ($join) {
        $join->on('r.employee_id', '=', 'e.id')
             ->where('r.year', 2026);        // compiled into the ON clause
    })
    ->select('e.name', 'r.score')
    ->get();
```

### 4. RIGHT JOIN and CROSS JOIN

RIGHT JOIN is a mirrored LEFT JOIN — all right-table rows survive. Most teams rewrite it as a LEFT join with the tables swapped for readability; Postgres and MySQL support both.

```sql
-- All departments, even empty ones, with any employees they have
SELECT d.name AS department, e.name AS employee
FROM employees e
RIGHT JOIN departments d ON e.department_id = d.id;
```

```php
DB::table('employees as e')
    ->rightJoin('departments as d', 'e.department_id', '=', 'd.id')
    ->select('d.name as department', 'e.name as employee')
    ->get();
```

CROSS JOIN produces the Cartesian product — every row of A paired with every row of B. Legitimate for generating grids (every employee × every payroll period); catastrophic when it happens by accident via a missing `ON` condition.

```sql
-- Scaffold one attendance-summary slot per employee per period
SELECT e.id AS employee_id, p.id AS period_id
FROM employees e
CROSS JOIN payroll_periods p
WHERE p.year = 2026;
```

```php
DB::table('employees as e')
    ->crossJoin('payroll_periods as p')
    ->where('p.year', 2026)
    ->select('e.id as employee_id', 'p.id as period_id')
    ->get();
```

### 5. Advanced Join Clauses — Closures and joinSub

Compound `ON` conditions use a closure receiving a `JoinClause`:

```sql
SELECT a.employee_id, a.check_in, s.starts_at
FROM attendances a
JOIN shifts s
  ON s.employee_id = a.employee_id
 AND s.work_date   = a.work_date
 AND s.status      = 'published';
```

```php
DB::table('attendances as a')
    ->join('shifts as s', function ($join) {
        $join->on('s.employee_id', '=', 'a.employee_id')
             ->on('s.work_date', '=', 'a.work_date')
             ->where('s.status', 'published');
    })
    ->select('a.employee_id', 'a.check_in', 's.starts_at')
    ->get();
```

`joinSub` joins against a derived table — the standard way to attach an aggregate without fanning out rows:

```sql
-- Each employee with their latest attendance timestamp
SELECT e.id, e.name, la.last_seen
FROM employees e
JOIN (
    SELECT employee_id, MAX(check_in) AS last_seen
    FROM attendances
    GROUP BY employee_id
) la ON la.employee_id = e.id;
```

```php
$latest = DB::table('attendances')
    ->select('employee_id', DB::raw('MAX(check_in) as last_seen'))
    ->groupBy('employee_id');

DB::table('employees as e')
    ->joinSub($latest, 'la', 'la.employee_id', '=', 'e.id')
    ->select('e.id', 'e.name', 'la.last_seen')
    ->get();
```

`leftJoinSub` and `crossJoinSub` exist for the other variants. `joinLateral` / `leftJoinLateral` (Laravel 10+, MySQL 8.0.14+/Postgres) let the subquery reference outer columns — ideal for "top N per group".

### 6. Self-Joins — Employee → Manager

A self-join aliases the same table twice. The manager hierarchy is the canonical case:

```sql
SELECT e.name AS employee, m.name AS manager
FROM employees e
LEFT JOIN employees m ON e.manager_id = m.id;   -- LEFT: CEO has no manager
```

```php
DB::table('employees as e')
    ->leftJoin('employees as m', 'e.manager_id', '=', 'm.id')
    ->select('e.name as employee', 'm.name as manager')
    ->get();
```

Both aliases are mandatory — without them every column reference is ambiguous. Self-joins also solve "find duplicates" (join a table to itself on the duplicated column with `a.id < b.id`) and same-table comparisons ("employees earning more than their manager"):

```sql
SELECT e.name, e.base_salary, m.base_salary AS manager_salary
FROM employees e
JOIN employees m ON e.manager_id = m.id
WHERE e.base_salary > m.base_salary;
```

```php
DB::table('employees as e')
    ->join('employees as m', 'e.manager_id', '=', 'm.id')
    ->whereColumn('e.base_salary', '>', 'm.base_salary')
    ->select('e.name', 'e.base_salary', 'm.base_salary as manager_salary')
    ->get();
```

One level per join: a 3-level chain needs three aliases. For unbounded depth, use recursive CTEs (Lesson 4) — not joins.

### 7. Joins vs Eloquent Relationships

```
Need model objects & their behavior?        Need flat rows for a screen/report?
┌──────────────────────────────┐            ┌──────────────────────────────┐
│ Employee::with('department') │            │ DB::table('employees')       │
│ 2 queries, full models,      │            │   ->join('departments',...)  │
│ casts/accessors/policies     │            │ 1 query, exact columns,      │
│ work, no column collisions   │            │ sortable/filterable on both  │
└──────────────────────────────┘            │ tables' columns              │
                                            └──────────────────────────────┘
```

**Joins win when:** you must filter or sort by a related column (`ORDER BY departments.name` across a paginated grid); you aggregate across tables; you export/report flat rows; you want one round trip.
**Relationships win when:** you render nested structures (employee card with department object); you need model features; the related data is reused by policies/resources; you want to avoid column-name collisions entirely.
**Hybrid:** Eloquent queries accept joins too — `Employee::query()->join(...)` — useful for relation-based sorting while still hydrating `Employee` models. Then `select('employees.*')` is essential (see pitfalls).

### 8. Join Pitfalls

**Row fan-out (duplicates).** Joining a one-to-many multiplies left rows by match count. An employee with 3 skills appears 3 times; `SUM(salary)` then triple-counts.

```sql
-- ❌ Salary total is inflated by the skills join
SELECT SUM(e.base_salary) FROM employees e JOIN skills s ON s.employee_id = e.id;

-- ✅ Aggregate the many-side first, then join
SELECT SUM(e.base_salary)
FROM employees e
JOIN (SELECT DISTINCT employee_id FROM skills) s ON s.employee_id = e.id;
```

```php
$skilled = DB::table('skills')->select('employee_id')->distinct();

DB::table('employees as e')
    ->joinSub($skilled, 's', 's.employee_id', '=', 'e.id')
    ->sum('e.base_salary');
```

Reaching for `DISTINCT` on the final output is usually a bandage over fan-out — fix the join shape instead.

**Ambiguous columns.** Both tables have `id`, `name`, `created_at`. `SELECT *` after a join lets one table's column silently overwrite the other's in the result object; an unqualified `WHERE name = ?` throws `Column 'name' in where clause is ambiguous`.

```php
// ❌ d.name overwrites e.name in the stdClass result; where('id', ...) is ambiguous
DB::table('employees as e')->join('departments as d', 'e.department_id', '=', 'd.id')
    ->where('id', 5)->get();

// ✅ Qualify everything, alias collisions
DB::table('employees as e')->join('departments as d', 'e.department_id', '=', 'd.id')
    ->where('e.id', 5)
    ->select('e.id', 'e.name', 'd.name as department_name')
    ->get();
```

When mixing joins into Eloquent, always add `->select('employees.*')` so the joined table's `id` cannot clobber the model's primary key — a bug that corrupts `save()` calls into updating the wrong table's row id.

## Real-World Use Cases

| Scenario | Join shape |
|---|---|
| HRMS org chart page: employee, department, manager name in one grid | `employees ⋈ departments` + self LEFT join for manager |
| ERP invoice list sortable by customer name | `invoices ⋈ customers`, `ORDER BY customers.name` — impossible to paginate correctly with lazy loading |
| CRM: leads never contacted | LEFT join to `activities` + `WHERE activities.id IS NULL` (anti-join) |
| SaaS billing: each tenant with latest subscription row | `joinSub` on a grouped MAX, or `joinLateral` for top-1-per-group |
| Payroll matrix: every employee × every period scaffold | CROSS join `employees × payroll_periods` before filling actuals |
| Compliance: employees paid more than their manager | Self join on `manager_id` + `whereColumn` |

## Best Practices

| Practice | Reason |
|---|---|
| Alias every table (`employees as e`) and qualify every column | Eliminates ambiguity errors and makes SQL reviewable |
| Never `SELECT *` across a join | Colliding `id`/`name`/`created_at` columns silently overwrite each other |
| Default to LEFT join when the right side is optional; INNER only when absence should exclude the row | Encodes business meaning in the join type |
| Put right-table filters in the `ON` clause for LEFT joins | `WHERE` on the right table cancels the outer join |
| Join on indexed columns (FKs should always be indexed) | Un-indexed join keys force full scans per row on the probe side |
| Aggregate the many-side in a `joinSub` before joining | Prevents fan-out from corrupting SUM/COUNT |
| Rewrite RIGHT joins as LEFT joins | One mental model for the whole team |
| In Eloquent + join hybrids, always `select('employees.*')` | Protects the model's primary key from being clobbered |

## Common Mistakes

**WHERE on the right table of a LEFT join:**

```php
// ❌ Employees without a 2026 review disappear — outer join cancelled
DB::table('employees as e')
    ->leftJoin('reviews as r', 'r.employee_id', '=', 'e.id')
    ->where('r.year', 2026)
    ->get();

// ✅ Condition belongs in the ON clause
DB::table('employees as e')
    ->leftJoin('reviews as r', fn ($j) => $j->on('r.employee_id', '=', 'e.id')->where('r.year', 2026))
    ->get();
```

**Aggregating over a fanned-out join:**

```php
// ❌ Each invoice counted once per line item
DB::table('invoices as i')
    ->join('invoice_lines as l', 'l.invoice_id', '=', 'i.id')
    ->sum('i.total');

// ✅ Aggregate lines separately, then join
$lines = DB::table('invoice_lines')
    ->select('invoice_id', DB::raw('SUM(amount) as line_total'))
    ->groupBy('invoice_id');
DB::table('invoices as i')
    ->joinSub($lines, 'l', 'l.invoice_id', '=', 'i.id')
    ->sum('i.total');
```

**SELECT * with colliding columns:**

```php
// ❌ $row->id is the DEPARTMENT id (last table wins), $row->name is the department name
DB::table('employees as e')->join('departments as d', 'e.department_id', '=', 'd.id')->get();

// ✅ Explicit, aliased columns
DB::table('employees as e')->join('departments as d', 'e.department_id', '=', 'd.id')
    ->select('e.id', 'e.name as employee_name', 'd.name as department_name')->get();
```

**Simulating a join with a loop:**

```php
// ❌ N+1 in disguise, no index support, all in PHP memory
$employees = DB::table('employees')->get();
foreach ($employees as $e) {
    $e->department = DB::table('departments')->find($e->department_id);
}

// ✅ One statement
DB::table('employees as e')
    ->leftJoin('departments as d', 'e.department_id', '=', 'd.id')
    ->select('e.*', 'd.name as department_name')
    ->get();
```

**Self-join without distinct aliases:**

```php
// ❌ Throws "Not unique table/alias: employees"
DB::table('employees')->join('employees', 'employees.manager_id', '=', 'employees.id');

// ✅ Two aliases
DB::table('employees as e')->leftJoin('employees as m', 'e.manager_id', '=', 'm.id');
```

## Performance Considerations

- **Index both sides of every join key.** FK columns (`department_id`, `manager_id`, `invoice_id`) need indexes; the referenced primary keys already have them. A missing FK index turns a nested-loop join into repeated full scans.
- **Join order is the optimizer's decision, filter selectivity is yours.** The engine picks the driving table; your job is giving it selective, indexed predicates (`WHERE e.status = 'active'`) so fewer rows enter the join.
- **Fan-out multiplies work downstream.** A 10k-row result fanned to 300k by two one-to-many joins costs sorting, network transfer, and PHP memory — pre-aggregate with `joinSub`.
- **CROSS joins scale multiplicatively.** 10k employees x 26 pay periods = 260k rows; generate and insert in chunks, never `get()` the whole product.
- **Covering the join with a composite index** (e.g. `(employee_id, work_date, status)` on `shifts`) can serve compound ON clauses entirely from the index.
- Verify with `EXPLAIN`: look for `type: ref/eq_ref` on joined tables; `type: ALL` on a big joined table means a missing index (full treatment in Lesson 5).

## Security Considerations

- Join conditions built from user input are identifier injection risks — never interpolate table or column names from requests into `join()`; allowlist them exactly as with `orderBy`.
- Multi-tenant joins must scope **every** table: `->where('e.tenant_id', $t)->where('d.tenant_id', $t)` (or include `tenant_id` in the ON clause). Scoping only one side lets a crafted FK read another tenant's rows.
- LEFT-join anti-patterns can leak data through NULL handling: an "unmatched" row in a permission join must be treated as *denied*, not rendered with blank permissions.
- When exposing joined results through an API, alias and whitelist output columns explicitly — `SELECT *` across joins can leak columns (salary, cost price) added to either table later.

## Hands-On Exercises

1. **Join-type drill.** Given `employees` and `departments` seeders (include a department-less employee and an empty department), write the four join types in raw SQL and Query Builder, and record the row counts each returns. Explain every difference.
2. **Anti-join report.** List all CRM `contacts` with no row in `activities` in the last 90 days — once with `LEFT JOIN ... IS NULL`, once with `whereNotExists`. Compare `EXPLAIN` output.
3. **Compound ON clause.** Join `attendances` to published `shifts` on `(employee_id, work_date)` and flag late check-ins (`check_in > starts_at + 15 min`) using `whereColumn` and a raw interval expression.
4. **joinSub aggregate.** Produce "each department: name, headcount, average salary" without fan-out, using a grouped subquery joined to `departments` — empty departments must appear with zeros (`leftJoinSub` + `COALESCE`).
5. **Three-level self-join.** Output employee, manager, and manager's manager names for the whole company in one query, NULL-safe at each level. Then write one paragraph on why joins cannot handle *unbounded* depth and what you would use instead.

## Mini Project

**Build: Department Roster & Coverage Report**

One endpoint powering an HR ops screen: for every department (even empty ones) show headcount, department head name, employees missing a shift assignment for next week, and the department's latest hire.

Requirements:

- [ ] Single Query Builder statement per widget — no PHP-side joins or loops over queries
- [ ] `rightJoin` or reversed `leftJoin` so empty departments appear with zero counts
- [ ] Self-join to resolve each department head's name from `departments.head_employee_id`
- [ ] `leftJoinSub` for "latest hire per department" (MAX(hired_at) subquery)
- [ ] Anti-join for employees with no `shift_assignments` row in the target week
- [ ] All columns explicitly selected and aliased; zero ambiguous references
- [ ] Feature test asserting the empty department shows up with headcount 0

## Enterprise Project Example

ERP module: **accounts-receivable aging grid** — every open invoice with customer, outstanding balance, and days overdue; sortable by any column; invoices with no payments included.

```sql
SELECT i.id, i.number, c.name AS customer,
       i.total - COALESCE(p.paid, 0) AS balance,
       DATEDIFF(CURDATE(), i.due_date) AS days_overdue
FROM invoices i
JOIN customers c ON c.id = i.customer_id AND c.tenant_id = i.tenant_id
LEFT JOIN (
    SELECT invoice_id, SUM(amount) AS paid
    FROM payments GROUP BY invoice_id
) p ON p.invoice_id = i.id
WHERE i.tenant_id = ? AND i.status = 'open' AND i.due_date < CURDATE()
ORDER BY days_overdue DESC, i.id;
```

```php
$payments = DB::table('payments')
    ->select('invoice_id', DB::raw('SUM(amount) as paid'))
    ->groupBy('invoice_id');

$aging = DB::table('invoices as i')
    ->join('customers as c', function ($j) {
        $j->on('c.id', '=', 'i.customer_id')
          ->on('c.tenant_id', '=', 'i.tenant_id');   // tenant-safe join
    })
    ->leftJoinSub($payments, 'p', 'p.invoice_id', '=', 'i.id')
    ->where('i.tenant_id', $tenantId)
    ->where('i.status', 'open')
    ->whereDate('i.due_date', '<', today())
    ->select('i.id', 'i.number', 'c.name as customer',
        DB::raw('i.total - COALESCE(p.paid, 0) as balance'),
        DB::raw('DATEDIFF(CURDATE(), i.due_date) as days_overdue'))
    ->orderByDesc('days_overdue')->orderBy('i.id')
    ->paginate(50);
```

The payments pre-aggregation is the load-bearing decision: joining `payments` directly would fan out multi-payment invoices and corrupt the balance.

## Interview Questions

1. **INNER vs LEFT join in one sentence each?** INNER keeps only matched pairs; LEFT keeps every left row and NULL-fills the right side when unmatched.
2. **Why does a WHERE condition on the right table break a LEFT join?** NULL-extended rows fail the WHERE comparison (NULL = x is not true), so unmatched left rows are filtered out — equivalent to an INNER join. Move the condition into ON.
3. **What is row fan-out and how do you aggregate safely?** One-to-many joins duplicate the one-side row per match, inflating SUM/COUNT. Pre-aggregate the many-side in a derived table (`joinSub`) and join one row per key.
4. **How do you write an anti-join, and which form is usually better?** `LEFT JOIN ... WHERE right.id IS NULL` or `WHERE NOT EXISTS (...)`. Modern optimizers treat them similarly; `NOT EXISTS` states intent and is NULL-safe, unlike `NOT IN` with nullable subquery columns.
5. **When do you join inside an Eloquent query, and what must you remember?** Sorting/filtering by related columns on paginated model lists. Always `select('base_table.*')` so joined columns cannot overwrite the model's attributes, especially `id`.
6. **What is a self-join? Give two use cases.** A table joined to an aliased copy of itself: resolving `manager_id` to a manager name; finding duplicate rows via `a.col = b.col AND a.id < b.id`.
7. **When is a CROSS join correct?** Generating a complete grid — every employee x every payroll period, every product x every warehouse — before filling in actuals.
8. **`joinSub` vs a JOIN LATERAL — difference?** `joinSub` joins one fixed derived table; a lateral join re-evaluates the subquery per outer row and may reference outer columns — the tool for "top N per group".

## Laravel Documentation References

- https://laravel.com/docs/12.x/queries#joins — join, leftJoin, rightJoin, crossJoin, advanced clauses
- https://laravel.com/docs/12.x/queries#subquery-joins — joinSub, leftJoinSub, lateral joins
- https://laravel.com/docs/12.x/queries#selects — explicit selects and aliases
- https://laravel.com/docs/12.x/eloquent-relationships — the relationship alternative to joins

## Additional Resources

- Book: *SQL Antipatterns, Volume 1* — Bill Karwin (chapters on naive trees and ambiguous groups)
- Article: "A Visual Explanation of SQL Joins" — Jeff Atwood (codinghorror.com)
- Article: "Ordering database queries by relationship columns" — Jonathan Reinink (reinink.ca)
- Video: Laracasts — "Eloquent Performance Patterns" (joins vs subqueries episodes)
- Docs: MySQL 8.4 Reference — "JOIN Clause"; PostgreSQL — "Queries: Joined Tables"
- Package: `staudenmeir/laravel-adjacency-list` for recursive hierarchies beyond fixed-depth self-joins
