# Phase 8 · Lesson 2 — Chunking, Lazy Collections & Cursor

> **Phase 8 — Performance** · Estimated time: **4 hours**

## Learning Objectives

- [ ] Choose correctly between `get()`, `chunk()`, `chunkById()`, `lazy()`, and `cursor()` for large datasets
- [ ] Explain the update-while-chunking trap and why `chunkById()` avoids it
- [ ] Describe how `LazyCollection` and PHP generators evaluate items one at a time
- [ ] Explain `cursor()`'s single-query streaming model and its real memory profile (including buffered vs unbuffered drivers)
- [ ] Justify cursor pagination over offset pagination for big tables
- [ ] Estimate memory/time cost of a 1M-row export under each strategy

## Why This Topic Exists

`Employee::all()` hydrates every row into a PHP object in memory at once. At 1,000 rows nobody notices. At 1,000,000 rows — a payroll export, a year-end ledger reconciliation, a tenant data migration — the process eats gigabytes and the queue worker dies with `Allowed memory size exhausted`. Laravel ships four distinct tools for streaming large datasets with bounded memory, and they are *not* interchangeable: each has a different query pattern, memory profile, and failure mode. Picking the wrong one either reintroduces the memory problem, silently skips rows, or hammers the database. This lesson makes the differences concrete.

## Theory

### 1. The baseline problem: `get()` loads everything

```php
// 1M payroll_entries rows → one query, ~2.4 GB peak memory, then OOM on most workers
$entries = PayrollEntry::where('period_id', $period->id)->get();
```

Every row becomes a `PayrollEntry` model (attributes array + original array + object overhead ≈ 1.5–3 KB/row for a modest table). Memory scales O(N). Fine for pages; fatal for batch jobs.

```
get():      [■■■■■■■■■■■■■■■■■■■■]  all 1M models in RAM at once
chunk(1k):  [■] → free → [■] → …    1k models at a time, repeated queries
lazy(1k):   [■] streamed through     1k-row buffer behind an iterator
cursor():   [·] one model at a time  single query, driver-buffered rows
```

### 2. `chunk()` — batched queries with LIMIT/OFFSET

```php
PayrollEntry::where('period_id', $period->id)
    ->orderBy('id')
    ->chunk(1000, function ($entries) {
        foreach ($entries as $entry) {
            // process...
        }
    });
// select ... order by id limit 1000 offset 0
// select ... order by id limit 1000 offset 1000
// select ... order by id limit 1000 offset 2000 ...
```

Memory is bounded at one chunk (~1,000 models). Two costs remain: (a) each successive OFFSET forces the database to walk and discard all prior rows (see §6), and (b) the **update-while-chunking trap**.

### 3. The update-while-chunking trap → `chunkById()`

If the callback *changes the column you filter on*, offset pagination skips rows:

```php
// ❌ BUG: processes only ~half the rows
Employee::where('status', 'pending_import')
    ->chunk(500, function ($employees) {
        foreach ($employees as $employee) {
            $employee->update(['status' => 'imported']);   // shrinks the result set!
        }
    });
```

Walkthrough: chunk 1 takes rows 1–500 and flips their status. Now only rows 501+ still match `pending_import` — but they have shifted down to positions 1–500 of the *new* result set. Chunk 2 asks for OFFSET 500 of that shrunken set and skips 500 unprocessed rows. Half the import never runs, with no error.

```php
// ✅ chunkById paginates by primary key, not offset
Employee::where('status', 'pending_import')
    ->chunkById(500, function ($employees) {
        foreach ($employees as $employee) {
            $employee->update(['status' => 'imported']);
        }
    });
// select ... where status = 'pending_import' and id > 0    order by id limit 500
// select ... where status = 'pending_import' and id > 500  order by id limit 500
```

`chunkById()` remembers the last seen id and uses `WHERE id > ?` — the position of remaining rows can't shift underneath it, and it's also faster (keyset seek, no offset scan). Rules: don't add your own `orderBy` (it orders by the key itself), and pass the column/alias explicitly when it isn't `id`. **Default to `chunkById()` over `chunk()` whenever a primary key exists** — which is essentially always.

### 4. `lazy()` and LazyCollection internals

```php
foreach (Invoice::where('status', 'issued')->lazy(1000) as $invoice) {
    $gateway->sync($invoice);   // one model in scope at a time
}
```

`lazy()` (and `lazyById()`, which shares `chunkById`'s keyset behavior — same trap-avoidance rules apply) returns a `LazyCollection`: a collection facade over a **PHP generator**. Internally it runs the same chunked queries as `chunk()`/`chunkById()`, but instead of pushing a callback, it *yields* models one by one:

```php
// Simplified essence of what lazy() wraps
function employeeGenerator(int $chunkSize): Generator {
    $lastId = 0;
    do {
        $rows = Employee::where('id', '>', $lastId)->orderBy('id')->limit($chunkSize)->get();
        foreach ($rows as $row) {
            yield $row;                 // execution pauses here until consumer asks for next
            $lastId = $row->id;
        }
    } while ($rows->isNotEmpty());
}
```

Why this matters: `LazyCollection` supports nearly the full Collection API (`filter`, `map`, `each`, `takeWhile`, `remember`…) but evaluates **item by item on demand** instead of materializing intermediate arrays. Chaining `->filter()->map()` on a normal Collection of 1M items creates two more 1M-item arrays; on a LazyCollection it creates none — each model flows through the whole pipeline before the next is fetched:

```php
Employee::lazy(1000)
    ->filter(fn ($e) => $e->isEligibleForBonus())
    ->map(fn ($e) => BonusLine::fromEmployee($e))
    ->each(fn ($line) => $writer->writeRow($line->toArray()));
// Peak memory ≈ one chunk + one model, regardless of table size
```

Beware terminal operations that must see everything: `->count()`, `->sortBy()`, `->groupBy()`, `->all()` materialize the sequence and reinstate O(N) memory. A `LazyCollection` is also single-pass unless you call `->remember()` (which then caches — and re-accumulates memory).

### 5. `cursor()` — one query, streamed hydration

```php
foreach (LeaveRequest::where('status', 'approved')->cursor() as $request) {
    $ledger->credit($request);
}
// Exactly ONE query: select * from leave_requests where status = 'approved'
```

`cursor()` executes a single query and hydrates **one Eloquent model at a time** from the underlying PDO statement via a generator. PHP-side memory holds one model regardless of row count.

The honest caveat: with the default `PDO::MYSQL_ATTR_USE_BUFFERED_QUERY = true`, the MySQL client library still buffers the **raw result set** (untyped strings, far smaller than models, but still O(N) bytes) in the PHP process. So `cursor()` slashes *hydration* memory, not necessarily *driver* memory. For truly flat memory on huge tables you either use unbuffered queries (with their own restriction: no other query may run on that connection until the result is fully consumed — awkward if your loop writes via the same connection) or prefer `lazy()`, which keeps both sides bounded via chunked queries. Postgres (`pgsql`) fetches progressively and does not have this buffering issue in the same way.

Other `cursor()` limits: you cannot eager load relations onto it (`with()` is ignored per-row — touching a relation in the loop is N+1), so it fits flat single-table streams best.

### 6. Offset pagination vs cursor pagination

```sql
-- Offset: page 40,000 of an audit log
select * from audit_logs order by id desc limit 25 offset 999975;
-- MySQL must READ AND DISCARD 999,975 rows before returning 25. Every. Page.
```

Offset cost grows linearly with page depth; deep pages on big tables take seconds and get worse under write load (rows shift between page loads → duplicates/skips). Keyset ("cursor") pagination seeks directly:

```sql
select * from audit_logs where id < 4820113 order by id desc limit 25;  -- index seek, O(log N)
```

Laravel builds this in:

```php
// API / infinite scroll — returns next_cursor / prev_cursor tokens
$logs = AuditLog::orderBy('id', 'desc')->cursorPaginate(25);
```

Trade-offs: cursor pagination needs a deterministic, indexed ordering (append a unique tiebreaker like `id` when sorting by non-unique columns such as `created_at`), and it cannot jump to "page 73" — only next/previous. For admin grids that genuinely need numbered pages, keep `paginate()` but cap the max page; for feeds, exports, and infinite scroll, cursor pagination is strictly better.

### 7. Memory comparison — 1M-row payroll export

Scenario: stream 1,000,000 `payroll_entries` rows (avg 350 bytes/row raw) to a CSV from a queue worker. MySQL 8, `memory_limit=512M`. Representative measurements:

| Strategy | Queries | Peak PHP memory | Wall time | Outcome |
|---|---|---|---|---|
| `get()` | 1 | ~2.4 GB | — | ❌ OOM at ~200k rows |
| `chunk(1000)` | 1,000 | ~28 MB | ~95 s | ✅ but offsets slow later chunks |
| `chunkById(1000)` | 1,000 | ~28 MB | ~62 s | ✅ keyset seeks stay fast |
| `lazy(1000)` (`lazyById`) | 1,000 | ~24 MB | ~64 s | ✅ best ergonomics (pipeline style) |
| `cursor()` (buffered mysql) | 1 | ~410 MB* | ~58 s | ⚠ driver buffers raw rows |
| `cursor()` + `toBase()` unbuffered | 1 | ~9 MB | ~51 s | ✅ fastest, but connection restrictions |

\* one model hydrated at a time, but the buffered client holds the whole raw result set. Numbers vary with schema/hardware — the *shape* (O(N) vs O(chunk) vs O(1)) is what to remember.

**Default recommendation:** `lazyById()` for jobs that read-and-update, `lazy()`/`chunkById()` for exports, `cursor()` for medium result sets (≤ a few hundred MB raw) where single-query speed matters.

## Real-World Use Cases

- **Payroll export (HRMS)** — month-end job streams 1M+ payroll entries to SFTP as CSV: `lazyById(2000)` keeps the worker under 64 MB where `get()` OOM'd.
- **Invoice reminder batch (ERP)** — nightly job flags overdue invoices and updates `reminder_sent_at`: must be `chunkById`/`lazyById` because the WHERE clause (`reminder_sent_at IS NULL`) is mutated by the job itself.
- **CRM deduplication sweep** — stream all contacts through a fuzzy matcher with `lazy()`, pushing candidate pairs to a queue, without ever holding the contact table in memory.
- **Tenant offboarding (SaaS)** — GDPR export of every record belonging to a tenant: chunked reads per table feeding a streamed ZIP writer; memory stays flat no matter the tenant's size.
- **Audit-log API** — mobile app infinite scroll over 300M audit rows uses `cursorPaginate()`; the old `paginate()` version took 11 s at page 5,000, cursor version is ~15 ms at any depth.

## Best Practices

| Practice | Why |
|---|---|
| Default to `chunkById()`/`lazyById()`, not `chunk()`/`lazy()` | Immune to the shifting-offset trap; faster via keyset seeks |
| Never modify the filtered column inside plain `chunk()` | Rows silently skipped — the classic batch-job data bug |
| Keep chunk size 500–2,000 for OLTP databases | Balances round-trips against per-chunk memory and lock time |
| Wrap per-chunk work in its own transaction, not one giant one | Bounded undo log, releases locks, restartable on failure |
| Use `cursorPaginate()` for feeds, exports, infinite scroll | O(log N) page fetch at any depth; stable under concurrent writes |
| Add a unique tiebreaker column to cursor-paginated ordering | Non-unique `created_at` alone causes skipped/duplicated rows |
| Avoid `count()`, `sortBy()`, `groupBy()` on LazyCollections | They materialize the whole sequence and restore O(N) memory |
| Dispatch heavy per-row work to queued jobs; stream only IDs | Keeps the iterator loop fast and each unit retryable |
| Disable Telescope/Debugbar and `DB::enableQueryLog()` in batch jobs | Query logging itself accumulates O(queries) memory |

## Common Mistakes

**Mutating the WHERE column inside `chunk()`**

```php
// ❌ skips ~half the matching rows (offset over a shrinking set)
Invoice::where('status', 'draft')->chunk(200, function ($invoices) {
    $invoices->each->update(['status' => 'issued']);
});

// ✅ keyset chunking is stable under mutation
Invoice::where('status', 'draft')->chunkById(200, function ($invoices) {
    $invoices->each->update(['status' => 'issued']);
});
```

**Ordering `chunkById()` by another column**

```php
// ❌ custom order conflicts with the id-keyset mechanism — wrong/missed rows
Employee::orderBy('name')->chunkById(500, $callback);

// ✅ chunkById owns the ordering; sort downstream if needed
Employee::chunkById(500, $callback);
```

**Expecting eager loading to work with `cursor()`**

```php
// ❌ with() is useless here — each ->employee access is a fresh query (N+1)
foreach (LeaveRequest::with('employee')->cursor() as $request) {
    $names[] = $request->employee->name;
}

// ✅ lazy() runs chunked queries, so eager loading works per chunk... but note:
// lazy() yields models one-by-one; use chunkById to eager load per batch:
LeaveRequest::with('employee')->chunkById(1000, function ($requests) use (&$names) {
    foreach ($requests as $request) {
        $names[] = $request->employee->name;   // loaded, no extra query
    }
});
```

**Materializing a LazyCollection by accident**

```php
// ❌ sortBy() pulls all 1M rows into memory — lazy() gained nothing
$top = Employee::lazy()->sortBy('salary')->take(10);

// ✅ let the database sort using its index
$top = Employee::orderByDesc('salary')->limit(10)->get();
```

**Deep OFFSET pagination on a huge table**

```php
// ❌ page 20,000 forces MySQL to scan+discard 499,975 rows
AuditLog::latest('id')->paginate(25);

// ✅ cursor pagination seeks by key at any depth
AuditLog::orderByDesc('id')->cursorPaginate(25);
```

## Performance Considerations

- **Chunk size tuning**: below ~200, round-trip overhead dominates (1M rows @ 100 = 10,000 queries); above ~5,000, per-chunk memory and row-lock windows grow. 1,000–2,000 is the sweet spot for typical OLTP row widths. Measured on the payroll export: `chunkById(100)` ~140 s, `chunkById(1000)` ~62 s, `chunkById(5000)` ~58 s but 5× chunk memory.
- **`chunk()` vs `chunkById()` speed**: on 1M rows the final `chunk()` queries each discard ~1M rows (**~95 s total**); `chunkById()` seeks by PK (**~62 s**). The gap widens with table size.
- **Hydration cost is real**: building Eloquent models is ~3–5× slower and heavier than stdClass rows. For pure exports combine streaming with `toBase()` or `DB::table()` — the payroll export dropped **~62 s → ~38 s** and per-row memory by ~60% switching to query-builder rows (Lesson 4 covers `toBase()`).
- **Transactions**: one transaction around a million updates bloats the undo/redo logs and holds locks for minutes. Commit per chunk; make the job idempotent (status flags / `whereNull` guards) so a mid-run crash restarts cleanly.
- **Replica lag trap**: long streaming reads against a read replica can be killed by replica timeouts or see stale data; for correctness-critical batches read from primary or snapshot.
- **Don't log a million queries**: Telescope/Debugbar/`DB::enableQueryLog()` grow memory linearly with query count — disable them in long-running jobs (`Telescope::stopRecording()`), or the observer OOMs before the work does.

## Security Considerations

- **Exports are data-exfiltration surfaces.** A streamed "all employees" CSV must apply the same tenant scoping and field-level rules as the UI — global scopes on the models you stream, and explicit column selection so `national_id`/salary never enter the file unless the requester's role permits.
- **Cursor tokens leak ordering values.** Laravel's cursor is base64-encoded column values (`id`, timestamps). Don't order cursor pagination by sensitive columns (salary, SSN-derived keys) — the cursor exposes them. Treat cursors as opaque but not secret-safe.
- **Long-lived jobs and permission drift**: a 40-minute export authorized at dispatch time may outlive a permission revocation. Re-verify authorization at execution (in the job's `handle()`), not only at dispatch.
- **Rate-limit and audit export endpoints**: streaming endpoints that accept filters can be abused to enumerate a tenant's entire dataset; log who exported what, when, and how many rows.
- **Temp files**: chunked CSV/ZIP writers spill to disk — write to non-public storage, name unpredictably, and delete in a `finally` block so payroll data doesn't linger in `/tmp`.

## Hands-On Exercises

1. **Measure the baseline.** Seed 200k `payroll_entries`. Write an artisan command that exports them to CSV with `get()`, logging `memory_get_peak_usage(true)`. Lower `memory_limit` until it fails; record the threshold.
2. **Fix it four ways.** Re-implement the export with `chunkById(1000)`, `lazy(1000)`, `cursor()`, and `DB::table()->lazyById()`. Produce your own version of this lesson's comparison table (queries / peak memory / wall time).
3. **Reproduce the chunking trap.** Seed 10k employees with `status = 'pending'`. Flip status inside plain `chunk()` and count how many were actually processed. Repeat with `chunkById()`. Write the explanation in your own words in the command's docblock.
4. **Cursor-paginate the audit log.** Build an `/api/audit-logs` endpoint with `cursorPaginate(50)` ordered by `id desc`, returning `next_cursor`. Compare response time against `paginate()` at page 1 and page 2,000 (seed 1M rows; use `Benchmark::dd()`).
5. **Lazy pipeline.** Using `LazyCollection`, stream a 500 MB application log file (`LazyCollection::make` with `fgets`), filter lines containing `payment.failed`, map to structured arrays, and insert in 500-row batches — under 32 MB peak memory.

## Mini Project

**"Year-End Compensation Statement Generator"** — an artisan command + queued job that renders one PDF statement per active employee.

Requirements checklist:

- [ ] `php artisan statements:generate {year}` dispatches one queued job per 500 employees using `lazyById()` over active employees (IDs only)
- [ ] Each job loads its 500 employees *with* eager-loaded salary components (no N+1 — budget test included)
- [ ] Progress tracked in a `statement_batches` table updated per chunk; command is safely re-runnable (skips employees with an existing statement for the year)
- [ ] Peak worker memory stays under 128 MB with 100k employees (assert via logging `memory_get_peak_usage`)
- [ ] Per-chunk DB transaction; a mid-run failure loses at most one chunk
- [ ] Query logging/Telescope disabled inside the job

## Enterprise Project Example

ERP month-end close: mark overdue invoices, accrue penalties, and emit a ledger file.

```php
// invoices: id, tenant_id, customer_id, status, due_at, total_cents, penalty_cents
//   index: (tenant_id, status, due_at), primary key id

class AccrueOverduePenalties implements ShouldQueue
{
    public function __construct(public readonly int $tenantId) {}

    public function handle(LedgerWriter $ledger): void
    {
        Invoice::query()
            ->where('tenant_id', $this->tenantId)
            ->where('status', 'issued')
            ->where('due_at', '<', now())
            ->lazyById(1000)                       // keyset — safe while we mutate status
            ->each(function (Invoice $invoice) use ($ledger) {
                DB::transaction(function () use ($invoice, $ledger) {
                    $penalty = $invoice->calculatePenalty();
                    $invoice->update([
                        'status'        => 'overdue',
                        'penalty_cents' => $penalty,
                    ]);
                    $ledger->append($invoice, $penalty);   // streamed file write
                });
            });
    }
}
```

The first production version used `->get()` and died at ~380k invoices (**~1.9 GB, OOM**); the second used `chunk()` and silently skipped ~48% of invoices (status mutation + offset). The `lazyById()` version processes 1M invoices in **~9 minutes at ~70 MB peak**, is restartable (already-`overdue` rows drop out of the WHERE), and each invoice commits atomically.

## Interview Questions

1. **Why does `chunk()` skip rows when you update the filtered column?** It paginates with LIMIT/OFFSET over a live query; updating rows out of the filter shrinks the result set, so the next OFFSET jumps over unprocessed rows. `chunkById()` uses `WHERE id > lastId` keyset pagination, which is stable under mutation.
2. **`lazy()` vs `cursor()` — same thing?** No. `lazy()` runs many chunked queries and yields models via a generator (memory O(chunk)); `cursor()` runs one query and hydrates row-by-row — but on buffered MySQL the raw result set still sits in client memory, so its footprint is O(result bytes), not O(1).
3. **What is a LazyCollection under the hood?** A Collection API wrapped around a PHP generator; each pipeline stage (`filter`, `map`) is applied per item on demand, so no intermediate arrays are materialized. Single-pass unless `remember()` is used.
4. **Which LazyCollection operations destroy the memory benefit?** Anything requiring the full sequence: `sortBy`, `groupBy`, `count`, `all`, `reverse`, `unique` (unbounded). Push those into SQL instead.
5. **Why does offset pagination degrade on large tables?** `LIMIT 25 OFFSET 1,000,000` makes the engine read and discard a million rows first — O(offset) per page — and concurrent inserts shift rows between pages causing duplicates/skips. Keyset (`cursorPaginate`) seeks by indexed value: O(log N) at any depth.
6. **When is `paginate()` still the right choice?** Numbered-page admin grids where users jump to arbitrary pages and totals matter, on tables small enough (or filtered enough) that deep offsets never occur. Cap max page depth defensively.
7. **How do you keep a million-row batch job restartable?** Idempotent row selection (status flag / `whereNull` marker checked in the WHERE), keyset iteration, per-chunk transactions, and progress checkpoints — a crash loses at most one chunk and a re-run continues naturally.
8. **A queue worker OOMs during a big export even though you used `cursor()` on MySQL — likely cause?** Buffered PDO: the client buffers the entire raw result set; also check Telescope/query-log accumulation. Fix with `lazyById()` (or unbuffered connection) and stop query recording in the job.

## Laravel Documentation References

- https://laravel.com/docs/12.x/eloquent#chunking-results
- https://laravel.com/docs/12.x/eloquent#chunking-using-lazy-collections
- https://laravel.com/docs/12.x/eloquent#cursors
- https://laravel.com/docs/12.x/collections#lazy-collections
- https://laravel.com/docs/12.x/queries#chunking-results
- https://laravel.com/docs/12.x/pagination#cursor-pagination
- https://laravel.com/docs/12.x/queues#job-batching

## Additional Resources

- PHP manual: Generators (`yield`) — the primitive beneath LazyCollection and cursor()
- Article: "Efficient Pagination Using Deferred Joins" (Aaron Francis / PlanetScale) — offset pagination internals and remedies
- Video: Aaron Francis, "Blazing Fast Pagination" — keyset vs offset with benchmarks
- Package: `openspout/openspout` — streaming CSV/XLSX writer that pairs naturally with `lazyById()`
- Package: `laravel/horizon` — memory monitoring for the queue workers running these jobs
- Book: *SQL Performance Explained* (Markus Winand) — chapter on keyset pagination; use-the-index-luke.com for the free companion
