# Phase 8 · Lesson 4 — Query & Application Optimization

> **Phase 8 — Performance** · Estimated time: **5 hours**

## Learning Objectives

- [ ] Cut payload and memory with `select()`, `value()`, `pluck()`, and `toBase()`
- [ ] Write index-aware queries and read `EXPLAIN` output well enough to fix them
- [ ] Eliminate queries-in-loops and cache computed aggregates
- [ ] Choose `exists()` over `count()` and know why it matters
- [ ] Pick pagination strategies for huge admin tables
- [ ] Move heavy work to queues; know what Octane and connection pooling change
- [ ] Run a repeatable profiling workflow (Telescope, Debugbar, EXPLAIN, slow query log) and apply it to a real slow-dashboard case

## Why This Topic Exists

After N+1s are fixed and caching is in place, the remaining slowness is usually death by a thousand cuts: `SELECT *` on 60-column tables, counts where an existence check would do, aggregates recomputed per request, unindexed WHEREs that scan millions of rows, and heavy work done inline in the request. None of these is dramatic alone; together they are the difference between a 4-second dashboard and a 180 ms one. This lesson is the systematic sweep: what to look for, how to measure instead of guess, and the standard fixes ranked by effort-to-impact.

## Theory

### 1. Fetch only what you need — `select()`, `value()`, `pluck()`

```php
// ❌ SELECT * on a wide table: 58 columns, JSON blobs, ~4 KB/row
$employees = Employee::where('department_id', $deptId)->get();

// ✅ the grid renders 5 columns — fetch 5 columns
$employees = Employee::where('department_id', $deptId)
    ->select(['id', 'name', 'job_title', 'email', 'hired_at'])
    ->get();
// 1,000 rows: ~4.1 MB transferred → ~180 KB · hydration ~210 ms → ~48 ms
```

Single values and key/value maps deserve even less machinery:

```php
// ❌ full model for one field
$email = Employee::find($id)->email;

// ✅ one column, no model
$email = Employee::whereKey($id)->value('email');

// ✅ id => name map for a dropdown — no models at all
$options = Department::orderBy('name')->pluck('name', 'id');
```

Caveat: `select()` that omits FK columns breaks later relation loading, and omitted attributes read as `null` — pair narrow selects with API Resources so nothing downstream expects missing fields.

### 2. `exists()` vs `count()`

```php
// ❌ counts all matching rows just to make a boolean
if (LeaveRequest::where('employee_id', $id)->where('status', 'pending')->count() > 0) { ... }

// ✅ stops at the first matching row (SELECT EXISTS(... LIMIT 1))
if (LeaveRequest::where('employee_id', $id)->where('status', 'pending')->exists()) { ... }
// On 2M-row table where employee has 40k rows: ~120 ms → ~2 ms
```

`count()` must visit every matching index entry; `exists()` short-circuits. Use `doesntExist()` for the negation. Only call `count()` when the number itself is displayed.

### 3. Index-aware query writing

The database can only use an index if your predicate lets it. The rules that matter daily:

```php
// ❌ function on the column → index on due_at unusable (full scan)
Invoice::whereRaw('DATE(due_at) = ?', [$date])->get();
// ✅ range predicate keeps the index
Invoice::whereBetween('due_at', [$date.' 00:00:00', $date.' 23:59:59'])->get();

// ❌ leading wildcard can't use the index on name
Employee::where('name', 'like', "%{$term}%")->get();
// ✅ prefix search is indexable; full substring search needs FULLTEXT or Scout/Meilisearch
Employee::where('name', 'like', "{$term}%")->get();

// Composite indexes are read left-to-right:
// index (tenant_id, status, due_at) serves:
Invoice::where('tenant_id', $t)->where('status', 'overdue')->get();               // ✅
Invoice::where('tenant_id', $t)->whereBetween('due_at', [$a, $b])->get();         // ✅ (tenant_id + range)
Invoice::where('status', 'overdue')->get();                                       // ❌ skips leading column
```

Verify with `EXPLAIN`:

```sql
EXPLAIN SELECT * FROM invoices WHERE tenant_id = 42 AND status = 'overdue' ORDER BY due_at LIMIT 25;
-- Want: type=ref/range, key=idx_tenant_status_due, rows≈small, Extra: Using index condition
-- Red flags: type=ALL (full scan), rows=2.4M, Extra: Using filesort / Using temporary
```

Index design guidelines: index FK columns and every column in hot WHERE/ORDER BY combinations; prefer one composite index matching the query shape over several single-column indexes; don't index low-selectivity booleans alone; every index taxes writes — payroll-insert-heavy tables want few, lean indexes.

### 4. Never query in a loop; cache computed aggregates

```php
// ❌ one query per department (plus one per iteration for the count)
foreach (Department::all() as $dept) {
    $stats[$dept->name] = Employee::where('department_id', $dept->id)->count();
}

// ✅ one grouped query
$stats = Employee::query()
    ->join('departments', 'departments.id', '=', 'employees.department_id')
    ->groupBy('departments.name')
    ->select('departments.name', DB::raw('COUNT(*) as headcount'))
    ->pluck('headcount', 'name');
```

For lookups inside unavoidable loops, fetch once and index in memory:

```php
$rates = TaxRate::pluck('rate', 'grade_id');           // 1 query
foreach ($payrollLines as $line) {
    $tax = $line->gross * ($rates[$line->grade_id] ?? 0);   // O(1) array access
}
```

Aggregates that many requests share (headcounts, AR totals) belong in cache (Lesson 3) or in denormalized summary columns/tables maintained by observers or scheduled jobs — recomputing a company-wide SUM per page view is the classic dashboard killer.

### 5. `toBase()` and query-builder reads for reports

Eloquent hydration (model objects, casts, events, accessors) costs real CPU and memory. Reports and exports that only read rows don't need it:

```php
// ❌ 200k Eloquent models for a CSV: ~510 MB, ~14 s
$rows = PayrollEntry::where('period_id', $p)->get();

// ✅ stdClass rows: ~180 MB, ~6 s — or combine with lazyById() for flat memory
$rows = PayrollEntry::where('period_id', $p)
    ->select(['employee_id', 'gross_cents', 'tax_cents', 'net_cents'])
    ->toBase()
    ->get();
```

`toBase()` keeps the Eloquent query-building (scopes, relations already applied) but returns plain rows. `DB::table()` goes one step lower. Rule: models for behavior, base rows for reporting.

### 6. Pagination strategies for huge admin tables

| Strategy | Jump to page N | Total count | Deep-page cost | Fit |
|---|---|---|---|---|
| `paginate()` | Yes | Yes (extra COUNT) | O(offset) — degrades | Small/filtered grids |
| `simplePaginate()` | No (next/prev) | No | O(offset) still | Mid-size lists, no count needed |
| `cursorPaginate()` | No (next/prev) | No | O(log N) — flat | Big tables, feeds, exports |

Enterprise-grid pragmatics: the COUNT on `paginate()` can cost more than the page itself on 10M rows — cache the total (or show "10,000+"), default to `cursorPaginate` ordered by an indexed unique key, force a filter (e.g., date range) before allowing browse, and cap offset depth if you must keep numbered pages. MySQL 8 lacks cheap exact counts; design the UI so it doesn't need one.

### 7. Queue heavy work; a note on Octane and pooling

Anything slower than ~100 ms that the user doesn't need synchronously belongs on a queue: PDF payslips, XLSX exports, bulk imports, external API fan-out, report generation, webhooks. The request enqueues and returns; workers do the work; the UI polls or gets a broadcast event. This is the single biggest "perceived performance" lever in enterprise apps — the dashboard case study below uses it.

**Octane** keeps the framework booted between requests (Swoole/FrankenPHP/RoadRunner), removing ~15–40 ms of bootstrap per request and enabling concurrent task APIs. It does not fix slow queries — it amplifies throughput once queries are fast, and it introduces state-leak discipline (singletons persisting between requests) you must test for.

**Connection pooling overview**: PHP-FPM opens/closes a DB connection per request (or persistent per worker). At high concurrency, or with per-connection-expensive databases (Postgres), a pooler (PgBouncer, ProxySQL, RDS Proxy) multiplexes many app connections onto few DB connections — preventing `too many connections` storms during traffic spikes and making worker scaling safe. Laravel needs no code change; point `DB_HOST` at the pooler and prefer transaction-level pooling (beware session state like `SET` vars and advisory locks).

### 8. The profiling workflow — "the dashboard is slow"

Never optimize on vibes. The loop: **measure → identify the biggest cost → fix → re-measure**.

```
1. Reproduce & time it        curl -w / browser devtools / APM trace   → 4.2 s TTFB
2. Where does time go?        Debugbar/Telescope: query count, per-query ms, PHP time
3. Worst query first          EXPLAIN it; check indexes, shape, row estimates
4. Fix, re-measure            keep a numbers log; stop when target met
5. Lock it in                 query-budget test + slow-query-log alerting
```

**Case study — HRMS company dashboard, 4.2 s → 180 ms:**

| Step | Finding | Fix | Result |
|---|---|---|---|
| 0 | Baseline TTFB 4.2 s, 214 queries, 190 MB | — | 4.2 s |
| 1 | 180 duplicate queries: `departments`, `users` per row | Eager load + `withCount` (Lesson 1) | 2.6 s, 12 queries |
| 2 | AR-aging query 1.9 s; `EXPLAIN`: type=ALL on 3.1M `invoices`, filesort | Composite index `(tenant_id, status, due_at)` | 900 ms; query now 40 ms |
| 3 | Headcount + leave aggregates recomputed each view (4 GROUP BYs, ~500 ms) | `Cache::flexible([300, 3600])` per widget (Lesson 3) | 380 ms |
| 4 | `SELECT *` hydrating 5k wide rows for a sparkline | `select()` 3 columns + `toBase()` | 240 ms, 38 MB |
| 5 | Payslip-status export block computed inline | Queued job + "preparing" UI state | **180 ms** |

Each step re-measured before the next; the fixes are ordered by measured cost, not by which technique is coolest. Final state is pinned by a Pest query-budget test and a p95 alert in APM.

## Real-World Use Cases

- **ERP AR-aging report** — unindexed `DATE(due_at)` predicate scanned 3.1M invoices per view; range predicate + composite index took the query from 1.9 s to 40 ms.
- **HRMS employee grid (2M rows across tenants)** — switched `paginate()` (COUNT was 800 ms alone) to `cursorPaginate()` with cached approximate totals; any-depth page loads in ~25 ms.
- **CRM bulk email selection** — "does this segment have members?" used `count()` on a 4M-row pivot; `exists()` made segment-picker interactions instant.
- **Payroll close** — tax computation looked up rates per line (12k queries); a `pluck()`ed rate map and grouped aggregates cut the close job from 22 min to 3 min.
- **SaaS admin tenant search** — leading-wildcard LIKE replaced with Meilisearch (Scout) for substring search; DB keeps a prefix index for exact-code lookups.

## Best Practices

| Practice | Why |
|---|---|
| Profile before optimizing; keep a numbers log per fix | Prevents cargo-cult fixes; proves ROI; enables rollback decisions |
| `select()` explicit columns on every list/report query | Wide-table `SELECT *` dominates transfer + hydration cost |
| `exists()`/`doesntExist()` for boolean checks | COUNT walks all matches; EXISTS stops at one |
| Design composite indexes to match query shape (left-to-right) | One right index beats five wrong ones; check with EXPLAIN |
| No queries inside loops — group, join, or pre-`pluck()` maps | Loop queries are N+1's uglier sibling |
| Cache or denormalize shared aggregates | Company-wide SUMs per request never scale |
| `toBase()`/`DB::table()` for read-only reporting paths | Skips model hydration: ~2–3× faster, ~60% less memory |
| Default big grids to `cursorPaginate`; avoid mandatory COUNTs | Offset + COUNT are the two admin-table killers |
| Queue anything >100 ms the user doesn't need inline | Perceived performance is response time, not total work |
| Alert on slow query log / APM p95, not averages | Averages hide the pages your worst-hit users see |

## Common Mistakes

**Boolean from `count()`**

```php
// ❌
if ($employee->leaveRequests()->count() > 0) { ... }
// ✅
if ($employee->leaveRequests()->exists()) { ... }
```

**Function-wrapped indexed column**

```php
// ❌ index on created_at is dead
Invoice::whereRaw('YEAR(created_at) = ?', [2026])->count();
// ✅ sargable range
Invoice::whereBetween('created_at', ['2026-01-01', '2026-12-31 23:59:59'])->count();
```

**Query-per-iteration lookups**

```php
// ❌ 12,000 payroll lines → 12,000 rate queries
foreach ($lines as $line) {
    $rate = TaxRate::where('grade_id', $line->grade_id)->value('rate');
}
// ✅ one query, O(1) lookups
$rates = TaxRate::pluck('rate', 'grade_id');
foreach ($lines as $line) {
    $rate = $rates[$line->grade_id] ?? 0;
}
```

**Full models for a dropdown**

```php
// ❌ hydrates whole Department models, serializes everything to the client
$departments = Department::all();
// ✅
$departments = Department::orderBy('name')->pluck('name', 'id');
```

**Numbered pagination on a 10M-row audit table**

```php
// ❌ COUNT(*) + deep OFFSET per request
AuditLog::where('tenant_id', $t)->latest()->paginate(50);
// ✅ keyset pagination, no count
AuditLog::where('tenant_id', $t)->orderByDesc('id')->cursorPaginate(50);
```

**Optimizing without measuring**

```php
// ❌ "I added five indexes and enabled Octane" — dashboard still 4 s (time was in a loop of queries)
// ✅ Debugbar first: 214 queries → the fix is eager loading, not infrastructure
```

## Performance Considerations

- **Effort-to-impact ranking (typical enterprise app):** fix N+1s and loops (10–100× on affected pages) → add/repair indexes (10–1000× per query) → cache aggregates (10–50× per widget) → narrow selects/`toBase()` (2–5×) → queue heavy work (perceived instant) → Octane/pooling (throughput, ~1.2–2× latency).
- Representative numbers from this lesson: wide-select employee list **~210 ms → ~48 ms**; AR-aging with proper index **1.9 s → 40 ms**; `exists()` vs `count()` on large sets **~120 ms → ~2 ms**; report via `toBase()` **~14 s/510 MB → ~6 s/180 MB**; dashboard end-to-end **4.2 s → 180 ms**.
- **Indexes are not free**: each one slows INSERT/UPDATE and consumes RAM in the buffer pool. Audit unused indexes (`sys.schema_unused_indexes` in MySQL) quarterly on write-heavy tables like `time_entries`.
- **EXPLAIN estimates lie when statistics are stale** — `ANALYZE TABLE` after bulk loads before trusting row counts.
- **The COUNT in `paginate()` is a full separate query** — on filtered 10M-row tables it can exceed the page query; cache it, approximate it, or drop it.
- **Watch p95/p99, not averages**: a 180 ms average with a 6 s p99 means your heaviest tenants live in the tail — segment metrics by tenant size.

## Security Considerations

- **`whereRaw`/`DB::raw` are injection doors**: optimization work is when raw SQL creeps in. Always bind parameters (`whereRaw('... = ?', [$x])`), never interpolate user input, and code-review every `raw()` added "for performance."
- **Narrow selects are also data-minimization**: excluding `salary_cents`, `national_id`, `bank_account` from list queries means a leaked serializer or logged query can't expose what was never fetched.
- **Slow query logs and Telescope contain live data** (names, amounts in bindings). Restrict access, redact where supported, and prune retention — a profiling tool must not become the breach.
- **Queued reports need re-authorization at run time**: a queued "all salaries export" authorized at dispatch may execute after the requester's access was revoked; re-check the policy in `handle()` and store outputs in private storage with signed, expiring URLs.
- **Resource exhaustion is a DoS surface**: unbounded page sizes (`?per_page=100000`), unfiltered exports, and uncapped date ranges let one user monopolize the DB. Validate and cap these inputs like any other untrusted data.
- **Cursor tokens encode ordering values** — don't cursor-paginate by sensitive columns, and treat tokens as tamper-evident but readable (they're base64, not encrypted).

## Hands-On Exercises

1. **EXPLAIN drill.** Seed 1M invoices. Write three intentionally bad queries (function-wrapped date, leading-wildcard LIKE, skipped composite prefix), capture `EXPLAIN` for each, fix them, and capture the after-EXPLAIN. Document type/key/rows changes.
2. **exists vs count vs value.** On the seeded data, benchmark (`Benchmark::dd()`) `count() > 0` vs `exists()`, and `find($id)->total_cents` vs `value('total_cents')` at 3 table sizes. Produce a small results table.
3. **Kill the loop.** You're given a payroll-preview service that queries tax rates, allowances, and department cost centers inside a per-employee loop (3 × N queries). Refactor to ≤ 4 total queries using `pluck()` maps and grouped aggregates; assert the budget in a test.
4. **Pagination shootout.** Implement the same audit-log endpoint with `paginate`, `simplePaginate`, and `cursorPaginate`; measure page 1 and page 10,000 response times on 2M rows and write up which you'd ship and why.
5. **Full profiling pass.** Take the deliberately slow dashboard from the repo's `slow-dashboard` branch (or build one: 150+ queries, missing index, inline export). Run the §8 workflow, keep a step-by-step numbers log, and land under 300 ms with a query-budget test.

## Mini Project

**"Admin Invoice Grid That Scales"** — a production-grade ERP invoice browser.

Requirements checklist:

- [ ] 2M seeded invoices across 50 tenants; grid shows number, customer, status, total, due date, line count
- [ ] Query uses explicit `select()`, `withCount('lines')`, eager-loaded `customer:id,name` — budget: ≤ 4 queries/page
- [ ] `cursorPaginate(50)` ordered by `(due_at, id)` with a matching composite index; EXPLAIN screenshot/notes committed
- [ ] Filters (tenant, status, due-date range) validated with capped ranges; per_page capped at 100
- [ ] Total count shown as cached approximate ("~1.9M"), refreshed by a scheduled command
- [ ] CSV export runs as a queued job using `toBase()` + `lazyById()`, stored privately, delivered via signed URL
- [ ] Pest tests: query budget, page-10k latency sanity check, filter validation, export authorization re-check

## Enterprise Project Example

Monthly payroll cost dashboard widget in an HRMS — the query set behind "cost by department, MTD vs last month."

```php
// employees:       id, tenant_id, department_id, status
// payroll_entries: id, tenant_id, employee_id, period_id, gross_cents, net_cents, created_at
//   index: (tenant_id, period_id, employee_id)
// departments:     id, tenant_id, name

final class PayrollCostWidget
{
    public function build(int $tenantId, PayrollPeriod $current, PayrollPeriod $previous): array
    {
        return Cache::flexible("hrms:t{$tenantId}:widget:payroll-cost:{$current->id}", [300, 3600],
            function () use ($tenantId, $current, $previous) {
                // One grouped, index-aligned, non-hydrating query per period
                $byDept = fn (int $periodId) => DB::table('payroll_entries')
                    ->join('employees', 'employees.id', '=', 'payroll_entries.employee_id')
                    ->join('departments', 'departments.id', '=', 'employees.department_id')
                    ->where('payroll_entries.tenant_id', $tenantId)
                    ->where('payroll_entries.period_id', $periodId)
                    ->groupBy('departments.id', 'departments.name')
                    ->select('departments.name', DB::raw('SUM(gross_cents) as gross_cents'))
                    ->pluck('gross_cents', 'name');

                $currentCosts  = $byDept($current->id);
                $previousCosts = $byDept($previous->id);

                return $currentCosts->map(fn ($cents, $dept) => [
                    'department' => $dept,
                    'gross'      => $cents / 100,
                    'delta_pct'  => $previousCosts->get($dept)
                        ? round((($cents - $previousCosts[$dept]) / $previousCosts[$dept]) * 100, 1)
                        : null,
                ])->values()->all();
            });
    }
}
```

History: v1 loaded `Employee::with('payrollEntries')` and summed in PHP — 1 + N queries, ~2.3 s, 160 MB. v2 (grouped `DB::table` queries + index) — 2 queries, ~120 ms. v3 (adds `Cache::flexible`) — ~2 ms warm, recompute deferred. The widget's Pest test asserts ≤ 2 queries on cache miss and 0 on hit.

## Interview Questions

1. **Walk me through diagnosing a slow page.** Measure TTFB; open Debugbar/Telescope for query count and per-query time; attack the largest cost first (duplicates → eager load; one slow query → EXPLAIN + index; many cheap queries → loops/caching); re-measure after each change; pin with a query-budget test and APM alerting.
2. **Why is `exists()` faster than `count() > 0`?** EXISTS lets the engine stop at the first matching row; COUNT must enumerate all matches (walking the whole matching index range). Same answer shape, orders-of-magnitude different work on large sets.
3. **What makes a predicate non-sargable?** Wrapping the column in a function (`DATE(col)`, `YEAR(col)`), leading-wildcard LIKE, type-mismatched comparisons, or arithmetic on the column — the index stores raw column values, so the engine must compute per row and scan.
4. **How do composite indexes work and how do you order columns?** The index is sorted by col1, then col2, then col3; queries must use a leftmost prefix. Order by: equality-filtered columns first (highest-selectivity equality earliest), then the range/sort column last. `(tenant_id, status, due_at)` serves tenant+status+date-range but not status alone.
5. **When would you use `toBase()` or `DB::table()` over Eloquent?** Read-only reporting/exports at volume where model behavior (casts, accessors, events) isn't needed — hydration is 2–3× the cost. Keep Eloquent where domain behavior, scopes-as-policy, and events matter.
6. **`paginate` vs `simplePaginate` vs `cursorPaginate`?** `paginate`: numbered pages + total (extra COUNT, O(offset) deep pages). `simplePaginate`: next/prev, no COUNT, still offset-based. `cursorPaginate`: keyset WHERE on indexed order — flat cost at any depth, but no jumping and needs deterministic unique ordering.
7. **What does Octane change — and not change?** Removes per-request framework boot (~15–40 ms) and enables long-lived workers/concurrency; it does not speed up your SQL, and it adds state-leak risks (singletons, static props) requiring careful service design and tests.
8. **Why put PgBouncer/ProxySQL in front of the database?** Each app worker holding a connection exhausts DB connection limits at scale; a pooler multiplexes thousands of client connections over tens of server connections, absorbing spikes and reducing per-connection overhead — with the caveat that transaction pooling breaks session-scoped features.

## Laravel Documentation References

- https://laravel.com/docs/12.x/queries#select-statements
- https://laravel.com/docs/12.x/queries#aggregates (count, exists)
- https://laravel.com/docs/12.x/queries#chunking-results
- https://laravel.com/docs/12.x/pagination
- https://laravel.com/docs/12.x/pagination#cursor-pagination
- https://laravel.com/docs/12.x/queues
- https://laravel.com/docs/12.x/octane
- https://laravel.com/docs/12.x/telescope
- https://laravel.com/docs/12.x/database#running-queries
- https://laravel.com/docs/12.x/migrations#indexes

## Additional Resources

- Book: *SQL Performance Explained* (Markus Winand) / use-the-index-luke.com — the best short text on indexing
- Book: *High Performance MySQL, 4th ed.* (O'Reilly) — EXPLAIN, schema, and server-level tuning
- Video course: "Eloquent Performance Patterns" (Jonathan Reinink) — subqueries, ordering by relations, genuinely advanced Eloquent
- Package: `barryvdh/laravel-debugbar`, `laravel/telescope` — the measurement half of this lesson
- Package: `spatie/laravel-ray` — profiling/debugging without dumping into responses
- Tools: `mysqldumpslow` / `pt-query-digest` (Percona) — mining the slow query log; MySQL `sys` schema views for unused indexes
- Article: PlanetScale/Aaron Francis blog series on MySQL indexing for application developers
