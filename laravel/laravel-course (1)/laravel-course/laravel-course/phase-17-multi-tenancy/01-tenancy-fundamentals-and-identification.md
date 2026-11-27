# Phase 17 · Lesson 1 — Multi-Tenancy Fundamentals & Tenant Identification

> **Phase 17 — Multi-Tenancy** · Estimated time: **5 hours**

## Learning Objectives

- [ ] Define multi-tenancy and distinguish it from multi-instance deployment
- [ ] Diagram the main tenancy models and their isolation/cost trade-offs
- [ ] Compare tenant identification strategies (subdomain, domain, path, header, user's tenant_id)
- [ ] Build tenant middleware that resolves and binds the current tenant into the container
- [ ] Implement a `BelongsToTenant` trait with a global scope and creating hook
- [ ] Design the `Tenant` model and a provisioning/onboarding flow

## Why This Topic Exists

You built an HRMS. Company A wants it. Then company B. Running one deployed copy per customer (multi-instance) means N servers, N deploy pipelines, N databases to migrate at 2 a.m. — operational cost grows linearly with sales, which kills SaaS economics.

Multi-tenancy is the alternative: **one application serving many customers (tenants), each seeing only its own data, as if it were the only customer**. The entire discipline reduces to two problems this phase covers:

1. **Identification** — for every request, job, and command: *which tenant is this?*
2. **Isolation** — given the tenant: *how do we guarantee they can never touch anyone else's data?*

Get identification wrong and users see errors. Get isolation wrong and company A reads company B's salaries — a breach that ends the business. That asymmetry shapes every decision in this phase.

## Theory

### 1. What multi-tenancy is (and is not)

```
Multi-instance (NOT multi-tenancy)          Multi-tenant
┌─────────┐ ┌─────────┐ ┌─────────┐         ┌───────────────────────────┐
│ App v2.1│ │ App v2.0│ │ App v1.9│         │        App (one build)    │
│ DB: acme│ │ DB: globx│ │ DB: init│        │  tenant ctx per request   │
└─────────┘ └─────────┘ └─────────┘         └─────────────┬─────────────┘
 3 deploys, 3 versions drift,                one deploy, one version,
 ops cost O(customers)                       data partitioned by tenant
```

A **tenant** is the unit of isolation — usually a customer company (`acme-corp` in your HRMS), sometimes a workspace or team. Everything a tenant owns (employees, leave requests, invoices) must be invisible to every other tenant; some things are shared platform-level (plans, feature definitions, the tenants table itself).

### 2. Tenancy models at a glance

```
            Shared everything ◀──────────────────────▶ Shared nothing
┌────────────────────┬─────────────────────┬──────────────────────────┐
│ Shared DB,         │ Shared app,         │ Shared app,              │
│ tenant_id column   │ schema per tenant   │ database per tenant      │
│                    │ (Postgres schemas)  │                          │
│ cheapest, easiest  │ middle ground       │ strongest isolation,     │
│ weakest isolation  │                     │ heaviest operations      │
└────────────────────┴─────────────────────┴──────────────────────────┘
```

This lesson's identification techniques apply to all three; Lesson 2 compares the data strategies in depth. What never changes: the app must know the current tenant before touching any tenant-owned resource.

### 3. Tenant identification strategies — comparison

| Strategy | Example | Pros | Cons | Best for |
|---|---|---|---|---|
| Subdomain | `acme.hrms.app` | Clean branding; tenant known pre-auth; easy local wildcard DNS | Wildcard TLS cert; cookie scoping care | B2B SaaS default |
| Custom domain | `hr.acme.com` | White-label; enterprise sales requirement | Per-domain TLS issuance (ACME automation); CNAME onboarding | Enterprise tiers |
| Path prefix | `hrms.app/acme/...` | One domain, one cert; simplest infra | Every route/URL generator needs the prefix; ugly; cookie sharing across tenants | Internal tools |
| Header | `X-Tenant: acme` | Clean for APIs/mobile; no URL coupling | Not for browsers; header spoofing must be validated against auth | Machine-to-machine APIs |
| Authenticated user's `tenant_id` | `$user->tenant_id` | Zero URL surface; can't be spoofed independently of auth | Tenant unknown pre-login (login page can't be tenant-branded); multi-tenant users need a switcher | Single-workspace apps |

Production systems combine them: subdomain (web) + header (API) + user's `tenant_id` as a **cross-check** — if the URL says `acme` but the authenticated user belongs to `globex`, that is a 403, not a silent switch.

### 4. The Tenant model

```php
// app/Domains/Tenancy/Models/Tenant.php
final class Tenant extends Model
{
    use HasUlids;

    protected $fillable = ['name', 'slug', 'plan', 'trial_ends_at', 'data'];

    protected function casts(): array
    {
        return [
            'trial_ends_at' => 'datetime',
            'suspended_at'  => 'datetime',
            'data'          => 'array',      // tenant-specific settings blob
        ];
    }

    public function domains(): HasMany
    {
        return $this->hasMany(TenantDomain::class);
    }

    public function isSuspended(): bool
    {
        return $this->suspended_at !== null;
    }
}
```

```sql
tenants        (id ULID, name, slug UNIQUE, plan, trial_ends_at, suspended_at, data JSON, ...)
tenant_domains (id, tenant_id, domain UNIQUE, is_primary, verified_at, ...)
```

Notes: ULIDs avoid leaking tenant counts through sequential IDs in URLs. A separate `tenant_domains` table supports both `{slug}.hrms.app` and any number of verified custom domains per tenant.

### 5. The tenant context service and resolution middleware

Centralize "who is the current tenant" in one container-bound service — never a global variable, never a static property sprinkled around:

```php
// app/Domains/Tenancy/TenantContext.php
final class TenantContext
{
    private ?Tenant $tenant = null;

    public function set(Tenant $tenant): void
    {
        $this->tenant = $tenant;
    }

    public function tenant(): Tenant
    {
        return $this->tenant ?? throw new TenantNotResolved();
    }

    public function tenantOrNull(): ?Tenant
    {
        return $this->tenant;
    }

    public function check(): bool
    {
        return $this->tenant !== null;
    }
}
```

```php
// TenancyServiceProvider
$this->app->scoped(TenantContext::class);   // scoped, NOT singleton: resets per
                                            // request/job under Octane and queues
```

The middleware resolves and binds:

```php
// app/Domains/Tenancy/Http/ResolveTenant.php
final class ResolveTenant
{
    public function __construct(private TenantContext $context) {}

    public function handle(Request $request, Closure $next): Response
    {
        $tenant = $this->resolveFrom($request)
            ?? abort(404);                       // unknown tenant = generic 404,
                                                 // don't confirm slugs exist
        if ($tenant->isSuspended()) {
            abort(403, 'This account is suspended.');
        }

        $this->context->set($tenant);

        // Make dependent services tenant-aware for this request
        config(['cache.prefix' => "tenant:{$tenant->id}"]);
        URL::defaults(['tenant' => $tenant->slug]);

        return $next($request);
    }

    private function resolveFrom(Request $request): ?Tenant
    {
        $host = $request->host();                          // acme.hrms.app or hr.acme.com

        if (str_ends_with($host, config('tenancy.central_domain'))) {
            $slug = str_replace('.'.config('tenancy.central_domain'), '', $host);

            return Tenant::query()->where('slug', $slug)->first();
        }

        return TenantDomain::query()
            ->where('domain', $host)
            ->whereNotNull('verified_at')
            ->first()?->tenant;
    }
}
```

Register it early in the `web`/`api` groups (before auth if you want tenant-branded login pages), and add the **cross-check** after auth:

```php
// EnsureUserBelongsToTenant middleware (after 'auth')
if ($request->user()->tenant_id !== $this->context->tenant()->id) {
    abort(403);   // URL tenant ≠ user's tenant: never silently switch
}
```

Resolution flow:

```
Request: https://acme.hrms.app/leave-requests
   │
   ▼
ResolveTenant middleware
   ├─ parse host → slug "acme" → Tenant::where(slug)
   ├─ suspended? → 403        not found? → 404
   ├─ TenantContext::set($tenant)  ← single source of truth
   └─ side bindings: cache prefix, URL defaults
   ▼
auth middleware → EnsureUserBelongsToTenant (cross-check)
   ▼
Controller / queries — all tenant-scoped automatically (next section)
```

### 6. Tenant-aware global scope — the BelongsToTenant trait

Manual `where('tenant_id', ...)` on every query is a guarantee of eventual disaster — one forgotten clause is a data leak. A global scope makes scoping automatic:

```php
// app/Domains/Tenancy/Concerns/BelongsToTenant.php
trait BelongsToTenant
{
    public static function bootBelongsToTenant(): void
    {
        static::addGlobalScope(new TenantScope());

        static::creating(function (Model $model): void {
            if ($model->getAttribute('tenant_id') === null) {
                $model->setAttribute(
                    'tenant_id',
                    app(TenantContext::class)->tenant()->id   // throws if unresolved
                );
            }
        });
    }

    public function tenant(): BelongsTo
    {
        return $this->belongsTo(Tenant::class);
    }
}
```

```php
// app/Domains/Tenancy/TenantScope.php
final class TenantScope implements Scope
{
    public function apply(Builder $builder, Model $model): void
    {
        $context = app(TenantContext::class);

        if ($context->check()) {
            $builder->where(
                $model->qualifyColumn('tenant_id'),
                $context->tenant()->id
            );
        }
    }
}
```

```php
final class Employee extends Model
{
    use BelongsToTenant;
    // Employee::all() is now always scoped; Employee::create() auto-fills tenant_id
}
```

Design decisions that matter:

- **The creating hook throws** when no tenant is resolved rather than inserting `NULL` — a background job that forgot tenant context fails loudly instead of creating orphan rows.
- **Platform/admin code** (cross-tenant reporting, support tooling) must opt out *explicitly*: `Employee::withoutGlobalScope(TenantScope::class)` — grep-able, reviewable.
- The scope no-ops when context is empty so central-domain code (marketing pages, tenant signup) can run; combine with tests asserting tenant routes always have context.

### 7. Provisioning and onboarding flow

Signup on the central domain creates the tenant, its first admin, and seed data — atomically where possible, queued where slow:

```php
final class ProvisionTenantAction
{
    public function execute(TenantSignupData $data): Tenant
    {
        $tenant = DB::transaction(function () use ($data) {
            $tenant = Tenant::create([
                'name'          => $data->companyName,
                'slug'          => $data->slug,
                'plan'          => 'trial',
                'trial_ends_at' => now()->addDays(14),
            ]);

            $tenant->domains()->create([
                'domain'      => $data->slug.'.'.config('tenancy.central_domain'),
                'is_primary'  => true,
                'verified_at' => now(),
            ]);

            // Seed inside tenant context so BelongsToTenant fills tenant_id
            app(TenantContext::class)->set($tenant);

            $admin = User::create([
                'tenant_id' => $tenant->id,
                'name'      => $data->adminName,
                'email'     => $data->adminEmail,
                'password'  => Hash::make($data->password),
                'role'      => Role::Owner,
            ]);

            DefaultLeavePolicies::seedFor($tenant);   // leave types, approval chains

            return $tenant;
        });

        TenantProvisioned::dispatch($tenant);   // afterCommit: welcome mail,
                                                // billing customer, analytics
        return $tenant;
    }
}
```

```
Signup form (central domain)
   │  POST /signup
   ▼
ProvisionTenantAction ── tx: tenant + primary domain + owner user + seeds
   │
   ├─ event: TenantProvisioned (afterCommit)
   │     ├─ create billing customer (Stripe)
   │     ├─ send welcome email with https://acme.hrms.app
   │     └─ notify sales/analytics
   ▼
Redirect → https://acme.hrms.app/login
```

For database-per-tenant models, provisioning additionally creates the database and runs migrations — that variant is covered in Lesson 2.

## Real-World Use Cases

- **HRMS SaaS:** each customer company is a tenant on `{slug}.hrms.app`; enterprise plan unlocks verified custom domains (`people.acme.com`) via the `tenant_domains` table.
- **ERP:** a holding company runs 6 subsidiaries as 6 tenants sharing one platform login; `EnsureUserBelongsToTenant` is replaced by a membership pivot (`tenant_user`) plus an explicit tenant switcher.
- **CRM API:** mobile and integration clients send `X-Tenant` + bearer token; middleware verifies the token's user belongs to that tenant before binding context.
- **Agency platform:** the agency (platform owner) uses `withoutGlobalScope(TenantScope::class)` in an internal admin panel to support customers — every such call is audit-logged.

## Best Practices

| Practice | Why |
|---|---|
| One `TenantContext` service, container-`scoped()` | Single source of truth; safe under Octane/queues |
| Resolve tenant in middleware, before controllers run | No code path can "forget" resolution |
| Cross-check URL tenant vs authenticated user's tenant | Spoofed subdomain/header cannot ride an existing session |
| `creating` hook throws when context missing | Orphan `NULL` tenant rows are impossible |
| Unknown tenant → 404, suspended → 403 | Don't leak which slugs exist; clear suspension UX |
| ULIDs for tenant IDs | No tenant-count leakage; sortable; index-friendly |
| `withoutGlobalScope(TenantScope::class)` only in named admin/report classes | Escape hatch stays grep-able and reviewable |
| Test helper `actingAsTenant($tenant)` used in every feature test | Tenancy is exercised by default, not bypassed |

## Common Mistakes

**Mistake 1 — Singleton context under Octane**

```php
// ❌ Singleton survives across requests: tenant A's context bleeds into B's request
$this->app->singleton(TenantContext::class);
```

```php
// ✅ scoped(): fresh instance per request/job lifecycle
$this->app->scoped(TenantContext::class);
```

**Mistake 2 — Trusting the header without a cross-check**

```php
// ❌ Any authenticated user can read another tenant by changing one header
$tenant = Tenant::where('slug', $request->header('X-Tenant'))->firstOrFail();
$context->set($tenant);
```

```php
// ✅ Header selects; membership authorizes
$tenant = Tenant::where('slug', $request->header('X-Tenant'))->firstOrFail();
abort_unless($request->user()->tenant_id === $tenant->id, 403);
$context->set($tenant);
```

**Mistake 3 — Scoping manually instead of globally**

```php
// ❌ 400 call sites, one forgotten where() = breach
$employees = Employee::where('tenant_id', $tenantId)->get();
```

```php
// ✅ BelongsToTenant trait; the query cannot be written unscoped by accident
$employees = Employee::all();
```

**Mistake 4 — Resolving tenant from user input on tenant pages**

```php
// ❌ tenant_id from the form body — attacker posts another tenant's id
LeaveRequest::create($request->all());
```

```php
// ✅ tenant_id never comes from input; the creating hook injects it from context
LeaveRequest::create($request->validated());   // 'tenant_id' not fillable-from-request
```

## Performance Considerations

- The tenant lookup runs on **every request** — cache it: `Cache::remember("tenant:host:{$host}", 300, ...)`, invalidated on tenant/domain updates. A missed index on `tenant_domains.domain` or `tenants.slug` taxes the whole app.
- The global scope adds one `WHERE tenant_id = ?` per query — free *if* every tenant-owned table's indexes lead with `tenant_id` (Lesson 2 covers composite index design).
- `URL::defaults` and config mutation in middleware are cheap; avoid heavyweight per-request work (feature-flag hydration, settings loads) in `ResolveTenant` — lazy-load those behind the context.
- Wildcard subdomains put every tenant behind the same HTTP cache namespace by default; include the host in cache keys for response caching/CDN.

## Security Considerations

- **Identification is authentication's sibling:** the resolved tenant must always be reconciled with the authenticated principal (user's tenant_id or a membership table). URL/header alone selects; it must never authorize.
- Session cookies on `.hrms.app` (dot-prefixed) are sent to *all* subdomains — either scope the cookie per subdomain or ensure the session's user is re-validated against the resolved tenant each request (the cross-check middleware does this).
- Enumeration: `nonexistent.hrms.app` should be indistinguishable from a real-but-forbidden tenant (404 both ways where feasible).
- Custom domains require verification (DNS TXT challenge) before activation — otherwise anyone can point a domain at your app and phish a tenant's brand.
- Log the tenant id in every log line (context processor) — forensics on a cross-tenant incident is impossible without it.

## Hands-On Exercises

1. **Strategy matrix.** For an HRMS with web app, mobile API, and white-label enterprise tier, write a one-page decision doc choosing identification per surface and the cross-check rules between them.
2. **Middleware + context.** Implement `TenantContext`, `ResolveTenant`, and `EnsureUserBelongsToTenant`. Feature-test: correct subdomain → 200; unknown → 404; suspended → 403; user from another tenant → 403.
3. **BelongsToTenant trait.** Apply to `Employee` and `LeaveRequest`. Tests: queries auto-scope; creates auto-fill; creating without context throws; `withoutGlobalScope` sees all rows.
4. **Provisioning.** Build `ProvisionTenantAction` + signup controller on the central domain. Assert the transaction rolls back cleanly when seeding fails (no half-provisioned tenant).
5. **Local wildcard setup.** Configure `*.hrms.test` locally (dnsmasq/hosts entries or Herd/Valet wildcard) and demo two tenants side by side in two browser profiles, proving session separation.

## Mini Project

**Build: tenancy foundation for the HRMS.**

Requirements checklist:

- [ ] `tenants` + `tenant_domains` migrations (ULID keys, unique slug/domain)
- [ ] `TenantContext` (`scoped`), `ResolveTenant`, `EnsureUserBelongsToTenant` middleware registered
- [ ] `BelongsToTenant` on `User`, `Employee`, `Department`, `LeaveRequest`
- [ ] Cached host→tenant resolution with invalidation on domain change
- [ ] Central-domain signup flow running `ProvisionTenantAction` (tenant + owner + seed leave types)
- [ ] `actingAsTenant()` test helper; full feature-test matrix from Exercise 2
- [ ] Log context including `tenant_id` on every request

## Enterprise Project Example

HRMS with two tenants after this lesson:

```
acme.hrms.app                      globex.hrms.app
   │                                   │
   └────────────┬──────────────────────┘
                ▼
        ResolveTenant middleware
                │
     ┌──────────┴───────────┐
     ▼                      ▼
 TenantContext(acme)   TenantContext(globex)
     │                      │
 Employee::all()        Employee::all()
 → WHERE tenant_id=T1   → WHERE tenant_id=T2
```

```sql
tenants   (id, slug, ...)            -- T1=acme, T2=globex
users     (id, tenant_id, email, ...)         -- email unique PER TENANT, not global
employees (id, tenant_id, department_id, ...)
leave_requests (id, tenant_id, employee_id, ...)

-- unique-per-tenant constraint (details in Lesson 2):
ALTER TABLE users ADD UNIQUE uq_users_tenant_email (tenant_id, email);
```

The manager dashboard controller contains zero tenancy code — `PendingApprovalsQuery` (Phase 16) inherits scoping from `BelongsToTenant` on `LeaveRequest`, which is precisely the goal: tenancy is infrastructure, invisible to feature code.

## Interview Questions

1. **Multi-tenant vs multi-instance?** Multi-tenant: one deployed app partitions data among customers at runtime; O(1) operations. Multi-instance: a deployment per customer; strong isolation but O(n) ops cost and version drift. SaaS economics usually force multi-tenant.
2. **Compare subdomain vs header identification.** Subdomain: browser-friendly, tenant known pre-auth, needs wildcard TLS; the B2B default. Header: clean for APIs, useless for browsers, and must always be reconciled with the authenticated user since headers are attacker-controlled.
3. **Why must the tenant context be container-scoped rather than a singleton or static?** Long-lived workers (Octane, queue workers) reuse the process; a singleton/static carries tenant A's context into tenant B's request — the worst class of bug. `scoped()` resets per request/job.
4. **How does a global tenant scope prevent leaks that code review can't?** It moves scoping from N call sites (each forgettable) to one boot hook. Unscoped access requires an explicit, grep-able `withoutGlobalScope`, converting a silent bug class into a reviewable decision.
5. **What belongs in the creating hook of BelongsToTenant, and why throw?** Auto-fill `tenant_id` from context; throw when context is missing so jobs/commands lacking tenant context fail fast instead of writing orphan or wrongly-scoped rows.
6. **How do you support custom domains safely?** A `tenant_domains` table with DNS verification (`verified_at`) before routing, automated per-domain TLS (ACME), and resolution that only matches verified rows — preventing domain-squatting phishing.
7. **A user from tenant A hits tenant B's subdomain with a valid session. What happens?** The cross-check middleware compares the session user's `tenant_id` with the resolved tenant and returns 403. Silent switching or trusting the URL alone would be an access-control failure.
8. **Where would you put per-tenant configuration like leave policies?** Structured tables when queried/validated (leave types), a `data` JSON column on `tenants` for lightweight display settings; hydrate lazily behind the context, not eagerly in middleware.

## Laravel Documentation References

- https://laravel.com/docs/12.x/middleware — resolution middleware and ordering
- https://laravel.com/docs/12.x/container#binding-scoped — `scoped()` bindings
- https://laravel.com/docs/12.x/eloquent#global-scopes — TenantScope implementation
- https://laravel.com/docs/12.x/eloquent#events — `creating` model hook
- https://laravel.com/docs/12.x/routing#route-group-subdomain-routing — subdomain routing
- https://laravel.com/docs/12.x/urls#default-values — `URL::defaults` for tenant params

## Additional Resources

- Package: `stancl/tenancy` — automatic tenancy (both single & multi-DB); study its bootstrappers
- Package: `spatie/laravel-multitenancy` — lighter, explicit tenancy; closer to this lesson's hand-rolled approach
- Article: "Multi-tenant SaaS patterns" — AWS SaaS Lens whitepaper (vocabulary and models)
- Video: Laracon talks by Samuel Štancl on tenancy architectures
- Book: *Architecting Multi-Tenant SaaS* — Tod Golding (platform-neutral, excellent trade-off framing)
