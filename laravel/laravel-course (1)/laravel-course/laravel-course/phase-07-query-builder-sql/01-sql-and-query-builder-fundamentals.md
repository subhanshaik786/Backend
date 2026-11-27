# Phase 7 · Lesson 1 — SQL & Query Builder Fundamentals

> **Phase 7 — Query Builder & SQL** · Estimated time: **4 hours**

## Learning Objectives

- [ ] Understand where the Query Builder sits between raw PDO and Eloquent, and choose the right tool per use case
- [ ] Write SELECT queries with column selection, `DISTINCT`, and aliases — in raw SQL and Query Builder
- [ ] Perform inserts with `insert`, `insertGetId`, `insertOrIgnore`, and `upsert`, knowing exactly what SQL each emits
- [ ] Run mass UPDATE and DELETE statements safely, and know when `truncate` is (and is not) acceptable
- [ ] Express every practical WHERE form: `orWhere`, `whereNot`, `LIKE`, `BETWEEN`, `IN`, `NULL` checks, `EXISTS`, date and column comparisons, and nested closures
- [ ] Control ordering and pagination with `orderBy`, `limit`/`offset` (`take`/`skip`) and keyset pagination
- [ ] Read the SQL the Query Builder generates and verify it with `toSql()` / `toRawSql()`

## Why This Topic Exists

Every ORM eventually hits a wall. Eloquent is superb for CRUD on aggregate roots — an `Employee`, a `LeaveRequest` — but enterprise systems live on reports, bulk imports, dashboards, and cross-table analytics where hydrating thousands of model objects is pure waste. The Query Builder solves this: nearly the full expressive power of SQL through a fluent, database-agnostic, injection-safe PHP API, without model hydration overhead.

The deeper problem it solves is *safety with flexibility*. Concatenating SQL strings by hand is how payroll systems get breached. The Query Builder uses PDO parameter binding for every value you pass, so you write arbitrary queries without gluing user input into SQL. And if you cannot read the SQL your builder calls produce, you cannot debug a slow report or spot a missing index — which is why this lesson shows raw SQL next to every builder call.

## Theory

### 1. Where the Query Builder Sits

```
┌────────────────────────────────────────────────────┐
│  Eloquent ORM        Model objects, relations,     │
│  (Employee::query()) events, casts, mutators       │
├────────────────────────────────────────────────────┤
│  Query Builder       Fluent SQL construction,      │
│  (DB::table(...))    returns stdClass/Collection   │
├────────────────────────────────────────────────────┤
│  PDO + Grammar       Parameter binding, dialect    │
│  (MySQL / Postgres)  compilation, connections      │
└────────────────────────────────────────────────────┘
```

Every Eloquent query *is* a Query Builder query underneath — `Employee::where(...)` proxies to the same builder. `DB::table()` simply skips model hydration.

**Choose Eloquent when** you need model behavior: casts, accessors, events, relationships, policies.
**Choose Query Builder when** you need reports and aggregations, bulk writes, joins across many tables, or raw speed on large result sets.

```php
use Illuminate\Support\Facades\DB;

$rows = DB::table('employees')->get();          // Collection of stdClass
$rows = DB::table('employees as e')->get();     // table alias
$row  = DB::table('employees')->find(42);       // by primary key
$name = DB::table('employees')->where('id', 42)->value('email'); // single column
$list = DB::table('departments')->pluck('name', 'id');           // key/value pairs
```

Inspect generated SQL at any time:

```php
DB::table('employees')->where('status', 'active')->toSql();
// "select * from `employees` where `status` = ?"
DB::table('employees')->where('status', 'active')->toRawSql(); // bindings inlined
```

### 2. SELECT — Columns, DISTINCT, Aliases

```sql
-- Raw SQL
SELECT id, first_name, last_name, email FROM employees;
SELECT DISTINCT department_id FROM employees;
SELECT first_name AS name, base_salary AS salary FROM employees;
```

```php
// Query Builder
DB::table('employees')->select('id', 'first_name', 'last_name', 'email')->get();

DB::table('employees')->select('department_id')->distinct()->get();

DB::table('employees')
    ->select('first_name as name', 'base_salary as salary')
    ->get();

// Add columns to an existing select
$query = DB::table('employees')->select('first_name');
$query->addSelect('base_salary')->get();
```

`get()` returns an `Illuminate\Support\Collection` of `stdClass` objects — not models. Access with `$row->email`, and remember there are no casts: a `decimal` column comes back as a string on MySQL.

### 3. INSERT — insert, insertGetId, insertOrIgnore, upsert

```sql
-- Single and multi-row insert
INSERT INTO departments (name, code) VALUES ('Engineering', 'ENG');
INSERT INTO departments (name, code) VALUES ('Finance', 'FIN'), ('HR', 'HR');

-- Insert returning the new id (MySQL: LAST_INSERT_ID; Postgres: RETURNING id)
INSERT INTO employees (first_name, email) VALUES ('Priya', 'priya@acme.com');

-- Skip duplicate-key errors (MySQL: INSERT IGNORE; Postgres: ON CONFLICT DO NOTHING)
INSERT IGNORE INTO skills (employee_id, skill) VALUES (7, 'SQL');

-- Upsert (MySQL: ON DUPLICATE KEY UPDATE; Postgres: ON CONFLICT ... DO UPDATE)
INSERT INTO leave_balances (employee_id, leave_type, balance)
VALUES (7, 'annual', 20)
ON DUPLICATE KEY UPDATE balance = VALUES(balance);
```

```php
DB::table('departments')->insert(['name' => 'Engineering', 'code' => 'ENG']);

DB::table('departments')->insert([                    // multi-row, one statement
    ['name' => 'Finance', 'code' => 'FIN'],
    ['name' => 'HR',      'code' => 'HR'],
]);

$id = DB::table('employees')->insertGetId([
    'first_name' => 'Priya', 'email' => 'priya@acme.com',
]);

DB::table('skills')->insertOrIgnore(['employee_id' => 7, 'skill' => 'SQL']);

DB::table('leave_balances')->upsert(
    [['employee_id' => 7, 'leave_type' => 'annual', 'balance' => 20]],
    ['employee_id', 'leave_type'],   // unique-key columns that define "conflict"
    ['balance']                      // columns to update on conflict
);
```

`upsert` requires a **unique index** on the conflict columns — on MySQL any unique index triggers the update; on Postgres the listed columns must match an actual constraint. `insertOrIgnore` silently swallows duplicate-key errors, so never use it where you need to know a row was skipped.

### 4. UPDATE

```sql
UPDATE employees SET status = 'inactive', updated_at = NOW()
WHERE last_login_at < '2025-01-01';

-- Increment / decrement
UPDATE products SET stock = stock - 1 WHERE id = 99;
```

```php
DB::table('employees')
    ->where('last_login_at', '<', '2025-01-01')
    ->update(['status' => 'inactive', 'updated_at' => now()]);

DB::table('products')->where('id', 99)->decrement('stock');
DB::table('products')->where('id', 99)->increment('stock', 5, ['restocked_at' => now()]);

DB::table('settings')->updateOrInsert(
    ['tenant_id' => 3, 'key' => 'theme'],   // match columns
    ['value' => 'dark']                     // values to set
);
```

Query Builder updates **do not** fire model events, touch `updated_at` automatically, or respect soft deletes. You must set timestamps and add `whereNull('deleted_at')` yourself. `updateOrInsert` runs a SELECT then an UPDATE/INSERT — two statements, not an atomic upsert.

### 5. DELETE and TRUNCATE

```sql
DELETE FROM audit_logs WHERE created_at < '2025-01-01';
DELETE FROM sessions;          -- row-by-row, logged, transactional, fires FK cascades
TRUNCATE TABLE sessions;       -- DDL: resets auto-increment, implicit commit on MySQL
```

```php
DB::table('audit_logs')->where('created_at', '<', '2025-01-01')->delete();
DB::table('sessions')->delete();      // deletes all rows (transaction-safe)
DB::table('sessions')->truncate();    // fast, but NOT transaction-safe on MySQL
```

`truncate` on MySQL causes an implicit commit — never call it inside a transaction you expect to roll back. On Postgres it is transactional but takes an `ACCESS EXCLUSIVE` lock.

### 6. WHERE — Every Form You Need

```sql
SELECT * FROM employees WHERE status = 'active';
SELECT * FROM employees WHERE base_salary >= 50000;
SELECT * FROM employees WHERE status = 'active' OR status = 'probation';
SELECT * FROM employees WHERE NOT (status = 'terminated');
SELECT * FROM employees WHERE last_name LIKE 'Sha%';
SELECT * FROM invoices  WHERE total BETWEEN 1000 AND 5000;
SELECT * FROM employees WHERE department_id IN (1, 4, 9);
SELECT * FROM employees WHERE department_id NOT IN (1, 4, 9);
SELECT * FROM employees WHERE terminated_at IS NULL;
SELECT * FROM employees WHERE terminated_at IS NOT NULL;
SELECT * FROM leave_requests WHERE DATE(created_at) = '2026-07-01';
SELECT * FROM leave_requests WHERE YEAR(start_date) = 2026 AND MONTH(start_date) = 7;
SELECT * FROM employees WHERE updated_at > last_synced_at;         -- column vs column
SELECT * FROM departments d WHERE EXISTS (
    SELECT 1 FROM employees e WHERE e.department_id = d.id
);
```

```php
DB::table('employees')->where('status', 'active')->get();          // '=' implied
DB::table('employees')->where('base_salary', '>=', 50000)->get();
DB::table('employees')->where('status', 'active')->orWhere('status', 'probation')->get();
DB::table('employees')->whereNot('status', 'terminated')->get();
DB::table('employees')->where('last_name', 'like', 'Sha%')->get();
DB::table('invoices')->whereBetween('total', [1000, 5000])->get();
DB::table('employees')->whereIn('department_id', [1, 4, 9])->get();
DB::table('employees')->whereNotIn('department_id', [1, 4, 9])->get();
DB::table('employees')->whereNull('terminated_at')->get();
DB::table('employees')->whereNotNull('terminated_at')->get();
DB::table('leave_requests')->whereDate('created_at', '2026-07-01')->get();
DB::table('leave_requests')->whereYear('start_date', 2026)->whereMonth('start_date', 7)->get();
DB::table('employees')->whereColumn('updated_at', '>', 'last_synced_at')->get();
DB::table('departments')->whereExists(function ($q) {
    $q->select(DB::raw(1))->from('employees')
      ->whereColumn('employees.department_id', 'departments.id');
})->get();
```

Array shorthand for multiple ANDed conditions:

```php
DB::table('employees')->where([
    ['status', '=', 'active'],
    ['base_salary', '>', 50000],
])->get();
```

**Nested closures — grouping OR conditions correctly:**

```sql
SELECT * FROM employees
WHERE department_id = 4
  AND (status = 'active' OR rehire_eligible = 1);
```

```php
DB::table('employees')
    ->where('department_id', 4)
    ->where(function ($q) {
        $q->where('status', 'active')->orWhere('rehire_eligible', true);
    })
    ->get();
```

The closure compiles to a parenthesized group. Without it, `orWhere` binds loosely and returns rows from *every* department — the single most common Query Builder bug.

### 7. ORDER BY

```sql
SELECT * FROM employees ORDER BY last_name ASC, hired_at DESC;
SELECT * FROM audit_logs ORDER BY id DESC;   -- prefer indexed column over created_at
```

```php
DB::table('employees')->orderBy('last_name')->orderByDesc('hired_at')->get();
DB::table('audit_logs')->latest('id')->get();     // ORDER BY id DESC
DB::table('audit_logs')->oldest('id')->get();     // ORDER BY id ASC
DB::table('faq_items')->inRandomOrder()->first(); // ORDER BY RAND() — avoid on big tables
DB::table('employees')->orderBy('hired_at')->reorder('id', 'desc')->get(); // replace ordering
```

### 8. LIMIT / OFFSET

```sql
SELECT * FROM employees ORDER BY id LIMIT 25 OFFSET 50;   -- page 3, 25 per page
```

```php
DB::table('employees')->orderBy('id')->skip(50)->take(25)->get();
DB::table('employees')->orderBy('id')->offset(50)->limit(25)->get();  // identical

// Production pagination helpers
DB::table('employees')->orderBy('id')->paginate(25);        // runs a COUNT(*) too
DB::table('employees')->orderBy('id')->simplePaginate(25);  // no COUNT — prev/next only
DB::table('employees')->orderBy('id')->cursorPaginate(25);  // keyset: WHERE id > ? LIMIT 25
```

An `OFFSET` of 500 000 still scans and discards 500 000 rows. For deep pagination (exports, infinite scroll, APIs), use `cursorPaginate` — it compiles to `WHERE id > :last_seen LIMIT n` and stays fast at any depth. Always pair limit/offset with a deterministic `ORDER BY` (unique column last), or pages can repeat/skip rows.

## Real-World Use Cases

| Scenario | Why Query Builder |
|---|---|
| HRMS attendance dashboard aggregating 2M punch rows into daily counts | No need for 2M `Attendance` models; `stdClass` rows are far lighter |
| ERP nightly import of 50k invoice lines from a supplier feed | Multi-row `insert()` / `upsert()` in chunks of 1 000 — minutes become seconds |
| CRM deduplication: skip contacts that already exist by email | `insertOrIgnore` against the unique `(tenant_id, email)` index |
| SaaS usage metering: increment per-tenant API counters | `updateOrInsert` / `increment` without loading a model |
| Payroll archival: purge audit rows older than the retention window | Chunked `delete()` with an indexed `created_at` predicate |
| Admin grid with filters on status, department, salary band | Composable `where` chains built conditionally with `when()` |

Conditional filter composition — the pattern behind every enterprise list screen:

```php
$employees = DB::table('employees')
    ->when($request->query('department'), fn ($q, $d) => $q->where('department_id', $d))
    ->when($request->query('status'), fn ($q, $s) => $q->where('status', $s))
    ->when($request->query('q'), fn ($q, $term) =>
        $q->where(fn ($w) => $w->where('last_name', 'like', "{$term}%")
                               ->orWhere('email', 'like', "{$term}%")))
    ->orderBy('last_name')
    ->paginate(25)
    ->withQueryString();
```

## Best Practices

| Practice | Reason |
|---|---|
| Always `select()` explicit columns in reports and joins | `SELECT *` breaks with ambiguous columns after a join and drags unneeded bytes over the wire |
| Verify SQL with `toRawSql()` / `DB::listen()` during development | You cannot tune what you cannot read |
| Batch bulk inserts in chunks of 500–1 000 rows | One statement per chunk; avoids max-packet limits and giant transactions |
| Never call `update()`/`delete()` without a `where` unless you truly mean the whole table | Laravel will happily run `DELETE FROM employees` |
| Add `whereNull('deleted_at')` manually when querying soft-deleting tables via `DB::table` | Query Builder knows nothing about model traits |
| Use `when()` for conditional filters instead of `if` blocks mutating the query | Keeps chains readable and testable |
| Prefer `cursorPaginate` for feeds and exports | Keyset pagination is O(page size); offset is O(offset) |
| Wrap multi-statement writes in `DB::transaction()` | Partial bulk writes corrupt financial data |

## Common Mistakes

**Ungrouped orWhere — leaks rows across your other filters:**

```php
// ❌ Returns probation employees from EVERY department
DB::table('employees')
    ->where('department_id', 4)
    ->where('status', 'active')
    ->orWhere('status', 'probation')
    ->get();

// ✅ Parenthesize the OR group
DB::table('employees')
    ->where('department_id', 4)
    ->where(fn ($q) => $q->where('status', 'active')->orWhere('status', 'probation'))
    ->get();
```

**Materializing a subquery in PHP:**

```php
// ❌ Pulls every id into PHP, then ships thousands of bindings back
$ids = DB::table('employees')->where('status', 'active')->pluck('id')->all();
DB::table('leave_requests')->whereIn('employee_id', $ids)->get();

// ✅ Let the database do it in one statement
DB::table('leave_requests')->whereIn('employee_id', function ($q) {
    $q->select('id')->from('employees')->where('status', 'active');
})->get();
```

**Expecting model behavior from stdClass rows:**

```php
// ❌ update() on a plain row object — fatal error, stdClass has no methods
$row = DB::table('employees')->find(42);
$row->update(['status' => 'inactive']);

// ✅ Issue an explicit update
DB::table('employees')->where('id', 42)->update(['status' => 'inactive']);
```

**insert() one row at a time inside a loop:**

```php
// ❌ 10 000 round trips
foreach ($lines as $line) {
    DB::table('invoice_lines')->insert($line);
}

// ✅ Chunked multi-row inserts
foreach (array_chunk($lines, 1000) as $chunk) {
    DB::table('invoice_lines')->insert($chunk);
}
```

**Pagination without deterministic ordering:**

```php
// ❌ Rows can repeat or vanish between pages — order is undefined
DB::table('employees')->paginate(25);

// ✅ Tie-break on a unique column
DB::table('employees')->orderBy('last_name')->orderBy('id')->paginate(25);
```

## Performance Considerations

- **Hydration cost is real.** Fetching 100k rows as Eloquent models costs roughly 3–10x the memory and CPU of `DB::table()->get()`; for read-only reporting the builder (or `->toBase()` on an Eloquent query) is the right default.
- **`whereDate()`/`whereYear()` wrap the column in a function** (`DATE(created_at)`), which defeats a plain B-tree index on MySQL. For range filters on indexed timestamps, prefer `whereBetween('created_at', [$start, $end])`.
- **`count()` inside `paginate()` is a second query.** On multi-million-row tables with complex filters the COUNT can dominate; switch to `simplePaginate` or cache the total.
- **`inRandomOrder()` sorts the whole table.** Past a few thousand rows, pick from a random id range instead.
- **Streaming large results:** `lazy()` / `cursor()` yield rows via a generator without loading the whole set; `chunkById()` issues repeated keyset queries — use it when you also write while iterating.
- **`DISTINCT` triggers a sort or hash de-dup** — often a signal that a join is fanning out rows; fix the join instead of de-duplicating output.
- Use `DB::listen(fn ($q) => logger()->debug($q->sql, $q->bindings))` or Telescope locally to catch chatty query patterns before code review.

## Security Considerations

- **Values are always bound; identifiers never are.** `where('email', $input)` is injection-safe. Column names, table names, and sort directions from user input are not: `orderBy($request->sort)` throws if malicious in newer Laravel, but the safe pattern is an allowlist.

```php
// ❌ User controls an identifier
DB::table('employees')->orderBy($request->query('sort'))->get();

// ✅ Allowlist identifiers
$sort = in_array($request->query('sort'), ['last_name', 'hired_at', 'base_salary'], true)
    ? $request->query('sort') : 'last_name';
DB::table('employees')->orderBy($sort)->get();
```

- **Escape LIKE wildcards in user search terms** — `%` and `_` in input turn a prefix search into a full scan and can leak rows: `addcslashes($term, '%_\')`.
- **Mass-assignment does not apply here.** `DB::table('employees')->update($request->all())` writes any column the user sends, including `base_salary`. Always pass an explicit array of allowed keys (`$request->only([...])` at minimum, explicit mapping ideally).
- **Multi-tenant scoping is manual.** Eloquent global scopes do not run through `DB::table()`; every builder query in a SaaS app must include `->where('tenant_id', $tenantId)` — centralize this in a scoped helper to make it impossible to forget.
- Grant the application database user only DML it needs; `truncate` requires DROP privilege on MySQL — a good reason to deny it to the web user.

## Hands-On Exercises

1. **SQL ↔ Builder translation drill.** Take these three raw statements and write the equivalent Query Builder calls, then verify with `toRawSql()`:
   `SELECT DISTINCT department_id FROM employees WHERE terminated_at IS NULL;`
   `UPDATE invoices SET status = 'overdue' WHERE due_date < CURDATE() AND status = 'sent';`
   `DELETE FROM password_reset_tokens WHERE created_at < NOW() - INTERVAL 1 HOUR;`
2. **Filterable employee directory.** Build a `GET /api/employees` endpoint using only `DB::table()`: filters for `department`, `status`, free-text `q` (name/email prefix), sortable by an allowlisted column, paginated with `paginate(25)`. No Eloquent allowed.
3. **Idempotent leave-balance seeder.** Write a command that upserts one `leave_balances` row per active employee per leave type (`annual`, `sick`, `casual`) without duplicating rows on re-run. Prove idempotency by running it twice and asserting the row count.
4. **Bulk import benchmark.** Import 100 000 generated attendance rows three ways — per-row `insert()`, chunked multi-row `insert()` (1 000/chunk), and chunked inside one transaction. Record wall time for each and explain the differences.
5. **Keyset vs offset.** Seed 1M `audit_logs` rows. Compare `offset(900000)->limit(25)` against `cursorPaginate(25)` at the same depth using `microtime()` and `EXPLAIN`. Write a short note on why the offset version degrades.

## Mini Project

**Build: Audit Log Browser (Query Builder only)**

A read-heavy admin screen over an `audit_logs` table (`id`, `tenant_id`, `user_id`, `action`, `subject_type`, `subject_id`, `ip`, `created_at`).

Requirements:

- [ ] Seeder inserts 250k rows using chunked multi-row inserts inside transactions
- [ ] List endpoint: filters for `action`, `user_id`, and a `from`/`to` date range using `whereBetween`
- [ ] Free-text IP prefix search with LIKE-wildcard escaping
- [ ] Cursor pagination ordered by `id desc`
- [ ] A retention command: deletes rows older than N days in chunks of 5 000 (`chunkById` + `delete`), logging total purged
- [ ] Every query's raw SQL captured via `DB::listen()` into the log in local environment
- [ ] Tenant scoping applied through one shared helper method, not repeated inline

## Enterprise Project Example

HRMS module: **probation review sweep**. Nightly job that flags employees whose probation ended without a review, using only builder calls.

```sql
-- Target rows
SELECT e.id, e.first_name, e.last_name, e.probation_ends_at
FROM employees e
WHERE e.status = 'probation'
  AND e.probation_ends_at < CURDATE()
  AND NOT EXISTS (
      SELECT 1 FROM performance_reviews pr
      WHERE pr.employee_id = e.id AND pr.type = 'probation'
  );
```

```php
final class FlagOverdueProbationReviews
{
    public function handle(): int
    {
        $overdue = DB::table('employees as e')
            ->select('e.id', 'e.first_name', 'e.last_name', 'e.probation_ends_at')
            ->where('e.status', 'probation')
            ->whereDate('e.probation_ends_at', '<', today())
            ->whereNotExists(function ($q) {
                $q->select(DB::raw(1))
                  ->from('performance_reviews as pr')
                  ->whereColumn('pr.employee_id', 'e.id')
                  ->where('pr.type', 'probation');
            })
            ->orderBy('e.probation_ends_at')
            ->get();

        DB::transaction(function () use ($overdue) {
            DB::table('hr_tasks')->insert(
                $overdue->map(fn ($e) => [
                    'type'        => 'probation_review_overdue',
                    'employee_id' => $e->id,
                    'due_at'      => now()->addDays(3),
                    'created_at'  => now(),
                    'updated_at'  => now(),
                ])->all()
            );

            DB::table('employees')
                ->whereIn('id', $overdue->pluck('id'))
                ->update(['review_flagged_at' => now(), 'updated_at' => now()]);
        });

        return $overdue->count();
    }
}
```

Notes that make this "enterprise": the anti-join via `whereNotExists` keeps it one round trip; the insert is multi-row; both writes share a transaction so a crash cannot flag employees without creating their tasks.

## Interview Questions

1. **When would you pick the Query Builder over Eloquent?** Reporting/aggregation, bulk writes, multi-table joins, and hot paths where model hydration cost matters. Eloquent wins when you need casts, events, relations, or policies.
2. **Is `DB::table('users')->where('email', $input)` SQL-injection safe? Why?** Yes — the value is sent as a PDO binding, never concatenated into SQL. Only identifiers (columns/tables/directions) need manual allowlisting.
3. **Difference between `insertOrIgnore` and `upsert`?** `insertOrIgnore` drops conflicting rows silently (INSERT IGNORE / ON CONFLICT DO NOTHING); `upsert` updates specified columns on conflict (ON DUPLICATE KEY UPDATE / ON CONFLICT DO UPDATE). Both require a unique index to define the conflict.
4. **Why is `DELETE FROM t` different from `TRUNCATE t`?** DELETE is row-by-row DML: transactional, fires FK cascades, keeps auto-increment. TRUNCATE is DDL: resets the counter, is much faster, and on MySQL commits implicitly, so it cannot be rolled back.
5. **What bug does a bare `orWhere` after other `where` calls cause?** Missing parentheses: `A AND B OR C` parses as `(A AND B) OR C`, leaking rows past filter A. Fix by grouping the OR inside a `where(fn ($q) => ...)` closure.
6. **Why does deep OFFSET pagination get slow, and what replaces it?** The engine must produce and discard all skipped rows. Keyset (cursor) pagination replaces it: filter `WHERE id > last_seen ORDER BY id LIMIT n`, constant cost at any depth.
7. **What does `whereColumn` do that `where` does not?** Compares two columns (`updated_at > last_synced_at`). `where('a', 'b')` would compare column `a` to the *string* `'b'`.
8. **Do Query Builder writes respect soft deletes or model events?** No. `deleted_at` filtering, timestamps, observers, and global scopes are Eloquent features; builder queries bypass them all — a frequent source of bugs when mixing the two.

## Laravel Documentation References

- https://laravel.com/docs/12.x/queries — Query Builder (select, insert, update, delete, where clauses)
- https://laravel.com/docs/12.x/queries#unions-and-ordering-grouping-limit-and-offset
- https://laravel.com/docs/12.x/pagination — paginate, simplePaginate, cursorPaginate
- https://laravel.com/docs/12.x/database — running raw queries, transactions, listening for query events
- https://laravel.com/docs/12.x/eloquent — for the boundary between builder and ORM

## Additional Resources

- Book: *SQL Antipatterns, Volume 1* — Bill Karwin (Pragmatic Bookshelf)
- Book: *High Performance MySQL, 4th ed.* — Silvia Botros & Jeremy Tinley (O'Reilly)
- Article: "Efficient Pagination Using Deferred Joins" — Aaron Francis (planetscale.com/blog)
- Video: Laracasts — "Eloquent Performance Patterns" by Jonathan Reinink
- Package: `barryvdh/laravel-debugbar` and `laravel/telescope` for query inspection
- Tool: MySQL `EXPLAIN` / Postgres `EXPLAIN ANALYZE` (deep dive in Lesson 5)
