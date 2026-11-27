# Phase 20 · Lesson 3 — Logging, Monitoring & CI/CD

> **Phase 20 — Deployment** · Estimated time: **6 hours**

## Learning Objectives

- [ ] Configure log channels, stacks, daily rotation, and JSON output for aggregators
- [ ] Add tenant/user context to every log line and use log levels correctly
- [ ] Integrate an error tracker (Sentry/Flare/Bugsnag) the right way
- [ ] Monitor uptime, queue depth, slow queries, and app metrics (Pulse) with alerting
- [ ] Build a health check endpoint that load balancers and humans can trust
- [ ] Write a GitHub Actions pipeline: pint → phpstan → pest → build assets → deploy
- [ ] Run database migrations safely in deploys using the expand/contract pattern
- [ ] Verify releases with post-deploy smoke checks

## Why This Topic Exists

Production systems fail in two modes: loudly (exceptions) and silently (queue lag, disk filling, a scheduler that stopped). Logging and monitoring convert both into pages *before* customers notice. In an HRMS, "the accrual job has not succeeded in 26 hours" must be an alert, not a support ticket in week three.

CI/CD is the other half of reliability: humans forget deploy steps; pipelines do not. A pipeline that formats, analyzes, tests, builds, and deploys the same way every time turns releases from events into non-events — which is what lets an enterprise ship on a Tuesday afternoon during payroll week.

## Theory

### 1. Logging Channels and Stacks

```php
// config/logging.php
'default' => env('LOG_CHANNEL', 'stack'),

'channels' => [
    'stack' => [
        'driver'   => 'stack',
        'channels' => ['daily', 'stderr'],     // fan out one write to many sinks
        'ignore_exceptions' => false,
    ],

    'daily' => [
        'driver' => 'daily',
        'path'   => storage_path('logs/laravel.log'),
        'level'  => env('LOG_LEVEL', 'info'),
        'days'   => 14,                        // rotation: laravel-2026-07-26.log, pruned after 14
        'replace_placeholders' => true,
    ],

    'stderr' => [                              // for containers / journald / aggregators
        'driver'    => 'monolog',
        'handler'   => Monolog\Handler\StreamHandler::class,
        'formatter' => Monolog\Formatter\JsonFormatter::class,
        'with'      => ['stream' => 'php://stderr'],
        'level'     => 'info',
    ],

    'audit' => [                               // separate stream, longer retention
        'driver' => 'daily',
        'path'   => storage_path('logs/audit.log'),
        'level'  => 'info',
        'days'   => 365,
    ],
],
```

- **`single`** (one growing file) is a disk-filler; **`daily`** rotates and prunes.
- A **stack** writes each record to several channels — human-readable daily file *plus* JSON stderr for the aggregator is the standard pair.
- Dedicated channels (`Log::channel('audit')->info(...)`) separate compliance streams (who approved which leave request) from app noise, with their own retention.

**JSON logs for aggregators.** Loki, ELK, Datadog, CloudWatch all parse JSON natively; plain-text multiline stack traces get mangled. `JsonFormatter` emits one structured object per line — filterable by any field:

```json
{"message":"Leave request approved","context":{"tenant_id":42,"user_id":817,"leave_request_id":9313},"level_name":"INFO","datetime":"2026-07-26T10:14:03+00:00"}
```

### 2. Contextual Logging — Tenant and User IDs

A log line without context is trivia. `Log::shareContext()` stamps every subsequent record in the request/job:

```php
// app/Http/Middleware/AddLogContext.php
public function handle(Request $request, Closure $next): Response
{
    Log::shareContext([
        'request_id' => $requestId = (string) Str::uuid(),
        'tenant_id'  => tenant()?->id,
        'user_id'    => $request->user()?->id,
        'ip'         => $request->ip(),
    ]);

    return $next($request)->header('X-Request-Id', $requestId);
}
```

Jobs inherit shared context automatically in Laravel 12 (context propagates through dispatch), so a payslip job's logs carry the tenant that queued it. Now "show me everything tenant 42 did between 10:00 and 10:15" is a one-line aggregator query, and the `X-Request-Id` header lets support correlate a user's screenshot with exact log lines.

**Log levels used correctly:**

| Level | Meaning | Example |
|---|---|---|
| `emergency`/`alert`/`critical` | System unusable / act now | Payroll bank API down mid-run |
| `error` | Operation failed, needs investigation | Payslip PDF generation threw |
| `warning` | Suspicious but handled | FX rate provider slow; used cached rate |
| `notice` | Significant business events | Payroll run completed for tenant 42 |
| `info` | Normal operations worth tracing | Leave request submitted |
| `debug` | Developer detail — **never in prod** (`LOG_LEVEL=info`) | Full request payloads |

Alert rules key off levels: `critical+` pages immediately, `error` rate-of-change alerts, `warning` shows on dashboards. That only works if developers respect the semantics — codify examples in your contribution guide.

### 3. Error Tracking (Sentry / Flare / Bugsnag)

Logs record; error trackers *aggregate*: dedupe by fingerprint, first/last seen, release tagging, and paging integrations. The integration pattern is identical across vendors — install SDK, DSN in env, report via the exception handler:

```php
// bootstrap/app.php
->withExceptions(function (Exceptions $exceptions) {
    $exceptions->report(function (Throwable $e) {
        if (app()->bound('sentry')) {
            app('sentry')->captureException($e);
        }
    });

    $exceptions->dontReport([TenantSuspendedException::class]);   // expected domain outcomes
})
```

Production rules:

- Tag releases (`SENTRY_RELEASE` = git SHA set at deploy) so "new in this release" regressions are visible instantly, and link the tracker to deploy notifications.
- **Scrub PII before send** — configure `before_send` to strip request bodies, salaries, tokens; an error tracker full of employee data is itself a breach surface.
- Sample: 100% of errors, but trace/performance sampling at 1–10% to control cost.
- Alert on *new issue* and *regression*, not every event — event-level alerts train people to ignore pages.

### 4. Monitoring: Uptime, Queues, Pulse, Slow Queries

| Layer | What to watch | Tooling |
|---|---|---|
| Uptime (outside-in) | `/up` returns 200 from multiple regions | OhDear, Pingdom, UptimeRobot |
| Queues | Depth, **oldest job age**, failed count, worker liveness | Horizon metrics, `queue:monitor`, Prometheus exporters |
| App metrics | Slow requests/queries/jobs, exceptions, usage per user | **Laravel Pulse** |
| Database | Slow query log, connections, replication lag | `long_query_time=1` + pt-query-digest / PMM |
| Host | CPU, RAM, disk (logs fill disks!), fpm saturation | node_exporter + Grafana, or vendor agents |

**Pulse** is Laravel's first-party lightweight APM: a dashboard of slow requests, slow queries, slow jobs, exceptions, cache hit rates, and busiest users/tenants. Install, migrate, protect the `/pulse` route with a gate, and sample recorders in `config/pulse.php`. It is not a Datadog replacement, but for a single app it answers "what got slow after Tuesday's deploy" in one screen.

Queue alerting without Horizon:

```php
Schedule::command('queue:monitor redis:default,redis:payroll --max=500')
    ->everyFiveMinutes();   // fires QueueBusy event over threshold → notification listener pages
```

MySQL slow query log: `slow_query_log=1`, `long_query_time=1` (seconds), review weekly with `pt-query-digest`; pair with `Model::preventLazyLoading()` in staging and Pulse's slow-query recorder in production.

### 5. The Health Check Endpoint

Laravel 12 ships a basic `/up` route (returns 200 when the app boots). Enterprise systems extend it with dependency checks:

```php
// routes/web.php
Route::get('/health', function () {
    $checks = [
        'db'        => rescue(fn () => DB::select('select 1') && true, false),
        'redis'     => rescue(fn () => Redis::ping() === true || Redis::ping() === '+PONG', false),
        'storage'   => rescue(fn () => Storage::disk('s3')->exists('.health') || true, false),
        'queue'     => now()->timestamp - (int) Cache::get('queue:heartbeat', 0) < 300,
        'scheduler' => now()->timestamp - (int) Cache::get('scheduler:heartbeat', 0) < 120,
    ];

    $healthy = !in_array(false, $checks, true);

    return response()->json([
        'status' => $healthy ? 'ok' : 'degraded',
        'checks' => $checks,
    ], $healthy ? 200 : 503);
})->middleware('throttle:60,1');
```

Design rules: the **load balancer** should target the cheap `/up` (a failing Redis must not make the LB kill web nodes that could still serve cached pages — decide per dependency); the **paging monitor** targets `/health`; never leak versions or hostnames on an unauthenticated endpoint; and keep it fast (< 100 ms) with short timeouts on each probe. Spatie's `laravel-health` package productionizes this pattern with scheduled checks and notifications.

### 6. CI/CD — GitHub Actions for Laravel + Inertia

```yaml
# .github/workflows/ci-cd.yml
name: CI / CD
on:
  push: { branches: [main] }
  pull_request:

concurrency: { group: "${{ github.workflow }}-${{ github.ref }}", cancel-in-progress: true }

jobs:
  quality:
    runs-on: ubuntu-latest
    services:
      mysql:
        image: mysql:8.4
        env: { MYSQL_DATABASE: hrms_test, MYSQL_ROOT_PASSWORD: secret }
        ports: ['3306:3306']
        options: --health-cmd="mysqladmin ping" --health-interval=5s --health-retries=10
    steps:
      - uses: actions/checkout@v4
      - uses: shivammathur/setup-php@v2
        with: { php-version: '8.3', coverage: pcov, extensions: 'redis, pdo_mysql' }
      - run: composer install --no-interaction --prefer-dist
      - name: Code style (Pint)
        run: vendor/bin/pint --test
      - name: Static analysis (PHPStan/Larastan)
        run: vendor/bin/phpstan analyse --memory-limit=1G
      - name: Tests (Pest)
        run: php artisan test --parallel --coverage --min=80
        env:
          DB_CONNECTION: mysql
          DB_HOST: 127.0.0.1
          DB_DATABASE: hrms_test
          DB_PASSWORD: secret

  assets:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 22, cache: npm }
      - run: npm ci
      - run: npm run build                     # Vite: type-checks Vue + builds hashed assets
      - uses: actions/upload-artifact@v4
        with: { name: assets, path: public/build }

  deploy:
    needs: [quality, assets]
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    environment: production                    # gated: required reviewers + env secrets
    steps:
      - uses: actions/checkout@v4
      - uses: actions/download-artifact@v4
        with: { name: assets, path: public/build }
      - name: Deploy (Deployer)
        run: |
          composer install --no-dev -q
          vendor/bin/dep deploy production -v
        env:
          SSH_PRIVATE_KEY: ${{ secrets.DEPLOY_SSH_KEY }}
      - name: Smoke check
        run: |
          curl -fsS --retry 5 --retry-delay 3 https://hrms.acme.com/up
          curl -fsS https://hrms.acme.com/health | jq -e '.status == "ok"'
```

Pipeline order rationale: **pint** (cheapest, fails fastest) → **phpstan** (catches type errors tests miss) → **pest** (slowest gate) → assets built once and shipped as an artifact (never build on prod nodes) → **deploy** only from `main`, gated by a GitHub *environment* holding secrets and required approvals. Secrets live in environment scopes (`secrets.DEPLOY_SSH_KEY`), never in the YAML or repo.

### 7. Migrations in Deploys — Expand/Contract

`php artisan migrate --force` runs mid-deploy, but old code keeps serving traffic for seconds (or, with rolling deploys, minutes) after the schema changes — and rollback of *code* is instant while rollback of *data* is not. The **expand/contract** pattern makes every migration backward-compatible with the previous release:

```
Release N   (EXPAND):   add nullable column / new table / dual-write old+new
Release N+1 (MIGRATE):  backfill data in batches; switch reads to new column
Release N+2 (CONTRACT): drop old column / remove dual-write
```

Example — renaming `employees.salary` to `salary_cents`:

```php
// ❌ One-shot rename: old code (still running) writes to a column that no longer exists
Schema::table('employees', fn (Blueprint $t) => $t->renameColumn('salary', 'salary_cents'));

// ✅ Release N: expand
Schema::table('employees', fn (Blueprint $t) => $t->unsignedBigInteger('salary_cents')->nullable());
// model mutator dual-writes both columns; backfill command copies in chunks

// ✅ Release N+2: contract (after verifying reads on new column)
Schema::table('employees', fn (Blueprint $t) => $t->dropColumn('salary'));
```

Rules: migrations must never depend on the *new* code being live; destructive changes (drop/rename/type-change) always wait one release; long backfills run as queued commands, not inside the migration; and `migrate --force` runs before the symlink flip so the new code never meets an old schema.

### 8. Post-Deploy Smoke Checks

The deploy is not done when the symlink flips; it is done when the release proves itself:

```bash
# deploy/smoke.sh — run by CI after deploy; non-zero exit triggers rollback
set -euo pipefail
BASE=https://hrms.acme.com

curl -fsS --max-time 5 "$BASE/up" > /dev/null                        # app boots
curl -fsS "$BASE/health" | jq -e '.status == "ok"' > /dev/null       # dependencies
curl -fsS -o /dev/null -w '%{http_code}' "$BASE/login" | grep -q 200 # a real page renders
```

Add one authenticated Inertia request via a synthetic monitor (login → view dashboard) for full-stack confidence, and watch the error tracker for "new issues in release <sha>" for the first 30 minutes.

## Real-World Use Cases

| Scenario | Pattern applied |
|---|---|
| **HRMS support escalation** | User screenshot includes `X-Request-Id`; support pastes it into the aggregator and sees every log line, query, and job for that request — resolution in minutes, not days. |
| **ERP month-end slowdown** | Pulse's slow-query recorder pinpointed an unindexed `invoices.due_on` scan introduced two releases earlier; slow query log confirmed; index shipped same day. |
| **CRM compliance audit** | The `audit` channel (365-day retention, JSON, tenant/user context) answered "who exported customer lists in Q1" without engineering involvement. |
| **SaaS release regression** | Sentry release tagging showed a `TypeError` first-seen at release `9f3ab21`; the gated pipeline rolled back via symlink in 90 seconds; expand/contract meant old code ran fine on the new schema. |

## Best Practices

- JSON logs to stderr/aggregator + human-readable daily file via a stack; never `single` in production.
- `Log::shareContext()` middleware from day one — retrofitting request IDs across a mature codebase is painful.
- Levels are an API: document them, review them, alert off them. `LOG_LEVEL=info` in prod; `debug` is a local tool.
- Error tracker: release tagging, PII scrubbing, new-issue alerts only. `dontReport` expected domain exceptions.
- Health endpoints in two tiers: cheap `/up` for the LB, dependency-aware `/health` for pagers.
- Pipeline gates in cost order (pint → phpstan → pest); build assets once as artifacts; deploy only via gated environments.
- Every migration reviewed with the question: "can the *previous* release run against this schema?" If no, split it.
- Automate the rollback path and smoke checks — an untested rollback is a rumor, not a plan.

## Common Mistakes

**❌ Logging sensitive payloads**

```php
Log::info('Payroll processed', ['employee' => $employee->toArray()]);  // salary, bank a/c into logs
```

**✅ IDs and business facts only**

```php
Log::info('Payroll processed', ['employee_id' => $employee->id, 'period' => $period]);
```

**❌ error-level for expected business outcomes**

```php
Log::error('Leave rejected: insufficient balance');   // pages on-call for normal behavior
```

**✅ Levels match semantics**

```php
Log::info('Leave rejected', ['reason' => 'insufficient_balance', 'leave_request_id' => $id]);
```

**❌ One-shot destructive migration during a live deploy**

```php
Schema::table('employees', fn ($t) => $t->renameColumn('salary', 'salary_cents'));
// old release still serving traffic writes to a missing column → 500s during the deploy window
```

**✅ Expand → backfill → contract across releases**

```php
// N:   add salary_cents nullable + dual-write
// N+1: chunked backfill command; switch reads
// N+2: drop salary
```

**❌ Secrets in the workflow file**

```yaml
run: sshpass -p 'Pr0dPass' ssh deploy@hrms.acme.com ...   # committed forever in git history
```

**✅ Environment-scoped secrets + deploy keys**

```yaml
environment: production
env: { SSH_PRIVATE_KEY: "${{ secrets.DEPLOY_SSH_KEY }}" }
```

**❌ Health check that takes the site down**

```php
Route::get('/health', fn () => Storage::disk('s3')->files());  // lists a whole bucket, 8s, unthrottled
```

**✅ Cheap probes, short timeouts, throttled, 503 on degraded**

```php
rescue(fn () => DB::select('select 1'), false);  // each probe < 100ms, endpoint throttled
```

## Performance Considerations

- Logging is synchronous I/O on the request path: keep prod at `info`, avoid logging inside tight loops, and prefer sampled debug via feature flags when investigating.
- JSON formatting cost is negligible; shipping is not — use an agent (vector/fluent-bit/promtail) tailing files or stderr rather than HTTP handlers inside PHP (a Slack/HTTP Monolog handler on the request path adds its latency to user requests).
- Rotation + `days` pruning prevents the classic full-disk outage; monitor disk anyway — logs are the usual culprit.
- Pulse sampling keeps its overhead around 1%; run its storage on a separate DB connection for busy apps and trim regularly.
- Slow query log at `long_query_time=1` costs little; at `0` it becomes its own I/O problem. Digest weekly, do not tail live.
- CI wall-time is developer feedback latency: cache composer/npm, parallelize pest, cancel superseded runs (`concurrency`), shard suites past ~5 minutes.

## Security Considerations

- Logs are a PII surface: scrub tokens/passwords (Monolog processors), never log full request bodies on auth routes, and apply retention policy — GDPR erasure extends to log archives and the error tracker.
- Aggregator and Sentry access equals production data access: SSO plus role restrictions, and scrub with `before_send` so salaries never leave your infrastructure.
- `/health` unauthenticated must reveal only booleans — no versions, hostnames, or connection strings; throttle it against probe amplification.
- CI is part of your attack surface: pin action versions, least-privilege deploy keys (one repo, one server user), environment protection rules for prod secrets, and no secrets exposed to PR-triggered workflows from forks.
- Audit channel integrity: append-only shipping to the aggregator means a compromised app node cannot rewrite history — a SOC 2 talking point.
- Alert on security signals too: spikes in 403s per tenant (enumeration), failed logins per IP, `error` bursts on auth routes.

## Hands-On Exercises

1. **Structured logging retrofit.** Add the `AddLogContext` middleware, switch the default channel to a stack (daily + JSON stderr), trigger three request types, and write the `jq` query that isolates one tenant's lines.
2. **Level audit.** Grep the project for `Log::` calls, classify each against the level table, and fix at least three misuses. Document the level policy in the contribution guide.
3. **Health endpoint + heartbeats.** Implement `/health` with the five probes (db, redis, storage, queue heartbeat, scheduler heartbeat), wire the two heartbeats from Lesson 2, and verify a stopped worker flips the endpoint to 503 within five minutes.
4. **Pipeline build-out.** Create the full GitHub Actions workflow (quality job with MySQL service, assets artifact, gated deploy stub). Break each gate deliberately (style error, type error, failing test) and confirm the fail-fast order.
5. **Expand/contract rehearsal.** Execute the `salary → salary_cents` rename across three "releases" locally, running the *old* code against each intermediate schema to prove compatibility at every step.

## Mini Project

Assemble the **observability & delivery pack** for the HRMS:

- `config/logging.php`: stack (daily 14d + JSON stderr) and `audit` channel (365d); context middleware; documented level policy.
- Sentry (or Flare) wired with release tagging from git SHA, PII scrubbing, and `dontReport` for domain exceptions.
- Pulse installed, gated, sampled; `queue:monitor` with a paging listener; MySQL slow-query log enabled in the dev stack.
- `/up` + `/health` endpoints; `deploy/smoke.sh`.
- Complete `ci-cd.yml` (pint → phpstan → pest → assets → deploy via Deployer → smoke), with `production` environment protection and secrets.
- Runbook: "new Sentry issue", "queue depth alert", and "rollback — including what to do when a migration blocks it".

## Enterprise Project Example

Payroll-day observability across the core models:

```php
// Contextual, audit-grade trail through the payroll pipeline
Log::channel('audit')->notice('Payroll run started', [
    'tenant_id' => $tenant->id, 'period' => '2026-07', 'initiated_by' => $user->id,
]);

// app/Jobs/GeneratePayslip.php
public function handle(): void
{
    // shared context (tenant_id, run_id) propagated from the dispatching request
    Log::info('Payslip generated', [
        'employee_id' => $this->employee->id,
        'invoice_id'  => $this->contractorInvoice?->id,   // ERP linkage for contractors
    ]);
}

public function failed(Throwable $e): void
{
    Log::error('Payslip generation failed', ['employee_id' => $this->employee->id]);
    // Sentry receives the exception with tenant/user tags automatically via context
}
```

Deploy timeline on payroll day: PR merged → pipeline green in 6 minutes → gated approval → Deployer release with an expand-only migration on `leave_requests` → smoke checks pass → Sentry shows "release 9f3ab21, 0 new issues" → Pulse p95 flat. `Employee`, `LeaveRequest`, `Invoice`, and `Tenant` data never appears in logs — only their IDs do.

## Interview Questions

1. **Why JSON logs in production?**
   Aggregators index structured fields; multiline text traces break parsing. One JSON object per line makes tenant/user/request filtering a query instead of a grep, and stack channels let you keep a human-readable file too.

2. **How do you make every log line carry the tenant and request ID?**
   `Log::shareContext()` in early middleware (inherited by queued jobs in Laravel 12 via context propagation), plus returning `X-Request-Id` to the client for support correlation.

3. **Error tracker vs logs — why both?**
   Logs are the chronological record; trackers deduplicate exceptions into issues with first/last-seen, release attribution, and paging. You triage in the tracker, then pivot to logs via request ID for surrounding context.

4. **What belongs in a health endpoint, and what must not?**
   Cheap, timeboxed dependency probes returning booleans and an overall 200/503. No versions, hostnames, or config values; throttled; and the load balancer should hit a cheaper liveness route than the pager's dependency check.

5. **Walk through a safe rename of a column under zero-downtime deploys.**
   Expand (add new nullable column, dual-write), backfill in chunks out-of-band, switch reads, then contract (drop the old column) a release later — every schema state must support the previous release's code, because code rolls back instantly and data does not.

6. **Why do migrations run before the symlink flip?**
   New code must never serve against the old schema; expand-style migrations remain compatible with old code, so migrating first is safe in both directions during the cutover window.

7. **Order and rationale of your CI gates?**
   Pint (seconds, style), PHPStan (type/contract errors tests miss), Pest against a real MySQL service (behavior), asset build as an artifact (build once, deploy the same bytes), gated deploy plus smoke checks. Cheapest-fails-first minimizes feedback latency.

8. **How do you monitor a queue that is "empty but dead"?**
   Liveness over depth: a scheduled ping job writes a heartbeat the health endpoint checks; `queue:monitor` covers backlog; oldest-job-age covers slow drain; an external dead-man's switch covers whole-host death.

## Laravel Documentation References

- Logging — https://laravel.com/docs/12.x/logging
- Error Handling — https://laravel.com/docs/12.x/errors
- Pulse — https://laravel.com/docs/12.x/pulse
- Health/up route — https://laravel.com/docs/12.x/configuration#health
- Migrations — https://laravel.com/docs/12.x/migrations
- Deployment — https://laravel.com/docs/12.x/deployment

## Additional Resources

- Sentry for Laravel — https://docs.sentry.io/platforms/php/guides/laravel/
- Spatie laravel-health — https://spatie.be/docs/laravel-health
- GitHub Actions: setup-php — https://github.com/shivammathur/setup-php
- Expand/contract (parallel change) — https://martinfowler.com/bliki/ParallelChange.html
- Monolog handlers & processors — https://seldaek.github.io/monolog/
- Deployer Laravel recipe — https://deployer.org/docs/7.x/recipe/laravel
