# Phase 17 · Lesson 3 — Tenant Security: Queues, Cache, Storage & Offboarding

> **Phase 17 — Multi-Tenancy** · Estimated time: **6 hours**

## Learning Objectives

- [ ] Treat tenant isolation as a security boundary and audit every access path against it
- [ ] Use scoped route model binding and write tests that hunt cross-tenant leaks
- [ ] Serialize tenant context into queued jobs and restore it in workers correctly
- [ ] Isolate cache entries per tenant with key prefixes and tags
- [ ] Isolate file storage per tenant (directories, buckets, signed URLs)
- [ ] Apply tenant-aware rate limiting and per-tenant feature flags with Pennant
- [ ] Design GDPR-compliant tenant offboarding: export, deletion, and backup handling

## Why This Topic Exists

Lesson 1 scoped Eloquent queries; Lesson 2 chose where data lives. Neither is enough, because tenant data flows through more than the database: it sits in Redis cache keys, rides inside queued job payloads, lands on S3 as uploaded contracts, and leaks through unscoped route bindings long before any query scope runs.

**Tenant isolation is a security boundary, not a query feature.** Every subsystem that touches tenant data must enforce it independently, because attackers (and bugs) probe the weakest layer, never the strongest. The classic failure modes are known and repeatable: the ID-swap URL attack, the lost-tenant-context queue bug, the shared cache key that serves tenant A's dashboard numbers to tenant B. This lesson closes each one and finishes with the legally mandated end of the lifecycle: offboarding a tenant with a defensible export-and-erase procedure.

## Theory

### 1. The isolation audit model

```
                 ┌──────────────────────────────────────────┐
 Request ───────▶│ Route binding   ← scoped? (§2)           │
                 │ Policy/Gate     ← tenant-checked? (§2)   │
                 │ Query           ← global scope (L1)      │
                 │ Cache           ← prefixed/tagged? (§4)  │
                 │ Queue           ← context serialized?(§3)│
                 │ Storage         ← path/bucket scoped?(§5)│
                 │ Rate limiter    ← per-tenant keys? (§6)  │
                 └──────────────────────────────────────────┘
 Rule: every layer enforces tenancy INDEPENDENTLY.
 A single layer's failure must not be sufficient for a leak.
```

### 2. Route model binding and the ID-swap attack

The most common cross-tenant vulnerability in review is trivially simple. Tenant A's user is on `/leave-requests/8341`; they type `8342` — an ID belonging to tenant B:

```php
// ❌ Unscoped binding: finds ANY leave request by ID, then maybe forgets to authorize
Route::get('/leave-requests/{leaveRequest}', [LeaveRequestController::class, 'show']);
```

With the `BelongsToTenant` global scope from Lesson 1, implicit binding is already filtered — the scope applies to the binding query, so tenant B's row resolves as a 404. Defense in depth still demands both of:

```php
// ✅ 1. Scope-aware binding (global scope covers it), plus child scoping for nesting:
Route::get('/employees/{employee}/leave-requests/{leaveRequest:id}', ...)
    ->scopeBindings();   // leaveRequest must belong to employee, not just exist

// ✅ 2. Policy that re-checks tenancy explicitly — never rely on the scope alone
final class LeaveRequestPolicy
{
    public function view(User $user, LeaveRequest $leave): bool
    {
        return $user->tenant_id === $leave->tenant_id      // belt AND suspenders
            && ($leave->employee->user_id === $user->id
                || $user->employee->manages($leave->employee));
    }
}
```

**Leak-hunting tests** — write these once as an abstract case and run them for every tenant-owned resource:

```php
final class CrossTenantLeakTest extends TestCase
{
    public function test_cannot_view_other_tenants_leave_request(): void
    {
        [$acme, $globex] = Tenant::factory()->count(2)->create();
        $foreign = LeaveRequest::factory()->forTenant($globex)->create();

        $this->actingAsTenantUser($acme)
            ->get(route('leave-requests.show', $foreign->getKey()))
            ->assertNotFound();               // 404, not 403: don't confirm existence
    }

    public function test_cannot_update_approve_or_delete_foreign_records(): void
    {
        // same pattern for PUT/PATCH/DELETE and for every model:
        // Employee, Department, Invoice, Payslip, Document...
    }

    public function test_index_never_lists_foreign_rows(): void
    {
        [$acme, $globex] = Tenant::factory()->count(2)->create();
        LeaveRequest::factory()->count(3)->forTenant($globex)->create();

        $this->actingAsTenantUser($acme)
            ->get(route('leave-requests.index'))
            ->assertJsonCount(0, 'data');
    }
}
```

Make the suite systematic: iterate `get_declared_classes` for models using `BelongsToTenant` (or maintain an explicit registry) and assert each has a leak test — a CI check that fails when someone adds a tenant model without one.

### 3. Queue isolation — the classic lost-tenant-context bug

The bug: a controller (tenant context set by middleware) dispatches a job; the job runs later in a **worker process where no middleware ever ran**. The job calls `Employee::create()` → the `creating` hook finds no tenant → exception if you built Lesson 1 correctly, or *silently writes with the wrong/NULL tenant* if you didn't. Worse variants: the worker still holds the *previous* job's tenant context and writes tenant A's payslip into tenant B.

The fix has three parts — capture, restore, reset:

```php
// 1. CAPTURE — a trait jobs use; records the tenant at dispatch time
trait TenantAware
{
    public string $tenantId;

    public function initializeTenantAware(): void   // called from constructor
    {
        $this->tenantId = app(TenantContext::class)->tenant()->id;
    }
}

// 2. RESTORE + 3. RESET — a queue middleware, not per-job boilerplate
final class RestoreTenantContext
{
    public function handle(object $job, Closure $next): void
    {
        if (! property_exists($job, 'tenantId')) {
            $next($job);                            // platform-level job, no tenant
            return;
        }

        $tenant = Tenant::findOrFail($job->tenantId);

        $context = app(TenantContext::class);
        $context->set($tenant);
        // multi-DB strategy: also app(DatabaseSwitcher::class)->switchTo($tenant);

        try {
            $next($job);
        } finally {
            $context->clear();                      // NEVER let context leak into
            // multi-DB: switchToCentral();         // the next job on this worker
        }
    }
}

// Job:
final class GeneratePayslipJob implements ShouldQueue
{
    use Queueable, TenantAware;

    public function __construct(public int $employeeId)
    {
        $this->initializeTenantAware();
    }

    public function middleware(): array
    {
        return [new RestoreTenantContext()];
    }

    public function handle(CalculatePayslipAction $action): void
    {
        // context restored: Employee::findOrFail is tenant-scoped again
        $action->execute(Employee::findOrFail($this->employeeId));
    }
}
```

The `finally`-reset is the part everyone forgets: without it, a worker that processed a tenant-aware job keeps that tenant for subsequent jobs that *forgot* their trait — turning a missing-context error into a wrong-context breach. (Packages: `stancl/tenancy` and `spatie/laravel-multitenancy` both ship exactly this capture/restore/reset machinery for their contexts.)

### 4. Cache isolation

A cache key like `dashboard:stats` is shared by every tenant — tenant A's headcount renders on tenant B's dashboard. Two mechanisms:

**Per-tenant key prefix** (set once in `ResolveTenant` middleware, Lesson 1):

```php
config(['cache.prefix' => 'tenant:'.$tenant->id]);
Cache::forget('dashboard:stats');    // actually tenant:01J8...:dashboard:stats
```

Prefixing is total but blunt: flushing one tenant means iterating known keys or versioning the prefix (`tenant:{id}:v{n}` where bumping `n` orphans old entries for TTL cleanup).

**Tags** (Redis/Memcached) allow surgical per-tenant flushes:

```php
Cache::tags(['tenant:'.$tenant->id])
    ->remember('dashboard:stats', 300, fn () => $this->computeStats());

Cache::tags(['tenant:'.$tenant->id])->flush();   // offboarding, plan change
```

A `TenantCache` wrapper keeps call sites honest:

```php
final class TenantCache
{
    public function __construct(private TenantContext $context) {}

    public function remember(string $key, int $ttl, Closure $callback): mixed
    {
        return Cache::tags([$this->tag()])->remember($key, $ttl, $callback);
    }

    public function flushTenant(): void
    {
        Cache::tags([$this->tag()])->flush();
    }

    private function tag(): string
    {
        return 'tenant:'.$this->context->tenant()->id;
    }
}
```

Audit rule: raw `Cache::` calls in tenant-facing code are review flags; they must justify why the data is tenant-independent (e.g., a public holiday calendar shared by all tenants in a country).

### 5. Storage isolation

Uploaded documents (contracts, payslips, ID scans) are among the most sensitive tenant data. Isolation layers:

```php
// Per-tenant directory convention, enforced by one service — never hand-built paths
final class TenantStorage
{
    public function __construct(private TenantContext $context) {}

    public function put(string $path, UploadedFile $file): string
    {
        return $file->storeAs($this->root().'/'.$path, $file->hashName(), 's3');
    }

    public function temporaryUrl(string $path, int $minutes = 10): string
    {
        abort_unless(str_starts_with($path, $this->root().'/'), 403);  // path traversal guard

        return Storage::disk('s3')->temporaryUrl($path, now()->addMinutes($minutes));
    }

    private function root(): string
    {
        return 'tenants/'.$this->context->tenant()->id;
    }
}
```

- **Directory-per-tenant** (`tenants/{ulid}/documents/...`) on a shared bucket suits most SaaS; the path prefix is enforced by `TenantStorage`, and nothing else may touch the disk directly.
- **Bucket-per-tenant** for enterprise/compliance tiers: per-bucket policies, per-bucket encryption keys (SSE-KMS with tenant-specific keys), per-bucket replication regions — the storage twin of database-per-tenant.
- **Never serve files by guessable public URL.** Every download goes through an authorized route that checks the document's policy, then issues a short-lived **signed URL** (`temporaryUrl`). The DB row (`documents` table with `tenant_id`, `path`, `visibility`) is the source of truth; the path stored there is validated against the tenant root on write *and* on read.

### 6. Tenant-aware rate limiting

Per-user limits don't stop one tenant's script from consuming the API capacity of all tenants (noisy neighbor at the HTTP layer); global limits punish everyone for one abuser. Limit per tenant, and sell higher limits as a plan feature:

```php
// AppServiceProvider::boot()
RateLimiter::for('tenant-api', function (Request $request) {
    $tenant = app(TenantContext::class)->tenant();

    return [
        Limit::perMinute($tenant->plan->apiRateLimit())        // e.g. 60 / 600 / 6000
            ->by('tenant:'.$tenant->id),
        Limit::perMinute(30)->by('user:'.$request->user()->id), // per-user sublimit
    ];
});

// routes/api.php
Route::middleware(['auth:sanctum', 'tenant', 'throttle:tenant-api'])->group(...);
```

Apply the same idea beyond HTTP: queue job middleware `RateLimited('tenant-exports')` keyed by tenant stops one tenant's 500 report jobs from starving the fleet's workers.

### 7. Per-tenant feature flags with Pennant

Enterprise sales runs on "can you enable X just for us?" — model flags per tenant, not per user:

```php
// Service provider
Feature::define('advanced-payroll', function (Tenant $tenant) {
    return match (true) {
        $tenant->plan === 'enterprise'      => true,
        $tenant->hasAddon('payroll-plus')   => true,
        default                             => false,
    };
});

// Anywhere behind the tenant context:
if (Feature::for($tenant)->active('advanced-payroll')) { ... }

// Blade/Inertia share for the Vue side:
'features' => Feature::for($tenant)->all(),
```

Pennant stores resolved values per scope (the tenant) in its `features` table — decisions are stable until you `Feature::for($tenant)->forget(...)`. Flags become part of the tenant's contract surface: gate routes, navigation items, and queue workflows from the same definitions so UI and API can't disagree.

### 8. Tenant offboarding — export, deletion, GDPR

Offboarding is a legal workflow, not a `DELETE` statement. GDPR (and most enterprise contracts) require: export on request (Art. 20 portability), erasure within a defined window (Art. 17), and proof.

```
Cancellation effective
   │
   ▼ suspend access (tenant->suspended_at) ── users locked out, data intact
   │   grace period (e.g. 30 days, contractual)
   ▼ export package
   │   ├─ per-model JSON/CSV dumps (scope-filtered) + uploaded files
   │   ├─ manifest with counts + checksums
   │   └─ delivered via time-limited signed URL to verified owner
   ▼ hard delete (after grace period + written confirmation)
   │   ├─ shared DB: DELETE by tenant_id (FK cascade order), chunked
   │   ├─ multi-DB:  DROP DATABASE tenant_x  (the clean win of that strategy)
   │   ├─ storage:   delete tenants/{id}/ prefix or the bucket
   │   ├─ cache:     Cache::tags("tenant:{id}")->flush()
   │   └─ search/analytics/logs: purge tenant-keyed documents
   ▼ record: offboarding_log (who, when, what counts, checksum of manifest)
       Backups: deletion propagates as retention expiry (e.g. 35 days);
       document this window in the DPA — it is the honest answer.
```

```php
final class OffboardTenantAction
{
    public function execute(Tenant $tenant, OffboardingRequest $request): void
    {
        abort_unless($tenant->isSuspended(), 422, 'Suspend before offboarding.');

        Bus::chain([
            new ExportTenantDataJob($tenant->id),        // package + signed URL email
            new PurgeTenantRecordsJob($tenant->id),      // chunked deletes / DROP DATABASE
            new PurgeTenantStorageJob($tenant->id),      // S3 prefix/bucket
            new PurgeTenantCacheAndSearchJob($tenant->id),
            new RecordOffboardingJob($tenant->id, $request->confirmedBy),
        ])->dispatch();
    }
}
```

Deletion code runs `withoutGlobalScope` by necessity (the context may be gone) — it is the one place where raw `where('tenant_id', $id)` is mandatory and must be triple-reviewed.

## Real-World Use Cases

- **HRMS payslip generation:** monthly payroll dispatches 10,000 `GeneratePayslipJob`s across 300 tenants; `RestoreTenantContext` + per-tenant `RateLimited` job middleware keep workers correct and fair.
- **CRM document vault:** contracts stored under `tenants/{id}/contracts/`, served exclusively through policy-checked signed URLs; enterprise tier gets its own KMS-encrypted bucket.
- **ERP API partners:** integration partners get per-tenant API limits by plan (60/600/6000 rpm); one partner's runaway sync throttles only that tenant.
- **SaaS beta program:** `Feature::define('ai-review-summaries')` enabled for design-partner tenants via Pennant; support can toggle per tenant without deploys.
- **Offboarding at contract end:** a departing enterprise tenant receives a checksummed export package; 30 days later a chained purge deletes DB rows, S3 prefix, cache tags, and search documents, with an audit record for the DPA.

## Best Practices

| Practice | Why |
|---|---|
| Every tenant model has a cross-tenant leak test (enforced by a registry check in CI) | Turns "we think it's scoped" into "it's proven scoped" |
| Foreign-tenant resources return 404, not 403 | Don't confirm existence of other tenants' record IDs |
| Queue middleware restores AND resets context in `finally` | Worker reuse must never carry tenant state forward |
| All cache access in tenant paths goes through `TenantCache` | Raw `Cache::` calls are grep-able review flags |
| All file access goes through `TenantStorage`; paths validated against tenant root | Kills path traversal and hand-built path drift |
| Signed URLs short-lived (minutes) and issued post-policy-check | A leaked URL expires before it spreads |
| Rate limits keyed by tenant first, user second | Noisy-neighbor control + plan upsell surface |
| Offboarding is a chained, logged workflow with a grace period | Legal defensibility; no "oops" hard deletes |

## Common Mistakes

**Mistake 1 — Trusting job payload IDs without restored context**

```php
// ❌ Worker has no (or stale) tenant context; findOrFail hits the wrong scope
public function handle(): void
{
    $employee = Employee::withoutGlobalScopes()->findOrFail($this->employeeId);
    // "withoutGlobalScopes to make the test pass" — the leak is now permanent
}
```

```php
// ✅ Restore context via job middleware; keep the scoped lookup
public function middleware(): array { return [new RestoreTenantContext()]; }
public function handle(): void
{
    $employee = Employee::findOrFail($this->employeeId);   // scoped again
}
```

**Mistake 2 — Cache keys without tenant namespace**

```php
// ❌ First tenant to warm the cache defines everyone's dashboard
Cache::remember('dashboard:stats', 300, fn () => $this->stats());
```

```php
// ✅ Tenant-tagged via the wrapper
$this->tenantCache->remember('dashboard:stats', 300, fn () => $this->stats());
```

**Mistake 3 — Serving uploads by path from user input**

```php
// ❌ ?file=tenants/OTHER_TENANT/contracts/x.pdf — path traversal across tenants
return Storage::disk('s3')->download($request->query('file'));
```

```php
// ✅ Resolve the Document row (tenant-scoped), authorize, then sign ITS path
$document = Document::findOrFail($request->integer('document_id'));
$this->authorize('view', $document);
return redirect($this->tenantStorage->temporaryUrl($document->path));
```

**Mistake 4 — Rate limiting by user only**

```php
// ❌ A tenant with 500 users gets 500× the API capacity of a 1-user tenant
Limit::perMinute(60)->by($request->user()->id);
```

```php
// ✅ Tenant-level ceiling with a per-user sublimit inside it
[Limit::perMinute($plan->apiRateLimit())->by('tenant:'.$tenant->id),
 Limit::perMinute(30)->by('user:'.$request->user()->id)]
```

## Performance Considerations

- `RestoreTenantContext` adds one tenant fetch per job — cache `Tenant::find` behind a short-TTL store (`Cache::remember("tenant:{$id}", 60, ...)`) when job volume is high; invalidate on tenant updates.
- Cache tags on Redis cost extra round trips per operation versus plain keys; for ultra-hot paths prefer prefixed keys and reserve tags for data you genuinely need to flush per tenant.
- Signed URL generation is CPU-cheap (HMAC) — issue per request rather than storing; stored URLs become stale security liabilities.
- Chunk offboarding deletes (`->chunkById(1000)`) and run them off-peak; a single `DELETE ... WHERE tenant_id = ?` on a 100M-row shared table can lock and bloat (MySQL) or produce huge WAL spikes (Postgres). `DROP DATABASE` (multi-DB) is instant by comparison.
- Per-tenant rate limiter state lives in Redis — key cardinality is tenants × limiters, trivial; but choose windows carefully: 6,000/min plans need sliding-window semantics to avoid thundering-herd bursts at window edges.

## Security Considerations

- This entire lesson *is* security; the meta-points: **defense in depth** (binding + policy + scope + storage checks — any single failure is non-fatal), **fail loud** (missing context throws; never defaults to a tenant), and **observability** (tenant_id in every log line and audit event, or incident forensics are guesswork).
- Queue payloads are stored in Redis/DB — they contain tenant IDs and business data. Encrypt sensitive payload fields (`ShouldBeEncrypted` on jobs) and restrict queue-store access like any datastore holding tenant data.
- Pennant flags can gate *security-relevant* behavior (SSO enforcement, IP allowlists); treat flag mutation as an admin-audited action, not a support toggle.
- Export packages are the crown jewels at rest: encrypt them, deliver via single-use short-lived signed URLs to a verified owner identity, and expire + delete the package after pickup.
- Backups: erasure requests must be reflected in backup retention policy and documented in the DPA ("purged from live systems immediately; from backups within N days") — auditors ask exactly this.

## Hands-On Exercises

1. **Leak test suite.** Build the abstract cross-tenant leak test and the model-registry CI check. Introduce a deliberately unscoped route; watch the suite catch it; fix it.
2. **Break and fix the queue.** Dispatch a `GeneratePayslipJob` without `RestoreTenantContext` from a tenant request into a plain worker: observe the `TenantNotResolved` exception. Add the middleware and trait; verify the payslip lands in the right tenant. Then simulate the stale-context variant (two jobs, second without the trait) and prove the `finally` reset saves it.
3. **Cache bleed demo.** Write a failing test where two tenants share `dashboard:stats`, then fix with `TenantCache` tags and add a per-tenant flush on plan change.
4. **Signed document flow.** Implement the `documents` table + `TenantStorage` + policy-checked download route issuing 5-minute signed URLs. Prove the path-traversal case returns 403 and a foreign tenant's document_id returns 404.
5. **Full offboarding drill.** Provision a throwaway tenant with seeded data + files; run the export → verify manifest checksums → run the purge chain → assert zero rows, zero objects, zero cache tags, and one offboarding_log record remain.

## Mini Project

**Build: the tenant isolation hardening pack for the HRMS.**

Requirements checklist:

- [ ] `scopeBindings()` on nested tenant routes; policies re-check `tenant_id` explicitly
- [ ] Cross-tenant leak test suite covering Employee, Department, LeaveRequest, Invoice, Document + CI registry check
- [ ] `TenantAware` trait + `RestoreTenantContext` queue middleware (restore + `finally` reset), applied to all tenant jobs
- [ ] `TenantCache` wrapper adopted in dashboard and report code; per-tenant flush wired to plan changes
- [ ] `TenantStorage` with root validation + signed-URL-only downloads
- [ ] `throttle:tenant-api` limiter with plan-based tiers; queue rate limiting for export jobs
- [ ] Two Pennant flags (`advanced-payroll`, `beta-analytics`) resolved per tenant and shared to Inertia
- [ ] `OffboardTenantAction` chain: export package → purge DB/storage/cache/search → audit record

## Enterprise Project Example

Payslip lifecycle crossing every boundary in this lesson:

```
HR clicks "Run payroll"  (acme.hrms.app)
   │ ResolveTenant → context=acme; throttle:tenant-api checked
   ▼
StartPayrollRunAction ── tx ── dispatch GeneratePayslipJob × 1,200 (afterCommit)
   │                            each job: TenantAware captures acme
   ▼ worker (no HTTP, no middleware stack)
RestoreTenantContext ── restores acme (and tenant DB in multi-DB mode)
   ▼
CalculatePayslipAction ── writes payslips (tenant-scoped creating hook)
   ├─ PDF rendered → TenantStorage::put("payslips/2026-07/{emp}.pdf")
   ├─ TenantCache flush: tag tenant:acme, key payroll:summary
   └─ finally: context cleared before the next tenant's job
   ▼
Employee opens payslip → policy check → 5-min signed URL → S3
```

```sql
documents (id, tenant_id, employee_id, kind, path, created_at, ...)
    -- path always 'tenants/{tenant_ulid}/...'; validated on write and read
offboarding_logs (id, tenant_id, exported_at, purged_at, manifest_sha256,
                  confirmed_by, row_counts JSON)
```

Every hop — HTTP, queue, storage, cache — re-established tenancy independently; deleting any single check would still leave the payslip unreachable across tenants. That redundancy is the design goal, not an accident.

## Interview Questions

1. **Why is tenant isolation called a security boundary rather than a data-access feature?** Because its failure mode is a breach, not a bug: every subsystem (routing, authz, queries, cache, queues, storage) must enforce it independently so that no single missed check is sufficient for cross-tenant access.
2. **Explain the lost-tenant-context queue bug and its full fix.** Jobs run in workers where no middleware set the context, so scoped queries/creating hooks misbehave; worse, long-lived workers can retain the previous job's tenant. Fix: capture tenant id at dispatch (trait), restore via job middleware, and reset in `finally` so state never leaks to the next job.
3. **Route binding already 404s foreign records via the global scope — why also check tenant_id in policies?** Defense in depth: scopes can be bypassed (`withoutGlobalScope`, raw queries, future refactors), and policies also run for jobs/commands. Two independent checks mean one mistake is survivable.
4. **How do you flush exactly one tenant's cache?** Tag every tenant entry (`Cache::tags(["tenant:{id}"])`) and flush the tag; with prefix-only isolation, version the prefix and let old entries expire. A wrapper class keeps call sites from bypassing either.
5. **Design secure file downloads in a multi-tenant DMS.** DB row is authority (tenant-scoped `documents` with stored path under the tenant root); download route authorizes via policy, validates the path prefix, then redirects to a short-lived signed URL. No public paths, no user-supplied paths, per-tenant KMS buckets for regulated tiers.
6. **Why rate-limit by tenant instead of user, and how in Laravel?** Per-user limits let large tenants multiply their share and don't stop tenant-wide abuse. `RateLimiter::for` returning stacked limits — tenant ceiling (plan-based) plus per-user sublimit — throttles fairly and monetizes limits.
7. **How does Pennant support per-tenant features?** Define features with a `Tenant` scope resolver (`Feature::for($tenant)`); Pennant persists the resolved value per tenant, making flags stable, queryable, and toggleable per customer without deploys — the mechanism behind enterprise "enable X for us".
8. **What makes tenant offboarding GDPR-defensible?** Suspend-first grace period, verified export delivery (portability), chained and logged purge across DB/storage/cache/search (erasure), an audit record with counts and manifest checksum, and a documented backup-retention window in the DPA.

## Laravel Documentation References

- https://laravel.com/docs/12.x/routing#implicit-model-binding-scoping — `scopeBindings()`
- https://laravel.com/docs/12.x/queues#job-middleware — restore/reset middleware
- https://laravel.com/docs/12.x/queues#encrypted-jobs — `ShouldBeEncrypted`
- https://laravel.com/docs/12.x/cache#cache-tags — per-tenant tagging
- https://laravel.com/docs/12.x/filesystem#temporary-urls — signed storage URLs
- https://laravel.com/docs/12.x/rate-limiting — named limiters, `Limit::by`
- https://laravel.com/docs/12.x/pennant — feature flags with custom scopes
- https://laravel.com/docs/12.x/authorization#creating-policies — tenancy re-checks in policies

## Additional Resources

- Package: `laravel/pennant` — feature flags (first-party)
- Package: `stancl/tenancy` — study its queue/cache/filesystem bootstrappers as a checklist
- Package: `spatie/laravel-multitenancy` — `SwitchTenantTask` pattern for queues
- OWASP: Multi-tenancy and Broken Access Control (A01) guidance — the ID-swap class
- Article: AWS SaaS Lens — tenant isolation strategies section
- GDPR Articles 17 & 20 (erasure, portability) — the legal spec behind offboarding flows
