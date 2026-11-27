# Phase 12 · Lesson 2 — Failed Jobs, Batching, Horizon & Best Practices

> **Phase 12 — Queues** · Estimated time: **5 hours**

## Learning Objectives

- [ ] Configure retries deliberately: `tries`, `backoff` strategies, `retryUntil`
- [ ] Handle terminal failure with `failed()` and the `failed_jobs` table; replay with `queue:retry`
- [ ] Orchestrate thousands of jobs with `Bus::batch` (then/catch/finally, progress, cancellation)
- [ ] Chain dependent jobs and know when chains beat batches
- [ ] Run Horizon: supervisors, balancing strategies, metrics, and alerts
- [ ] Apply production queue discipline: small payloads, idempotency, depth monitoring
- [ ] Deploy without eating jobs: `queue:restart` and graceful worker shutdown

## Why This Topic Exists

Lesson 1 made work asynchronous. This lesson makes it **operable**. In production, jobs fail for boring reasons — a mail provider 500s for ten minutes, a payroll API rate-limits you, a deploy restarts a worker mid-job. An enterprise system is judged not by whether failures happen but by what happens next: does the payslip retry with backoff and eventually land, or does it silently vanish while HR assures employees it was sent?

Three capabilities separate hobby queues from production queues: a **failure pipeline** (retries → terminal failure → inspection → replay), **orchestration** (run 5,000 payroll jobs as one trackable unit with completion callbacks), and **observability** (Horizon: who is running what, how deep are the queues, page someone when it drowns).

## Theory

### 1. Retries — tries, backoff, retryUntil

```php
final class SyncEmployeeToPayrollProvider implements ShouldQueue
{
    use Queueable;

    public int $tries = 5;                       // max attempts (first run counts as attempt 1)

    // Exponential-ish backoff: waits between attempts, last value repeats
    public function backoff(): array
    {
        return [10, 60, 300, 900];               // 10s, 1m, 5m, 15m, 15m...
    }
}
```

Time-based alternative — "retry as often as needed until a deadline":

```php
public int $tries = 0;                           // unlimited attempts...

public function retryUntil(): \DateTime
{
    return now()->addHours(6);                   // ...but only within 6 hours
}
```

Choosing:

- **Attempt-based (`tries` + `backoff`)** when each attempt is expensive or failures are likely permanent (bad data). Backoff should grow — hammering a struggling API every 10 seconds makes its outage worse.
- **Deadline-based (`retryUntil`)** for transient-outage scenarios with a business SLA: "attendance must sync before midnight, retry all evening if needed."
- `retryUntil` wins if both are defined. Note: with `RateLimited` middleware, every release consumes an attempt — deadline-based retry pairs better with rate limiting.

Failure flow:

```
attempt 1 ── exception ──► release(backoff[0]) ── attempt 2 ── exception ──► ...
                                                     │
                             attempts exhausted (or retryUntil passed)
                                                     ▼
                                    job marked FAILED (terminal)
                                    ├─ row inserted into failed_jobs (payload + exception)
                                    ├─ failed(Throwable $e) method called on the job
                                    └─ JobFailed event fired (hook for alerting)
```

### 2. Terminal Failure — failed(), failed_jobs, queue:retry

```php
public function failed(\Throwable $e): void
{
    // Runs on a FRESH job instance after the final attempt. Compensate + escalate:
    $this->employee->update(['payroll_sync_status' => SyncStatus::Failed]);

    Notification::route('slack', config('services.slack.ops_webhook'))
        ->notify(new PayrollSyncFailed($this->employee->id, $e->getMessage()));
}
```

Operating the graveyard:

```bash
php artisan queue:failed                 # list: uuid, connection, queue, class, failed_at
php artisan queue:retry 91401d2c-...    # replay one by uuid
php artisan queue:retry --queue=integrations   # replay a whole queue's failures
php artisan queue:retry all              # replay everything (after the outage ends)
php artisan queue:forget 91401d2c-...   # discard one
php artisan queue:prune-failed --hours=168     # scheduled hygiene: drop old rows
```

The `failed_jobs` row stores the **full payload and stack trace** — you can retry a job from last Tuesday after fixing the bug it exposed. Schedule `queue:prune-failed` weekly; the table grows forever otherwise.

### 3. Job Batching — Monthly Payroll for 5,000 Employees

One job per employee (parallel, granular retries) but tracked as one business operation:

```php
// Migration once: php artisan make:queue-batches-table && php artisan migrate

use Illuminate\Bus\Batch;
use Illuminate\Support\Facades\Bus;

public function execute(PayrollRun $run): Batch
{
    $jobs = $run->tenant->employees()->active()->pluck('id')
        ->map(fn (int $id) => new GeneratePayslipPdf($id, $run->id));

    return Bus::batch($jobs)
        ->name("payroll-{$run->period}")
        ->onQueue('reports')
        ->allowFailures()                              // one bad employee ≠ dead batch
        ->progress(function (Batch $batch) {           // fires as jobs complete
            broadcast(new PayrollProgressUpdated($batch->id, $batch->progress()));
        })
        ->then(function (Batch $batch) use ($run) {    // every job succeeded
            $run->markCompleted();
            FinalizePayrollRun::dispatch($run);
        })
        ->catch(function (Batch $batch, \Throwable $e) use ($run) {
            // FIRST failure only — flag for review, batch continues (allowFailures)
            $run->flagForReview($e->getMessage());
        })
        ->finally(function (Batch $batch) use ($run) { // success or not, always runs
            Cache::forget("payroll-lock:{$run->tenant_id}");
        })
        ->dispatch();
}

// Live progress endpoint for the Inertia UI
public function progress(string $batchId)
{
    $batch = Bus::findBatch($batchId);
    abort_unless($batch, 404);

    return response()->json([
        'total'      => $batch->totalJobs,
        'processed'  => $batch->processedJobs(),
        'failed'     => $batch->failedJobs,
        'progress'   => $batch->progress(),            // 0–100
        'finished'   => $batch->finished(),
        'cancelled'  => $batch->cancelled(),
    ]);
}
```

Essentials:

- **`allowFailures()` is almost always right for business batches.** Without it, the first failure cancels the batch; employee #2,741's corrupt data would halt 2,259 remaining payslips.
- Jobs inside a batch use the `Batchable` trait and should check `$this->batch()->cancelled()` early and return.
- `Bus::findBatch()` reads the `job_batches` table — progress survives restarts and is queryable from any process.
- Cancel from the UI: `$batch->cancel()`; remaining jobs see the flag and no-op.
- Callbacks receive no guarantee of *which* worker runs them — keep them small; dispatch follow-up jobs rather than doing heavy work inline.

### 4. Job Chaining — Sequential Dependencies

```php
// Order matters: provision → seed → configure → announce
Bus::chain([
    new ProvisionTenantDatabase($tenant),
    new SeedDefaultRoles($tenant),
    new ConfigureLeavePolicies($tenant),
    new SendTenantReadyEmail($tenant),
])->onQueue('provisioning')
  ->catch(fn (\Throwable $e) => TenantProvisioningFailed::dispatch($tenant->id, $e->getMessage()))
  ->dispatch();
```

- A chain is **sequential**: each job runs only after the previous succeeds; one failure stops the rest (then `catch` runs).
- Batch = parallel siblings; chain = dependent pipeline. They compose: `Bus::batch()` can contain arrays (each array = a chain), and `->chain([...])` can follow a batch via `then()`.

### 5. Horizon — Redis Queue Operations

```bash
composer require laravel/horizon
php artisan horizon:install
php artisan horizon          # replaces all your queue:work invocations (Redis only)
```

Horizon is a supervisor + dashboard for Redis queues: it starts and scales worker pools per your config, records per-job metrics, and exposes `/horizon`.

```php
// config/horizon.php (production excerpt)
'defaults' => [
    'supervisor-app' => [
        'connection' => 'redis',
        'queue' => ['notifications', 'default'],
        'balance' => 'auto',            // shifts workers to the deepest queue
        'autoScalingStrategy' => 'time',// scale by estimated clear time
        'minProcesses' => 2,
        'maxProcesses' => 12,
        'tries' => 3,
        'timeout' => 60,
    ],
    'supervisor-heavy' => [
        'connection' => 'redis',
        'queue' => ['reports', 'imports'],
        'balance' => 'auto',
        'minProcesses' => 1,
        'maxProcesses' => 4,
        'timeout' => 300,               // remember: redis retry_after must exceed this
        'memory' => 512,
    ],
],

'environments' => [
    'production' => ['supervisor-app' => [], 'supervisor-heavy' => []],
    'local'      => ['supervisor-app' => ['maxProcesses' => 3]],
],
```

Balancing strategies:

| Strategy | Behavior | Use |
|---|---|---|
| `simple` | Split workers evenly across queues | Uniform workloads |
| `auto` | Reassign workers toward queue pressure (depth × wait) | Default for mixed workloads |
| `false` | Drain queues strictly in listed order | Hard priority semantics |

Dashboard & metrics: throughput, avg runtime and wait per queue/job class, failed-job browser with stack traces and one-click retry, tags (`public function tags(): array` → `['tenant:'.$id, 'payroll']`) to find a specific tenant's jobs.

Gate access — `/horizon` is an admin tool:

```php
// HorizonServiceProvider
protected function gate(): void
{
    Gate::define('viewHorizon', fn ($user) => $user->hasRole('ops-admin'));
}
```

Alerting: schedule `horizon:snapshot` every 5 minutes for metrics; watch for long waits:

```php
// AppServiceProvider::boot — notify ops if a queue's wait exceeds threshold
Horizon::routeSlackNotificationsTo(config('services.slack.ops_webhook'), '#ops-alerts');

// config/horizon.php
'waits' => ['redis:notifications' => 30, 'redis:reports' => 300],   // seconds
```

Run Horizon itself under Supervisor/systemd/container restart policy — it is the process that must never be down.

### 6. Production Discipline

**Small payloads — pass IDs, fetch fresh.** Covered in Lesson 1; at Horizon scale it also keeps Redis memory flat: 10k queued jobs × 2 KB payload = 20 MB; × 500 KB payload = 5 GB and a Redis eviction incident.

**Idempotency patterns** (at-least-once delivery is a fact, not a risk):

```php
public function handle(): void
{
    // 1. Natural idempotency — derive state, don't increment it
    $balance = $this->employee->approvedLeaveDays();          // recompute from source rows
    $this->employee->leaveBalance()->update(['used' => $balance]);

    // 2. Idempotency key for external side effects
    $key = "payslip-email:{$this->payslip->id}";
    if (! Cache::add($key, true, now()->addDay())) {
        return;                                               // already sent
    }
    Mail::to($this->employee)->send(new PayslipMail($this->payslip));
}
```

**Monitor queue depth, not just failures.** A queue that never fails but grows by 50 jobs/minute is an outage in progress. Watch: depth per queue, oldest-job age (wait time), failure rate, and worker memory. Horizon gives the first three; ship them to your APM for alerting history.

**Graceful deploys — `queue:restart`.** Workers hold old code in memory. After deploying:

```bash
php artisan queue:restart      # sets a cache flag; each worker finishes its CURRENT job, then exits
# supervisor/horizon restarts them → new code loaded
```

Sequence: migrate → `queue:restart` (or `horizon:terminate`) → workers drain current jobs and respawn. Never `kill -9` workers — that abandons in-flight jobs until `retry_after` re-releases them (duplicate execution risk). Ensure your process manager's `stopwaitsecs` exceeds your longest job timeout so SIGTERM drains cleanly.

## Real-World Use Cases

| Scenario | Mechanism |
|---|---|
| Monthly payroll, 5,000 employees | `Bus::batch` with `allowFailures`, progress broadcast to an Inertia progress bar, `then` triggers bank-file generation |
| Tenant onboarding in a SaaS | `Bus::chain`: provision DB → seed roles → configure policies → welcome email; `catch` alerts ops |
| Year-end tax document generation | Batch per tenant, `retryUntil` end of day, failed subset re-run via Horizon UI |
| ERP invoice dispatch to 800 customers | Batch + idempotency key per invoice email; `failed()` flags invoices for manual send |
| Payroll provider outage (4 hours) | Backoff absorbs it; after recovery, `queue:retry --queue=integrations` replays the residue |
| Black-Friday-scale notification spike | Horizon `auto` balancing shifts workers to `notifications`; wait-time alert pages ops at 30 s |

## Best Practices

| Practice | Why |
|---|---|
| Explicit `tries`/`backoff` on every production job | The default (1 try) means any blip = terminal failure |
| Growing backoff for external APIs | Protects the struggling dependency; avoids retry storms |
| `allowFailures()` + per-job `failed()` for business batches | Isolate bad records; keep the run moving |
| `failed()` must compensate AND escalate | A failed sync should mark state and page someone — not just log |
| Schedule `queue:prune-batches` and `queue:prune-failed` | Both tables grow unbounded otherwise |
| Horizon tags per tenant/module | "Show me tenant 42's stuck jobs" in one search |
| Alert on wait time, not only failures | Depth growth is the earliest outage signal |
| `horizon:terminate` in every deploy script | Old code keeps running until workers restart |
| Idempotency keys around external side effects | Retries + at-least-once delivery guarantee duplicates otherwise |

## Common Mistakes

**Default retries in production**

```php
// ❌ tries defaults to 1 — one SES timeout permanently kills the payslip email
final class EmailPayslip implements ShouldQueue { use Queueable; }

// ✅
public int $tries = 5;
public function backoff(): array { return [30, 120, 600]; }
```

**Retrying non-retryable failures**

```php
// ❌ Validation error will fail identically 5 times, then land in failed_jobs anyway
public function handle(): void
{
    $this->provider->submit($this->buildPayload());   // throws InvalidPayload for bad data
}

// ✅ Fail fast on permanent errors; retry only transient ones
try {
    $this->provider->submit($this->buildPayload());
} catch (InvalidPayloadException $e) {
    $this->fail($e);                                  // straight to failed_jobs, no retries
}
```

**Heavy work inside batch callbacks**

```php
// ❌ then() runs on some worker inline — a 10-minute finalization blocks it
->then(fn (Batch $b) => (new PayrollFinalizer)->finalizeEverything($run))

// ✅ Callbacks dispatch; jobs work
->then(fn (Batch $b) => FinalizePayrollRun::dispatch($run))
```

**Deploying without restarting workers**

```bash
# ❌ git pull && php artisan migrate   → workers still execute LAST WEEK'S job code
# ✅ ... && php artisan horizon:terminate   (or queue:restart)  → drain current job, respawn on new code
```

**Batch jobs that ignore cancellation**

```php
// ❌ User cancels the payroll run; 3,000 remaining jobs still generate PDFs
public function handle(): void { $this->generate(); }

// ✅
public function handle(): void
{
    if ($this->batch()?->cancelled()) {
        return;
    }
    $this->generate();
}
```

## Performance Considerations

- **Batch insert cost**: `Bus::batch(5000 jobs)` serializes 5,000 payloads in the dispatching request. For very large batches, dispatch the batch from a job itself, or `add()` jobs to the batch in chunks from a seeder job.
- **Callback pressure**: `progress()` fires per completed job — broadcasting 5,000 events hammers your websocket layer. Throttle: broadcast only when `progress()` crosses a 5% boundary (cache the last sent value).
- **Horizon autoscaling limits**: `maxProcesses` × memory per worker must fit the box. 12 workers × 512 MB imports = 6 GB before the OS blinks.
- **`trim` settings in horizon.php** control how long completed/failed metrics stay in Redis — generous trims on busy systems eat Redis memory.
- **Failed-job table growth**: a poison message retried by a scheduler in a loop can insert thousands of rows per hour; alert on failed-jobs *rate*, not just presence.
- **Chain latency adds up**: each hop re-queues (queue latency + boot). A 6-job chain with 200 ms queue latency has >1 s of pure orchestration overhead — fine for provisioning, wrong for request-path work.

## Security Considerations

- **Gate `/horizon` behind an admin authorization gate** — it exposes payloads (may include IDs, tenant structure) and allows retrying/deleting jobs. Treat retry permission as a write permission on business data.
- **failed_jobs payloads may contain personal data** — the table is effectively a PII store; include it in your data-retention policy (hence scheduled pruning) and restrict DB access.
- **Replays are privileged operations**: `queue:retry all` after a bug fix can re-run jobs whose authorization context changed (employee left, tenant suspended). Jobs must re-verify state — never assume dispatch-time permission still holds.
- **Batch cancellation authorization**: expose `$batch->cancel()` only through a policy-guarded endpoint; cancelling a payroll run is a business decision, not a button anyone can press.
- **Alert webhooks (Slack) are secrets** — config/env, never hardcoded; rotate on team departure.

## Hands-On Exercises

1. **Failure pipeline tour.** Make a job that always throws. Set `tries=3`, `backoff=[5,10]`; watch attempts in the worker output, inspect the `failed_jobs` row (payload + trace), fix the job, `queue:retry` it, and confirm success.
2. **Backoff strategy comparison.** Implement the payroll-provider sync twice: attempt-based (`tries=5`, growing backoff) and deadline-based (`retryUntil` +2 h). Simulate a 90-second outage with a cache flag the job checks; document which strategy recovered faster and why.
3. **Batch with progress.** Batch 200 fake payslip jobs (random 50–300 ms sleep, 5% random failure with `allowFailures`). Build the JSON progress endpoint and a Vue progress bar polling it; show failed count and a "retry failed" button using `queue:retry --queue=...` semantics via Horizon.
4. **Chain vs batch reasoning.** Tenant onboarding as a chain; then deliberately convert it to a batch and document what breaks (ordering) — a written answer is part of the exercise.
5. **Deploy drill (hard).** Start Horizon, enqueue a 60-second job, deploy a change to that job's log line mid-run, call `horizon:terminate`. Verify: current job finishes on old code, next job runs new code, nothing is lost or duplicated. Write down the exact sequence your CI should run.

## Mini Project — Payroll Run Orchestrator

The batching flagship, end to end.

Requirements checklist:

- [ ] `PayrollRun` model (`tenant_id`, `period`, `status`, `batch_id`, `flagged_reason`)
- [ ] `StartPayrollRun` action: guards against concurrent runs (cache lock), creates the run, dispatches the batch (`allowFailures`, named, on `reports`)
- [ ] `GeneratePayslipPdf` batchable job: idempotent (unique payslip row per employee+period), cancellation-aware, `tries=3`, growing backoff
- [ ] Progress endpoint + Inertia progress UI; broadcast at 5% increments only
- [ ] `then` → `FinalizePayrollRun` job; `catch` → flag run; `finally` → release lock
- [ ] `failed()` on the PDF job marks the employee's payslip row `failed` for a review screen
- [ ] Horizon configured with `supervisor-heavy` for `reports`; wait-time alert at 300 s
- [ ] Tests: `Bus::fake()` asserts batch composition; worker-integration test for idempotent re-run

## Enterprise Project Example — Month-End Close in an ERP

Month-end close touches invoices, payroll, and reporting — three patterns in one flow:

```php
final class MonthEndCloseOrchestrator
{
    public function run(Tenant $tenant, string $period): void
    {
        Bus::chain([
            // 1. Sequential gate: nothing proceeds until books are locked
            new LockAccountingPeriod($tenant->id, $period),

            // 2. Parallel heavy lifting as a nested batch inside the chain
            new DispatchInvoiceFinalizationBatch($tenant->id, $period),

            // 3. Only after ALL invoices finalize
            new GenerateMonthlyFinancialReports($tenant->id, $period),
            new NotifyFinanceTeam($tenant->id, $period),
        ])->onQueue('reports')
          ->catch(fn (\Throwable $e) => MonthEndCloseFailed::dispatch($tenant->id, $period, $e->getMessage()))
          ->dispatch();
    }
}

final class DispatchInvoiceFinalizationBatch implements ShouldQueue
{
    use Queueable;

    public function __construct(public int $tenantId, public string $period) {}

    public function handle(): void
    {
        $jobs = Invoice::where('tenant_id', $this->tenantId)
            ->period($this->period)->draft()
            ->pluck('id')
            ->map(fn (int $id) => new FinalizeInvoice($id));

        // Chain continues only via the batch's then-callback
        Bus::batch($jobs)
            ->name("invoice-close:{$this->tenantId}:{$this->period}")
            ->allowFailures()
            ->then(fn () => $this->batch() /* chain resumes */)
            ->onQueue('reports')
            ->dispatch();
    }
}
```

Horizon's tag view (`tenant:42`, `period:2026-07`) lets ops answer "why is tenant 42's close stuck?" in seconds: the dashboard shows `FinalizeInvoice` failures with stack traces, retryable in one click after the data fix.

## Interview Questions

1. **Walk through a job's life from exception to replay.** Exception → release with backoff → repeat until tries/retryUntil exhausted → `failed_jobs` insert, `failed()` hook, `JobFailed` event → human inspects via Horizon/`queue:failed` → `queue:retry {uuid}` re-dispatches the stored payload.
2. **`backoff` array vs `retryUntil` — when each?** Attempt-list backoff for costly attempts and likely-permanent failures; deadline (`retryUntil`) for transient outages with a business SLA. `retryUntil` takes precedence when both exist.
3. **What does `allowFailures()` change on a batch?** Without it, first failure cancels the batch (remaining jobs no-op) and fires `catch`. With it, `catch` still fires on the first failure but siblings keep processing; `then` requires zero failures, `finally` always runs.
4. **Batch vs chain?** Batch = parallel independent siblings with collective tracking; chain = strict sequential dependency where failure halts the remainder. Compose both for phase-gated parallel work.
5. **What does Horizon add over `queue:work` + Supervisor?** Declarative worker pools with auto-balancing/scaling per queue pressure, per-job metrics (runtime, wait), tag-based search, failed-job UI with retry, and wait-time alerting — Redis-only.
6. **How do you deploy new code without breaking in-flight jobs?** `queue:restart`/`horizon:terminate` sets a signal; workers finish their current job then exit; the process manager respawns them on new code. Process-manager stop timeout must exceed the longest job timeout.
7. **Why must `failed()` not be your only alerting?** It runs per job class; systemic issues (Redis down, worker crash-loop) never reach it. You also need queue-level monitors: depth, oldest-job age, failure rate.
8. **A retried job sent a duplicate invoice email — diagnose.** The job did the side effect then crashed before completion (or timeout < runtime with retry_after too low). Fix: idempotency key around the send, verify retry_after > timeout, and make the job's DB writes atomic with a sent-marker.

## Laravel Documentation References

- https://laravel.com/docs/12.x/queues#dealing-with-failed-jobs
- https://laravel.com/docs/12.x/queues#job-batching
- https://laravel.com/docs/12.x/queues#job-chaining
- https://laravel.com/docs/12.x/queues#error-handling
- https://laravel.com/docs/12.x/horizon
- https://laravel.com/docs/12.x/queues#queue-workers-and-deployment

## Additional Resources

- Book: "Laravel Queues in Action" — Mohamed Said (chapters on failures and batching)
- Horizon source code — small, readable; see how supervisors balance
- Article: AWS Builders' Library, "Timeouts, retries, and backoff with jitter"
- Supervisor docs (`stopwaitsecs`) — http://supervisord.org/configuration.html
- Package: `laravel/pulse` — app-level monitoring that complements Horizon
- Talk: "Queues at scale" — Laracon EU (search recent editions)
