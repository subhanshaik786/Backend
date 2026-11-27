# Phase 20 · Lesson 2 — Queues in Production: Supervisor, Horizon & the Scheduler

> **Phase 20 — Deployment** · Estimated time: **5 hours**

## Learning Objectives

- [ ] Explain why `queue:work` must run under a process manager in production
- [ ] Write and manage a complete Supervisor program config (`numprocs`, `stopwaitsecs`, autorestart)
- [ ] Relate `stopwaitsecs` to job `timeout` and `retry_after` without losing or double-running jobs
- [ ] Use `queue:restart` correctly on every deploy
- [ ] Run Horizon under Supervisor and choose balancing strategies
- [ ] Configure the scheduler cron entry and harden schedules with `withoutOverlapping`, `onOneServer`, `runInBackground`
- [ ] Monitor workers and scheduled tasks so silent failures page someone

## Why This Topic Exists

Queues carry the work users never see: payslip PDFs, leave-approval notifications, invoice ledger postings, tenant provisioning. In development, `php artisan queue:work` in a terminal is fine. In production, that process **will** die — deploys, memory leaks, Redis blips, OOM kills, reboots — and when it dies silently, jobs pile up unprocessed. Nobody notices until payroll day.

The scheduler has the same failure profile: one missing cron line and every "daily" job in the company stops — accrual runs, report emails, cleanup tasks — with no error anywhere, because nothing is running to produce one. Production queue/scheduler work is therefore 20% Laravel and 80% process supervision and monitoring.

## Theory

### 1. Why queue:work Needs a Process Manager

`queue:work` boots the framework once and loops forever — fast, but with consequences:

- **It exits on purpose**: `--max-jobs`, `--max-time`, `memory_limit` breaches, `queue:restart` signals all end the process by design. Something must start it again.
- **It exits by accident**: fatal errors, lost Redis connections, OOM killer, server reboots.
- **Long-lived state goes stale**: it never re-reads code or config after boot — deployments require a coordinated restart.

A process manager (Supervisor, systemd) guarantees: start on boot, restart on exit, a fixed number of copies, and captured output. Supervisor is the Laravel-community standard because its per-program config maps cleanly onto worker pools.

```
┌────────────────────────── supervisord (daemon, runs as root) ─────────────────────────┐
│  program: hrms-worker          numprocs=4      →  4 × php artisan queue:work redis     │
│  program: hrms-worker-payroll  numprocs=2      →  2 × php artisan queue:work redis     │
│                                                     --queue=payroll                    │
│  autorestart=true  → any dead worker replaced within seconds                           │
└────────────────────────────────────────────────────────────────────────────────────────┘
```

### 2. Supervisor Config Walkthrough

```ini
; /etc/supervisor/conf.d/hrms-worker.conf
[program:hrms-worker]
process_name=%(program_name)s_%(process_num)02d
command=php /var/www/hrms/current/artisan queue:work redis
        --queue=default,notifications
        --sleep=3 --tries=3 --backoff=10
        --max-time=3600 --max-jobs=1000 --memory=256
autostart=true                 ; start when supervisord starts
autorestart=true               ; restart on ANY exit (crash or planned)
startsecs=5                    ; must stay up 5s to count as RUNNING
user=www-data                  ; never root — jobs run app code
numprocs=4                     ; 4 concurrent workers for this pool
redirect_stderr=true
stdout_logfile=/var/log/supervisor/hrms-worker.log
stdout_logfile_maxbytes=50MB
stopwaitsecs=3600              ; grace period before SIGKILL — see below
stopsignal=TERM
```

Line-by-line reasoning:

| Directive | Why it matters |
|---|---|
| `command` uses `current/artisan` | Workers launched through the deploy symlink; but remember the *running* process holds pre-deploy code until restarted |
| `--max-time=3600 --max-jobs=1000` | Planned suicide beats slow leaks; supervisor restarts a fresh process with fresh code/config |
| `--tries=3 --backoff=10` | Failure policy at the worker level (job-level `$tries` overrides) |
| `user=www-data` | Same permissions as web; storage writable, no root capability |
| `numprocs=4` | Concurrency; each is a full PHP process — size against CPU/RAM and DB connection limits |
| `process_name=..._%(process_num)02d` | Required with numprocs>1: unique names `hrms-worker_00..03` |
| `stopwaitsecs=3600` | On stop, Supervisor sends SIGTERM, waits this long for graceful exit, then SIGKILLs |

**`stopwaitsecs` vs job `timeout` — the classic data-loss trap.** `queue:work` finishes its current job after SIGTERM before exiting. If your longest job (`--timeout`, or `$timeout` on the job class) can run 30 minutes, `stopwaitsecs` must exceed 1800 — otherwise Supervisor SIGKILLs mid-payroll-batch. And both must stay **below** `retry_after` on the queue connection (`config/queue.php`), or a still-running job gets re-delivered to another worker and runs twice — double bank transfers. The invariant:

```
job timeout  <  retry_after (connection)     → no concurrent duplicate delivery
job timeout  ≤  stopwaitsecs                 → no SIGKILL mid-job on deploy/stop
```

### 3. Managing Workers with supervisorctl

```bash
sudo supervisorctl reread            # parse new/changed .conf files
sudo supervisorctl update           # apply changes (starts new programs)
sudo supervisorctl status           # hrms-worker:hrms-worker_00  RUNNING  pid 1182, uptime 2:03:11
sudo supervisorctl restart "hrms-worker:*"
sudo supervisorctl stop all         # respects stopwaitsecs
sudo supervisorctl tail -f hrms-worker:hrms-worker_00
```

`reread + update` after every config edit; `restart program:*` restarts a pool. These commands belong in your deploy tooling and your runbook, not in one engineer's shell history.

### 4. queue:restart on Deploy

Workers hold the **old code** in memory after a deploy. `php artisan queue:restart` sets a Redis/cache flag; each worker checks it between jobs and exits gracefully; Supervisor immediately boots replacements that load the new release.

```bash
# deploy script, after the symlink flip
php artisan queue:restart      # workers drain current job, exit, respawn on new code
```

Notes:

- Requires a functioning cache driver (the signal travels via cache) — another reason `CACHE_STORE=redis` in production.
- Without it, yesterday's workers process today's jobs with yesterday's serializers — the classic "job class not found / property mismatch" post-deploy exception.
- `queue:restart` + `autorestart=true` is the pair; `queue:restart` alone (no supervisor) just stops your fleet.

### 5. Horizon in Production

Horizon replaces raw `queue:work` pools for Redis queues: one master process supervises its own workers, with balancing, metrics, and a dashboard. Supervisor then manages just the single `horizon` process:

```ini
; /etc/supervisor/conf.d/hrms-horizon.conf
[program:hrms-horizon]
process_name=%(program_name)s
command=php /var/www/hrms/current/artisan horizon
autostart=true
autorestart=true
user=www-data
redirect_stderr=true
stdout_logfile=/var/log/supervisor/hrms-horizon.log
stopwaitsecs=3600              ; ≥ your longest job, same rule as before
```

```php
// config/horizon.php
'environments' => [
    'production' => [
        'supervisor-default' => [
            'connection'   => 'redis',
            'queue'        => ['default', 'notifications'],
            'balance'      => 'auto',        // shift workers toward the busiest queue
            'minProcesses' => 2,
            'maxProcesses' => 10,
            'balanceMaxShift'   => 3,        // max workers moved per rebalance tick
            'balanceCooldown'   => 3,
            'tries'        => 3,
            'timeout'      => 300,
        ],
        'supervisor-payroll' => [
            'connection'   => 'redis',
            'queue'        => ['payroll'],
            'balance'      => 'simple',
            'processes'    => 4,
            'timeout'      => 1800,          // long-running payroll batches
        ],
    ],
],
```

Balancing strategies:

| Strategy | Behavior | Use |
|---|---|---|
| `simple` | Splits processes evenly across listed queues | Predictable, homogeneous load |
| `auto` | Reallocates processes toward queue backlog/wait time | Mixed workloads (default choice) |
| `false` (off) | Queues consumed strictly in listed order | Priority semantics: `['high','default','low']` |

Deploys use `php artisan horizon:terminate` (graceful, honors current jobs) — Supervisor restarts it on the new release. Protect the `/horizon` dashboard with the `viewHorizon` gate (authenticated + role-checked), never open to the internet.

### 6. The Scheduler

One cron entry, every schedule in code:

```cron
# crontab -e (as the app user)
* * * * * cd /var/www/hrms/current && php artisan schedule:run >> /dev/null 2>&1
```

```php
// routes/console.php (Laravel 12)
use Illuminate\Support\Facades\Schedule;

Schedule::command('leave:accrue-monthly')
    ->monthlyOn(1, '02:00')
    ->timezone('Asia/Kolkata')
    ->withoutOverlapping()          // lock: skip if previous run still going
    ->onOneServer()                 // multi-server: only one node runs it (needs shared cache)
    ->runInBackground()             // don't serialize this minute's other tasks behind it
    ->appendOutputTo(storage_path('logs/schedule-accrual.log'))
    ->emailOutputOnFailure('ops@acme.com');

Schedule::command('payroll:generate-drafts')->monthlyOn(25, '01:00')->onOneServer();
Schedule::command('invoices:mark-overdue')->dailyAt('00:30')->withoutOverlapping();
Schedule::command('horizon:snapshot')->everyFiveMinutes();      // Horizon metrics
Schedule::command('queue:prune-failed --hours=168')->daily();
Schedule::job(new SyncAttendanceDevices)->everyTenMinutes();
```

Hardening options that matter:

| Method | Problem it solves |
|---|---|
| `withoutOverlapping($expiresAt = 1440)` | Yesterday's still-running import colliding with today's; lock auto-expires (minutes) in case of crash |
| `onOneServer()` | 3 web nodes each have cron → 3 accrual runs; cache-based lock elects one. **Requires shared Redis/memcached cache** |
| `runInBackground()` | `schedule:run` executes tasks serially by default; one slow task delays the rest of the minute |
| `->timezone()` | Payroll at 02:00 *local*, immune to server TZ |
| `->environments('production')` | Prevents staging from emailing customers |

### 7. Health Checks for Workers and the Scheduler

Silent death is the enemy. Three complementary patterns:

```php
// 1. Heartbeat: schedule writes a timestamp every minute
Schedule::call(fn () => Cache::put('scheduler:heartbeat', now()->timestamp))
    ->everyMinute();

// Health endpoint checks it (and queue depth) — see Lesson 3 for the full endpoint
$schedulerAlive = now()->timestamp - Cache::get('scheduler:heartbeat', 0) < 120;
$queueDepth     = Redis::llen('queues:default');
$oldestPending  = /* compare oldest reserved job timestamp */;
```

- **Scheduler heartbeat**: if the cache key goes stale > 2 min, cron is broken — alert.
- **Queue liveness**: dispatch a trivial `PingJob` every 5 min that writes `queue:heartbeat`; workers dead → key stale → alert. Depth alone is not enough (an empty queue with dead workers looks "healthy").
- **External dead-man's-switch**: `->pingOnSuccess($url)` / `thenPing()` to Healthchecks.io / OhDear cron monitors — pages you when the ping *stops arriving*, catching whole-server failure that internal checks cannot report.
- `supervisorctl status` scraped by node monitoring catches FATAL (crash-looping) programs.

## Real-World Use Cases

| Scenario | Production pattern |
|---|---|
| **HRMS payslip month-end** | Dedicated `payroll` queue with its own Horizon supervisor (`timeout=1800`, 4 processes) so 40-minute batch runs never starve leave-notification jobs. |
| **ERP invoice sync to ledger** | `withoutOverlapping` on the 5-minute sync command prevented duplicate journal postings when the ERP API slowed to 8-minute responses. |
| **CRM on three web nodes** | Every node has cron (for redundancy) + `onOneServer()` on every schedule — any node can run tasks, exactly one does. |
| **SaaS tenant provisioning** | `ProvisionTenant` job chain on a `provisioning` queue; Horizon `auto` balancing absorbs signup spikes without touching config. |

## Best Practices

- One Supervisor program per worker *pool* (queue set + resource profile) — 2–4 pools cover most apps.
- Always set `--max-time`/`--max-jobs` (or Horizon equivalents): planned recycling beats debugging a 9-day-old leaking worker.
- Enforce the timing invariant in code review: `timeout < retry_after` and `timeout ≤ stopwaitsecs` — keep the three values documented side by side.
- `php artisan queue:restart` (or `horizon:terminate`) is a mandatory deploy step, after the symlink flip.
- Give long jobs their own queue and supervisor; keep `default` snappy so user-facing notifications never wait behind a report export.
- Route schedule output somewhere (`appendOutputTo`, `emailOutputOnFailure`) — the default discards it.
- Monitor the *absence* of success (dead-man's switch), not just the presence of errors.
- Cap failed-job table growth: `queue:prune-failed` weekly, after alerting on new failures daily.

## Common Mistakes

**❌ nohup as a process manager**

```bash
nohup php artisan queue:work &   # dies on reboot/crash; nothing restarts it
```

**✅ Supervisor program with autorestart**

```ini
[program:hrms-worker]
command=php /var/www/hrms/current/artisan queue:work redis --max-time=3600
autorestart=true
numprocs=4
```

**❌ stopwaitsecs shorter than the longest job**

```ini
stopwaitsecs=10        ; payroll job runs 20 min → SIGKILL mid-transfer on every deploy
```

**✅ Grace period ≥ job timeout, and both < retry_after**

```ini
stopwaitsecs=3600      ; timeout=1800 on payroll jobs; retry_after=3700 in config/queue.php
```

**❌ Deploy without queue:restart**

```bash
ln -sfn releases/new current && systemctl reload php8.3-fpm
# workers still run last week's code; new payloads hit old class definitions
```

**✅ Restart workers as the final deploy step**

```bash
ln -sfn releases/new current && systemctl reload php8.3-fpm
php artisan queue:restart      # or: php artisan horizon:terminate
```

**❌ Scheduled task on N servers, N runs**

```php
Schedule::command('payroll:generate-drafts')->monthlyOn(25, '01:00');
// three web nodes → three draft payrolls → finance opens three tickets
```

**✅ Cache-elected single runner**

```php
Schedule::command('payroll:generate-drafts')->monthlyOn(25, '01:00')
    ->onOneServer()->withoutOverlapping();
```

**❌ queue:listen in production**

```bash
php artisan queue:listen   # boots the entire framework per job — 10-50x slower
```

**✅ queue:work (long-lived) under supervision, restarted on deploy**

```bash
php artisan queue:work redis --sleep=3 --tries=3 --max-time=3600
```

## Performance Considerations

- Each worker is a full PHP process holding a DB connection: `numprocs × pools × nodes` must fit MySQL's `max_connections` with room for web traffic.
- Throughput tuning order: (1) make jobs faster, (2) add processes, (3) split queues by latency class. More workers on a lock-contended job just increases contention.
- `--sleep=3` controls idle polling; Horizon's Redis blocking pops are more responsive with less Redis chatter.
- `runInBackground()` on any schedule task > ~10 s; otherwise the whole minute's schedule serializes behind it.
- `--memory=256` makes the worker exit gracefully past the threshold — pair with Supervisor restart rather than trusting `memory_limit` fatals.
- Horizon's `auto` balancer reacts within seconds; for hard priority (payments before newsletters) prefer queue order with balancing off.
- Watch *oldest job age* rather than raw depth: depth 10k of 5 ms jobs is fine; depth 3 with a 40-minute-old head job is an incident.

## Security Considerations

- Workers run as `www-data` (or a dedicated `queue` user) — never root. Jobs execute with worker privileges; deserialization bugs escalate accordingly.
- Job payloads live in Redis in plain text: never put raw salaries, tokens, or card data in job properties — pass model IDs (`SerializesModels`) and re-read inside the handler under current authorization.
- Protect `/horizon` with the `viewHorizon` gate (role-checked) and ideally VPN/IP allowlist — the dashboard shows payloads and lets users retry/delete jobs.
- Failed-job rows contain the full serialized payload — apply the same retention and access controls as application data (GDPR deletions include `failed_jobs`).
- The schedule lives in git + one fixed cron line, so schedule changes go through code review, not SSH; lock down crontab edit rights.
- `emailOutputOnFailure` targets an ops alias, not an individual — people leave; aliases persist.

## Hands-On Exercises

1. **Supervisor from zero.** On a VM/container, install Supervisor, create the `hrms-worker` program (2 procs), kill a worker with `kill -9`, and time how fast it returns. Then `supervisorctl stop` and observe `stopwaitsecs` honoring an in-flight `sleep(30)` job.
2. **Break the timing invariant on purpose.** Set `retry_after=60` and a job that sleeps 90 s; watch it get delivered twice (log the attempt UUID). Fix the config and prove single delivery.
3. **Deploy-restart drill.** Rename a job class property, deploy without `queue:restart`, dispatch, and capture the unserialization error. Redo with the restart step and confirm clean processing.
4. **Scheduler hardening.** Take a `reports:daily` command that sleeps 90 s, schedule it every minute, and demonstrate: overlap without protection, then `withoutOverlapping` skipping, then `runInBackground` unblocking a second task.
5. **Dead-man's switch.** Wire `->thenPing()` to a free Healthchecks.io check, then comment out the cron line and verify the alert fires within the grace period.

## Mini Project

Build the **worker operations pack** for the HRMS:

- Supervisor configs: `hrms-horizon.conf` (or two `queue:work` pools: default+notifications, payroll) with `stopwaitsecs` derived from documented job timeouts.
- `config/horizon.php` production environment: `auto` balancing for default, dedicated payroll supervisor with `timeout=1800`.
- `routes/console.php` schedule: monthly accrual, daily overdue invoices, five-minute attendance sync, Horizon snapshots, failed-job pruning — every task hardened (`onOneServer`, `withoutOverlapping`, timezone, output capture).
- Health: `PingJob` queue heartbeat + scheduler heartbeat + an endpoint reading both.
- Runbook: deploy steps, "queue backed up" triage, "scheduler silent" triage.

## Enterprise Project Example

Month-end close across the HRMS/ERP models:

```php
// routes/console.php
Schedule::command('attendance:lock-previous-month')->monthlyOn(1, '00:30')
    ->onOneServer()->withoutOverlapping()->timezone('Asia/Kolkata');

Schedule::command('leave:accrue-monthly')->monthlyOn(1, '02:00')
    ->onOneServer()->withoutOverlapping()
    ->thenPing(config('services.healthchecks.accrual'));

Schedule::command('payroll:dispatch-run')->monthlyOn(1, '03:00')->onOneServer();
```

```php
// app/Console/Commands/DispatchPayrollRun.php — hands off to the queue, exits fast
Bus::batch(
    Employee::query()->active()->get()
        ->map(fn ($e) => new GeneratePayslip($e, now()->subMonth()->format('Y-m')))
)->onQueue('payroll')
 ->then(fn () => Notification::route('mail', 'finance@acme.com')
     ->notify(new PayrollBatchCompleted()))
 ->dispatch();
```

The command runs for milliseconds (scheduler-friendly); the heavy lifting lands on the `payroll` Horizon supervisor with `timeout=1800`, `stopwaitsecs=3600`, `retry_after=3700` — the invariant, in production numbers. `LeaveRequest` notifications keep flowing on `default` throughout the run; `Invoice` posting jobs for contractor payouts ride the same pipeline.

## Interview Questions

1. **Why run `queue:work` under Supervisor rather than nohup/tmux?**
   Workers exit by design (max-time, memory, queue:restart) and by accident (crashes, reboots). Supervisor guarantees boot-time start, automatic restart, a fixed process count, and captured logs — worker death becomes a non-event.

2. **Explain the relationship between job timeout, `retry_after`, and `stopwaitsecs`.**
   `timeout` must be less than `retry_after`, or a running job is re-delivered and executes twice; `stopwaitsecs` must be at least the timeout, or Supervisor SIGKILLs jobs mid-flight during stops/deploys. Rule: `timeout < retry_after` and `timeout ≤ stopwaitsecs`.

3. **What does `queue:restart` actually do?**
   Writes a restart timestamp to the shared cache; each worker checks it between jobs and exits gracefully after finishing the current one. Supervisor respawns workers, which boot the newly deployed code. Requires a working central cache driver.

4. **`queue:work` vs `queue:listen`?**
   `work` boots the framework once and loops — fast, needs restarts to see new code. `listen` re-boots the framework per job — always fresh but an order of magnitude slower; development convenience only.

5. **How does Horizon change the Supervisor picture?**
   Supervisor manages one `horizon` master; Horizon spawns and balances its own workers per config (`auto`/`simple`/off, min/max processes). Deploys use `horizon:terminate` instead of `queue:restart`.

6. **How do you run scheduled tasks exactly once across a multi-server fleet?**
   Install the cron entry on every node for redundancy and add `onOneServer()` to each task — first node to grab the shared cache lock runs it. Requires Redis/memcached cache; with per-node file cache every node "wins".

7. **`withoutOverlapping` — mechanism and failure mode?**
   A cache mutex held for the task's duration, with an expiry (default 24 h) so a crashed run cannot deadlock the schedule forever. If a task legitimately outlives the expiry, a second instance can start — set the expiry consciously for long tasks.

8. **How would you detect that all workers died while the queue happens to be empty?**
   Depth metrics show nothing; use liveness: a scheduled `PingJob` through the queue writing a heartbeat key, alert on staleness — plus `supervisorctl status` scraping and an external cron dead-man's switch for whole-host failure.

## Laravel Documentation References

- Queues: Supervisor configuration — https://laravel.com/docs/12.x/queues#supervisor-configuration
- Queues: running the queue worker — https://laravel.com/docs/12.x/queues#running-the-queue-worker
- Job expirations & timeouts — https://laravel.com/docs/12.x/queues#job-expirations-and-timeouts
- Horizon — https://laravel.com/docs/12.x/horizon
- Task Scheduling — https://laravel.com/docs/12.x/scheduling
- Running tasks on one server — https://laravel.com/docs/12.x/scheduling#running-tasks-on-one-server

## Additional Resources

- Supervisor documentation — http://supervisord.org/configuration.html
- Healthchecks.io (cron monitoring) — https://healthchecks.io
- Oh Dear cron-job monitoring — https://ohdear.app/features/cron-job-monitoring
- Laracasts: Laravel Horizon — https://laracasts.com
- systemd service units (Supervisor alternative) — https://www.freedesktop.org/software/systemd/man/systemd.service.html
