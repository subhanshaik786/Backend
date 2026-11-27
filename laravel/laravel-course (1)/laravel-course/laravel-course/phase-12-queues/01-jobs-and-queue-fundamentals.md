# Phase 12 · Lesson 1 — Jobs & Queue Fundamentals

> **Phase 12 — Queues** · Estimated time: **5 hours**

## Learning Objectives

- [ ] Explain why queues exist and what they do to response times and reliability
- [ ] Compare queue drivers (sync, database, redis, sqs) and pick per environment
- [ ] Create jobs and understand payload serialization and `SerializesModels`
- [ ] Use delayed dispatch, multiple queues, and worker priority ordering
- [ ] Run workers correctly: `queue:work` flags, and the timeout vs retry_after relationship
- [ ] Dispatch after database commits and explain the race it prevents
- [ ] Apply job middleware: rate limiting and `WithoutOverlapping`
- [ ] Enforce unique jobs and know where uniqueness is tracked

## Why This Topic Exists

A web request has a hard budget: the user is watching a spinner. Sending a welcome email takes 800 ms through SES; generating a payslip PDF takes 2 s; syncing an employee to the payroll provider's API takes whatever their API feels like today. Do these inline and every action inherits the latency and the failure modes of its slowest side effect — one SMTP hiccup and "Approve Leave" returns a 500 even though the approval itself succeeded.

Queues split work into "must happen before we respond" and "must happen soon, reliably". The request records intent and returns; workers execute the rest with retries, backoff, and isolation. This is the backbone of every serious enterprise app — payroll runs, report generation, imports, notifications all live on queues.

## Theory

### 1. Sync vs Async — What the User Feels

```
SYNCHRONOUS — everything inside the request
Client ──► POST /leave-requests/42/approve
           ├─ update status          ( 10 ms)
           ├─ send email to employee (800 ms)  ◄─ SMTP is slow today…
           ├─ recalc leave balance   ( 40 ms)
           ├─ call payroll API       (1200 ms) ◄─ …their API too
           └─ write audit log        ( 15 ms)
Client ◄── 200 OK after ~2,065 ms   (and a 500 if ANY step failed)

ASYNCHRONOUS — record intent, respond, workers do the rest
Client ──► POST /leave-requests/42/approve
           ├─ update status          (10 ms)
           └─ push 3 jobs to queue   ( 2 ms)
Client ◄── 200 OK after ~12 ms
                     │
        ┌────────────┴─────────────┐
        ▼            ▼             ▼
   [worker 1]   [worker 2]    [worker 3]
   send email   payroll API   audit log     ◄─ each retried independently on failure
```

Two wins, not one: **latency** (12 ms vs 2 s) and **reliability** (a failing side effect retries in the background instead of failing the user's action).

### 2. Queue Drivers Compared

| Driver | Backing store | Throughput | Delayed jobs | Ordering | Ops burden | Use when |
|---|---|---|---|---|---|---|
| `sync` | none — runs inline | n/a | ignored | n/a | none | local dev quick checks; **never** production |
| `database` | `jobs` table | low–medium (polling, row locks) | yes | FIFO-ish | none extra (you have a DB) | small apps, low volume, no Redis available |
| `redis` | Redis lists/sorted sets | high | yes | FIFO per queue | run/manage Redis | the default for self-hosted enterprise apps; required for Horizon |
| `sqs` | AWS SQS | very high, managed | yes (≤15 min native) | best-effort (standard) | IAM + queue config | AWS-native deployments, spiky scale, zero queue infrastructure |

Notes that matter in interviews and production:

- `database` driver puts queue write load on your primary DB and polls it; fine at hundreds of jobs/minute, painful at thousands.
- SQS standard queues deliver *at least once* and roughly ordered — your jobs must be idempotent (they should be anyway).
- Driver choice is config (`QUEUE_CONNECTION=redis`); code is identical. Start local with `database`, ship with `redis`.

### 3. Creating and Dispatching Jobs

```bash
php artisan make:job GeneratePayslipPdf
```

```php
final class GeneratePayslipPdf implements ShouldQueue
{
    use Queueable;   // Laravel 12 consolidates Dispatchable/InteractsWithQueue/SerializesModels here

    public function __construct(
        public Employee $employee,
        public PayrollRun $run,
    ) {}

    public function handle(PayslipRenderer $renderer): void   // dependencies injected here
    {
        $pdf = $renderer->render($this->employee, $this->run);

        Storage::disk('hr-documents')->put(
            "payslips/{$this->employee->tenant->ulid}/{$this->run->period}/{$this->employee->id}.pdf",
            $pdf
        );
    }
}

// Dispatching
GeneratePayslipPdf::dispatch($employee, $run);                      // queue it
GeneratePayslipPdf::dispatch($employee, $run)->onQueue('reports');  // named queue
GeneratePayslipPdf::dispatchSync($employee, $run);                  // run NOW, inline (rare: CLI tools, tests)
GeneratePayslipPdf::dispatchIf($run->isFinalized(), $employee, $run);
```

### 4. Payload Serialization and `SerializesModels`

When a job is pushed, Laravel serializes the job object into the queue payload. Eloquent models get special treatment via `SerializesModels` (included in `Queueable`):

```
dispatch()                              worker picks up payload
   │                                        │
   ├─ Employee #118 (loaded model)          ├─ ModelIdentifier {class, id, connection}
   │      ▼                                 │      ▼
   └─ stored as ModelIdentifier ────────────└─ Employee::findOrFail(118)  ◄─ FRESH from DB
```

Consequences you must internalize:

- **The model is re-fetched at run time.** Changes made after dispatch are visible to the job — usually what you want (job sees current truth), occasionally surprising (a "send old value" job must capture the value, not the model).
- **Unsaved attribute changes and loaded relations are not part of the payload.** Pass scalars for point-in-time data: `public string $previousStatus`, not a dirty model.
- **Deleted model ⇒ `ModelNotFoundException`** when the worker deserializes; the job fails. Guard with `deleteWhenMissingModels`:

```php
public bool $deleteWhenMissingModels = true;   // employee deleted? silently drop the job
```

- Everything else in the constructor is plain `serialize()`d — keep payloads small (IDs and scalars), never a 5 MB parsed CSV. Big data goes to storage; the job gets the path.

### 5. Delayed Jobs, Multiple Queues, Priorities

```php
// Delay: send onboarding survey 3 days after joining
SendOnboardingSurvey::dispatch($employee)->delay(now()->addDays(3));

// Multiple queues: separate lanes for different urgency/SLAs
SendLeaveApprovalNotification::dispatch($leave)->onQueue('notifications'); // user-facing, fast
GeneratePayslipPdf::dispatch($employee, $run)->onQueue('reports');         // heavy, slower
SyncEmployeeToPayrollProvider::dispatch($employee)->onQueue('integrations');
```

Priority is a **worker** concept, not a queue property — the worker drains queues in the order listed:

```bash
php artisan queue:work redis --queue=notifications,default,reports
# notifications emptied first, then default, then reports
```

Typical enterprise topology: one worker pool for `notifications,default` (many fast workers), a separate pool for `reports` (few workers, high memory/timeout), one for `integrations` (rate-limited third parties). Separation means a payroll run queuing 5,000 PDFs cannot delay password-reset emails.

### 6. Running Workers — Flags That Matter

```bash
php artisan queue:work redis \
  --queue=notifications,default \
  --tries=3 \            # max attempts per job before failing
  --backoff=10 \         # seconds between retries (jobs can override)
  --timeout=60 \         # kill the job process after 60s
  --max-jobs=1000 \      # restart worker after N jobs (defends against leaks)
  --max-time=3600 \      # restart worker after N seconds
  --memory=256           # restart if memory exceeded (checked between jobs)
```

- `queue:work` boots the framework **once** and holds it in memory — fast, but code changes are invisible until restart (hence `queue:restart` on deploy; covered next lesson). `queue:listen` re-boots per job: slow, dev only.
- Workers die; supervise them. `Supervisor` on VMs, container restart policies on ECS/K8s, Horizon supervisors on Redis.

**timeout vs retry_after — the relationship everyone gets wrong.**

- `--timeout` (worker): how long a job may run before the worker kills it.
- `retry_after` (config/queue.php, per connection): how long the queue waits before assuming the worker died and **re-releasing the job to another worker**.

```
RULE: retry_after MUST be greater than your longest --timeout.

retry_after = 90, timeout = 120  ❌
  t=0    worker A picks job (slow PDF batch)
  t=90   queue: "A must be dead" → releases job → worker B starts SAME job
  t=90+  A and B both processing → duplicate payslips, double emails

retry_after = 180, timeout = 120 ✅
  A is killed at 120 if stuck; release at 180 only happens if A truly died.
```

For SQS the equivalent of `retry_after` is the queue's Visibility Timeout, configured in AWS, not in Laravel.

### 7. Dispatching After DB Commits

The classic race:

```php
DB::transaction(function () use ($data) {
    $employee = Employee::create($data);
    SyncEmployeeToPayrollProvider::dispatch($employee);   // pushed IMMEDIATELY
    // ... more work, transaction still open ...
});
// Fast worker picks the job BEFORE commit → Employee #118 not visible → ModelNotFoundException
```

Fixes, in order of preference:

```php
// 1. Global default — config/queue.php, per connection
'redis' => [
    // ...
    'after_commit' => true,   // all dispatches inside transactions wait for commit
],

// 2. Per dispatch
SyncEmployeeToPayrollProvider::dispatch($employee)->afterCommit();

// 3. Per job class
public bool $afterCommit = true;
```

With `after_commit`, a rolled-back transaction also means the job is **never dispatched** — exactly right: no employee row, no sync job. Set the global default to `true` in enterprise apps and never think about this bug class again.

### 8. Job Middleware

Middleware wraps `handle()` like HTTP middleware wraps controllers — cross-cutting queue concerns live here, not inside job logic.

```php
use Illuminate\Queue\Middleware\RateLimited;
use Illuminate\Queue\Middleware\WithoutOverlapping;

// Job class
public function middleware(): array
{
    return [
        // Third-party API allows 60 calls/min — define limiter in AppServiceProvider
        (new RateLimited('payroll-provider'))->releaseAfter(30),

        // Never run two balance recalcs for the SAME employee concurrently
        (new WithoutOverlapping($this->employee->id))
            ->releaseAfter(10)      // blocked instance retried in 10s
            ->expireAfter(180),     // lock auto-expires (crash safety)
    ];
}

// AppServiceProvider::boot()
RateLimiter::for('payroll-provider', fn () => Limit::perMinute(60));
```

- `RateLimited` releases (not fails) jobs over the limit — they retry later and **do** consume an attempt; pair with generous `tries` or `retryUntil`.
- `WithoutOverlapping` needs a cache driver supporting locks (redis, memcached, database). Scope the key: per-employee, per-tenant — not global, or you serialize the whole system.

### 9. Unique Jobs

Prevent the *same logical job* from being queued twice — e.g., two admins click "Recalculate leave balances" together:

```php
final class RecalculateLeaveBalances implements ShouldQueue, ShouldBeUnique
{
    use Queueable;

    public function __construct(public Tenant $tenant) {}

    public int $uniqueFor = 3600;                       // lock TTL safety net

    public function uniqueId(): string
    {
        return 'leave-recalc:'.$this->tenant->id;       // uniqueness is PER TENANT
    }
}
```

- Uniqueness is enforced with a **cache lock** at dispatch time (driver must support locks); duplicate dispatches are dropped silently.
- The lock releases when the job completes or fails terminally — `uniqueFor` is the crash safety net.
- `ShouldBeUniqueUntilProcessing` releases the lock when the job **starts** instead — allows re-queuing while one is running.
- Distinguish from `WithoutOverlapping`: unique = "don't enqueue a duplicate"; overlapping = "don't *run* two at once". They compose.

## Real-World Use Cases

| Scenario | Queue design |
|---|---|
| HRMS: leave approved | Notification job on `notifications`; balance recalc with `WithoutOverlapping($employeeId)`; audit job on `default` |
| Payroll: month-end run for 5,000 employees | 5,000 `GeneratePayslipPdf` jobs on `reports` queue, dedicated worker pool (batching in Lesson 2) |
| ERP: nightly stock sync to marketplace API | `RateLimited('marketplace')` middleware honoring the vendor's 120 req/min limit |
| CRM: bulk email campaign | Delayed dispatch spread over hours; unique job per (campaign, contact) prevents double sends |
| SaaS: tenant CSV employee import | One import job per file (path in payload, not contents), `ShouldBeUnique` per file checksum |
| Onboarding sequence | Day-0 welcome now; day-3 survey via `delay()`; day-30 review scheduling via `delay()` |

## Best Practices

| Practice | Why |
|---|---|
| `after_commit => true` globally | Kills the dispatch-before-commit race everywhere at once |
| Small payloads: IDs and scalars, paths not blobs | Redis memory, fast (de)serialization, no stale-model illusions |
| Named queues by workload class, separate worker pools | Heavy jobs cannot starve user-facing ones; independent scaling |
| `retry_after` > longest `--timeout` (rule of thumb: +2×) | Prevents duplicate concurrent execution of one job |
| Every job idempotent | At-least-once delivery is reality on every driver |
| `--max-jobs` / `--max-time` / `--memory` on workers | Long-lived PHP leaks; planned restarts beat OOM kills |
| Type-hint dependencies in `handle()`, not constructor | Constructor state is serialized; services must not be |
| One job = one responsibility | A 5-step job that fails at step 4 retries steps 1–3 too |

## Common Mistakes

**Fat payloads**

```php
// ❌ Serializes the whole parsed spreadsheet into Redis
ImportEmployees::dispatch($rows);            // $rows = 20k arrays

// ✅ Payload is a path + tenant id; the job streams the file
ImportEmployees::dispatch($tenant->id, $storedCsvPath);
```

**Passing point-in-time data as a model**

```php
// ❌ SerializesModels refetches — by run time, status already changed; email says "approved" twice
NotifyStatusChange::dispatch($leaveRequest);

// ✅ Capture the transition as scalars at dispatch time
NotifyStatusChange::dispatch($leaveRequest->id, from: 'pending', to: 'approved');
```

**Dispatching inside an open transaction without afterCommit**

```php
// ❌ Worker may run before commit → ModelNotFoundException (or worse, stale reads)
DB::transaction(function () use ($data) {
    $invoice = Invoice::create($data);
    SendInvoiceToCustomer::dispatch($invoice);
});

// ✅
SendInvoiceToCustomer::dispatch($invoice)->afterCommit();   // or after_commit => true in config
```

**Constructor-injecting services**

```php
// ❌ Tries to serialize a PDF renderer (and its sockets/handles) into the payload
public function __construct(private PayslipRenderer $renderer, public Employee $employee) {}

// ✅ Data in constructor, services in handle()
public function __construct(public Employee $employee) {}
public function handle(PayslipRenderer $renderer): void { ... }
```

**timeout ≥ retry_after**

```ini
; ❌ retry_after=60 while --timeout=120: jobs running >60s get duplicated
; ✅ config/queue.php: 'retry_after' => 300, worker: --timeout=120
```

## Performance Considerations

- **Worker count is your throughput dial**: jobs/sec ≈ workers ÷ avg job time. 8 workers × 250 ms jobs ≈ 32 jobs/sec. Measure, then scale pools per queue.
- **`queue:work` vs `queue:listen`**: `work` keeps the framework booted (~30–80 ms saved per job); `listen` is only for local iteration.
- **Redis over database driver at scale**: the database driver polls and takes row locks; at thousands of jobs/minute it contends with your application queries.
- **Delayed jobs on Redis** sit in a sorted set and are migrated to the ready list by workers — cheap. On the database driver, they add polling load.
- **Chunk mega-work into many small jobs** (one per employee, not one per payroll run): parallelism across workers, cheap retries, granular failure.
- **Watch queue depth, not just worker CPU**: a growing `notifications` backlog with idle `reports` workers means your pool split is wrong.

## Security Considerations

- **Payloads are readable** in Redis/DB by anyone with infra access — never put passwords, tokens, or raw PII in job properties; pass IDs and re-fetch inside the job. (`ShouldBeEncrypted` exists for the rare justified exception.)
- **Jobs run with no authenticated user.** `auth()->user()` is null in a worker. Pass the acting user's ID explicitly and re-check authorization *inside* the job — permissions may have changed between dispatch and execution.
- **Re-validate tenant scope in the job**: a job that receives `$employeeId` must confirm the employee still belongs to the expected tenant before touching data — defense against confused-deputy bugs in multi-tenant systems.
- **Don't log payloads wholesale** — they may contain personal data; log job class + key IDs.
- **Rate-limit externally triggered dispatches** (webhooks, public forms) so an attacker cannot flood your queue into a denial of service.

## Hands-On Exercises

1. **First job.** Create `SendWelcomeEmail` dispatched on employee creation. Run it with `QUEUE_CONNECTION=database`, watch the `jobs` table row appear and disappear, then switch to `redis` and confirm identical behavior with zero code change.
2. **Serialization proof.** Dispatch a job carrying an `Employee`, then rename the employee *before* starting the worker. Log the name inside `handle()` — explain the output. Repeat with the name passed as a string constructor arg.
3. **Priority lanes.** Configure `notifications` and `reports` queues. Enqueue 20 slow report jobs then 5 notification jobs; run one worker with `--queue=notifications,reports` and verify from logs that notifications jump the line.
4. **Race reproduction.** Remove `after_commit`, dispatch inside a transaction with a deliberate `sleep(2)` before commit, and run a worker — capture the `ModelNotFoundException`. Re-enable `afterCommit()` and show it disappears.
5. **Overlap control (hard).** `RecalculateLeaveBalance` with `WithoutOverlapping($employeeId)`: dispatch 10 copies for one employee and 10 for another; prove per-employee serialization but cross-employee parallelism via timestamped logs. Add `ShouldBeUnique` and show duplicate dispatches are dropped.

## Mini Project — Employee CSV Import Pipeline

Queue-first import used by every tenant.

Requirements checklist:

- [ ] Upload stores CSV to the `imports` disk; controller dispatches `ImportEmployees` (tenant id + path only) `afterCommit()`
- [ ] Job streams the CSV with `chunk`-style reading; one nested `RegisterImportedEmployee` job per row on the `imports` queue
- [ ] `ShouldBeUnique` on the parent job keyed by file checksum (double-click safe)
- [ ] Per-row jobs idempotent via `updateOrCreate` on `(tenant_id, employee_code)`
- [ ] `imports` worker pool documented: `--tries=3 --backoff=15 --timeout=30`, `retry_after=90`
- [ ] Import status row (`pending/processing/completed`) updated by the jobs; Inertia page polls it
- [ ] Tests: `Queue::fake()` asserts dispatch chain; one integration test with a real worker via `queue:work --once`

## Enterprise Project Example — Leave Approval Fan-Out (HRMS)

```php
// Controller action — the ONLY synchronous work is the state change
public function approve(ApproveLeaveRequest $request, LeaveRequest $leave)
{
    DB::transaction(function () use ($request, $leave) {
        $leave->approve($request->user());          // status + approved_by + timestamp

        NotifyEmployeeOfLeaveDecision::dispatch($leave->id, decision: 'approved')
            ->onQueue('notifications')->afterCommit();

        RecalculateLeaveBalance::dispatch($leave->employee)
            ->onQueue('default')->afterCommit();

        SyncAbsenceToPayrollProvider::dispatch($leave->employee)
            ->onQueue('integrations')->afterCommit();
    });

    return back()->with('success', 'Leave approved.');
}

// The balance job — every fundamental from this lesson in one class
final class RecalculateLeaveBalance implements ShouldQueue
{
    use Queueable;

    public int $tries = 3;
    public bool $deleteWhenMissingModels = true;    // employee offboarded? drop it

    public function __construct(public Employee $employee) {}

    public function middleware(): array
    {
        return [(new WithoutOverlapping($this->employee->id))->expireAfter(120)];
    }

    public function handle(LeaveBalanceCalculator $calculator): void
    {
        $calculator->recalculate($this->employee);  // idempotent: derives from approved leave rows
    }
}
```

Approve responds in ~15 ms; the payroll provider's flaky API retries three times in the background without the HR manager ever seeing an error.

## Interview Questions

1. **What two distinct problems do queues solve?** Latency (respond before slow side effects run) and reliability (side effects retry with backoff in isolation instead of failing the user's request).
2. **How does `SerializesModels` work and why?** Models are reduced to a class+ID identifier at dispatch and re-fetched fresh at run time — keeps payloads tiny and avoids stale data, at the cost of point-in-time values needing explicit scalars.
3. **Explain timeout vs retry_after.** `--timeout` is how long a worker lets a job run before killing it; `retry_after` is how long the broker waits before assuming the worker died and re-releasing the job. `retry_after` must exceed the longest timeout or jobs execute twice concurrently.
4. **Why `afterCommit()` and what happens on rollback?** Dispatch inside a transaction can be consumed before commit (job sees missing/stale rows). With after-commit dispatch, the job is held until commit and never dispatched if the transaction rolls back.
5. **How do queue priorities actually work in Laravel?** They don't exist on the queue itself; workers drain queues in the order given to `--queue=high,default,low`. Real prioritization comes from queue separation plus dedicated worker pools.
6. **`WithoutOverlapping` vs `ShouldBeUnique`?** Unique prevents *enqueuing* a duplicate (lock at dispatch); WithoutOverlapping prevents *concurrent execution* (lock at run). Both need a lock-capable cache and can be combined.
7. **Why must jobs be idempotent?** Every driver is at-least-once: retries after timeout, visibility re-deliveries (SQS), worker crashes after side effect but before ack. Design so running twice equals running once (upserts, state checks, idempotency keys).
8. **database vs redis driver trade-offs?** Database: zero extra infra, transactional with app data, but polling + row locks limit throughput and load the primary DB. Redis: high throughput, blocking pops, Horizon support; requires running Redis and jobs are outside DB transactions (hence after_commit).

## Laravel Documentation References

- https://laravel.com/docs/12.x/queues
- https://laravel.com/docs/12.x/queues#creating-jobs
- https://laravel.com/docs/12.x/queues#dispatching-jobs
- https://laravel.com/docs/12.x/queues#job-middleware
- https://laravel.com/docs/12.x/queues#unique-jobs
- https://laravel.com/docs/12.x/queues#running-the-queue-worker
- https://laravel.com/docs/12.x/queues#queue-priorities

## Additional Resources

- Book: "Laravel Queues in Action" — Mohamed Said (the reference on this topic)
- Laravel Horizon docs (next lesson) — https://laravel.com/docs/12.x/horizon
- Redis docs: lists and sorted sets (how your queues are actually stored)
- AWS SQS visibility timeout documentation
- Supervisor process manager — http://supervisord.org/
- Video: Laracon talks by Mohamed Said on queue internals
