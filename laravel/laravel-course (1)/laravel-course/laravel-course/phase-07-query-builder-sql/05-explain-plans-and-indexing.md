# Phase 7 · Lesson 5 — EXPLAIN Plans & Indexing

> **Phase 7 — Query Builder & SQL** · Estimated time: **5 hours**

## Learning Objectives

- [ ] Describe how a database executes a query: parse → optimize → choose access paths → execute
- [ ] Run and read `EXPLAIN` (MySQL) and `EXPLAIN ANALYZE` (MySQL 8 / Postgres) on real queries
- [ ] Distinguish full table scan, index scan, index lookup, and index-only (covering) access
- [ ] Choose index types deliberately: B-tree, composite, covering, fulltext
- [ ] Order composite index columns correctly and reason about cardinality/selectivity
- [ ] Predict when an index will be ignored — functions on columns, leading wildcards, low selectivity, type mismatches
- [ ] Design an indexing strategy for a multi-million-row HRMS attendance table and prove it with plans

## Why This Topic Exists

Every query you have written in this phase compiles to a *plan*: a concrete sequence of table reads, index probes, sorts, and joins the engine chooses at runtime. Two logically identical queries can differ by four orders of magnitude in cost purely because of which plan the optimizer could pick — and the optimizer's options are limited by the indexes you did or did not create.

Most production database incidents in Laravel apps are not exotic: they are a missing index on a foreign key, a `WHERE DATE(created_at)` that silently disabled an index, or a report that full-scans a 40M-row table at 9 a.m. when every manager opens the dashboard. `EXPLAIN` is the only tool that shows you the plan *before* the incident. This lesson makes plan-reading a routine habit, not a post-outage skill.

## Theory

### 1. How a Database Executes a Query

```
SQL text
   │  parse & validate
   ▼
Logical plan            "filter employees by status, join departments"
   │  optimizer: estimates row counts using STATISTICS,
   │  enumerates access paths (scan vs each candidate index),
   │  picks the cheapest estimated plan
   ▼
Physical plan           "index lookup on idx_status, nested-loop join via PK"
   │  execute
   ▼
Rows ──▶ sort/aggregate if needed ──▶ client
```

Two consequences drive everything else:

1. **The optimizer works from statistics, not truth.** Row-count estimates come from sampled statistics (histograms, index dives). Stale or skewed stats → wrong plan. (`ANALYZE TABLE` on MySQL, `ANALYZE` on Postgres refresh them.)
2. **The optimizer can only choose among the access paths that exist.** No index on `checked_in_at` means no index path — the best possible plan is still a full scan.

Access paths, cheapest-to-serve first for selective predicates:

```
Index-only (covering)   read INDEX only — query satisfied without touching the table
Index lookup            probe index, then fetch matching table rows (MySQL: ref/range)
Index scan              walk the whole index in order (often for ORDER BY)
Full table scan         read every row (fine for tiny tables & very unselective filters)
```

### 2. EXPLAIN in MySQL

```sql
EXPLAIN SELECT e.id, e.name
FROM employees e
WHERE e.status = 'active' AND e.department_id = 4;
```

```
+----+-------------+-------+------+----------------------+----------------------+---------+-------+------+----------+-------------+
| id | select_type | table | type | possible_keys        | key                  | key_len | ref   | rows | filtered | Extra       |
+----+-------------+-------+------+----------------------+----------------------+---------+-------+------+----------+-------------+
|  1 | SIMPLE      | e     | ref  | idx_dept_status      | idx_dept_status      | 9       | const |  312 |   100.00 | Using index |
+----+-------------+-------+------+----------------------+----------------------+---------+-------+------+----------+-------------+
```

The columns that matter daily:

| Column | Meaning | What you want |
|---|---|---|
| `type` | Access method: `const` > `eq_ref` > `ref` > `range` > `index` > `ALL` | `ref`/`range` on filters; `eq_ref` on joins; never `ALL` on big tables |
| `key` / `possible_keys` | Index chosen / candidates | Your intended index in `key` |
| `rows` | Estimated rows examined | Close to rows actually needed |
| `filtered` | % of examined rows surviving remaining filters | High — low means the index isn't selective for this query |
| `Extra` | `Using index` (covering!), `Using where`, `Using filesort`, `Using temporary` | `Using index`; treat `filesort`/`temporary` on big sets as warnings |

`EXPLAIN ANALYZE` (MySQL 8.0.18+) **executes** the query and prints the real tree with actual timings and row counts:

```
-> Index lookup on e using idx_dept_status (department_id=4, status='active')
   (cost=112 rows=312) (actual time=0.041..1.2 rows=298 loops=1)
```

Compare `rows=` (estimate) against `actual ... rows=` — a large gap means stale statistics or a skewed distribution, and explains bad plan choices.

In Laravel, get the plan for any builder query without hand-assembling SQL:

```php
$query = DB::table('employees')->where('status', 'active')->where('department_id', 4);
$plan = DB::select('EXPLAIN ' . $query->toSql(), $query->getBindings());
// Eloquent/Builder also ship a helper that does exactly this:
$query->explain()->dd();
```

### 3. EXPLAIN in Postgres

```sql
EXPLAIN ANALYZE
SELECT e.id, e.name FROM employees e
WHERE e.status = 'active' AND e.department_id = 4;
```

```
Index Scan using idx_dept_status on employees e
  (cost=0.43..118.20 rows=310 width=40)
  (actual time=0.055..0.910 rows=298 loops=1)
  Index Cond: ((department_id = 4) AND (status = 'active'::text))
Planning Time: 0.180 ms
Execution Time: 0.960 ms
```

Reading Postgres plans:

- **Node types:** `Seq Scan` (full scan), `Index Scan` (index + table fetch), `Index Only Scan` (covering — wants a recent `VACUUM` for the visibility map), `Bitmap Index/Heap Scan` (mid-selectivity: gather matching pages, then read them in physical order).
- **`cost=0.43..118.20`** — startup cost .. total cost, in arbitrary planner units; comparisons between plans matter, absolute numbers do not.
- **`rows` vs `actual rows`** — the estimate-vs-reality gap, same diagnostic as MySQL.
- **`loops=`** — a nested inner node executed N times; multiply `actual time × loops` for true cost.
- Plain `EXPLAIN` estimates without executing; `EXPLAIN ANALYZE` executes — **wrap ANALYZE of writes in a transaction you roll back**: `BEGIN; EXPLAIN ANALYZE UPDATE ...; ROLLBACK;`.

### 4. Index Types

**B-tree** — the default everywhere. A sorted tree over the key; supports `=`, ranges, prefix `LIKE 'abc%'`, and `ORDER BY` along its sort order.

```
                    [ M ]
                  /       \
           [ D, H ]        [ R, W ]
          /   |    \      /    |   \
   leaf pages, sorted, doubly linked ──▶ range scans walk siblings
```

**Composite (multi-column)** — one B-tree sorted by `(col1, col2, col3)`. The **leftmost-prefix rule**: usable for filters on `(col1)`, `(col1, col2)`, `(col1, col2, col3)` — but not `(col2)` alone. A range predicate on a column stops index usage for the columns after it.

**Covering** — any index containing *every* column the query touches; the table is never read (`Using index` / `Index Only Scan`). Postgres can append non-key payload columns with `INCLUDE`.

**Fulltext** — inverted word index for natural-language search (`MATCH ... AGAINST` on MySQL, `tsvector/GIN` on Postgres); the correct answer when you are tempted by `LIKE '%term%'`.

```php
// Laravel 12 migration
Schema::table('attendances', function (Blueprint $table) {
    $table->index(['employee_id', 'work_date'], 'idx_att_emp_date');   // composite
    $table->unique(['employee_id', 'work_date'], 'uq_att_emp_date');   // unique
    $table->fullText(['notes'], 'ft_att_notes');                       // fulltext
});
DB::table('attendances')->whereFullText('notes', 'medical leave')->get();
```

### 5. Column Order in Composite Indexes

Rule of thumb: **equality columns first, then the range or sort column** — and among equality columns, order by how the queries group, not by cardinality folklore.

```sql
-- Query: WHERE employee_id = ? AND work_date BETWEEN ? AND ?
-- ✅ (employee_id, work_date): jump to the employee, walk the date range
-- ❌ (work_date, employee_id): every employee's rows in the date range are scanned,
--    then filtered — range first "uses up" the index
```

```
(employee_id, work_date)            (work_date, employee_id)
 emp 7 ├ 2026-06-01 ◀ start          06-01 ├ emp 3
       ├ 2026-06-02   contiguous            ├ emp 7 ◀ scattered matches
       ├ ...          walk           06-02 ├ emp 1
       └ 2026-06-30 ◀ stop                  ├ emp 7 ◀
```

A composite `(a, b)` also serves `ORDER BY a, b` and — after an equality on `a` — `ORDER BY b`, eliminating filesorts. One well-ordered composite index frequently replaces two single-column ones; the reverse is not true.

### 6. Cardinality, Selectivity, and When Indexes Are Ignored

**Cardinality** = distinct values in the column. **Selectivity** = fraction of rows a predicate keeps. Indexes pay off when predicates are selective (roughly < 5–20% of rows, engine-dependent); below that, scanning wins because index lookups cost a random table fetch per row.

The four classic ways to write a query that *cannot* use your index:

```sql
-- 1. Function wrapping the column (the index stores raw values, not results)
WHERE DATE(checked_in_at) = '2026-07-01'          -- ❌
WHERE checked_in_at >= '2026-07-01' AND checked_in_at < '2026-07-02'   -- ✅

-- 2. Leading wildcard (B-tree is sorted left-to-right)
WHERE last_name LIKE '%son'                        -- ❌ full scan
WHERE last_name LIKE 'Sha%'                        -- ✅ range on prefix

-- 3. Low selectivity (optimizer chooses the scan on purpose)
WHERE is_active = 1                                -- 95% of rows → scan is cheaper

-- 4. Type mismatch / implicit cast
WHERE employee_code = 12345                        -- column is VARCHAR → cast disables index
WHERE employee_code = '12345'                      -- ✅
```

Fixes when you truly must filter on an expression: generated/computed columns with an index, or a functional index (`ALTER TABLE ... ADD INDEX ((MONTH(work_date)))` on MySQL 8, `CREATE INDEX ... ON t (lower(email))` on Postgres — Laravel: `$table->rawIndex('(lower(email))', 'idx_email_lower')`).

### 7. Indexing Strategy: an HRMS Attendance Table at Scale

```sql
CREATE TABLE attendances (
    id            BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    tenant_id     BIGINT UNSIGNED NOT NULL,
    employee_id   BIGINT UNSIGNED NOT NULL,
    work_date     DATE            NOT NULL,
    checked_in_at DATETIME        NULL,
    checked_out_at DATETIME       NULL,
    minutes_late  SMALLINT        NOT NULL DEFAULT 0,
    source        VARCHAR(20)     NOT NULL,          -- biometric / mobile / manual
    created_at    TIMESTAMP NULL, updated_at TIMESTAMP NULL
);
-- 10 000 employees × ~250 workdays × 4 years  ≈ 10M rows and growing daily
```

The actual query workload decides the indexes — list it first:

| # | Query | Shape |
|---|---|---|
| Q1 | One employee's month view | `tenant_id = ? AND employee_id = ? AND work_date BETWEEN ? AND ?` |
| Q2 | Daily roster: who is in today | `tenant_id = ? AND work_date = ?` |
| Q3 | Late-arrival report per month | `tenant_id = ? AND work_date BETWEEN ? AND ? AND minutes_late > 15` |
| Q4 | Punch dedupe on ingest | `UNIQUE (employee_id, work_date)` semantics |
| Q5 | Payroll export, keyset-paged | `tenant_id = ? AND work_date BETWEEN ? AND ? ORDER BY id` |

Resulting index set:

```php
Schema::table('attendances', function (Blueprint $table) {
    // Q4 + Q1: uniqueness doubles as the employee-month path
    $table->unique(['employee_id', 'work_date'], 'uq_att_emp_date');

    // Q2 + Q3 + Q5: tenant-scoped date access; covering columns for the report
    $table->index(['tenant_id', 'work_date', 'minutes_late'], 'idx_att_tenant_date_late');
});
```

Reasoning worth internalizing:

- **Equality → range order holds everywhere:** `tenant_id` (equality) precedes `work_date` (range); `minutes_late` rides along so Q3 becomes index-only (`Using index`).
- **No index on `checked_in_at`, `source`, or `created_at`** — nothing in the workload filters by them selectively. Every extra index taxes the 10k inserts/minute the biometric devices generate.
- **The PK is the keyset cursor** for Q5 (`WHERE id > ? LIMIT 1000`) — exports never OFFSET-scan.
- Prove each one: `EXPLAIN` Q1–Q3 before and after; expect `type: range`, your index in `key`, and `rows` dropping from millions to hundreds.

## Real-World Use Cases

| Scenario | Plan/Index lesson |
|---|---|
| HRMS dashboard timing out at 9 a.m. | `EXPLAIN` showed `type: ALL` on 12M attendance rows; composite `(tenant_id, work_date)` fixed it |
| ERP invoice search by customer name fragment | `LIKE '%acme%'` scan replaced with MySQL fulltext / Postgres GIN index |
| CRM "my open deals" slow only for the biggest team | Low selectivity of `team_id` for that team — added `(team_id, status, updated_at)` so the sort rides the index |
| SaaS per-tenant queries fast in staging, slow in prod | Staging had 1 tenant; prod's leading `tenant_id` column was missing from half the indexes |
| Nightly payroll export locking the table for an hour | OFFSET pagination at depth ~9M; switched to keyset on the PK |
| Postgres report fast after deploy, slow a week later | Autovacuum lagging → Index Only Scans degraded to heap fetches; tuned vacuum on the hot table |

## Best Practices

| Practice | Reason |
|---|---|
| Index every foreign key used in joins (`department_id`, `employee_id`, `tenant_id`) | Un-indexed FKs turn joins and cascades into scans |
| Design indexes from the query workload list, not the schema | Indexes serve queries, not tables |
| Equality columns first, then the range/sort column | Leftmost-prefix rule; ranges terminate index usability |
| Lead multi-tenant indexes with `tenant_id` | Every production query carries it; without it each tenant scans all tenants' rows |
| Aim for covering indexes on your top 3 read queries | `Using index` / Index Only Scan removes all table I/O |
| `EXPLAIN` every new query touching a table > ~100k rows — in code review, not after deploy | Plans are reviewable artifacts |
| Drop unused indexes (`sys.schema_unused_indexes`, `pg_stat_user_indexes`) | Each index slows every insert/update and bloats the buffer pool |
| Re-run `ANALYZE` after bulk loads/purges | Stale statistics produce wrong plans |

## Common Mistakes

**Wrapping an indexed column in a function:**

```php
// ❌ DATE() disables the B-tree on checked_in_at — full scan
DB::table('attendances')->whereDate('checked_in_at', '2026-07-01')->get();

// ✅ Half-open range keeps the index
DB::table('attendances')
    ->where('checked_in_at', '>=', '2026-07-01 00:00:00')
    ->where('checked_in_at', '<',  '2026-07-02 00:00:00')
    ->get();
```

**Range column first in a composite index:**

```php
// ❌ Index (work_date, employee_id) scans every employee in the range
$table->index(['work_date', 'employee_id']);

// ✅ Equality first: jump to the employee, walk their dates
$table->index(['employee_id', 'work_date']);
```

**Leading wildcard search:**

```php
// ❌ '%merc%' cannot use the B-tree — 10M-row scan per keystroke
DB::table('customers')->where('name', 'like', "%{$term}%")->get();

// ✅ Prefix search where UX allows, fulltext where it does not
DB::table('customers')->where('name', 'like', "{$term}%")->get();
DB::table('customers')->whereFullText('name', $term)->get();
```

**Redundant single-column indexes:**

```php
// ❌ (a), (b), (a,b) — the first is a strict prefix of the third; pure write tax
$table->index('tenant_id');
$table->index('work_date');
$table->index(['tenant_id', 'work_date']);

// ✅ The composite alone serves tenant_id-only AND tenant_id+work_date queries
$table->index(['tenant_id', 'work_date']);
```

**Trusting estimates instead of measuring:**

```php
// ❌ "rows=200, ship it" — estimates lie when stats are stale
// ✅ EXPLAIN ANALYZE in staging with production-scale data; compare estimated vs actual
DB::table('attendances')->where(...)->explain()->dd();
```

## Performance Considerations

- **Every index is a write amplifier.** An insert into `attendances` updates the PK plus every secondary index; five indexes ≈ six B-tree writes per punch. Budget indexes on hot write tables ruthlessly.
- **Random I/O is the hidden cost of non-covering lookups.** 200k index hits that each fetch a table row can lose to one sequential scan — this is why the optimizer ignores low-selectivity indexes, and it is right.
- **Sorts and temp tables** (`Using filesort`, `Using temporary`; Postgres `Sort`/external merge) are plan smells on large sets — an index matching the ORDER BY usually removes them.
- **The buffer pool decides real latency:** a plan is fast only if its pages are hot. Smaller covering indexes cache better; measure p95, not just plan shape.
- **MySQL index dives vs statistics:** long `IN` lists switch from index dives to stats (`eq_range_index_dive_limit`, default 200) — estimates degrade quietly.
- **Postgres Index Only Scans depend on the visibility map** — heavy-update tables need timely autovacuum or the "index only" scan silently reads the heap anyway.
- Load-test plans at production scale: optimizers change strategy with data volume, so a staging DB with 1% of the rows validates nothing.

## Security Considerations

- `EXPLAIN` output leaks schema details (index names, row estimates) — never return it in API error payloads or expose debug toolbars in production.
- Timing differences from index hits vs misses can be an oracle (user enumeration on login by email). Keep lookups on unique indexes and response times constant where enumeration matters.
- Fulltext/functional indexes on sensitive columns (`lower(email)`, salary notes) replicate that data into index pages — encrypted-at-rest requirements apply to indexes too, and unredacted `EXPLAIN ANALYZE` in logs can embed real predicate values.
- Rate-limit and allowlist any user-driven search that can force scans (leading-wildcard search boxes) — a crafted filter that full-scans a 40M-row table per request is a denial-of-service primitive.

## Hands-On Exercises

1. **Plan-reading warm-up.** Seed 1M `attendances` rows. Run `EXPLAIN` (and `EXPLAIN ANALYZE`) on `WHERE employee_id = 42` before creating any secondary index, after a single-column index, and after `(employee_id, work_date)`. Record `type`, `key`, `rows` at each step.
2. **Break your own index.** With `(employee_id, work_date)` in place, write three variants that ignore it — `DATE(work_date) = ?`, `work_date LIKE '2026%'`, and `employee_id = '42'` on a BIGINT column (MySQL still uses it — explain why; then demo the string-column version that does not). Show each plan and each fix.
3. **Composite order shootout.** Create both `(work_date, employee_id)` and `(employee_id, work_date)`; run the employee-month query with `EXPLAIN ANALYZE` forcing each (`FORCE INDEX` / dropping one). Compare `rows` examined and actual times; write the leftmost-prefix explanation in your own words.
4. **Covering index upgrade.** Take the late-arrival report and extend the index so `Extra` shows `Using index` (Postgres: `Index Only Scan`). Measure the before/after difference at 5M rows.
5. **Full workload design.** Given five ERP invoice queries (by customer, by status+due date, by month totals, keyset export, dunning scan), produce the minimal index set, justify each column order, and prove every query's plan. Then delete one "obvious" index that the others make redundant.

## Mini Project

**Build: Query Plan Audit for the Attendance Module**

A repeatable audit script + fixes, run against a 5M-row seeded `attendances` table.

Requirements:

- [ ] Artisan command `attendance:plan-audit` that runs `EXPLAIN` on the module's 6 core queries via `$query->explain()` and prints a table of `type/key/rows/Extra`
- [ ] Red flags automated: fail the command when any plan shows `ALL` or `Using filesort` above a row threshold
- [ ] Migration adding the two-index strategy from Theory §7; audit passes afterwards
- [ ] Benchmark artifact: before/after p95 latency for each query (simple loop timing is fine)
- [ ] A `docs/attendance-indexing.md` note: workload table, chosen indexes, and the plans as proof
- [ ] CI job that runs the audit against the seeded database on every PR touching the module

## Enterprise Project Example

HRMS at scale: the **monthly late-arrivals report** for one tenant across 12M rows.

```sql
-- The query the dashboard runs
SELECT employee_id, COUNT(*) AS late_days, SUM(minutes_late) AS minutes
FROM attendances
WHERE tenant_id = 9
  AND work_date >= '2026-06-01' AND work_date < '2026-07-01'
  AND minutes_late > 15
GROUP BY employee_id;

-- Plan BEFORE (no suitable index):
--   type: ALL, rows: 12,480,000, Extra: Using where; Using temporary
-- Index:
CREATE INDEX idx_att_tenant_date_late
    ON attendances (tenant_id, work_date, minutes_late, employee_id);
-- Plan AFTER:
--   type: range, key: idx_att_tenant_date_late, rows: ~41,000, Extra: Using index
```

```php
public function lateArrivals(int $tenantId, CarbonInterface $month): Collection
{
    return DB::table('attendances')
        ->where('tenant_id', $tenantId)
        ->where('work_date', '>=', $month->startOfMonth()->toDateString())
        ->where('work_date', '<',  $month->copy()->addMonth()->startOfMonth()->toDateString())
        ->where('minutes_late', '>', 15)
        ->select('employee_id')
        ->selectRaw('COUNT(*) as late_days, SUM(minutes_late) as minutes')
        ->groupBy('employee_id')
        ->get();
}
```

Why this index shape: `tenant_id` equality leads; `work_date` range second; `minutes_late` cannot be *seeked* after a range but rides in the index so filtering never touches the table; `employee_id` makes it fully covering for the GROUP BY. The half-open date range (not `whereMonth`) is what keeps the range seek possible at all. Result: 12.4M examined rows → ~41k, `Using temporary` gone, dashboard tile from ~9s to ~40ms.

## Interview Questions

1. **What does `type: ALL` mean in MySQL EXPLAIN and when is it acceptable?** Full table scan. Acceptable on small tables or when the query genuinely needs most rows; a defect on large tables with selective filters.
2. **EXPLAIN vs EXPLAIN ANALYZE?** EXPLAIN shows the *estimated* plan without running it; ANALYZE executes and reports actual times/row counts. The estimate-vs-actual gap diagnoses stale statistics. ANALYZE on writes must be wrapped in a rolled-back transaction.
3. **What is a covering index?** An index containing every column the query reads, so the engine never fetches table rows — `Using index` (MySQL) / `Index Only Scan` (Postgres, subject to the visibility map).
4. **Why does column order in a composite index matter?** The index is sorted by the leftmost column first; only leftmost prefixes are seekable, and a range predicate ends seekability for later columns. Hence equality columns first, range/sort last.
5. **Give four reasons the optimizer ignores an existing index.** Function applied to the column, leading-wildcard LIKE, predicate matching too many rows (low selectivity — the scan is genuinely cheaper), and implicit type casts on the column side.
6. **What are cardinality and selectivity?** Cardinality: distinct values in a column. Selectivity: fraction of rows a predicate returns. Indexes help selective predicates; on unselective ones random-access cost exceeds a sequential scan.
7. **Why not index every column?** Each index adds write cost to every INSERT/UPDATE/DELETE, consumes buffer-pool memory, and can mislead the optimizer. Indexes are designed from the query workload, budgeted against write volume.
8. **A query is fast in staging, slow in production. Database-level causes?** Different data volume/distribution (plans flip with scale), stale statistics, cold buffer pool, missing prod index (drifted migrations), parameter skew (one tenant is huge), or lock contention — diagnose with EXPLAIN ANALYZE on the prod replica.

## Laravel Documentation References

- https://laravel.com/docs/12.x/migrations#indexes — creating, renaming, dropping indexes
- https://laravel.com/docs/12.x/queries#debugging — dd, dump, ddRawSql on builder queries
- https://laravel.com/docs/12.x/queries#full-text-where-clauses — whereFullText
- https://laravel.com/docs/12.x/database#monitoring-cumulative-query-time — whenQueryingForLongerThan
- https://laravel.com/docs/12.x/telescope — query watcher for slow-query surfacing

## Additional Resources

- Book: *SQL Performance Explained* — Markus Winand; companion site use-the-index-luke.com (the definitive indexing text)
- Book: *High Performance MySQL, 4th ed.* — schema and indexing chapters
- Docs: MySQL 8.4 "EXPLAIN Output Format" and "Optimization and Indexes"; PostgreSQL "Using EXPLAIN" and "Indexes"
- Tool: explain.depesz.com and explain.dalibo.com — Postgres plan visualizers; MySQL Workbench Visual Explain
- Article: "Things I Wished More Developers Knew About Databases" — Jaana Dogan
- Package: `laravel/pulse` (slow-query card) and `spatie/laravel-slow-queries` style monitors for continuous plan hygiene
