# Phase 2 · Lesson 2 — Route Groups, Middleware & Rate Limiting

> **Phase 2 — Routing** · Estimated time: **4 hours**

## Learning Objectives

- [ ] Organize large route files with groups, URI prefixes, and name prefixes
- [ ] Implement subdomain routing for a multi-tenant SaaS
- [ ] Create, register, and parameterize custom middleware in Laravel 12
- [ ] Explain the middleware onion and control before/after behavior and priority
- [ ] Define per-user and per-tenant rate limiters with the RateLimiter facade
- [ ] Return correct 429 responses with Retry-After headers to API clients

## Why This Topic Exists

A 400-route enterprise app without grouping is a wall of repetition: the same `auth` middleware, the same `/admin` prefix, the same `admin.` name prefix pasted 80 times. Repetition breeds drift — one route forgets `auth` and you have an incident.

Route groups solve *organization*. Middleware solves *cross-cutting concerns*: authentication, tenant resolution, locale, audit logging — logic that must run for many routes but belongs to none of them. Rate limiting solves *survival*: without it, one misbehaving integration script can consume every PHP-FPM worker and take payroll down for the whole company.

These three features are how a routing layer scales from "demo" to "platform."

## Theory

### 1. Route Groups

A group applies shared attributes to every route inside it:

```php
Route::middleware(['auth', 'verified'])
    ->prefix('admin')
    ->name('admin.')
    ->group(function () {
        Route::get('/departments', [DepartmentController::class, 'index'])
            ->name('departments.index');          // name: admin.departments.index
        Route::get('/departments/{department}', [DepartmentController::class, 'show'])
            ->name('departments.show');           // URI: /admin/departments/{department}
    });
```

Groups nest, and attributes merge: middleware arrays are combined, prefixes and name prefixes are concatenated:

```php
Route::middleware('auth')->prefix('erp')->name('erp.')->group(function () {
    Route::prefix('invoices')->name('invoices.')->group(function () {
        Route::get('/', [InvoiceController::class, 'index'])->name('index');
        // URI: /erp/invoices   name: erp.invoices.index   middleware: web + auth
    });
});
```

For very large apps, split by module and load each file with its own group:

```php
// routes/web.php
Route::middleware('auth')->group(base_path('routes/modules/hr.php'));
Route::middleware('auth')->group(base_path('routes/modules/billing.php'));
```

### 2. Name Prefixes vs URI Prefixes

They are independent. A common enterprise pattern is a versioned API where the URI carries the version but names do not (so `route()` calls survive version bumps):

```php
Route::prefix('api/v1')->name('api.')->group(function () {
    Route::get('/employees', [Api\EmployeeController::class, 'index'])->name('employees.index');
    // URI /api/v1/employees, name api.employees.index
});
```

> Note: `->name('admin.')` requires the trailing dot — Laravel concatenates literally.

### 3. Domain & Subdomain Routing (Multi-Tenant SaaS)

`Route::domain()` matches the `Host` header and captures subdomain segments as route parameters:

```php
// Landing site + central admin
Route::domain('app.example.com')->group(function () {
    Route::get('/', [CentralDashboardController::class, 'index'])->name('central.dashboard');
});

// One subdomain per tenant: acme.example.com, globex.example.com …
Route::domain('{tenant}.example.com')
    ->middleware(['web', 'auth', ResolveTenant::class])
    ->name('tenant.')
    ->group(function () {
        Route::get('/dashboard', [TenantDashboardController::class, 'index'])->name('dashboard');
        Route::get('/employees', [EmployeeController::class, 'index'])->name('employees.index');
    });
```

The `{tenant}` parameter is injected into controllers *and* available to middleware. A tenant-resolution middleware typically looks like:

```php
final class ResolveTenant
{
    public function handle(Request $request, Closure $next): Response
    {
        $tenant = Tenant::query()
            ->where('subdomain', $request->route('tenant'))
            ->where('status', TenantStatus::Active)
            ->first();

        abort_if($tenant === null, 404);            // unknown tenant → generic 404, no info leak

        app()->instance(Tenant::class, $tenant);     // bind current tenant for the rest of the request
        URL::defaults(['tenant' => $tenant->subdomain]); // route() no longer needs the param every call

        return $next($request);
    }
}
```

`URL::defaults()` is the detail people miss: without it, every `route('tenant.dashboard')` call must pass `['tenant' => ...]` manually.

Register domain routing considerations: declare **specific domains before wildcard domains**, and constrain the subdomain (`->where('tenant', '[a-z0-9-]+')`) so reserved names like `www` or `api` cannot match a tenant.

### 4. Middleware: Creating and Registering

Middleware is a class with a `handle` method that either passes the request onward or short-circuits with its own response.

```bash
php artisan make:middleware EnsureEmployeeIsActive
```

```php
namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response;

final class EnsureEmployeeIsActive
{
    public function handle(Request $request, Closure $next): Response
    {
        if ($request->user()->employee?->status !== 'active') {
            return $request->expectsJson()
                ? response()->json(['message' => 'Account suspended.'], 403)
                : redirect()->route('account.suspended');
        }

        return $next($request);
    }
}
```

In Laravel 12 there is no `Kernel.php` — registration happens in `bootstrap/app.php`:

```php
->withMiddleware(function (Middleware $middleware) {
    // Alias for use in route files
    $middleware->alias([
        'employee.active' => EnsureEmployeeIsActive::class,
        'tenant'          => ResolveTenant::class,
    ]);

    // Append to the web group (runs on every web request)
    $middleware->web(append: [SetUserLocale::class]);

    // Global middleware (every request, all groups)
    $middleware->append(TrackRequestId::class);

    // Control execution order explicitly
    $middleware->priority([
        ResolveTenant::class,
        EnsureEmployeeIsActive::class,
    ]);
})
```

### 5. The Middleware Onion

Middleware wraps the route action in layers. Code *before* `$next($request)` runs on the way in; code *after* runs on the way out, in reverse order:

```
Request ─────────────────────────────────────────────►
   │
   ▼
┌─ TrackRequestId ───────────────────────────────────┐
│  ┌─ Authenticate ──────────────────────────────┐   │
│  │  ┌─ ResolveTenant ─────────────────────┐    │   │
│  │  │  ┌─ EnsureEmployeeIsActive ────┐    │    │   │
│  │  │  │                             │    │    │   │
│  │  │  │      Controller action      │    │    │   │
│  │  │  │                             │    │    │   │
│  │  │  └──── after (rarely used) ────┘    │    │   │
│  │  └──── after: none ────────────────────┘    │   │
│  └──── after: none ────────────────────────────┘   │
└──── after: attach X-Request-Id header ─────────────┘
   │
   ▼
◄───────────────────────────────────────── Response
```

**Before middleware** acts on the request (auth checks, tenant binding). **After middleware** acts on the response:

```php
final class TrackRequestId
{
    public function handle(Request $request, Closure $next): Response
    {
        $id = $request->header('X-Request-Id') ?? (string) Str::ulid();
        Log::withContext(['request_id' => $id]);     // before: enrich logs

        $response = $next($request);                 // descend into the onion

        return $response->withHeaders(['X-Request-Id' => $id]);  // after: tag response
    }
}
```

**Terminable middleware** adds a `terminate(Request $request, Response $response)` method that runs *after the response is sent* to the client (under FPM) — the right place for slow audit writes.

**Middleware parameters** follow a colon in the alias, comma-separated:

```php
Route::post('/payroll/runs', [PayrollRunController::class, 'store'])
    ->middleware('role:payroll-admin,finance-director');

final class EnsureUserHasRole
{
    public function handle(Request $request, Closure $next, string ...$roles): Response
    {
        abort_unless($request->user()->hasAnyRole($roles), 403);
        return $next($request);
    }
}
```

**Priority** matters when middleware depend on each other: `ResolveTenant` must run before anything that queries tenant-scoped data. Route-level middleware order in the array is not guaranteed across groups — the `$middleware->priority([...])` list in `bootstrap/app.php` is the authoritative ordering.

### 6. Rate Limiting

Rate limiters are named policies defined with the `RateLimiter` facade (conventionally in `AppServiceProvider::boot()`), then attached with the `throttle` middleware:

```php
use Illuminate\Cache\RateLimiting\Limit;
use Illuminate\Support\Facades\RateLimiter;

public function boot(): void
{
    // Per authenticated user, falling back to IP for guests
    RateLimiter::for('api', function (Request $request) {
        return Limit::perMinute(60)->by($request->user()?->id ?: $request->ip());
    });

    // Per tenant — protects shared infrastructure from one noisy tenant
    RateLimiter::for('tenant-api', function (Request $request) {
        $tenant = app(Tenant::class);
        return Limit::perMinute($tenant->plan->api_rate_limit)   // plan-based limits
            ->by('tenant:'.$tenant->id);
    });

    // Expensive report generation: tiny burst, long window
    RateLimiter::for('reports', function (Request $request) {
        return [
            Limit::perMinute(3)->by($request->user()->id),
            Limit::perDay(50)->by($request->user()->id),         // multiple limits stack
        ];
    });

    // Login brute-force protection with a custom 429 body
    RateLimiter::for('login', function (Request $request) {
        return Limit::perMinute(5)
            ->by(Str::lower($request->input('email')).'|'.$request->ip())
            ->response(function (Request $request, array $headers) {
                return response()->json([
                    'message' => 'Too many login attempts. Try again shortly.',
                ], 429, $headers);
            });
    });
}
```

Attach to routes:

```php
Route::middleware(['auth:sanctum', 'throttle:tenant-api'])->group(function () {
    Route::apiResource('invoices', Api\InvoiceController::class);
});

Route::post('/login', [AuthController::class, 'store'])->middleware('throttle:login');
```

When a limit is exceeded, Laravel returns **HTTP 429 Too Many Requests** with `Retry-After` and `X-RateLimit-*` headers. Well-behaved clients read `Retry-After` and back off; document this in your API contract.

`throttle:60,1` (60 requests per 1 minute, keyed by user/IP) works without a named limiter — fine for quick cases, but named limiters centralize policy and allow per-plan logic.

Rate limit state lives in your **cache store**. In multi-server deployments the store must be shared (Redis), or each web node enforces its own independent counter.

## Real-World Use Cases

| Scenario | Feature applied |
|---|---|
| SaaS HRMS where each customer gets `{company}.hrms.io` | Wildcard domain group + `ResolveTenant` middleware + `URL::defaults()` |
| ERP admin area (`/admin/...`) restricted to back-office staff | Group with `prefix('admin')`, `name('admin.')`, `auth` + `role:admin` middleware |
| Per-plan API quotas (Starter 60/min, Enterprise 1000/min) | Named limiter reading `$tenant->plan->api_rate_limit` |
| Login brute-force protection on a public CRM portal | `throttle:login` keyed by email+IP with custom 429 response |
| Correlating logs across services during an incident | Global `TrackRequestId` middleware + `Log::withContext()` |
| Payroll run endpoint that must never be hammered | Stacked limits: 3/minute and 50/day per user |
| Suspending a tenant without deleting data | `ResolveTenant` returns 404 for non-active tenants — one switch |

## Best Practices

| Practice | Rationale |
|---|---|
| Group by module, one route file per module for big apps | Reviewable diffs; ownership maps to teams |
| Alias middleware; reference classes only in `bootstrap/app.php` | Route files stay readable; renames touch one place |
| Keep middleware single-purpose and fast | Every route in the group pays its cost on every request |
| Declare dependencies via the `priority()` list, not hope | Order bugs (tenant unresolved) are brutal to debug |
| Always define limiter fallback keys (`?: $request->ip()`) | An unauthenticated request must never share one global bucket |
| Prefix limiter keys (`'tenant:'.$id`) | Prevents key collisions between limiters sharing the cache |
| Use Redis cache for rate limiting in multi-server setups | File/array stores give each node its own counter |
| Return JSON 429s for API routes | HTML error pages break machine clients |

## Common Mistakes

**Querying tenant data before the tenant middleware ran:**

```php
// ❌ SetUserLocale reads tenant settings but may run before ResolveTenant
$middleware->web(append: [SetUserLocale::class, ResolveTenant::class]);

// ✅ Declare the dependency explicitly
$middleware->priority([
    \App\Http\Middleware\ResolveTenant::class,
    \App\Http\Middleware\SetUserLocale::class,
]);
```

**Rate limiter keyed only by IP for authenticated APIs:**

```php
// ❌ Whole office behind one NAT shares one bucket; attacker rotates IPs freely
RateLimiter::for('api', fn (Request $r) => Limit::perMinute(60)->by($r->ip()));

// ✅ Key by user, fall back to IP for guests
RateLimiter::for('api', fn (Request $r) => Limit::perMinute(60)->by($r->user()?->id ?: $r->ip()));
```

**Wildcard domain declared before specific domains:**

```php
// ❌ {tenant}.example.com swallows app.example.com — central admin becomes a "tenant"
Route::domain('{tenant}.example.com')->group(...);
Route::domain('app.example.com')->group(...);

// ✅ Specific first, and constrain the wildcard
Route::domain('app.example.com')->group(...);
Route::domain('{tenant}.example.com')->where('tenant', '[a-z0-9-]+')->group(...);
```

**Heavy work in the request path instead of terminate():**

```php
// ❌ Audit insert adds 20ms to every response the user waits for
$response = $next($request);
AuditLog::create([...]);
return $response;

// ✅ Send the response first, then audit
public function terminate(Request $request, Response $response): void
{
    AuditLog::create([...]);   // or dispatch a queued job
}
```

**Forgetting the trailing dot in a name prefix:**

```php
// ❌ Produces "adminusers.index"
Route::name('admin')->group(...);

// ✅ Produces "admin.users.index"
Route::name('admin.')->group(...);
```

## Performance Considerations

- **Middleware cost multiplies.** A 5ms middleware on a group of 200 routes is 5ms on every hit to all of them. Profile with Telescope/Debugbar; move slow work to `terminate()` or queued jobs.
- **Cache the tenant lookup.** `ResolveTenant` runs on every tenant request — `Cache::remember("tenant:{$subdomain}", 300, ...)` turns a per-request query into a per-5-minutes query. Invalidate on tenant update.
- **Rate limiting hits the cache store on every throttled request.** Redis handles this easily; the database cache driver will not at scale.
- **Session middleware on API routes is pure waste.** Keep stateless routes in the `api` group — no cookies, no session read/write, no CSRF.
- **`URL::defaults()` avoids repeated parameter merging** in views that render dozens of tenant links.

## Security Considerations

- **Middleware is your authorization perimeter.** Prefer putting `auth` on a group rather than trusting each controller; a new route added to the group is protected by default.
- **Fail closed.** `ResolveTenant` must `abort` when no tenant matches — never continue with a null tenant, which risks leaking central/shared data.
- **Return 404, not 403, for unknown tenants** — a 403 confirms the subdomain exists.
- **Login throttling keys should combine identifier + IP.** Email-only lets an attacker lock victims out (denial of service); IP-only is bypassed by rotating proxies.
- **Reserved subdomains** (`www`, `api`, `admin`, `mail`) must be excluded from tenant registration *and* from the wildcard route constraint.
- **Rate-limit expensive unauthenticated endpoints** (password reset, report export, search) — they are the first targets for resource-exhaustion attacks.
- **Trust proxies correctly** (`$middleware->trustProxies(...)`) or `$request->ip()` returns your load balancer's IP and every visitor shares one throttle bucket.

## Hands-On Exercises

1. **Group refactor.** Take ten flat admin routes and wrap them in one group with `prefix('admin')`, `name('admin.')`, and `auth`. Prove with `route:list --name=admin` that names and URIs are correct.
2. **Audit middleware.** Build `LogSensitiveAccess` middleware that (in `terminate()`) records user id, route name, and IP whenever a route tagged `->middleware('audit')` is hit. Verify responses are not slowed by adding a `usleep` in `terminate()`.
3. **Parameterized roles.** Implement `role:` middleware accepting multiple roles, apply it as `role:hr-admin,super-admin` to a department-management group, and write a feature test asserting 403 for a plain employee.
4. **Tenant subdomains locally.** Using entries in `/etc/hosts` (`acme.localhost`, `globex.localhost`), implement wildcard domain routing + `ResolveTenant`. Confirm cross-tenant URLs are impossible to generate accidentally thanks to `URL::defaults()`.
5. **Plan-based throttling.** Define a `tenant-api` limiter that reads the limit from a `plans.api_rate_limit` column. Write a test that exhausts a Starter tenant's quota, asserts the 429 and `Retry-After` header, then asserts an Enterprise tenant is still served.

## Mini Project

**"One noisy tenant cannot hurt the others":** build the request-hardening layer for a small multi-tenant invoicing SaaS.

Requirements checklist:

- [ ] Wildcard `{tenant}.invoicer.test` domain group with constrained subdomain
- [ ] `ResolveTenant` middleware: cached lookup, 404 on unknown/suspended tenant, container binding, `URL::defaults()`
- [ ] `TrackRequestId` global middleware adding `X-Request-Id` to logs and responses
- [ ] Named limiters: `tenant-api` (per-plan), `login` (email+IP, custom JSON 429), `exports` (2/min + 20/day stacked)
- [ ] Middleware priority declared so tenant resolution always precedes tenant-dependent middleware
- [ ] Feature tests covering: suspended tenant 404, quota exhaustion 429, request id present on every response
- [ ] `route:list` shows zero unprotected tenant routes

## Enterprise Project Example

The course HRMS uses this exact layering. Excerpt from `routes/tenant.php`:

```php
Route::domain('{tenant}.'.config('app.tenant_domain'))
    ->where(['tenant' => '[a-z0-9-]+'])
    ->middleware(['web', 'tenant'])                       // tenant alias = ResolveTenant
    ->name('tenant.')
    ->group(function () {

        Route::middleware(['auth', 'employee.active'])->group(function () {
            Route::get('/dashboard', DashboardController::class)->name('dashboard');

            Route::prefix('leave')->name('leave.')->group(function () {
                Route::get('/', [LeaveRequestController::class, 'index'])->name('index');
                Route::post('/', [LeaveRequestController::class, 'store'])
                    ->middleware('throttle:leave-submissions')   // 10/min per employee
                    ->name('store');
            });

            Route::prefix('payroll')->name('payroll.')
                ->middleware('role:payroll-admin')
                ->group(function () {
                    Route::post('/runs', [PayrollRunController::class, 'store'])
                        ->middleware('throttle:payroll-runs')    // 1/min — idempotency guard
                        ->name('runs.store');
                });
        });
    });
```

Schema note: `tenants` carries `subdomain (unique)`, `status`, `plan_id`; `plans` carries `api_rate_limit`. The `tenant-api` limiter reads through the `Tenant` container binding, so throttling is plan-aware with zero extra queries after the cached tenant lookup. During a real incident, the `X-Request-Id` header let the team trace one failing payroll request across nginx logs, Laravel logs, and the queue worker in minutes.

## Interview Questions

1. **How do nested route groups merge attributes?**
   Middleware arrays are merged (parent first), URI prefixes and name prefixes are concatenated in nesting order, and `where` constraints are combined. Domain is inherited unless overridden.

2. **Explain before vs after middleware.**
   Code before `$next($request)` runs on the way in (can short-circuit by returning a response); code after runs on the way out in reverse registration order and can mutate the response. `terminate()` runs after the response has been sent.

3. **How do you guarantee middleware execution order?**
   Via the middleware priority list (`$middleware->priority([...])` in `bootstrap/app.php`). Order within a route's middleware array is not a reliable contract across groups and global middleware.

4. **How would you rate-limit per tenant rather than per user?**
   A named limiter whose `by()` key is the tenant id (e.g., `'tenant:'.$tenant->id`), typically resolved from a container binding set by tenant middleware; the limit value can come from the tenant's plan.

5. **What does Laravel return when a rate limit is exceeded?**
   HTTP 429 with `Retry-After` (seconds) and `X-RateLimit-Limit` / `X-RateLimit-Remaining` headers. The body is customizable per limiter via `Limit::...->response()`.

6. **Why must the cache store be shared for rate limiting in a load-balanced deployment?**
   Counters live in the cache. With per-node stores (file/array), each node keeps its own counter, so the effective limit is multiplied by the node count and enforcement is inconsistent.

7. **How does subdomain routing pass the tenant to your code?**
   `{tenant}` in `Route::domain()` becomes a route parameter available via `$request->route('tenant')`, injectable into controller signatures, and usable by middleware; `URL::defaults()` back-fills it during URL generation.

8. **When would you use terminable middleware?**
   Work that needs request/response context but should not delay the client: audit logs, metrics, webhook pings. Requires FastCGI (`fastcgi_finish_request`) or Octane support to actually run post-send.

## Laravel Documentation References

- [Routing — Route Groups](https://laravel.com/docs/12.x/routing#route-groups)
- [Routing — Subdomain Routing](https://laravel.com/docs/12.x/routing#route-group-subdomain-routing)
- [Middleware](https://laravel.com/docs/12.x/middleware)
- [Middleware — Parameters](https://laravel.com/docs/12.x/middleware#middleware-parameters)
- [Middleware — Sorting](https://laravel.com/docs/12.x/middleware#sorting-middleware)
- [Routing — Rate Limiting](https://laravel.com/docs/12.x/routing#rate-limiting)
- [Rate Limiting (Cache-backed)](https://laravel.com/docs/12.x/rate-limiting)
- [Requests — Configuring Trusted Proxies](https://laravel.com/docs/12.x/requests#configuring-trusted-proxies)

## Additional Resources

- **Package:** [archtechx/tenancy](https://tenancyforlaravel.com) — full multi-tenancy toolkit (domain identification, DB separation)
- **Package:** [spatie/laravel-permission](https://github.com/spatie/laravel-permission) — the de facto role/permission middleware
- **Article:** "Multi-Tenant Laravel" — Freek Van der Herten / Spatie blog series on tenant resolution strategies
- **Video:** Laracasts — "Understanding Middleware" and "API Rate Limiting" lessons
- **Reference:** RFC 6585 — definition of HTTP 429 Too Many Requests
