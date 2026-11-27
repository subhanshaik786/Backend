# Phase 21 · Lesson 1 — The Laravel Ecosystem: A Decision Guide

> **Phase 21 — Laravel Ecosystem** · Estimated time: **6 hours**

## Learning Objectives

- [ ] Explain what each first-party package does and the problem it exists to solve
- [ ] Decide *for a given project* whether each package belongs in the stack — including when NOT to use it
- [ ] Perform minimal setup for Sanctum, Horizon, Telescope, Reverb, Pint, and Pennant from memory
- [ ] Distinguish the auth family (Breeze / Jetstream / Fortify / Sanctum / Passport) without confusion
- [ ] Map packages to enterprise concerns: tenant feature rollout, high-traffic APIs, SaaS billing, ops visibility
- [ ] Defend a "recommended enterprise stack" in an architecture review
- [ ] Recognize the operational cost each package adds (infra, upgrades, monitoring)

## Why This Topic Exists

Laravel ships a large first-party ecosystem, and the most common architecture mistakes in real projects are ecosystem mistakes: installing Passport when Sanctum was enough, running Telescope in production until the `telescope_entries` table eats the database, adopting Octane before profiling, or hand-rolling billing that Cashier already solved. Each package solves one sharply defined problem; knowing the *boundaries* — when a package is the wrong tool — is worth more than knowing its API.

This lesson is a decision guide: for each package, what it is, the problem, when to use it, when not to, minimal setup, and its enterprise relevance — ending with a master decision table and a recommended stack for the HRMS/ERP-class applications this course builds.

## Theory

### 0. The map

```
                        ┌─ AUTH ────────────────────────────────┐
                        │ Fortify (headless logic)              │
                        │ Breeze (simple scaffold)              │
                        │ Jetstream (scaffold + teams, on Fortify)│
                        │ Sanctum (SPA cookies + API tokens)    │
                        │ Passport (full OAuth2 server)         │
                        └───────────────────────────────────────┘
  ┌─ OPS/OBSERVABILITY ─────────┐      ┌─ RUNTIME/SCALE ────────┐
  │ Horizon  (queue dashboard)  │      │ Octane (app in memory) │
  │ Telescope (dev debugger)    │      │ Reverb (WebSockets)    │
  │ Pulse (prod health)         │      └────────────────────────┘
  └─────────────────────────────┘
  ┌─ PRODUCT FEATURES ──────────────────────────┐  ┌─ CODE QUALITY ─┐
  │ Scout (search) · Cashier (billing)          │  │ Pint (style)   │
  │ Pennant (feature flags)                     │  └────────────────┘
  └─────────────────────────────────────────────┘
```

### 1. Sanctum — SPA sessions and API tokens

- **What it is**: a lightweight auth package providing (a) cookie/session-based auth for first-party SPAs and (b) personal access tokens with abilities for APIs and mobile apps.
- **Problem it solves**: "my Vue/Inertia frontend and my mobile app both need to authenticate against the same Laravel backend" without running an OAuth2 server.
- **Use when**: first-party SPA (Inertia/Vue), mobile apps, simple partner tokens with scoped abilities.
- **NOT when**: third parties need "Sign in with your app" (OAuth2 authorization flows) or you must issue client-credential grants to many external clients — that's Passport.
- **Minimal setup**:

```bash
php artisan install:api        # installs Sanctum + routes/api.php in Laravel 12
```

```php
// SPA: stateful cookie auth — SANCTUM_STATEFUL_DOMAINS in .env, then
Route::middleware('auth:sanctum')->get('/user', fn (Request $r) => $r->user());

// Mobile/partner: token with abilities
$token = $user->createToken('mobile', ['leave:read', 'leave:create'])->plainTextToken;
```

- **Enterprise relevance**: the default auth spine for Inertia SPAs; token *abilities* (`payroll:read`) give partner integrations least-privilege access; tokens are revocable rows in `personal_access_tokens`.

### 2. Breeze — minimal auth scaffolding

- **What it is**: minimal, publish-into-your-app scaffolding for login, registration, password reset, email verification — with Blade, Livewire, or Inertia (Vue/React) stacks.
- **Problem it solves**: nobody should hand-write another login/reset flow; but you want code you own and can edit freely.
- **Use when**: starting almost any app, especially Inertia+Vue — you get idiomatic pages you'll customize anyway.
- **NOT when**: you need built-in teams/2FA UI out of the box (Jetstream) or you're adding auth features to a mature app without wanting scaffolding (Fortify alone).
- **Minimal setup**:

```bash
composer require laravel/breeze --dev
php artisan breeze:install vue --typescript --pest   # Inertia + Vue stack
npm install && npm run build && php artisan migrate
```

- **Enterprise relevance**: the scaffold is a starting point you then harden — SSO redirects, password policies, audit events. Because the code is published into your app, compliance changes are ordinary edits, not package fights.

### 3. Jetstream — batteries-included scaffolding

- **What it is**: heavier scaffolding built on Fortify: 2FA, session management, API token UI (Sanctum), optional team management; Livewire or Inertia.
- **Problem it solves**: shipping a SaaS-shaped app (teams, 2FA, profile, tokens) on day one.
- **Use when**: green-field SaaS whose account model genuinely matches Jetstream's teams, and you accept its structure.
- **NOT when**: your tenancy model differs from Jetstream teams (most enterprise multi-tenant apps — tenant ≠ team), or you want minimal code (Breeze). Retrofitting a different tenancy model onto Jetstream teams is a recurring source of pain — most enterprise teams take Breeze and build their own membership model.
- **Minimal setup**:

```bash
composer require laravel/jetstream
php artisan jetstream:install inertia --teams
npm install && npm run build && php artisan migrate
```

- **Enterprise relevance**: fine for internal tools and simple SaaS; for HRMS/ERP-class tenancy (organizations, branches, roles), prefer Breeze + custom tenancy so the account model is yours.

### 4. Fortify — headless auth backend

- **What it is**: the backend auth logic (login, registration, 2FA, password reset, email verification) as routes + actions, with **no UI**.
- **Problem it solves**: auth behavior without dictating a frontend — you bring your own views/SPA screens.
- **Use when**: fully custom frontend design, or adding 2FA/verification flows to an app that never had scaffolding. (Jetstream uses it under the hood.)
- **NOT when**: Breeze's published controllers already cover you (simpler to edit code you own), or pure token-API apps with no browser flows.
- **Minimal setup**:

```bash
composer require laravel/fortify
php artisan fortify:install && php artisan migrate
```

```php
// FortifyServiceProvider: bind your own views
Fortify::loginView(fn () => inertia('Auth/Login'));
```

- **Enterprise relevance**: the standard way to add TOTP 2FA to an existing enterprise app without adopting anyone's UI; actions (`CreateNewUser`) are clean extension points for provisioning logic.

### 5. Passport — full OAuth2 server

- **What it is**: a complete OAuth2 authorization server: authorization codes (with PKCE), client credentials, device flow, scopes, client management.
- **Problem it solves**: *third parties* building against your platform — "Connect your HRMS account to our analytics tool" consent screens, machine-to-machine client grants.
- **Use when**: you are a *platform* others integrate with via OAuth2, or a customer mandates OAuth2 flows for their integration.
- **NOT when**: it's your own SPA/mobile app (Sanctum), or you need SSO *into* your app via Google/Okta — that's Socialite/SAML on the client side, not an authorization server.
- **Minimal setup**:

```bash
composer require laravel/passport
php artisan install:api --passport
```

```php
// User model: Laravel\Passport\HasApiTokens (replaces Sanctum's trait)
Route::middleware('auth:api')->get('/user', ...);
```

- **Enterprise relevance**: the moment your ERP exposes a marketplace of third-party apps, Passport's consent + scopes model is the compliance-friendly answer. Until then it's operational overhead (keys, clients, token pruning) you don't need — the docs themselves say: if a SPA/mobile app is all you have, use Sanctum.

### 6. Horizon — Redis queue dashboard & supervisor

- **What it is**: configuration-as-code supervisor and dashboard for **Redis** queues: workload balancing, retries, failed-job inspection, throughput/latency metrics, tag-based search.
- **Problem it solves**: production queues are invisible without it — you learn about a backed-up `payroll` queue from angry users instead of a wait-time alert.
- **Use when**: any production app with Redis queues — effectively always in this course's stack.
- **NOT when**: queues run on SQS/database drivers (Horizon is Redis-only), or serverless (Vapor has its own queue story).
- **Minimal setup**:

```bash
composer require laravel/horizon
php artisan horizon:install
php artisan horizon        # replaces queue:work under supervisord
```

```php
// config/horizon.php — balanced supervisors per queue class
'defaults' => [
    'supervisor-default' => [
        'connection' => 'redis', 'queue' => ['default', 'notifications'],
        'balance' => 'auto', 'maxProcesses' => 10, 'tries' => 3,
    ],
    'supervisor-heavy' => [
        'connection' => 'redis', 'queue' => ['payroll', 'exports'],
        'balance' => 'auto', 'maxProcesses' => 4, 'timeout' => 900,
    ],
],
```

- **Enterprise relevance**: separate supervisors isolate payroll runs from notification storms; `horizon:snapshot` metrics + wait-time alerts are your queue SLOs; the dashboard (behind a `viewHorizon` gate) is the first stop in every "email didn't arrive" ticket.

### 7. Telescope — local/staging debugger

- **What it is**: a debug UI recording requests, queries, jobs, mail, cache ops, exceptions, scheduled tasks into database tables.
- **Problem it solves**: "what exactly happened during that request?" — N+1 hunting, payload inspection, mail preview — without sprinkling `dd()`.
- **Use when**: local development and staging, always.
- **NOT when**: production, except temporarily with aggressive filtering, auth gating, and sampling — it records request/job payloads (PII!) and its tables grow unboundedly. Use Pulse + real APM for production.
- **Minimal setup**:

```bash
composer require laravel/telescope --dev
php artisan telescope:install && php artisan migrate
```

```php
// TelescopeServiceProvider — record only what matters outside local
Telescope::filter(fn (IncomingEntry $entry) => app()->environment('local')
    || $entry->isReportableException() || $entry->isFailedJob() || $entry->isSlowQuery());
// + schedule: telescope:prune --hours=48
```

- **Enterprise relevance**: the N+1 detector for review environments; in regulated environments, its payload recording is a data-protection concern — dev-only is the policy, enforced by requiring it in `require-dev` and gating the provider registration on environment.

### 8. Scout — driver-based fulltext search

- **What it is**: model-level search abstraction (`Searchable` trait) syncing Eloquent models to a search engine: Meilisearch, Typesense, Algolia, or a database/collection driver.
- **Problem it solves**: real search (typo tolerance, relevance, facets) without hand-writing engine sync code — index updates ride model events/queues.
- **Use when**: user-facing search across sizable data — global "find employee/invoice/contact" bars, CRM search.
- **NOT when**: exact-match lookups and small filtered tables (the query-builder patterns from Phase 14 suffice); or when the ops cost of another service isn't justified — start with the database driver and upgrade.
- **Minimal setup**:

```bash
composer require laravel/scout
php artisan vendor:publish --provider="Laravel\Scout\ScoutServiceProvider"
# SCOUT_DRIVER=meilisearch, SCOUT_QUEUE=true
```

```php
class Contact extends Model { use Searchable; }
Contact::search('priya sharma')->where('tenant_id', $tenantId)->paginate(20);
```

- **Enterprise relevance**: tenant-filtered indexes are mandatory (filterable `tenant_id`); `SCOUT_QUEUE=true` so indexing never blocks user writes; Meilisearch/Typesense are the self-hosted enterprise defaults over per-record-priced SaaS engines.

### 9. Cashier — subscription billing (Stripe / Paddle)

- **What it is**: subscription lifecycle on top of Stripe or Paddle: plans, trials, swaps, proration, per-seat quantities, metered usage, invoices/PDFs, webhook handling, SCA flows.
- **Problem it solves**: billing edge cases (failed payments, dunning, proration, tax/SCA) that hand-rolled gateway code always gets wrong.
- **Use when**: SaaS subscription billing on Stripe/Paddle — i.e., billing *your* tenants.
- **NOT when**: one-off enterprise invoicing through your ERP's own AR module, gateways Cashier doesn't support, or fully custom revenue models — then use the gateway SDK directly.
- **Minimal setup**:

```bash
composer require laravel/cashier   # Stripe; laravel/cashier-paddle for Paddle
php artisan vendor:publish --tag="cashier-migrations" && php artisan migrate
```

```php
class Tenant extends Model { use Billable; }

$tenant->newSubscription('default', 'price_pro_monthly')
    ->trialDays(14)->quantity($tenant->employees()->count())   // per-seat
    ->create($paymentMethodId);

if ($tenant->subscribed('default')) { /* gate features */ }
```

- **Enterprise relevance**: per-seat HRMS pricing is `quantity()` syncs on employee onboarding/offboarding; webhook handling keeps local state truthful when cards fail; pair with Pennant to gate plan features.

### 10. Reverb — first-party WebSockets

- **What it is**: a Laravel-built WebSocket server implementing the Pusher protocol, driving Laravel's broadcasting (Echo on the client) without a third-party service.
- **Problem it solves**: real-time updates (presence, live dashboards, notifications) with self-hosted infrastructure and no per-message SaaS pricing.
- **Use when**: real-time features in the Inertia/Vue stack — approval inboxes updating live, collaborative screens, live ops dashboards.
- **NOT when**: you have no real-time requirement (polling every 30s is fine for many admin screens), or you're on a platform that can't hold long-lived connections — then Pusher/Ably as managed alternatives.
- **Minimal setup**:

```bash
php artisan install:broadcasting     # offers to install Reverb
php artisan reverb:start             # dev; supervisord in production
```

```php
// Broadcast a domain event to a private tenant channel
broadcast(new LeaveRequestApproved($leaveRequest))
    ->toOthers(); // channel: private-tenant.{id}.leave-requests
```

```js
// Vue (Echo)
Echo.private(`tenant.${tenantId}.leave-requests`)
   .listen('LeaveRequestApproved', (e) => refreshInbox());
```

- **Enterprise relevance**: channel **authorization** callbacks are where tenancy is enforced (`Broadcast::channel('tenant.{tenantId}.*', ...)` verifying membership); scaling is horizontal with a Redis pub/sub backbone; self-hosting keeps event payloads (HR data!) inside your network.

### 11. Octane — long-lived application server

- **What it is**: runs your app on FrankenPHP/Swoole/RoadRunner, booting the framework **once** and serving many requests from memory — plus concurrent tasks, ticks, and shared tables (Swoole).
- **Problem it solves**: per-request bootstrap overhead (framework boot, container build, provider registration) that dominates latency on high-RPS, low-work endpoints.
- **Use when**: high-traffic APIs where p99 matters, after profiling shows bootstrap is a real fraction of response time.
- **NOT when**: typical CRUD apps whose time goes to DB queries (Octane won't help); teams unaware of its **state-leak** rules — singletons and static properties persist across requests, so a stray `static $cache` or a singleton holding the "current tenant" becomes a cross-request (and cross-tenant!) bug.
- **Minimal setup**:

```bash
composer require laravel/octane
php artisan octane:install --server=frankenphp
php artisan octane:start --workers=8 --max-requests=500
```

- **Enterprise relevance**: real wins on hot API endpoints (2–5× throughput is common); but in multi-tenant apps the discipline is strict — never store tenant/user state in singletons; register flush callbacks in `octane.php`; `--max-requests` bounds leak accumulation. Adopt deliberately, with load tests, not by default.

### 12. Pulse — production health dashboard

- **What it is**: lightweight production monitoring: slow queries/requests/jobs, exceptions, cache hit rates, busiest users, server resources — aggregated cards, sampled, with bounded storage.
- **Problem it solves**: the "is production healthy, and who/what is hurting it" view, without a full APM contract or Telescope's unbounded PII-heavy recording.
- **Use when**: every production app that lacks (or complements) a commercial APM; the "top offenders" view is uniquely actionable.
- **NOT when**: you need distributed tracing, external synthetic checks, or log aggregation — Pulse complements, not replaces, an APM/Sentry.
- **Minimal setup**:

```bash
composer require laravel/pulse
php artisan vendor:publish --provider="Laravel\Pulse\PulseServiceProvider" && php artisan migrate
# /pulse behind an authorization gate; PULSE_INGEST sampling in config
```

- **Enterprise relevance**: "slowest queries" and "busiest tenants" cards answer capacity questions ("which tenant is generating the load?"); safe in production by design (sampling, aggregation, trimming) where Telescope is not.

### 13. Pint — opinionated code style

- **What it is**: zero-config PHP code-style fixer (built on PHP-CS-Fixer) with Laravel's own preset.
- **Problem it solves**: style debates and diff noise in review — formatting becomes a machine's job.
- **Use when**: every project, from the first commit.
- **NOT when**: an organization-wide PHP-CS-Fixer/PHPCS config is already mandated (don't run two fixers; Pint can often encode the same rules via `pint.json`).
- **Minimal setup**:

```bash
./vendor/bin/pint            # fix
./vendor/bin/pint --test     # CI check, non-zero on violations
```

```json
// pint.json
{ "preset": "laravel", "rules": { "declare_strict_types": true } }
```

- **Enterprise relevance**: `pint --test` in CI plus a pre-commit hook ends style review comments permanently; onboarding contractors inherit the style automatically.

### 14. Pennant — feature flags

- **What it is**: first-party feature flags: class-based or closure features, resolved per **scope** (user, tenant, any model), stored per-scope (database driver), with rich/variant values.
- **Problem it solves**: decoupling *deploy* from *release* — code ships dark, then activates per user/tenant/percentage, with instant rollback that needs no deployment.
- **Use when**: gradual rollouts, tenant-specific module activation, A/B-style variants, kill switches around risky integrations.
- **NOT when**: permanent configuration (that's config/settings), or authorization (that's policies) — flags are *temporary* by intent; stale flags are tech debt to purge.
- **Minimal setup**:

```bash
composer require laravel/pennant
php artisan vendor:publish --provider="Laravel\Pennant\PennantServiceProvider" && php artisan migrate
```

```php
// Define: gradual rollout of the new payroll engine, per tenant
Feature::define('new-payroll-engine', fn (Tenant $tenant) => match (true) {
    $tenant->isInternal()           => true,          // dogfood first
    $tenant->plan === 'enterprise'  => false,         // hold back conservative customers
    default                         => Lottery::odds(1, 10),  // 10% of the rest
});

// Use
if (Feature::for($tenant)->active('new-payroll-engine')) { ... }
```

- **Enterprise relevance**: *the* mechanism for per-tenant module rollout in SaaS (pilot tenants get the new leave workflow first); values are memoized per request and purgeable (`php artisan pennant:purge new-payroll-engine`) once a rollout completes.

### 15. Master decision table

| Package | Category | Reach for it when… | Skip / alternative |
|---|---|---|---|
| Sanctum | Auth | First-party SPA + mobile tokens + simple partner tokens | Passport (third-party OAuth2); JWT libs rarely justified |
| Breeze | Auth scaffold | New app, Inertia/Vue, want code you own | Jetstream (need teams/2FA UI); Fortify (no scaffold) |
| Jetstream | Auth scaffold | SaaS whose account model = Jetstream teams | Breeze + custom tenancy (most enterprise apps) |
| Fortify | Auth backend | Custom UI needing 2FA/verification logic | Breeze (its published code suffices) |
| Passport | OAuth2 server | You're a platform; third-party consent flows | Sanctum (own clients); Socialite (consuming SSO) |
| Horizon | Queues | Redis queues in production — always | SQS/database queues (use CloudWatch/etc.) |
| Telescope | Debugging | Local + staging insight | Production → Pulse/APM/Sentry |
| Scout | Search | Typo-tolerant, ranked, faceted search | Phase-14 filters/fulltext for structured lookups |
| Cashier | Billing | Stripe/Paddle subscription SaaS | Own AR module / unsupported gateways → SDK direct |
| Reverb | Real-time | Self-hosted WebSockets, tenant channels | Polling (low-freq needs); Pusher/Ably (managed) |
| Octane | Runtime | Profiled bootstrap overhead on high-RPS APIs | Default FPM until profiling says otherwise |
| Pulse | Monitoring | Production health + top-offender views | Full APM for tracing; both is common |
| Pint | Code style | Every repo, first commit | Existing org-wide fixer config |
| Pennant | Feature flags | Gradual/per-tenant rollout, kill switches | Config (permanent), policies (authorization) |

### 16. Recommended enterprise stack

For the HRMS/ERP/CRM SaaS this course builds (Laravel 12 + Inertia + Vue 3):

| Layer | Choice | Rationale |
|---|---|---|
| Auth scaffold | **Breeze (Inertia+Vue)** | Owned code, custom tenancy fits |
| Session/API auth | **Sanctum** | SPA cookies + mobile/partner tokens with abilities |
| Queues | **Redis + Horizon** | Isolation per queue class, metrics, retry ops |
| Debugging | **Telescope (dev/staging only)** | N+1 and payload inspection where PII rules allow |
| Production health | **Pulse** (+ Sentry/APM) | Bounded, sampled, top-offender views |
| Real-time | **Reverb** | Self-hosted tenant-scoped channels for inboxes/dashboards |
| Style | **Pint** in CI + pre-commit | Zero style debates |
| Flags | **Pennant** | Per-tenant module rollout, kill switches |
| Search | Scout + Meilisearch *when search demands it* | Deferred until product needs it |
| Billing | Cashier *if billing tenants via Stripe/Paddle* | Only for SaaS-billed deployments |
| Runtime | FPM now; **Octane** after profiling | Optimization, not a default |
| OAuth2 | Passport *only if a partner platform emerges* | Avoid premature complexity |

```
Vue 3 / Inertia SPA ──cookies──> Laravel 12 (Breeze scaffold, Sanctum guard)
Mobile / partners  ──tokens───>        │
                                        ├── Redis ── Horizon workers (payroll, exports, notifications)
                                        ├── Reverb <── Echo (live approval inbox)
                                        ├── Pennant (per-tenant flags)  ── Pulse (/pulse, gated)
                                        └── CI: pint --test · pest · scribe:generate
```

## Real-World Use Cases

- **HRMS (SaaS)**: Breeze+Sanctum auth; Horizon runs `payroll` on an isolated supervisor; Reverb pushes approval-inbox updates to managers; Pennant pilots the new leave workflow to 3 tenants; Cashier bills per active employee seat.
- **ERP (single large customer, on-prem)**: same skeleton minus Cashier; Passport added in year two when the customer's partner network needs OAuth2 client-credentials access to inventory APIs.
- **CRM with global search**: Scout+Meilisearch across contacts/companies/deals with tenant-filtered indexes; Octane adopted for the read-heavy REST API after profiling showed 35% bootstrap overhead; Pulse's "busiest users" identified a runaway integration.
- **Ops incident**: notification storm delays payroll emails — Horizon dashboard shows `notifications` queue starving `payroll`; fix is a supervisor split, verified by wait-time metrics; a Pennant kill switch had already disabled the misfiring integration without a deploy.

## Best Practices

| Practice | Why |
|---|---|
| Choose Sanctum vs Passport by *who* the client is (yours vs third-party) | The single most common ecosystem mis-pick |
| Telescope in `require-dev`; provider registered only outside production | PII + unbounded tables make prod use a liability |
| Separate Horizon supervisors per workload class | Payroll must not queue behind newsletters |
| Gate every dashboard (`/horizon`, `/pulse`, `/telescope`) with explicit authorization | They expose queries, payloads, user data |
| `SCOUT_QUEUE=true`; tenant-filterable search indexes | Non-blocking writes; no cross-tenant hits |
| Treat Pennant flags as temporary — track and purge after full rollout | Stale flags are unowned branching logic |
| Adopt Octane only with a state-leak review + `--max-requests` | Persistent workers turn sloppy singletons into cross-tenant bugs |
| Verify Cashier state via webhooks, not local assumptions | Cards fail after checkout; webhooks are the truth |
| Pin ecosystem packages in the same upgrade cadence as the framework | First-party majors track Laravel majors |
| `pint --test` in CI, not just locally | Style enforcement that can't be skipped |

## Common Mistakes

**Passport for a first-party SPA**

```php
// ❌ Full OAuth2 server, keys, clients, and token tables to log in your own Vue app
composer require laravel/passport

// ✅ Sanctum cookie auth for the SPA, tokens for mobile
php artisan install:api   // Sanctum
```

**Telescope running unbounded in production**

```php
// ❌ Registered unconditionally; telescope_entries grows by GB/day and records PII payloads
class TelescopeServiceProvider extends TelescopeApplicationServiceProvider { ... }

// ✅ Dev-only registration + pruning
// bootstrap/providers.php entry only when needed; and:
public function register(): void
{
    if ($this->app->environment('local', 'staging')) {
        $this->app->register(TelescopeServiceProvider::class);
    }
}
// schedule: $schedule->command('telescope:prune --hours=48')->daily();
```

**Tenant state in a singleton under Octane**

```php
// ❌ Second request in the same worker sees the previous tenant
app()->singleton(TenantContext::class);   // holds current tenant

// ✅ Scoped binding — recreated per request even on Octane
app()->scoped(TenantContext::class);
```

**One Horizon supervisor for everything**

```php
// ❌ 50k notification jobs delay payroll by hours
'queue' => ['default'],

// ✅ Isolated supervisors, distinct queues, explicit dispatch targets
ProcessPayrollRun::dispatch($run)->onQueue('payroll');
```

**Pennant flag as permanent authorization**

```php
// ❌ "Feature" that is really a permission — never removable
Feature::active('can-approve-leave');

// ✅ Authorization in policies; flags only for rollout of the *new* approval UI
$user->can('approve', $leaveRequest) && Feature::for($tenant)->active('new-approval-ui');
```

**Trusting checkout state instead of webhooks**

```php
// ❌ Local flag set at checkout; card later fails; tenant keeps premium forever
$tenant->update(['is_premium' => true]);

// ✅ Cashier's subscription state, kept truthful by webhooks
if ($tenant->subscribed('default')) { ... }
```

## Performance Considerations

- **Octane** removes ~20–60ms of per-request bootstrap; that's decisive at 5ms of business logic and irrelevant at 400ms of DB work — profile first. `--max-requests` recycles workers to cap leak growth.
- **Horizon** `balance=auto` shifts workers toward busy queues; watch **wait time**, not queue length, as the SLO metric.
- **Telescope/Pulse overhead**: Telescope writes several rows per request (why it stays out of prod); Pulse samples and aggregates precisely to stay cheap — set `PULSE_INGEST` sampling on high-traffic apps and use the Redis ingest for very hot paths.
- **Scout** indexing must be queued; a bulk import without `withoutSyncingToSearch()` + a later `scout:import` will hammer both DB and search engine.
- **Reverb** scales connections horizontally with Redis pub/sub; broadcast *events* should carry IDs, not fat payloads — clients refetch via the API.
- **Pint/CI**: run with `--dirty` locally for speed; full run in CI.

## Security Considerations

- **Dashboards are data**: Horizon shows job payloads, Telescope shows request bodies and mail, Pulse shows user activity. Every one sits behind an auth gate (`viewHorizon`, `viewTelescope`, `viewPulse`) restricted to ops roles — and ideally VPN/allowlist in enterprise deployments.
- **Sanctum**: SPA mode inherits session/CSRF protections — configure `SANCTUM_STATEFUL_DOMAINS` narrowly; tokens hash at rest, but treat `plainTextToken` like a password (show once); expire and prune (`sanctum:prune-expired`).
- **Passport**: protect private keys like TLS keys; enforce PKCE for public clients; scope tokens minimally.
- **Reverb**: private/presence channel auth callbacks are tenancy boundaries — test that a user of tenant A cannot subscribe to `tenant.B.*`.
- **Cashier webhooks**: verify signatures (built-in) and never expose the webhook route to CSRF middleware confusion; billing state changes only via verified events.
- **Pennant**: flags can gate half-finished features — ensure the *server* checks the flag too, not just the Vue UI, or "dark" features are one devtools call away.
- **Octane**: leaked state is a confidentiality bug class (tenant A's data rendered to tenant B); add a CI smoke test that hits two tenants alternately on one worker.

## Hands-On Exercises

1. **Auth chooser.** For four briefs — internal HR tool, public SaaS CRM, mobile-first field app, developer platform with third-party apps — write a one-paragraph auth-stack decision (Breeze/Jetstream/Fortify × Sanctum/Passport) with justification.
2. **Horizon isolation.** Configure two supervisors (`default+notifications`, `payroll`) with different `maxProcesses`/`timeout`. Dispatch 1,000 fake notification jobs and one payroll job; show via the dashboard that payroll wait time stays near zero.
3. **Pennant rollout.** Implement `new-approval-ui` with internal-tenants-first, then 25% lottery. Build an artisan command that reports activation counts per segment, then complete the rollout and purge the flag.
4. **Reverb inbox.** Broadcast `LeaveRequestSubmitted` on `private-tenant.{id}.approvals`; subscribe from Vue via Echo; write the channel-authorization test proving cross-tenant subscription fails.
5. **Octane audit.** Enable Octane locally, write a test that requests two different tenant contexts 50× against one worker, and hunt any state bleed (singletons, statics, memoized services). Document each fix.

## Mini Project

**"Ecosystem hardening" sprint on the course HRMS.**

Requirements:

- [ ] Breeze (Inertia+Vue) + Sanctum installed; mobile token issuance endpoint with abilities
- [ ] Horizon with `payroll` isolated; wait-time alert via `horizon:snapshot` + scheduled check
- [ ] Telescope registered local/staging only, pruned at 48h; `/telescope` gated
- [ ] Pulse in production config with sampling; `/pulse` gated to ops role
- [ ] Reverb powering a live approval inbox (event, channel auth, Echo listener)
- [ ] Pennant flag rolling the inbox out to pilot tenants only
- [ ] Pint clean (`--test` in CI) and a pre-commit hook
- [ ] One-page ADR: which ecosystem packages were adopted/deferred and why

## Enterprise Project Example

**Multi-tenant HRMS: the ecosystem working together on one feature — "new payroll engine" rollout.**

```php
// 1. Pennant decides who gets the new engine (per tenant)
Feature::define('new-payroll-engine', fn (Tenant $tenant) => match (true) {
    $tenant->isInternal()          => true,
    $tenant->pilot_program         => true,
    default                        => false,
});

// 2. The action branches once, at the boundary
class RunPayrollAction
{
    public function execute(Tenant $tenant, PayrollPeriod $period): PayrollRun
    {
        $engine = Feature::for($tenant)->active('new-payroll-engine')
            ? app(NewPayrollEngine::class)
            : app(LegacyPayrollEngine::class);

        $run = $engine->calculate($tenant, $period);

        // 3. Heavy work isolated on Horizon's payroll supervisor
        GeneratePayslips::dispatch($run)->onQueue('payroll');

        return $run;
    }
}

// 4. Completion pushed live over Reverb to the HR dashboard
class PayslipsGenerated implements ShouldBroadcast
{
    public function __construct(public PayrollRun $run) {}

    public function broadcastOn(): PrivateChannel
    {
        return new PrivateChannel("tenant.{$this->run->tenant_id}.payroll");
    }

    public function broadcastWith(): array
    {
        return ['run_id' => $this->run->id, 'status' => 'completed']; // IDs only
    }
}

// 5. Channel auth = tenancy boundary
Broadcast::channel('tenant.{tenantId}.payroll',
    fn (User $user, int $tenantId) => $user->tenant_id === (int) $tenantId
        && $user->hasRole('hr-admin'));
```

Observability during the pilot: Horizon shows `payroll` queue wait times per run; Pulse's slow-query card catches the new engine's unindexed allowance lookup in the first pilot week; Telescope on staging replays the exact request that produced a mismatched deduction. When pilot tenants sign off, the Pennant definition flips to `true`, runs for a release, then the flag and `LegacyPayrollEngine` are deleted together.

## Interview Questions

1. **Sanctum vs Passport — the decision rule?**
   Who is the client? Your own SPA/mobile/partner scripts → Sanctum (cookies for SPA, ability-scoped tokens otherwise). Third parties needing OAuth2 authorization/consent or client-credential flows → Passport. Passport for a first-party SPA is unnecessary operational weight.

2. **Breeze vs Jetstream vs Fortify?**
   Fortify is headless auth logic; Breeze is minimal scaffolding published into your app; Jetstream is Fortify plus opinionated UI, 2FA, sessions, API tokens, and teams. Enterprise default: Breeze (owned code, custom tenancy), Fortify when adding 2FA to custom UIs, Jetstream only when its team model matches yours.

3. **Why is Telescope dangerous in production and Pulse not?**
   Telescope records full request/job/mail payloads (PII) into unbounded tables on every request. Pulse samples, aggregates into fixed cards, and trims storage by design — it answers "what's slow, who's busy" without storing payloads.

4. **What breaks when you move a Laravel app to Octane?**
   Anything assuming a fresh process per request: singletons caching request/tenant state, static properties, leaked DB transactions, memoized config. Fixes: scoped bindings, flush callbacks, stateless services, `--max-requests`, and a cross-tenant leak test.

5. **How does Horizon differ from `queue:work` under supervisord?**
   Horizon supervises workers itself with configuration-as-code (per-queue supervisors, auto-balancing), adds metrics (throughput, wait time), tagging, retry UI, and failed-job inspection — but only for Redis queues.

6. **How would you roll a risky feature out per tenant?**
   Pennant: class/closure feature scoped to `Tenant`, activated for internal → pilot → percentage → all; server-side checks at the action boundary; kill switch semantics (flip off without deploy); purge the flag after rollout.

7. **When is Scout the wrong tool?**
   Structured filtering/sorting of tables (Phase-14 query patterns), exact lookups, or when the ops cost of a search service outweighs benefit — the database driver or SQL fulltext covers the middle ground.

8. **What does Cashier handle that naive Stripe integration misses?**
   Webhook-driven state sync (failed payments, cancellations), proration on plan swaps, trials, grace periods, per-seat quantity sync, SCA/3DS payment confirmation flows, and invoice generation — the long tail where billing bugs live.

## Laravel Documentation References

- [Sanctum](https://laravel.com/docs/12.x/sanctum) · [Passport](https://laravel.com/docs/12.x/passport)
- [Starter Kits (Breeze/Jetstream)](https://laravel.com/docs/12.x/starter-kits) · [Fortify](https://laravel.com/docs/12.x/fortify)
- [Horizon](https://laravel.com/docs/12.x/horizon) · [Telescope](https://laravel.com/docs/12.x/telescope) · [Pulse](https://laravel.com/docs/12.x/pulse)
- [Scout](https://laravel.com/docs/12.x/scout) · [Cashier (Stripe)](https://laravel.com/docs/12.x/billing)
- [Broadcasting](https://laravel.com/docs/12.x/broadcasting) · [Reverb](https://laravel.com/docs/12.x/reverb)
- [Octane](https://laravel.com/docs/12.x/octane) · [Pint](https://laravel.com/docs/12.x/pint) · [Pennant](https://laravel.com/docs/12.x/pennant)

## Additional Resources

- Laracasts: package-specific series (Horizon, Octane, Reverb deep dives)
- *Release It!* — Michael Nygard (kill switches, bulkheads — the theory behind flags and queue isolation)
- Meilisearch / Typesense docs (Scout engines, tenant tokens)
- Stripe docs: Billing lifecycle + webhooks (read alongside Cashier)
- spatie/laravel-permission — the de-facto RBAC companion the first-party ecosystem doesn't cover
- Laravel News + framework release notes — ecosystem packages ship majors alongside framework releases
