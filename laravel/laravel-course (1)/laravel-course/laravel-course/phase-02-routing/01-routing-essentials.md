# Phase 2 · Lesson 1 — Routing Essentials

> **Phase 2 — Routing** · Estimated time: **3 hours**

## Learning Objectives

- [ ] Register routes for every HTTP verb and understand when each verb is appropriate
- [ ] Use required, optional, and regex-constrained route parameters correctly
- [ ] Name routes consistently and generate URLs with the `route()` helper
- [ ] Use `Route::redirect()` and `Route::view()` to eliminate boilerplate controllers
- [ ] Implement fallback routes for graceful 404 handling in SPA and API contexts
- [ ] Cache routes for production and understand what breaks route caching
- [ ] Audit an application's routing surface with `php artisan route:list`

## Why This Topic Exists

Every HTTP request that reaches your Laravel application has exactly one question attached to it: *"Who handles this?"* The router answers that question. In a 10-route demo app this feels trivial. In an enterprise HRMS with 400+ routes across payroll, leave management, attendance, and admin modules, routing becomes an architectural concern:

- **URL structure is a public contract.** Once `/employees/{employee}/leave-requests` ships to browsers, mobile apps, and third-party integrations, you cannot casually rename it. Named routes decouple your code from URL strings so the contract can evolve.
- **The router is the first security gate.** A route that does not exist cannot be exploited. Constraining `{id}` to digits rejects garbage before it ever touches your database.
- **Route resolution happens on every single request.** Without caching, Laravel re-compiles hundreds of route definitions per request. Route caching turns this into a single optimized file load.

Understanding routing deeply means understanding how requests enter your system — everything else in Laravel sits behind it.

## Theory

### 1. The Request Lifecycle Entry Point

Before a route matches, the request has already passed through `public/index.php`, the HTTP kernel, and global middleware. The router's job is to match the method + URI pair against the compiled route collection:

```
Browser ──> public/index.php ──> HTTP Kernel ──> Global Middleware
                                                       │
                                                       ▼
                                              ┌─────────────────┐
                                              │     Router      │
                                              │  match METHOD   │
                                              │  match URI      │
                                              └────────┬────────┘
                                                       │
                              ┌────────────────────────┼──────────────────┐
                              ▼                        ▼                  ▼
                        Route found            No route found       Method exists,
                        run route              404 / fallback       wrong verb: 405
                        middleware ──> action
```

Routes live in `routes/web.php` (session, CSRF, cookies via the `web` middleware group) and `routes/api.php` (stateless, `api` group). In Laravel 12 these are registered in `bootstrap/app.php`:

```php
// bootstrap/app.php
return Application::configure(basePath: dirname(__DIR__))
    ->withRouting(
        web: __DIR__.'/../routes/web.php',
        api: __DIR__.'/../routes/api.php',
        commands: __DIR__.'/../routes/console.php',
        health: '/up',
    )
    ->create();
```

### 2. Registering Routes for Every HTTP Verb

```php
use App\Http\Controllers\EmployeeController;
use Illuminate\Support\Facades\Route;

Route::get('/employees', [EmployeeController::class, 'index']);        // read collection
Route::post('/employees', [EmployeeController::class, 'store']);       // create
Route::put('/employees/{employee}', [EmployeeController::class, 'update']);   // full replace
Route::patch('/employees/{employee}', [EmployeeController::class, 'update']); // partial update
Route::delete('/employees/{employee}', [EmployeeController::class, 'destroy']);
Route::options('/employees', fn () => response()->noContent());        // rarely manual — CORS handles this
```

Two multi-verb helpers exist. Use them sparingly:

```php
// Responds to GET and POST only
Route::match(['get', 'post'], '/payroll/preview', [PayrollController::class, 'preview']);

// Responds to every verb — legitimate for webhook catch-alls, dangerous elsewhere
Route::any('/webhooks/legacy-erp', [LegacyWebhookController::class, 'handle']);
```

> HTML forms only support GET and POST. Laravel spoofs PUT/PATCH/DELETE via a hidden `_method` field (`@method('PUT')` in Blade). Inertia and API clients send real verbs.

### 3. Route Parameters

**Required parameters** are wrapped in braces and injected into the action in order:

```php
Route::get('/departments/{department}/employees/{employee}', function (string $department, string $employee) {
    // /departments/engineering/employees/1042
});
```

**Optional parameters** take a `?` suffix and *must* have a default in the signature:

```php
Route::get('/reports/attendance/{month?}', function (?string $month = null) {
    $month ??= now()->format('Y-m');
    // /reports/attendance         → current month
    // /reports/attendance/2026-06 → June 2026
});
```

**Regex constraints** reject malformed input at the routing layer — before validation, before the database:

```php
Route::get('/employees/{employee}', [EmployeeController::class, 'show'])
    ->whereNumber('employee');

Route::get('/invoices/{invoice}', [InvoiceController::class, 'show'])
    ->where('invoice', 'INV-[0-9]{4}-[0-9]{6}');   // INV-2026-000123

Route::get('/tenants/{tenant}', [TenantController::class, 'show'])
    ->whereUuid('tenant');

Route::get('/leave/{status}', [LeaveRequestController::class, 'byStatus'])
    ->whereIn('status', ['pending', 'approved', 'rejected']);
```

Available shorthand helpers: `whereNumber`, `whereAlpha`, `whereAlphaNumeric`, `whereUuid`, `whereUlid`, `whereIn`.

**Global constraints** apply everywhere. Define once in `AppServiceProvider::boot()`:

```php
public function boot(): void
{
    Route::pattern('id', '[0-9]+');   // every {id} in the app must be numeric
}
```

**Encoded slashes**: by default, parameters never match `/`. If you must accept slashes (e.g., a file path), use `->where('path', '.*')` on the *last* segment only.

### 4. Named Routes and the `route()` Helper

Hardcoded URLs are technical debt. Name every route:

```php
Route::get('/employees/{employee}/payslips', [PayslipController::class, 'index'])
    ->name('employees.payslips.index');
```

Then generate URLs everywhere else:

```php
// Controller / service
return redirect()->route('employees.payslips.index', ['employee' => $employee]);

// Extra params become the query string automatically
route('employees.payslips.index', ['employee' => 7, 'year' => 2026]);
// → /employees/7/payslips?year=2026

// Blade
<a href="{{ route('employees.payslips.index', $employee) }}">Payslips</a>

// Signed URL for a sensitive, expiring link (e.g., payslip download emailed to employee)
URL::temporarySignedRoute('payslips.download', now()->addMinutes(30), ['payslip' => $payslip]);

// Checking the current route in middleware or components
$request->routeIs('employees.*');    // true for every route in the employees namespace
```

Naming convention used across this course: `resource.action` with dots — `employees.index`, `employees.leave-requests.store`, `admin.tenants.suspend`. The convention matters because tools like Ziggy (which exposes named routes to Vue/Inertia) and `routeIs()` wildcards depend on predictable hierarchies.

### 5. Redirect and View Routes

Do not write a controller method whose only job is `return redirect(...)` or `return view(...)`:

```php
// 302 temporary redirect
Route::redirect('/hr', '/departments');

// 301 permanent — use when a URL is retired for good (SEO, bookmarks)
Route::permanentRedirect('/staff', '/employees');

// Render a Blade view directly, with data
Route::view('/legal/privacy', 'legal.privacy', ['revision' => '2026-01']);
```

`Route::view()` is for genuinely static pages (privacy policy, maintenance notices). The moment a page needs a query or authorization logic, promote it to a controller.

### 6. Fallback Routes

`Route::fallback()` catches every request no other route matched. Define it **last** in the route file:

```php
// routes/web.php — Inertia SPA: render a branded 404 page component
Route::fallback(fn () => Inertia::render('Errors/NotFound')->toResponse(request())->setStatusCode(404));

// routes/api.php — never leak an HTML error page to an API consumer
Route::fallback(fn () => response()->json([
    'message' => 'Resource not found.',
], 404));
```

Note: fallback routes run the `web` (or `api`) middleware group, so sessions and auth state are available — unlike a raw 404 from the exception handler.

### 7. Route Caching

In production, `php artisan route:cache` serializes the entire route collection into `bootstrap/cache/routes-v7.php`. Laravel then loads that single file instead of evaluating your route files:

```bash
php artisan route:cache    # build the cache (run in every deploy)
php artisan route:clear    # remove it
```

The hard rule: **cached routes cannot contain closures.** Every route action must be a controller reference:

```php
// ❌ Breaks route:cache — closures cannot be serialized
Route::get('/health/queue', fn () => ['pending' => Queue::size()]);

// ✅ Cache-safe
Route::get('/health/queue', [HealthController::class, 'queue']);
```

(Exception: `Route::view`/`Route::redirect` are cache-safe because Laravel compiles them to internal controllers.) Typical deploy script:

```bash
php artisan config:cache && php artisan route:cache && php artisan view:cache && php artisan event:cache
```

### 8. Auditing with `route:list`

```bash
php artisan route:list                          # everything
php artisan route:list --path=employees         # filter by URI
php artisan route:list --name=payroll           # filter by name
php artisan route:list --method=DELETE          # find all destructive endpoints
php artisan route:list --except-vendor          # hide package routes (telescope, horizon…)
php artisan route:list --json | jq length       # count routes in CI
```

Make `route:list --except-vendor` part of code review for any PR that touches routing — it is the fastest way to spot an accidentally public endpoint.

## Real-World Use Cases

| Scenario | Routing feature applied |
|---|---|
| HRMS payslip links emailed monthly to 5,000 employees | `temporarySignedRoute()` so links expire and cannot be tampered with |
| ERP invoice numbers like `INV-2026-000123` in URLs | Regex constraint validating the format before the controller runs |
| CRM migrated from `/contacts` to `/customers` | `Route::permanentRedirect()` preserves old bookmarks and inbound links |
| Multi-tenant SaaS health endpoint for load balancers | `health: '/up'` in `bootstrap/app.php` — zero middleware overhead |
| Mobile app hitting a removed API endpoint | API `Route::fallback()` returns structured JSON 404 instead of an HTML error page |
| Attendance report for "this month by default" | Optional `{month?}` parameter with a computed default |

## Best Practices

| Practice | Rationale |
|---|---|
| Name **every** route, follow `resource.action` dot notation | URLs can change; names are the stable internal contract |
| Never hardcode URLs in Blade, Vue props, mails, or tests | `route()` keeps one source of truth |
| Constrain every parameter (`whereNumber`, `whereUuid`, …) | Rejects garbage at the cheapest possible layer |
| No closures in route files (except local-only tinkering) | Keeps `route:cache` working; closures also hide logic from tooling |
| Keep route files declarative — no logic, no queries | Route files are read constantly; they must be scannable |
| Run `route:cache` in every production deploy | 400 routes re-compiled per request is measurable waste |
| Order specific routes before wildcard routes | `/employees/export` must be declared before `/employees/{employee}` |
| Use `Route::view` / `Route::redirect` for trivial routes | One line instead of a controller method nobody maintains |

## Common Mistakes

**Wildcard route shadowing a specific route:**

```php
// ❌ /employees/export matches {employee} first — export is unreachable
Route::get('/employees/{employee}', [EmployeeController::class, 'show']);
Route::get('/employees/export', [EmployeeExportController::class, 'export']);

// ✅ Specific first, or constrain the parameter so 'export' can't match
Route::get('/employees/export', [EmployeeExportController::class, 'export']);
Route::get('/employees/{employee}', [EmployeeController::class, 'show'])->whereNumber('employee');
```

**Optional parameter without a default:**

```php
// ❌ Throws when the segment is absent
Route::get('/reports/{year?}', fn (string $year) => ...);

// ✅
Route::get('/reports/{year?}', fn (?string $year = null) => ...);
```

**Hardcoded URL that silently breaks after a refactor:**

```php
// ❌
return redirect('/employees/'.$employee->id.'/edit');

// ✅
return redirect()->route('employees.edit', $employee);
```

**Closure route pushed to production:**

```php
// ❌ Deploy fails at route:cache — "Unable to prepare route [debug/session]"
Route::get('/debug/session', fn () => session()->all());

// ✅ Don't ship debug routes; if a route is real, give it a controller
Route::get('/health/detailed', [HealthController::class, 'detailed'])->name('health.detailed');
```

**Using GET for state-changing actions:**

```php
// ❌ Crawlers, prefetchers, and browser extensions will "click" this
Route::get('/leave-requests/{leaveRequest}/approve', [LeaveApprovalController::class, 'approve']);

// ✅ Mutations go through POST/PUT/PATCH/DELETE — CSRF protection applies too
Route::post('/leave-requests/{leaveRequest}/approve', [LeaveApprovalController::class, 'approve']);
```

## Performance Considerations

- **Route caching is the single biggest routing win.** On an app with several hundred routes, `route:cache` removes measurable per-request bootstrap time and memory churn. It is free — automate it in deployment.
- **Matching order matters at scale.** Laravel groups compiled routes by HTTP method and static URI prefix, but a route file where every URI starts with a parameter defeats those optimizations. Prefer static prefixes (`/employees/{id}` over `/{resource}/{id}`).
- **Constraints save downstream work.** `whereNumber('employee')` means a request for `/employees/DROP-TABLE` is rejected without booting a controller, resolving bindings, or querying MySQL.
- **The `/up` health route** registered via `withRouting(health: '/up')` bypasses session middleware — point load-balancer checks there, not at your homepage, or you will pay for a session write on every probe.
- **`route:list --json` in CI** lets you diff the routing surface between releases and catch accidental route explosions from misconfigured resource routes.

## Security Considerations

- **Every route is attack surface.** Audit with `route:list` regularly; remove routes that no longer have a consumer.
- **Constraints are input validation at the perimeter.** A UUID constraint on `{tenant}` blocks enumeration probes like `/tenants/1`, `/tenants/2` structurally.
- **GET must be safe and idempotent.** State changes behind GET bypass CSRF protection entirely — Laravel only enforces CSRF tokens on POST/PUT/PATCH/DELETE web routes.
- **Signed routes for sensitive links.** Payslip downloads, invitation accepts, and unsubscribe links should use `temporarySignedRoute` plus the `signed` middleware, so tampering with parameters invalidates the URL.
- **Fallback routes must not echo the requested path** without escaping — reflected XSS via a 404 page is a classic finding.
- **Do not expose sequential integer IDs** in URLs for sensitive resources in multi-tenant apps; prefer UUIDs/ULIDs (covered with custom binding keys in Lesson 3).

## Hands-On Exercises

1. **Verb tour.** Create routes for `announcements`: GET list, GET single, POST create, PATCH update, DELETE remove. Verify each with `php artisan route:list --path=announcements`, then hit the wrong verb with `curl -X PUT` and confirm you receive a 405 with an `Allow` header.
2. **Constrained parameters.** Add `/invoices/{invoice}` constrained to the pattern `INV-\d{4}-\d{6}` and `/employees/{employee}` constrained to numbers. Confirm `/invoices/hello` returns 404 (not 500) and never reaches the controller (add a `logger()` call to prove it).
3. **Named-route refactor.** Take a small Blade layout with three hardcoded `<a href="/...">` links, name the target routes, and replace every href with `route()`. Then change one URI and confirm nothing else needed editing.
4. **Fallback + signed URL.** Add a JSON fallback to `routes/api.php`. Then create a `payslips.download` route protected by the `signed` middleware and generate a 15-minute `temporarySignedRoute` link from Tinker; verify that altering any query parameter yields a 403.
5. **Cache discipline.** Introduce a closure route on purpose, run `php artisan route:cache`, read the failure, fix it by extracting a controller, and re-cache. Measure `route:list --json | jq length` before and after adding a resource route to see the surface change.

## Mini Project

**Build the routing skeleton for an HR self-service portal** (controllers may return placeholder responses, but must be real classes).

Requirements checklist:

- [ ] `routes/web.php` contains routes for: dashboard, employee directory (list + profile), leave requests (list, create form, store, cancel), payslips (list, signed download)
- [ ] Every route is named using `resource.action` dot notation
- [ ] Every parameter is constrained (`whereNumber` or `whereUuid` as appropriate)
- [ ] `/hr` permanently redirects to `/dashboard`; `/legal/privacy` is a `Route::view`
- [ ] A web fallback renders a 404 page; the payslip download route uses the `signed` middleware
- [ ] `php artisan route:cache` succeeds with zero errors
- [ ] `php artisan route:list --except-vendor` output is committed to the README as the routing contract

## Enterprise Project Example

In the course's HRMS, the leave module's routing file looks like this (simplified — groups and middleware arrive in Lesson 2):

```php
// routes/web.php (leave module excerpt)
use App\Http\Controllers\Leave\LeaveRequestController;
use App\Http\Controllers\Leave\LeaveApprovalController;
use App\Http\Controllers\Leave\LeaveBalanceController;

Route::get('/leave-requests', [LeaveRequestController::class, 'index'])
    ->name('leave-requests.index');

Route::get('/leave-requests/create', [LeaveRequestController::class, 'create'])
    ->name('leave-requests.create');

Route::post('/leave-requests', [LeaveRequestController::class, 'store'])
    ->name('leave-requests.store');

Route::get('/leave-requests/{leaveRequest}', [LeaveRequestController::class, 'show'])
    ->whereNumber('leaveRequest')
    ->name('leave-requests.show');

// Approvals are mutations → POST, never GET
Route::post('/leave-requests/{leaveRequest}/approve', [LeaveApprovalController::class, 'approve'])
    ->whereNumber('leaveRequest')
    ->name('leave-requests.approve');

Route::post('/leave-requests/{leaveRequest}/reject', [LeaveApprovalController::class, 'reject'])
    ->whereNumber('leaveRequest')
    ->name('leave-requests.reject');

// Balance report defaults to the current year
Route::get('/leave-balances/{year?}', [LeaveBalanceController::class, 'index'])
    ->where('year', '20[0-9]{2}')
    ->name('leave-balances.index');
```

The Vue side (via Ziggy + Inertia) consumes only names, never URIs:

```js
router.post(route('leave-requests.approve', { leaveRequest: props.request.id }));
```

When HR later asked to rename the URL segment to `/time-off`, only the route file changed; every controller, test, mail, and Vue component kept working because they referenced `leave-requests.*` names.

## Interview Questions

1. **What happens if two routes match the same URI and method?**
   The first registered route wins; later ones are unreachable. That is why specific routes (e.g., `/employees/export`) must be declared before parameterized ones (`/employees/{employee}`), or the parameter must be constrained so the literal cannot match.

2. **Difference between a 404 and a 405 from the router?**
   404: no route matches the URI at all. 405 Method Not Allowed: the URI exists for other verbs; Laravel returns the allowed verbs in the `Allow` header.

3. **Why do closures break `route:cache`, and what is the fix?**
   Route caching serializes the route collection to a PHP file; closures are not serializable. The fix is to point every route at a controller class/method (or use `Route::view`/`Route::redirect`, which compile to internal controllers).

4. **How do optional route parameters work?**
   Suffix the parameter with `?` and give the action argument a default value. Without the default, requests missing the segment fail instead of using a fallback value.

5. **What are signed routes and when would you use them?**
   URLs carrying an HMAC signature of the full URL (optionally with expiry). Validated by the `signed` middleware; any tampering or expiry yields 403. Used for email links that must be secure without login: payslip downloads, invitations, unsubscribes.

6. **How does `Route::pattern()` differ from `->where()`?**
   `->where()` constrains one route's parameter; `Route::pattern()` in a service provider applies the constraint to every route parameter with that name application-wide. A route-level `where` can still override it.

7. **Why should mutations never be routed through GET?**
   GET requests are assumed safe/idempotent: they are prefetched, cached, crawled, and — critically — excluded from Laravel's CSRF verification. A GET `/approve` endpoint can be triggered by an `<img>` tag on a hostile page.

8. **How would you find every DELETE endpoint in a large app during a security review?**
   `php artisan route:list --method=DELETE --except-vendor`, optionally `--json` piped to `jq` for scripted audits.

## Laravel Documentation References

- [Routing](https://laravel.com/docs/12.x/routing)
- [Routing — Route Parameters](https://laravel.com/docs/12.x/routing#route-parameters)
- [Routing — Named Routes](https://laravel.com/docs/12.x/routing#named-routes)
- [Routing — Fallback Routes](https://laravel.com/docs/12.x/routing#fallback-routes)
- [Routing — Route Caching](https://laravel.com/docs/12.x/routing#route-caching)
- [URL Generation & Signed URLs](https://laravel.com/docs/12.x/urls)
- [Deployment — Optimization](https://laravel.com/docs/12.x/deployment#optimization)

## Additional Resources

- **Package:** [tighten/ziggy](https://github.com/tighten/ziggy) — exposes named Laravel routes to JavaScript/Vue; essential for Inertia apps
- **Article:** "Route Organization in Large Laravel Apps" — Tighten blog (tighten.com/blog)
- **Book:** *Laravel: Up & Running* (Matt Stauffer, O'Reilly) — Chapter 3 covers routing fundamentals with production nuance
- **Video:** Laracasts — "Laravel Path: Routing" series
- **Reference:** MDN — [HTTP request methods](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods) for verb semantics (safe, idempotent, cacheable)
