# Phase 14 · Lesson 3 — Versioning, Rate Limiting, Documentation & Errors

> **Phase 14 — REST APIs** · Estimated time: **4 hours**

## Learning Objectives

- [ ] Choose a versioning strategy (URI vs header) and know when a version bump is actually required
- [ ] Organize routes, controllers, and resources so two API versions coexist cleanly
- [ ] Configure per-token and per-tier rate limiters with correct headers and 429 bodies
- [ ] Generate honest, always-current API documentation from code with Scribe
- [ ] Design a consistent error envelope informed by RFC 7807 (problem+json)
- [ ] Centralize API exception rendering; hide internals in production
- [ ] Attach correlation IDs to every request for cross-system debugging

## Why This Topic Exists

An API is a promise. The moment a partner integrates against `GET /api/v1/invoices`, you have lost the freedom to rename fields casually. Versioning is how you keep evolving without breaking them; rate limiting is how you keep one misbehaving integration from taking down payroll for everyone; documentation is how integrators stop filing tickets; and a disciplined error format is how their developers debug without calling yours.

These four are the "operating an API" topics — less glamorous than resource design, and the difference between an API that enterprises trust and one they escalate about.

## Theory

### 1. Versioning strategies

| Strategy | Example | Pros | Cons |
|---|---|---|---|
| **URI path** | `/api/v1/employees` | Visible, cacheable, trivially routable, curl-friendly | "Ugly" URLs; version applies to whole surface |
| **Header** | `Accept: application/vnd.acme.v2+json` | Clean URLs, per-resource granularity possible | Invisible in logs/browser, harder for consumers, proxy/cache config needed |
| **Query param** | `?api_version=2` | Easy to try | Mixes contract with filters; caches vary poorly — avoid |

**Enterprise default: URI versioning.** Every major API your integrators already know (Stripe-style header pinning aside) uses visible versions; support tickets that include a full URL tell you the version immediately.

**When to actually bump:**

- Breaking: removing/renaming a field, changing a type or semantics, removing an endpoint, tightening validation on existing input → new version.
- Non-breaking: adding endpoints, adding optional request fields, adding response fields inside a wrapped envelope → same version.

Version reluctantly. Running v1 and v2 doubles test surface and support load. Most teams should aim to still be on v1 in year three by making additive changes, and reserve v2 for a genuine contract redesign. Publish a deprecation policy (e.g., "old versions supported 12 months after successor GA") the day v2 ships.

### 2. Route and folder organization

```
routes/
├── api/
│   ├── v1.php
│   └── v2.php
app/Http/
├── Controllers/Api/V1/...   ├── Resources/V1/...   ├── Requests/Api/V1/...
├── Controllers/Api/V2/...   ├── Resources/V2/...   └── Requests/Api/V2/...
```

```php
// bootstrap/app.php (Laravel 12)
->withRouting(
    web: __DIR__.'/../routes/web.php',
    then: function () {
        Route::middleware('api')->prefix('api/v1')->name('api.v1.')
            ->group(base_path('routes/api/v1.php'));
        Route::middleware('api')->prefix('api/v2')->name('api.v2.')
            ->group(base_path('routes/api/v2.php'));
    },
)
```

V2 does **not** fork the whole app — controllers stay thin, so v2 controllers reuse the same actions/services and differ mainly in FormRequests and Resources. If a v2 endpoint is identical, point the v2 route at the v1 controller explicitly; never `include` one route file inside another.

```
            ┌── routes/api/v1.php ──> Api\V1\EmployeeController ──> Resources\V1
Request ────┤                                        │
            └── routes/api/v2.php ──> Api\V2\EmployeeController ──┐
                                             │ (thin)             ▼
                                             └──────> App\Actions\Employees\* (shared domain)
```

### 3. Rate limiting for APIs

Define named limiters in a service provider (`AppServiceProvider::boot`):

```php
use Illuminate\Cache\RateLimiting\Limit;
use Illuminate\Support\Facades\RateLimiter;

RateLimiter::for('api', function (Request $request) {
    // Per token when authenticated, per IP otherwise
    return $request->user()
        ? Limit::perMinute(120)->by('token:'.$request->user()->currentAccessToken()->id)
        : Limit::perMinute(20)->by('ip:'.$request->ip());
});

RateLimiter::for('api-heavy', function (Request $request) {
    // Reports/exports: tighter, and tiered by plan
    $tenant = $request->user()?->tenant;

    return Limit::perMinute($tenant?->plan === 'enterprise' ? 30 : 6)
        ->by('tenant:'.($tenant?->id ?? $request->ip()))
        ->response(fn (Request $r, array $headers) => response()->json([
            'message' => 'Rate limit exceeded for report generation.',
            'retry_after_seconds' => $headers['Retry-After'] ?? null,
        ], 429, $headers));
});
```

```php
Route::middleware(['auth:sanctum', 'throttle:api'])->group(function () {
    Route::apiResource('employees', EmployeeController::class);
    Route::get('reports/payroll', PayrollReportController::class)
        ->middleware('throttle:api-heavy');
});
```

What consumers see:

```
HTTP/1.1 200 OK
X-RateLimit-Limit: 120
X-RateLimit-Remaining: 87

HTTP/1.1 429 Too Many Requests
Retry-After: 42
X-RateLimit-Limit: 120
X-RateLimit-Remaining: 0
{ "message": "Too Many Attempts." }
```

Design decisions that matter in production:

- **Key by token or tenant, not IP**, for authenticated traffic — corporate NATs put thousands of users behind one IP.
- **Tier by plan** (free/pro/enterprise) — rate limits are a billing feature in SaaS.
- **Separate buckets for expensive endpoints** (`api-heavy`) so a report loop can't exhaust the CRUD budget.
- **Document limits and the 429 body** — clients must implement backoff against `Retry-After`, so tell them it exists.
- Limiter state lives in your cache store; use Redis in production so limits are shared across app servers.

### 4. API documentation that stays honest

**OpenAPI in one paragraph.** OpenAPI (formerly Swagger) is a machine-readable contract: paths, parameters, schemas, auth, examples in YAML/JSON. From it you generate interactive docs, client SDKs, Postman collections, and contract tests. The strategic choice is *where the truth lives*: hand-written spec (spec-first) or generated from code (code-first). For Laravel teams, code-first with **Scribe** (or **dedoc/scramble**, which infers from static analysis with zero annotations) keeps docs from rotting.

```bash
composer require --dev knuckleswtf/scribe
php artisan vendor:publish --tag=scribe-config
php artisan scribe:generate
```

```php
/**
 * List leave requests.
 *
 * Returns the paginated leave requests visible to the authenticated user.
 *
 * @queryParam filter[status] string Filter by status. Example: pending
 * @queryParam sort string Sort order. Example: -starts_on
 * @responseFromApiResource App\Http\Resources\V1\LeaveRequestResource App\Models\LeaveRequest paginate=25
 */
public function index(ListLeaveRequestsRequest $request) { ... }
```

Scribe reads FormRequest rules for body/query parameters and can generate example responses straight from your API Resources against factory models — which is exactly the honesty mechanism: examples come from the same classes that serve production.

Keeping docs honest, concretely:

- Generate in CI (`php artisan scribe:generate`) and fail the build if the output has uncommitted diffs — docs drift becomes a red build, not a surprise.
- Prefer `@responseFromApiResource`/`@apiResource` over pasted JSON blobs.
- Publish the generated OpenAPI spec and run a smoke contract test (e.g., validate real responses against the spec for key endpoints).
- Document errors too: the 422 shape, the 429 shape, the error envelope below.

### 5. Error responses — RFC 7807 and a consistent envelope

RFC 7807 ("Problem Details for HTTP APIs", now RFC 9457) standardizes error bodies:

```json
{
  "type": "https://api.acme-hr.com/problems/leave-balance-exceeded",
  "title": "Leave balance exceeded",
  "status": 422,
  "detail": "Requested 5 days; only 2 days of casual leave remain.",
  "instance": "/api/v1/leave-requests"
}
```

You don't have to adopt problem+json wholesale; you must adopt its *discipline*: machine-readable type, human-readable detail, matching HTTP status, no internals. A pragmatic Laravel envelope:

```json
{
  "message": "Requested 5 days; only 2 days of casual leave remain.",
  "code": "leave_balance_exceeded",
  "errors": { "days": ["Only 2 days of casual leave remain."] },
  "correlation_id": "01J9ZK7Q7W3F1V5X8YB2M4N6P8"
}
```

`message` for humans, stable `code` for machines (clients branch on it, never on message text), `errors` only for validation, `correlation_id` always.

### 6. Centralized exception rendering

Laravel 12 configures this in `bootstrap/app.php`:

```php
use App\Exceptions\DomainException;
use Illuminate\Auth\AuthenticationException;
use Illuminate\Database\Eloquent\ModelNotFoundException;
use Symfony\Component\HttpKernel\Exception\NotFoundHttpException;

->withExceptions(function (Exceptions $exceptions) {
    $exceptions->shouldRenderJsonWhen(
        fn (Request $request) => $request->is('api/*') || $request->expectsJson()
    );

    // Domain exceptions carry their own code/status
    $exceptions->render(function (DomainException $e, Request $request) {
        if ($request->is('api/*')) {
            return response()->json([
                'message'        => $e->getMessage(),
                'code'           => $e->errorCode(),          // e.g. leave_balance_exceeded
                'correlation_id' => $request->attributes->get('correlation_id'),
            ], $e->status());
        }
    });

    // Never leak "No query results for model [App\Models\Invoice] 42"
    $exceptions->render(function (NotFoundHttpException|ModelNotFoundException $e, Request $request) {
        if ($request->is('api/*')) {
            return response()->json([
                'message'        => 'Resource not found.',
                'code'           => 'not_found',
                'correlation_id' => $request->attributes->get('correlation_id'),
            ], 404);
        }
    });

    $exceptions->render(function (Throwable $e, Request $request) {
        if ($request->is('api/*') && ! config('app.debug')) {
            return response()->json([
                'message'        => 'An unexpected error occurred.',
                'code'           => 'server_error',
                'correlation_id' => $request->attributes->get('correlation_id'),
            ], 500);
        }
    });
})
```

Rules: validation stays on Laravel's default 422 `{message, errors}` shape (documented, familiar); every custom rendering includes the correlation ID; the 500 branch is deliberately information-free in production — `APP_DEBUG=true` on a public API is a severity-1 misconfiguration (stack traces, env values, SQL all leak).

### 7. Correlation IDs

One ID, minted at the edge, present in every log line and every error body:

```php
class AssignCorrelationId
{
    public function handle(Request $request, Closure $next): Response
    {
        $id = $request->header('X-Correlation-Id') ?: (string) Str::ulid();

        $request->attributes->set('correlation_id', $id);
        Log::withContext(['correlation_id' => $id, 'tenant_id' => $request->user()?->tenant_id]);

        return tap($next($request), fn (Response $r) => $r->headers->set('X-Correlation-Id', $id));
    }
}
```

```
Mobile app ──X-Correlation-Id: 01J9…──> API ──logs──> queue job ──logs──> mail/webhook
                    ▲                                     (Log::withContext carried in job payload)
   support ticket: "it failed, id 01J9…" ──> grep one ID across every system
```

Accepting an inbound ID (validated/regenerated if malformed) lets a partner's request ID flow through your logs; returning it in the header and error body closes the loop for support.

## Real-World Use Cases

- **HRMS mobile + partner API**: mobile app tracks the current version; a payroll partner is pinned to v1. When compensation restructuring forces a new invoice schema, v2 ships for the partner while the mobile app migrates on its own schedule under the 12-month deprecation policy.
- **ERP integrations**: a badly written warehouse sync retries in a tight loop after a failure. The per-token limiter turns that into 429s with `Retry-After` instead of a database incident; the correlation ID in the 429 body lands in the partner's logs and shortcuts the support call.
- **CRM public API**: rate-limit tiers are part of the pricing page (60/min free, 600/min enterprise). Scribe docs with a "Try it" panel cut integration-support tickets dramatically.
- **Multi-tenant SaaS**: correlation IDs flow from the Vue SPA through the API into queued jobs and outbound webhooks; a tenant reporting "export failed at 14:32" is diagnosable with one grep across app, worker, and mail logs.

## Best Practices

| Practice | Why |
|---|---|
| URI versioning, version reluctantly, additive by default | Visible contract, minimal parallel-version burden |
| Written deprecation policy + `Deprecation`/`Sunset` headers on old versions | Partners plan migrations instead of discovering shutdowns |
| Rate-limit key = token/tenant, tiered by plan | Fair, sellable, NAT-safe |
| Separate limiters per cost class (CRUD vs reports vs auth) | One hot path can't starve the rest |
| Docs generated in CI from FormRequests/Resources | Docs can't silently drift from behavior |
| Stable machine-readable `code` in every error | Clients branch on codes, not message strings |
| One exception-rendering location (`withExceptions`) | No per-controller try/catch drift |
| `correlation_id` in every log line and error body | One-grep debugging across services |
| Contract tests per version | v2 work can't quietly break v1 |

## Common Mistakes

**Branching on version inside controllers**

```php
// ❌ Version checks metastasize through the codebase
public function show(Request $request, Employee $employee)
{
    if ($request->is('api/v2/*')) { /* new shape */ } else { /* old shape */ }
}

// ✅ Separate route files → separate thin controllers → shared actions, versioned resources
Route::prefix('api/v2')->group(base_path('routes/api/v2.php'));
```

**Rate limiting authenticated users by IP**

```php
// ❌ 3,000 employees behind one office NAT share 60 req/min
Limit::perMinute(60)->by($request->ip());

// ✅ Key by token (or tenant), fall back to IP only for guests
Limit::perMinute(120)->by(optional($request->user())->id ?: $request->ip());
```

**Leaking internals in error responses**

```php
// ❌ Exposes class names, table names, SQL to the caller
return response()->json(['error' => $e->getMessage(), 'trace' => $e->getTrace()], 500);

// ✅ Generic body + correlation ID; details go to logs/Sentry only
Log::error($e->getMessage(), ['exception' => $e]);
return response()->json([
    'message' => 'An unexpected error occurred.',
    'code' => 'server_error',
    'correlation_id' => $cid,
], 500);
```

**Clients matching on message text**

```php
// ❌ Breaks the day you reword the message
if ($response['message'] === 'Leave balance exceeded') { ... }

// ✅ Stable code field, message free to change
if ($response['code'] === 'leave_balance_exceeded') { ... }
```

**Hand-written docs JSON**

```markdown
❌ A `docs/employees.md` with pasted example responses, last touched 14 months ago.
✅ `@responseFromApiResource` + `scribe:generate` in CI with a dirty-diff check.
```

## Performance Considerations

- **Rate limiter storage is hot-path**: every API request does a cache round-trip. Use Redis (not the database cache driver); keep limiter keys short; consider `Limit::perMinute()->by()` granularity to avoid millions of one-off keys from unauthenticated scans.
- **429s are cheap protection**: rejecting at middleware costs microseconds versus the controller/query work it prevents — put `throttle` early in the middleware stack, after auth (so keys are token-based) but before heavy middleware.
- **Exception rendering should not query**: building the error envelope must not lazy-load relations or hit the DB, or a DB outage turns into a rendering loop.
- **Docs generation is dev/CI-only**: never generate at runtime; serve `public/docs` as static files behind auth if internal.
- **Version sprawl is a performance tax on the team**: each live version multiplies contract tests and cache variants; sunset aggressively per policy.

## Security Considerations

- **`APP_DEBUG=false` in production is non-negotiable** — debug pages leak env vars, credentials, and SQL. Alert on it in deployment checks.
- **404 vs 403 discipline** (from Lesson 1) applies to error rendering: `ModelNotFoundException` and authorization failures for hidden resources should be indistinguishable to a prober.
- **Rate limiting is also brute-force defense**: strict limiter on token issuance/login (`throttle:5,1` style), separate from the general API bucket.
- **Correlation IDs must be non-guessable but meaningless**: ULIDs are fine; never derive them from user IDs or timestamps alone, and never trust an inbound ID without sanitizing (length/charset) before logging — log injection via crafted headers is real.
- **Error `type` URLs (RFC 7807) should resolve to public docs**, not internal wiki pages.
- **Old API versions are attack surface**: they miss new validation and policies unless shared; deprecate on a schedule and monitor usage per version (a Pennant flag or middleware metric works).

## Hands-On Exercises

1. **Version fork.** Split routes into `routes/api/v1.php` and `v2.php`. In v2, rename `full_name` → `name` in `EmployeeResource`. Contract tests for both versions must pass independently.
2. **Tiered limiter.** Implement `throttle:api` keyed by Sanctum token with plan-based limits (60/600 per minute). Feature-test that the 61st free-plan request returns 429 with `Retry-After`, and that two different tokens don't share a bucket.
3. **Error envelope.** Create `DomainException` with `errorCode()`/`status()`, throw `LeaveBalanceExceededException` from a leave-request action, and assert the API returns 422 with `code: leave_balance_exceeded` and a correlation ID.
4. **Correlation middleware.** Build `AssignCorrelationId`, apply to the `api` group, and verify (a) response header present, (b) `Log::withContext` includes it, (c) inbound `X-Correlation-Id` is propagated but a 300-char malicious value is replaced.
5. **Docs in CI.** Install Scribe, annotate two endpoints with `@responseFromApiResource`, and add a CI step that runs `scribe:generate` and fails on a dirty git diff.

## Mini Project

**Operational hardening for the Phase-14 employees API.**

Requirements:

- [ ] v1 routes moved to `routes/api/v1.php`; skeleton v2 with one changed resource shape
- [ ] Named limiters: `api` (token-keyed, plan-tiered), `api-heavy` on the export endpoint, strict limiter on token issuance
- [ ] Custom 429 JSON body including `retry_after_seconds`
- [ ] `withExceptions` rendering: 404 (sanitized), 422 (default), 409 for domain state conflicts, 500 (generic) — all with `correlation_id`
- [ ] `AssignCorrelationId` middleware + `Log::withContext`
- [ ] Scribe docs generated in CI with drift check
- [ ] Feature tests: version isolation, limiter tiers, every error shape, debug-mode leak test (`APP_DEBUG=false` ⇒ no exception class names in body)

## Enterprise Project Example

**Multi-tenant HRMS: partner payroll integration surface.**

```php
// routes/api/v1.php — the surface a payroll provider consumes
Route::middleware(['auth:sanctum', 'abilities:payroll:read', 'throttle:partner-api'])
    ->group(function () {
        Route::get('employees', [V1\EmployeeController::class, 'index']);
        Route::get('employees/{employee}', [V1\EmployeeController::class, 'show']);
        Route::get('payslips', [V1\PayslipController::class, 'index'])
            ->middleware('throttle:api-heavy');
    });
```

```php
// Plan-tiered partner limiter
RateLimiter::for('partner-api', function (Request $request) {
    $tenant = $request->user()->tenant;

    return [
        Limit::perMinute($tenant->apiRateLimit())->by('tenant:'.$tenant->id),
        Limit::perDay($tenant->apiDailyQuota())->by('tenant-day:'.$tenant->id),
    ];
});
```

```php
// Domain exception the partner can handle programmatically
class PayrollPeriodLockedException extends DomainException
{
    public function errorCode(): string { return 'payroll_period_locked'; }
    public function status(): int { return 409; }
}
```

Operational flow when the partner reports a failure:

```
Partner log:  POST /api/v1/payslips → 409 payroll_period_locked, X-Correlation-Id: 01JA…
Support:      grep 01JA… → api log (tenant 512, period 2026-06 locked by user 88 at 09:14)
Resolution:   partner retries after period unlock — no engineering escalation needed
```

The version, the limiter tier, the stable error code, and the correlation ID each remove one class of support escalation — which is the actual business case for this lesson.

## Interview Questions

1. **URI vs header versioning — what would you pick and why?**
   URI for enterprise APIs: visible in logs and support tickets, trivially routable, cache-friendly. Header versioning keeps URLs clean and allows finer granularity but hides the contract from every intermediate system. Either way, version only on breaking changes.

2. **What counts as a breaking change?**
   Removing/renaming fields or endpoints, type/semantic changes, tightening validation of previously accepted input. Additions inside a wrapped envelope are non-breaking — which is why the envelope discipline from Lesson 1 matters.

3. **How does Laravel's rate limiter work under the hood?**
   Named limiters resolve to `Limit` objects; the `throttle` middleware increments a cache counter per key with a decay window and rejects with 429 + `Retry-After` when exceeded. Keys are whatever `by()` returns — token, tenant, IP — and state must live in a shared store (Redis) across app servers.

4. **Why return a stable `code` field in errors?**
   Clients need to branch (retry, surface to user, alert) without parsing human text that will be reworded or localized. It's the API equivalent of an exception class name.

5. **What is RFC 7807 and do you need full compliance?**
   A standard media type (`application/problem+json`) for error bodies: `type`, `title`, `status`, `detail`, `instance`. Full compliance is optional; its principles — machine-readable type, human detail, status parity, no internals — should shape any envelope.

6. **How do correlation IDs work across a queue boundary?**
   Middleware mints/propagates the ID and sets `Log::withContext`. For jobs, attach the ID to the job payload (constructor property or middleware) and re-establish log context in the worker, so the HTTP request and its async work share one searchable ID.

7. **How do you keep API docs from going stale?**
   Generate from the code that runs — FormRequests and API Resources via Scribe/Scramble — in CI, failing the build on drift. Docs written by hand about code are fiction with a delay.

8. **Why is `APP_DEBUG=true` in production a security incident?**
   Debug error pages render environment variables (credentials), full stack traces, and SQL with bindings to any caller who can trigger a 500 — remote information disclosure requiring no auth.

## Laravel Documentation References

- [Routing — rate limiting](https://laravel.com/docs/12.x/routing#rate-limiting)
- [Rate Limiting (cache-based)](https://laravel.com/docs/12.x/rate-limiting)
- [Error Handling](https://laravel.com/docs/12.x/errors)
- [Middleware](https://laravel.com/docs/12.x/middleware)
- [Logging — contextual information](https://laravel.com/docs/12.x/logging#contextual-information)
- [Sanctum — token abilities](https://laravel.com/docs/12.x/sanctum#token-abilities)

## Additional Resources

- RFC 9457 (obsoletes 7807) — Problem Details for HTTP APIs
- knuckleswtf/scribe and dedoc/scramble documentation
- Stripe API changelog + versioning docs — the reference model for graceful API evolution
- *The Design of Web APIs* — Arnaud Lauret
- OpenAPI Specification (spec.openapis.org)
- "Deprecation" and "Sunset" HTTP header RFCs (8594) for retiring versions
