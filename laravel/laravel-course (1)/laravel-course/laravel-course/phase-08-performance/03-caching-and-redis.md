# Phase 8 · Lesson 3 — Caching & Redis

> **Phase 8 — Performance** · Estimated time: **5 hours**

## Learning Objectives

- [ ] Choose the right cache driver (file, redis, memcached, database, array) per environment
- [ ] Use the Cache facade fluently: `get`/`put`/`remember`/`rememberForever`/`forget` with sensible TTLs
- [ ] Design stable cache key schemes and use tags for group invalidation
- [ ] Prevent cache stampedes with atomic locks and serve stale data with `Cache::flexible()`
- [ ] Explain Redis data structures, persistence, and eviction policies at an operational level
- [ ] Design a caching + invalidation strategy for HRMS permission matrices, org charts, and dashboards

## Why This Topic Exists

Some answers are expensive to compute and change rarely: an org chart walks thousands of rows, a permission matrix joins five tables, a dashboard aggregates a year of invoices. Recomputing them on every request wastes database capacity and adds hundreds of milliseconds per page. Caching trades a little staleness and complexity for a lot of speed. The complexity is real, though — the two classic failure modes are *serving wrong data* (bad invalidation) and *everyone recomputing at once when the cache expires* (stampede). This lesson covers both the API and the failure modes, because enterprise caching bugs are subtle: nobody files a ticket saying "the cache is stale," they file one saying "I revoked his access yesterday and he still sees payroll."

## Theory

### 1. Cache drivers and when to use each

```php
// config/cache.php — 'default' comes from CACHE_STORE
'stores' => [
    'redis'     => ['driver' => 'redis', 'connection' => 'cache'],
    'database'  => ['driver' => 'database', 'table' => 'cache'],
    'file'      => ['driver' => 'file', 'path' => storage_path('framework/cache/data')],
    'memcached' => ['driver' => 'memcached', /* servers... */],
    'array'     => ['driver' => 'array'],   // per-process, gone after request
]
```

| Driver | Shared across servers | Speed | Tags | Use for |
|---|---|---|---|---|
| `redis` | Yes | Sub-ms | Yes | Production default; also queues, locks, rate limiting |
| `memcached` | Yes | Sub-ms | Yes | Pure cache when Redis isn't available; no persistence |
| `database` | Yes | ~1–5 ms | No | Small apps, no extra infra; watch table growth |
| `file` | No (per server) | ~0.1–1 ms | No | Local dev, single-server apps |
| `array` | No (per request) | ns | Yes | Tests; memoization within one request |

Two rules of thumb: multi-server production means Redis (or memcached); tests use `array` so state never leaks between cases. You can address any store explicitly: `Cache::store('redis')->get(...)`.

### 2. The Cache facade — core operations

```php
use Illuminate\Support\Facades\Cache;

// Read (with default)
$chart = Cache::get("tenant:{$tenantId}:org-chart", []);

// Write with TTL — accepts seconds or a DateInterval/Carbon
Cache::put("tenant:{$tenantId}:org-chart", $chart, now()->addHours(6));

// Write only if absent (atomic on redis/memcached — the basis of locks)
Cache::add("payroll-run:{$periodId}:started", true, 3600);

// The workhorse: compute-if-missing
$chart = Cache::remember("tenant:{$tenantId}:org-chart", 21600, function () use ($tenantId) {
    return OrgChartBuilder::forTenant($tenantId)->build();
});

// No expiry — only for data invalidated explicitly on write
$settings = Cache::rememberForever("tenant:{$tenantId}:settings", fn () =>
    TenantSetting::where('tenant_id', $tenantId)->pluck('value', 'key')->all()
);

// Invalidate / inspect / counters
Cache::forget("tenant:{$tenantId}:org-chart");
Cache::has('key');                 // beware: false for stored null
$value = Cache::pull('one-time');  // get + forget
Cache::increment("api:{$tenantId}:calls");  // atomic on redis
```

TTL guidance: pick the *maximum staleness the business tolerates*, not a magic number. Permission matrix: minutes (or event-invalidated). Org chart: hours. Public holiday calendar: a day. And add jitter to mass-created keys (`21600 + random_int(0, 600)`) so 10,000 tenant caches don't all expire in the same second.

### 3. Cache keys and tags

Keys are a public API inside your team — make them boring and collision-proof:

```
{app}:{tenant}:{domain}:{entity}:{id}:{version}
hrms:t42:perms:user:187:v3
hrms:t42:dashboard:leave-summary:2026-07
```

```php
// Centralize key construction — never inline string-build keys in controllers
final class CacheKeys
{
    public static function permissions(Tenant $tenant, User $user): string
    {
        return "hrms:t{$tenant->id}:perms:user:{$user->id}:v".config('cache-versions.perms');
    }
}
```

**Tags** (redis/memcached/array only) let you flush a family of keys at once:

```php
Cache::tags(["tenant:{$tenantId}", 'dashboards'])
    ->remember("leave-summary:{$month}", 3600, fn () => $builder->build($tenantId, $month));

// Employee data changed → drop every dashboard for this tenant, nothing else
Cache::tags(["tenant:{$tenantId}", 'dashboards'])->flush();
```

Tagged reads require the same tags in the same context. If your store lacks tags (file/database), emulate group invalidation with a **version key**: include `Cache::get("tenant:{$id}:dash-version", 1)` in every key, and "flush" by incrementing the version (old entries age out via TTL).

### 4. Stampede prevention — locks and `Cache::flexible()`

The stampede: a hot key expires, and 200 concurrent requests all miss and all run the expensive query at once, flattening the database — a self-inflicted outage that recurs every TTL.

**Atomic locks** make one request compute while others wait or serve old data:

```php
$report = Cache::get($key);

if ($report === null) {
    $lock = Cache::lock("lock:{$key}", 30);   // Redis SET NX EX under the hood

    if ($lock->get()) {                        // I'm the one recomputer
        try {
            $report = ReportBuilder::build($tenantId);
            Cache::put($key, $report, 3600);
        } finally {
            $lock->release();
        }
    } else {
        // Someone else is computing — wait briefly, then read their result
        $lock->block(10);
        $report = Cache::get($key);
    }
}
```

**`Cache::flexible()`** — stale-while-revalidate, built in (Laravel 11.23+/12):

```php
$summary = Cache::flexible(
    "hrms:t{$tenantId}:dashboard:leave-summary",
    [3600, 21600],   // fresh for 1h; servable-but-stale until 6h
    fn () => LeaveSummary::build($tenantId),
);
```

Semantics: within 1 hour → cached value, no work. Between 1 and 6 hours → the *stale* value is returned immediately, and recomputation is deferred to run after the response (one recomputer, lock-protected). Past 6 hours → blocking recompute. Users almost never wait for the expensive path, and the stampede window disappears. Ideal for dashboards and reports where seconds-old data is indistinguishable from live.

### 5. Redis beyond "a fast cache"

Redis is an in-memory data-structure server; Laravel uses it for cache, sessions, queues, broadcasting, rate limiting, and locks. Structures worth knowing even if Laravel abstracts them:

| Structure | Redis ops | Laravel usage / direct use |
|---|---|---|
| String | GET/SET/INCR | `Cache::put/get/increment`; serialized PHP values |
| Hash | HSET/HGETALL | Compact per-entity field maps (e.g., live presence data) |
| List | LPUSH/BRPOP | Queue driver internals |
| Set | SADD/SISMEMBER | Tag membership; "online user ids" |
| Sorted set | ZADD/ZRANGE | Leaderboards, delayed/reserved queue jobs, sliding-window rate limits |

```php
use Illuminate\Support\Facades\Redis;

// Direct structure access when Cache's flat KV model doesn't fit
Redis::zadd("hrms:t{$tenantId}:top-overtime:2026-07", $hours, $employeeId);
$top10 = Redis::zrevrange("hrms:t{$tenantId}:top-overtime:2026-07", 0, 9, 'WITHSCORES');
```

**Redis vs database cache driver**: database cache adds load to the very system you're protecting, offers no tags, ~1–5 ms reads vs sub-ms, and its `cache` table bloats without pruning. It's acceptable for small single-DB apps; beyond that, Redis pays for itself immediately.

**Persistence**: RDB (periodic snapshots, may lose the last minutes on crash) vs AOF (append-only log, near-zero loss, larger/slower). For a *pure cache*, persistence off or RDB-only is fine — cold cache is a performance event, not data loss. If the same Redis holds **queues**, treat it as a datastore: AOF `everysec`, replication, and ideally a separate instance from the cache (`REDIS_CACHE_DB` or a distinct server) so `FLUSHDB`/eviction can never eat jobs.

**Eviction policies** (`maxmemory-policy`): for a dedicated cache instance use `allkeys-lru` (evict least-recently-used anywhere) — set an explicit `maxmemory`. `volatile-lru` only evicts keys that have TTLs; `noeviction` (a common default) makes writes *error* when memory is full — correct for a queue instance, an outage for a cache one. This asymmetry is precisely why cache and queues should not share an instance/policy.

### 6. What to cache in an HRMS — and how to invalidate it

| Data | Compute cost | Change rate | Strategy |
|---|---|---|---|
| Permission matrix per user | 5-table join | On role/permission edits | `rememberForever` + event-driven `forget` (correctness-critical) |
| Org chart per tenant | Recursive CTE, 10k rows | Weekly-ish | `remember` 6h + explicit flush on Employee dept/manager change |
| Dashboard aggregates (headcount, leave, payroll totals) | Heavy GROUP BYs | Continuous but tolerant | `Cache::flexible([300, 3600])` — staleness invisible |
| Reference data (leave types, grades, holidays) | Cheap but ubiquitous | Rare | `rememberForever` + flush from admin CRUD observers |
| External FX rates for payroll | API call, rate-limited | Daily | `remember` 24h + scheduled warm-up command |

Invalidation belongs next to the write, typically in model observers or domain events:

```php
class EmployeeObserver
{
    public function saved(Employee $employee): void
    {
        if ($employee->wasChanged(['department_id', 'manager_id', 'status'])) {
            Cache::forget(CacheKeys::orgChart($employee->tenant));
            Cache::tags(["tenant:{$employee->tenant_id}", 'dashboards'])->flush();
        }
    }
}

// Roles/permissions — never let these drift
class RolePermissionSynced
{
    public function handle(PermissionsChanged $event): void
    {
        foreach ($event->affectedUserIds as $userId) {
            Cache::forget(CacheKeys::permissionsFor($event->tenantId, $userId));
        }
    }
}
```

Decision rule: **correctness-critical data (authz, money) is event-invalidated with short or no TTL reliance; convenience data (dashboards) is TTL/flexible with tags as a bulk-flush hatch.** When in doubt, shorter TTL — a cheap recompute beats a wrong answer.

## Real-World Use Cases

- **HRMS permission matrix** — every request checks abilities; caching the resolved matrix per user turned a 5-join, 12 ms lookup ×N checks into a sub-ms Redis hit, with observer-driven `forget` on role changes so revocations apply within one request.
- **Org chart (10k employees)** — recursive tree build took ~1.8 s; cached 6h per tenant with flush-on-reassignment, page now renders in ~90 ms.
- **ERP finance dashboard** — YTD revenue, AR aging, top customers: `Cache::flexible([300, 3600])` means the CFO never waits 4 s; recomputes happen after responses.
- **CRM lead router** — round-robin pointer and per-rep open-lead counts kept as Redis counters (`increment`), avoiding a COUNT(*) per inbound lead.
- **Multi-tenant SaaS plan limits** — `tenant:{id}:limits` cached forever, flushed by billing webhooks; every API request checks limits without touching Postgres.

## Best Practices

| Practice | Why |
|---|---|
| Centralize key construction in a `CacheKeys` class | Prevents typo'd keys and undiscoverable invalidation sites |
| Prefix every key with tenant id in multi-tenant apps | Cross-tenant cache bleed is a data breach, not a bug |
| Always set `maxmemory` + `allkeys-lru` on cache Redis | Unbounded Redis eventually OOMs the host or blocks writes |
| Separate Redis for cache vs queues/sessions | Different persistence and eviction needs; cache flush must not kill jobs |
| Put invalidation in observers/events beside the write | Invalidation scattered across controllers always misses a path |
| Add TTL jitter to mass-created keys | Avoids synchronized expiry stampedes |
| Use `flexible()` or locks on any key that is hot + expensive | One recomputer instead of hundreds |
| Treat cache as ephemeral — app must work (slower) when cold | Redis restarts happen; cold start must not 500 |
| Never cache full model instances for long TTLs | Serialized stale schemas break on deploy; cache arrays/DTOs |

## Common Mistakes

**Caching per-user data under a shared key**

```php
// ❌ first user's payslips shown to everyone for an hour
$slips = Cache::remember('payslips-latest', 3600, fn () =>
    Payslip::where('employee_id', auth()->id())->latest()->take(6)->get());

// ✅ identity in the key (and tenant, always)
$slips = Cache::remember(
    "hrms:t{$tenantId}:payslips:emp:{$employeeId}:latest", 3600, fn () =>
    Payslip::where('employee_id', $employeeId)->latest()->take(6)->get());
```

**Invalidating by TTL when correctness matters**

```php
// ❌ revoked manager keeps payroll access for up to 1h
Cache::remember("perms:{$userId}", 3600, fn () => $resolver->for($user));

// ✅ cache forever, forget on the write path (observer/event)
Cache::rememberForever(CacheKeys::permissionsFor($tenantId, $userId), fn () => $resolver->for($user));
// + Cache::forget(...) in the role-change event listener
```

**`Cache::has()` around a null-storing computation**

```php
// ❌ stored null looks like a miss → recomputes forever
if (! Cache::has($key)) { Cache::put($key, $service->maybeNull(), 600); }
$value = Cache::get($key);

// ✅ remember() handles it; or wrap nullable results in a sentinel/array
$value = Cache::remember($key, 600, fn () => $service->maybeNull());
```

**Flushing the whole store to invalidate one family**

```php
// ❌ nukes sessions, other tenants, rate limiters — cache_clear as collateral damage
Cache::flush();

// ✅ tags (or version keys) scope the blast radius
Cache::tags(["tenant:{$tenantId}", 'dashboards'])->flush();
```

**Hot expensive key with plain `remember()`**

```php
// ❌ at expiry, every concurrent request runs the 4s aggregate — stampede
Cache::remember('company-dashboard', 300, fn () => Dashboard::build());

// ✅ stale-while-revalidate: one deferred recomputer, users never wait
Cache::flexible('company-dashboard', [300, 3600], fn () => Dashboard::build());
```

## Performance Considerations

- **Measured wins**: HRMS dashboard aggregates — before: 14 queries, ~3.9 s per view; after `flexible()`: 1 Redis GET, ~6 ms served, recompute amortized in the background. Permission checks — before: ~12 ms × ~8 checks/request ≈ 96 ms; after: ~0.4 ms × 8 ≈ 3 ms.
- **Round-trips add up here too**: 30 sequential `Cache::get()` calls at 0.5 ms each is 15 ms of pure latency. Batch with `Cache::many([...])` / `putMany()`, or restructure into one composite key.
- **Serialization cost**: caching a 10k-model Collection means `serialize()`/`unserialize()` megabytes per hit — sometimes slower than the query you avoided. Cache the *derived array/DTO* (the chart structure, the matrix), not model graphs.
- **Big values**: keep entries under ~100 KB where possible; >1 MB values strain Redis network buffers and PHP memory on every read. Split monoliths (`dashboard:widgets:headcount`, `...:leave`, `...:finance`) so pages fetch only what they render.
- **Tag overhead**: tagged writes maintain per-tag set structures — a small write amplification; don't tag keys you'll never group-flush.
- **`igbinary` serializer + phpredis** extension can cut payload size ~30–50% and CPU vs predis + native serialize for heavy cache traffic.
- **Warm critical caches on deploy** (a `cache:warm` artisan command for org charts, reference data) so the post-release minute isn't a stampede of cold misses.

## Security Considerations

- **Tenant isolation in keys is non-negotiable.** A missing `t{$tenantId}` prefix on a permission or dashboard key means Tenant A can be served Tenant B's data. Code-review cache keys like you review SQL.
- **Never cache secrets or tokens in shared stores casually** — Redis has no per-key ACLs from the app's perspective; anything with `redis-cli` access reads everything. Encrypt values that must be cached (e.g., short-lived third-party tokens) and keep TTLs tight.
- **Stale authorization is a vulnerability**, not a performance quirk: revocation must invalidate cached permission/role data synchronously (observer/event), and the cache path must fail *closed* (a Redis outage should fall back to the DB check, never to "allow").
- **Harden Redis itself**: bind to private interfaces, require AUTH/TLS, disable/rename `FLUSHALL`, `CONFIG`, `KEYS` in production. An open Redis port is a famous RCE/data-theft vector.
- **Cache poisoning**: never build cache keys from raw user input (headers, query strings) without normalization/allow-listing — attacker-controlled key parts can poison shared entries (classic with cached HTTP responses varying on unvalidated headers).
- **Session driver caution**: sessions in the same Redis as cache with `allkeys-lru` means memory pressure can evict live sessions — a security-adjacent availability failure. Separate instance or `volatile-lru` with sessions holding TTLs.

## Hands-On Exercises

1. **Driver tour.** Configure `file`, `database`, and `redis` stores. Write an artisan command that benchmarks 1,000 `put`+`get` cycles against each (`Benchmark::dd()`), and prints the ranking with timings.
2. **Remember + invalidate.** Cache a per-tenant leave-type list with `rememberForever`. Wire a `LeaveTypeObserver` that forgets the key on create/update/delete. Prove freshness with a feature test that edits a leave type and asserts the next read reflects it.
3. **Stampede lab.** Build an endpoint whose underlying computation sleeps 3 s. Hit it with 50 concurrent requests (`ab`/`wrk`/parallel `Http::pool`) on: plain `remember()`, a `Cache::lock()` guard, and `Cache::flexible()`. Record how many times the closure actually ran in each mode (increment a counter inside it).
4. **Tag vs version-key invalidation.** Implement dashboard caching twice: once with tags on Redis, once with the version-key pattern on the `file` store. Flush each and verify scope (other tenants' entries survive).
5. **Redis structures.** Without the Cache facade, build a "top 10 overtime this month" leaderboard with `ZADD`/`ZREVRANGE` updated from a `TimeEntryObserver`, and a sliding-window rate limiter for a report-export endpoint using a sorted set of timestamps.

## Mini Project

**"Tenant Dashboard Cache Layer"** — retrofit caching onto a slow HRMS dashboard.

Requirements checklist:

- [ ] Dashboard endpoint aggregates: headcount by department, pending leave count, payroll cost MTD, upcoming anniversaries (4 heavy queries)
- [ ] Each widget cached independently under `hrms:t{id}:dashboard:{widget}:{period}` via a `CacheKeys` class
- [ ] Widgets use `Cache::flexible([300, 3600])`; closure run-count exposed in a debug header to prove SWR behavior
- [ ] Employee/LeaveRequest/PayrollEntry observers flush the relevant tags on writes
- [ ] `php artisan dashboard:warm {tenant}` pre-computes all widgets; scheduled hourly
- [ ] Feature tests: cold-cache correctness, warm-cache query count == 0, invalidation-on-write, tenant isolation (tenant B never sees tenant A's cached widget)
- [ ] Graceful degradation test: with Redis store swapped for a failing fake, endpoint still returns live data

## Enterprise Project Example

Permission matrix caching in a multi-tenant HRMS (Employee, Department, Tenant models; spatie-style roles).

```php
// tables: users, roles, permissions, role_user (tenant-scoped), permission_role
// Resolved matrix example: ['leave.approve' => true, 'payroll.view' => false, ...]

final class CachedPermissionResolver
{
    public function __construct(private readonly DatabasePermissionResolver $inner) {}

    public function abilitiesFor(User $user): array
    {
        return Cache::rememberForever(
            CacheKeys::permissions($user->tenant_id, $user->id),
            fn () => $this->inner->abilitiesFor($user)   // the 5-table join, ~12 ms
        );
    }

    public function forget(int $tenantId, int $userId): void
    {
        Cache::forget(CacheKeys::permissions($tenantId, $userId));
    }
}

// Invalidation — beside every write path that affects authz
class RoleUserObserver
{
    public function __construct(private readonly CachedPermissionResolver $resolver) {}

    public function saved(RoleUser $pivot): void
    {
        $this->resolver->forget($pivot->tenant_id, $pivot->user_id);
    }

    public function deleted(RoleUser $pivot): void
    {
        $this->resolver->forget($pivot->tenant_id, $pivot->user_id);
    }
}

// Role→permission edits affect many users: bulk invalidation via queued job
class FlushPermissionsForRole implements ShouldQueue
{
    public function __construct(public readonly int $tenantId, public readonly int $roleId) {}

    public function handle(): void
    {
        RoleUser::where('role_id', $this->roleId)
            ->pluck('user_id')
            ->each(fn ($userId) => app(CachedPermissionResolver::class)
                ->forget($this->tenantId, $userId));
    }
}
```

Gate integration calls `abilitiesFor()`; a request making 8 authorization checks went from ~96 ms of permission SQL to ~3 ms of Redis reads, while role revocations propagate on the next request because invalidation lives on the write path, not on a TTL.

## Interview Questions

1. **`remember()` vs `rememberForever()` — how do you choose?** `remember` for data where TTL-bounded staleness is acceptable (dashboards, lists); `rememberForever` only when every write path explicitly invalidates (reference data, permissions). Forever + missed invalidation = permanent staleness, so it demands observer/event coverage.
2. **What is a cache stampede and how do you prevent it?** A hot key expires and many concurrent requests recompute simultaneously, overloading the source. Prevent with atomic locks (one recomputer, others wait/serve old), stale-while-revalidate (`Cache::flexible`), TTL jitter, and scheduled warming.
3. **How does `Cache::flexible()` differ from `remember()`?** It takes `[fresh, total]` TTLs: within fresh it's a plain hit; between fresh and total it returns the stale value immediately and refreshes in the background (deferred, lock-guarded); only past total does a request block on recompute.
4. **When are cache tags the wrong tool?** On stores that don't support them (file/database), when you'd never group-flush those keys (pure overhead), or when you need cross-store portability — then version-key namespacing is the portable alternative.
5. **Cache invalidation strategies you'd use in an HRMS?** Event/observer-driven `forget` for correctness-critical data (permissions, settings), TTL+SWR for tolerant aggregates (dashboards), tags/version keys for family flushes on coarse changes, and key-embedded versions (`updated_at` in key) for immutable-once-written artifacts.
6. **Redis eviction policies — which for a cache, which for a queue?** Cache: `allkeys-lru` (or `allkeys-lfu`) with explicit `maxmemory` — evicting is fine, erroring is not. Queue/session instance: `noeviction` — losing jobs silently is unacceptable; scale memory instead. Hence separate instances.
7. **Why can caching Eloquent models directly bite you?** Long-TTL serialized models resurrect stale attribute schemas after deploys (`__PHP_Incomplete_Class` or missing casts), are heavy to (de)serialize, and drag relations along accidentally. Cache plain arrays/DTOs derived from models.
8. **Redis is down — what should your app do?** Degrade, not die: cache reads fall through to the source (slower but correct), authorization fails closed to DB checks, and health checks alert. This is why "app must work with a cold/absent cache" is a design requirement, verified by a test with a broken store.

## Laravel Documentation References

- https://laravel.com/docs/12.x/cache
- https://laravel.com/docs/12.x/cache#cache-tags
- https://laravel.com/docs/12.x/cache#atomic-locks
- https://laravel.com/docs/12.x/cache#swr (stale-while-revalidate / flexible)
- https://laravel.com/docs/12.x/redis
- https://laravel.com/docs/12.x/session
- https://laravel.com/docs/12.x/rate-limiting
- https://laravel.com/docs/12.x/scheduling (cache warming commands)

## Additional Resources

- Redis docs: "Key eviction" and "Persistence" pages — the operational half of this lesson
- Book: *Redis in Action* (Josiah Carlson) — data-structure patterns beyond KV
- Article: "Caching for Cash" (talk by Kai Sassnowski) — practical Laravel caching decision-making
- Package: `phpredis` extension (vs predis) — measurable latency/CPU win at scale
- Package: `laravel/horizon` — visibility into the Redis your queues share (or shouldn't)
- Tool: `redis-cli --bigkeys` and `MEMORY USAGE key` — find the entries bloating your instance
