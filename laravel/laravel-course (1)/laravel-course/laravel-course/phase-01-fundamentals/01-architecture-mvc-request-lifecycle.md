    # Phase 1 · Lesson 1 — Laravel Architecture, MVC & the Request Lifecycle

> **Phase 1 — Laravel Fundamentals** · Estimated time: **4 hours**

## Learning Objectives

- [ ] Explain how Laravel structures an application using MVC and where MVC ends and Laravel's service-oriented architecture begins
- [ ] Trace a full HTTP request from `public/index.php` to the returned response, naming every stage
- [ ] Describe the role of the HTTP kernel, service providers, router, and middleware pipeline
- [ ] Navigate every top-level directory of a Laravel 12 project and know what belongs in each for an enterprise app
- [ ] Decide where enterprise concerns (services, actions, DTOs, policies) live relative to the default skeleton
- [ ] Read `bootstrap/app.php` in Laravel 12 and understand what it configures

## Why This Topic Exists

Every framework must answer one question: *when an HTTP request arrives, what code runs, in what order, and who decides?* Without a framework you would hand-write routing, input parsing, security filtering, and response building for every endpoint — and every developer on the team would do it differently.

Laravel solves this by imposing a **single, predictable pipeline** for every request and a **conventional directory layout** so that any Laravel developer can open any Laravel project and know where controllers, models, config, and jobs live. In enterprise systems (an HRMS with 400 tables, a multi-tenant CRM), this predictability is the difference between onboarding a developer in days versus months.

MVC is the surface-level pattern (separate data, presentation, and coordination), but Laravel's real architecture is a **service container + provider bootstrapping + middleware pipeline**. Understanding the lifecycle is what lets you answer production questions like "why does my tenant resolver run before my auth check?" or "why is this config value stale after deploy?"

## Theory

### 1. MVC in Laravel — and its limits

MVC splits responsibilities:

| Layer | Laravel artifact | Responsibility |
|---|---|---|
| Model | `app/Models/*` (Eloquent) | Data, persistence, relationships, domain state |
| View | `resources/views` Blade, or **Inertia + Vue pages** in our stack | Presentation only |
| Controller | `app/Http/Controllers/*` | Translate HTTP → domain calls → HTTP response |

With Inertia.js the "View" is a Vue 3 page component; the controller returns `Inertia::render('Employees/Index', [...])` instead of a Blade view. The MVC contract is unchanged — controllers still must not contain business logic.

```php
// app/Http/Controllers/EmployeeController.php
namespace App\Http\Controllers;

use App\Http\Requests\StoreEmployeeRequest;
use App\Services\Hr\EmployeeOnboardingService;
use Inertia\Inertia;
use Inertia\Response;

class EmployeeController extends Controller
{
    public function __construct(
        private readonly EmployeeOnboardingService $onboarding,
    ) {}

    public function store(StoreEmployeeRequest $request): \Illuminate\Http\RedirectResponse
    {
        $employee = $this->onboarding->onboard($request->validated());

        return to_route('employees.show', $employee)
            ->with('success', "Employee {$employee->full_name} onboarded.");
    }

    public function show(\App\Models\Employee $employee): Response
    {
        return Inertia::render('Employees/Show', [
            'employee' => $employee->load('department', 'manager'),
        ]);
    }
}
```

**The limit of MVC:** in an ERP, "approve a leave request" touches balances, notifications, audit logs, and payroll. That logic belongs in neither model nor controller — it belongs in a **service or action class** (`app/Services`, `app/Actions`). MVC handles the HTTP edge; your domain layer handles the business. Treat MVC as the *delivery mechanism*, not the whole architecture.

### 2. The full request lifecycle

```
 Browser
    │  GET /employees/42
    ▼
┌───────────────────────────────────────────────────────────────┐
│ public/index.php          (the ONLY public entry point)       │
│   1. require vendor/autoload.php   → Composer autoloader      │
│   2. require bootstrap/app.php     → Application instance     │
│   3. $app->handleRequest(Request::capture())                  │
└──────────────────────────────┬────────────────────────────────┘
                               ▼
┌───────────────────────────────────────────────────────────────┐
│ HTTP Kernel (Illuminate\Foundation\Http\Kernel)               │
│   • Runs bootstrappers:                                       │
│       LoadEnvironmentVariables → LoadConfiguration →          │
│       HandleExceptions → RegisterFacades →                    │
│       RegisterProviders → BootProviders                       │
└──────────────────────────────┬────────────────────────────────┘
                               ▼
┌───────────────────────────────────────────────────────────────┐
│ Service Providers                                             │
│   • register() on ALL providers  (bind things to container)   │
│   • boot() on ALL providers      (use bound things)           │
│   • Framework + package + app providers                       │
└──────────────────────────────┬────────────────────────────────┘
                               ▼
┌───────────────────────────────────────────────────────────────┐
│ Global Middleware  (every request)                            │
│   TrimStrings, ValidatePostSize, TrustProxies,                │
│   PreventRequestsDuringMaintenance, HandleCors ...            │
└──────────────────────────────┬────────────────────────────────┘
                               ▼
┌───────────────────────────────────────────────────────────────┐
│ Router  (routes/web.php, routes/api.php)                      │
│   • Matches URI + verb → route                                │
│   • Resolves route-model bindings (Employee #42)              │
└──────────────────────────────┬────────────────────────────────┘
                               ▼
┌───────────────────────────────────────────────────────────────┐
│ Route Middleware Stack  (onion model)                         │
│   web group: sessions, CSRF, cookies                          │
│   custom:    auth → verified → tenant.resolve → can:view      │
└──────────────────────────────┬────────────────────────────────┘
                               ▼
┌───────────────────────────────────────────────────────────────┐
│ Controller action                                             │
│   • Dependencies injected from container                      │
│   • FormRequest validated before method body runs             │
│   • Delegates to services / actions                           │
└──────────────────────────────┬────────────────────────────────┘
                               ▼
┌───────────────────────────────────────────────────────────────┐
│ Response                                                      │
│   • Return value normalized to Response object                │
│   • Travels BACK OUT through middleware (after-logic)         │
│   • Kernel sends response → terminate() on middleware         │
└──────────────────────────────┬────────────────────────────────┘
                               ▼
                            Browser
```

Key details worth internalizing:

- **`public/index.php` is the only file the web server exposes.** Everything else sits above the web root. If your deploy points the vhost at the project root instead of `public/`, you have a security incident (`.env` becomes downloadable).
- **Middleware is an onion.** Each middleware wraps the next; code before `$next($request)` runs on the way *in*, code after runs on the way *out*. `terminate()` runs after the response is sent — ideal for slow audit logging.
- **Route model binding** happens in middleware (`SubstituteBindings`), which is why a 404 for a missing `Employee` fires before your controller runs.
- **Laravel 12's `bootstrap/app.php`** replaces the old `app/Http/Kernel.php`. Middleware, routing, and exception handling are configured fluently:

```php
// bootstrap/app.php
use Illuminate\Foundation\Application;
use Illuminate\Foundation\Configuration\Exceptions;
use Illuminate\Foundation\Configuration\Middleware;

return Application::configure(basePath: dirname(__DIR__))
    ->withRouting(
        web: __DIR__.'/../routes/web.php',
        api: __DIR__.'/../routes/api.php',
        commands: __DIR__.'/../routes/console.php',
        health: '/up',
    )
    ->withMiddleware(function (Middleware $middleware) {
        $middleware->web(append: [
            \App\Http\Middleware\HandleInertiaRequests::class,
            \App\Http\Middleware\ResolveTenant::class,
        ]);
        $middleware->alias([
            'tenant' => \App\Http\Middleware\EnsureTenantIsActive::class,
        ]);
    })
    ->withExceptions(function (Exceptions $exceptions) {
        $exceptions->report(function (\App\Exceptions\PayrollLockedException $e) {
            // custom reporting
        });
    })->create();
```

### 3. Directory structure walkthrough (enterprise lens)

```
project/
├── app/                  ← your application code (PSR-4: App\)
│   ├── Console/          ← custom Artisan commands (e.g. payroll:run)
│   ├── Exceptions/       ← domain exceptions (LeaveBalanceExceededException)
│   ├── Http/
│   │   ├── Controllers/  ← thin HTTP translators, grouped by module
│   │   ├── Middleware/   ← tenant resolution, locale, audit context
│   │   ├── Requests/     ← FormRequests: validation + authorization
│   │   └── Resources/    ← API resources (JSON shaping)
│   ├── Jobs/             ← queued work (GeneratePayslipsJob)
│   ├── Models/           ← Eloquent models only — no HTTP awareness
│   ├── Policies/         ← authorization per model
│   ├── Providers/        ← app service providers
│   ├── Events/ Listeners/ Notifications/ Observers/ Rules/
│   └── (added by you in enterprise apps)
│       ├── Actions/      ← single-purpose invokable ops (ApproveLeaveRequest)
│       ├── Services/     ← multi-step domain orchestration
│       ├── DTOs/ (or Data/) ← typed data transfer objects
│       └── Enums/        ← PHP 8.1+ backed enums (LeaveStatus, InvoiceState)
├── bootstrap/
│   ├── app.php           ← application configuration (L12: middleware, routing, exceptions)
│   ├── providers.php     ← list of app providers
│   └── cache/            ← framework caches (config.php, routes-v7.php) — never edit
├── config/               ← ALL config; only place env() may be called
├── database/
│   ├── factories/        ← model factories for tests/seeding
│   ├── migrations/       ← schema history — never edit a shipped migration
│   └── seeders/          ← reference data (roles, leave types, tax slabs)
├── public/               ← web root: index.php + built assets ONLY
├── resources/
│   ├── js/               ← Vue 3 pages/components (Inertia), app.ts
│   ├── css/              ← Tailwind entry
│   └── views/            ← app.blade.php root template (Inertia), mail views
├── routes/
│   ├── web.php           ← Inertia/session routes
│   ├── api.php           ← stateless token routes
│   └── console.php       ← closure commands + schedules
├── storage/
│   ├── app/              ← generated files (payslip PDFs — use private disk)
│   ├── framework/        ← sessions, compiled views, cache — never commit
│   └── logs/             ← laravel.log
├── tests/
│   ├── Feature/          ← HTTP-level tests (most of your suite)
│   └── Unit/             ← isolated class tests
├── vendor/               ← Composer-managed — never edit, never commit
├── artisan               ← CLI entry point
├── composer.json         ← PHP deps + autoload map
└── vite.config.js        ← asset build (Vue plugin, code splitting)
```

Enterprise conventions that keep large apps sane:

- **Group by module inside layers** once you pass ~30 controllers: `App\Http\Controllers\Hr\`, `App\Services\Payroll\`, `App\Models\Billing\`.
- **`storage/app` is not a document store.** Generated payslips and contracts go to S3-compatible disks with private visibility; `storage/` is for transient artifacts.
- **`bootstrap/cache` explains "stale config" bugs**: if `config:cache` ran, `.env` changes are ignored until you re-cache.

### 4. Where requests can short-circuit

A request can end early at several points — knowing them speeds up debugging:

1. **Maintenance mode** middleware → 503 before routing.
2. **CORS preflight** answered by `HandleCors` before your routes.
3. **Route not matched** → 404 from the router.
4. **Model binding fails** → 404 before controller.
5. **FormRequest fails validation** → 422 (API) or redirect-with-errors (web) before the controller body.
6. **Policy/middleware denies** → 403.

If your log shows no controller entry, the request died in one of these stages.

## Real-World Use Cases

- **Multi-tenant SaaS HRMS**: a `ResolveTenant` middleware inspects the subdomain (`acme.hrms.app`), loads the `Tenant` model, and switches the database connection — all *before* the controller runs. Lifecycle knowledge tells you it must be registered after sessions (if tenant lives in session) but before auth (if users are per-tenant).
- **ERP audit trail**: a `terminate()`-phase middleware writes "user X viewed invoice Y" audit rows *after* the response is sent, so auditing never slows the user.
- **CRM API + web app in one codebase**: `routes/api.php` (stateless, token auth, no CSRF) serves mobile clients while `routes/web.php` (session, CSRF, Inertia) serves the SPA — same controllers optionally shared, different middleware groups.
- **Zero-downtime deploys**: understanding `bootstrap/cache` explains the deploy script order: `composer install` → `php artisan config:cache` → `php artisan route:cache` → reload PHP-FPM.

## Best Practices

| Practice | Why it matters in enterprise apps |
|---|---|
| Keep controllers under ~100 lines; delegate to services/actions | Business logic becomes testable without HTTP and reusable from jobs/commands |
| One FormRequest per state-changing endpoint | Validation + authorization co-located, controllers stay clean |
| Namespace by module (`Hr`, `Payroll`, `Billing`) early | Prevents 200-file flat directories at scale |
| Never put logic in routes files | Route files are a map, not a program; closures also break `route:cache` |
| Point the web server at `public/` only | Anything else exposes `.env`, `storage/`, source code |
| Treat middleware order as architecture | Tenant → auth → authorization ordering bugs are subtle and severe |
| Use the `/up` health route | Load balancers need a cheap liveness check that skips heavy middleware |
| Add `Actions/`, `Services/`, `DTOs/` deliberately, documented in an ADR | Everyone must agree where business logic lives |

## Common Mistakes

**❌ Business logic in the controller**

```php
public function store(Request $request)
{
    $employee = Employee::create($request->all());
    $employee->leaveBalances()->create(['type' => 'annual', 'days' => 20]);
    Mail::to($employee->email)->send(new WelcomeMail($employee));
    Slack::notify("New hire: {$employee->name}");
    // ...40 more lines
}
```

**✅ Controller delegates to a service**

```php
public function store(StoreEmployeeRequest $request, EmployeeOnboardingService $onboarding)
{
    $employee = $onboarding->onboard(EmployeeData::from($request->validated()));

    return to_route('employees.show', $employee);
}
```

---

**❌ Mass assignment straight from the request**

```php
Employee::create($request->all()); // 'salary' or 'is_admin' can be injected
```

**✅ Only validated, whitelisted data**

```php
Employee::create($request->validated()); // FormRequest defines exactly what's allowed
```

---

**❌ Querying in the Blade/Vue layer or route closure**

```php
Route::get('/dashboard', function () {
    return Inertia::render('Dashboard', ['invoices' => Invoice::all()]); // untestable, uncached routes
});
```

**✅ Named controller + scoped query**

```php
Route::get('/dashboard', [DashboardController::class, 'index'])->name('dashboard');
```

---

**❌ Editing `bootstrap/cache/config.php` or files in `vendor/` to "fix" behavior**

**✅ Change `config/*.php` or publish/override via a service provider, then re-run `config:cache`**

## Performance Considerations

- **Bootstrap cost is paid on every request** under PHP-FPM: providers registered, config loaded. Keep provider `register()`/`boot()` light — no DB queries, no HTTP calls. Heavy providers slow *every* endpoint.
- **`php artisan config:cache` + `route:cache`** collapse dozens of file reads into one `require` of an opcache-warm array. Mandatory in production; measure ~1–5 ms saved per request.
- **OPcache** makes the lifecycle cheap by caching compiled PHP. Ensure `opcache.validate_timestamps=0` in prod with a deploy-time reset.
- **Octane** (Swoole/FrankenPHP) boots the framework *once* and serves many requests — the lifecycle diagram changes: providers boot once, so any static/singleton state leaks across requests. Design services stateless from day one and Octane adoption becomes trivial.
- **Middleware count matters**: each global middleware runs on every request including assets that fall through to Laravel. Keep the global stack minimal; put costly middleware (tenant DB switch) only on groups that need it.

## Security Considerations

- **Web root = `public/` only.** Verify with `curl https://app.example.com/.env` — must 404 at the web-server level.
- **Middleware ordering is a security control**: CSRF (`VerifyCsrfToken`) must wrap all session-authenticated POSTs; `auth` must precede any authorization middleware; tenant scoping must precede any data access.
- **Never trust route parameters**: model binding fetches by ID, but *authorization* (does this user's tenant own Employee 42?) is a separate step — policy or global scope. Missing this is the classic IDOR bug in multi-tenant apps.
- **Debug mode leaks the lifecycle**: `APP_DEBUG=true` in production exposes env vars, stack traces, and query bindings on error pages. Deploy checklists must assert `APP_DEBUG=false`.
- **`storage/` and `bootstrap/cache` must be writable by PHP but not web-accessible** — cached config contains decrypted secrets.

## Hands-On Exercises

1. **Trace the boot**: Add `logger('provider booted: '.static::class)` temporarily to `AppServiceProvider::boot()`, hit a page, and read `storage/logs/laravel.log`. Then run `php artisan about` and identify which providers are deferred.
2. **Middleware onion**: Write a `RequestTimer` middleware that records `microtime(true)` before `$next($request)`, adds an `X-Duration-Ms` header after, and logs in `terminate()`. Register it globally via `bootstrap/app.php` and verify the header with browser dev tools.
3. **Lifecycle short-circuits**: Create routes that demonstrate each early exit: a 404 (unmatched), a 404 (failed `Employee` binding), a 422 (FormRequest), and a 403 (denying middleware). Write a feature test asserting each status code.
4. **Enterprise restructure**: Take a controller with inline logic (write one that creates a `LeaveRequest`, decrements a balance, and sends a notification) and refactor it into `App\Actions\Leave\SubmitLeaveRequest` with the controller reduced to ≤10 lines. Keep tests green.
5. **Deploy simulation**: Run `php artisan config:cache`, change a value in `.env`, and observe that `config('app.name')` doesn't change. Explain why in a comment, then fix with `config:clear`. Script the correct production cache sequence in a `deploy.sh`.

## Mini Project

**Build: "Request X-Ray" — a lifecycle inspector for your app**

Requirements checklist:

- [ ] `TraceRequest` middleware assigns a UUID to each request and shares it via `Log::withContext()`
- [ ] Middleware records total duration and peak memory; adds `X-Trace-Id` and `X-Duration-Ms` response headers
- [ ] A `terminate()` hook persists a `request_traces` row (route name, user id, tenant id, duration, status) via a queued job
- [ ] An Inertia page `Admin/Traces/Index.vue` lists the 100 slowest traces with route + duration
- [ ] Route closures are forbidden: `php artisan route:cache` must succeed (add to CI)
- [ ] Feature tests: header present, trace row created, page renders for admin only (403 otherwise)

## Enterprise Project Example

**HRMS module: leave request submission through the lifecycle.**

Schema sketch:

```sql
employees      (id, tenant_id, department_id, name, email, joined_on, ...)
departments    (id, tenant_id, name, manager_id)
leave_requests (id, tenant_id, employee_id, type, starts_on, ends_on,
                days, status, approved_by, decided_at)
```

Flow mapped to lifecycle stages:

```
POST /leave-requests
  → global middleware (trim, CORS)
  → web group (session, CSRF)
  → ResolveTenant middleware        // subdomain → Tenant, sets connection + context
  → auth, EnsureEmployeeProfile     // must be an active employee
  → StoreLeaveRequestRequest        // dates valid, no overlap, balance rule object
  → LeaveRequestController::store   // 6 lines
      → SubmitLeaveRequest action   // App\Actions\Leave — transaction:
            create request, hold balance, fire LeaveRequestSubmitted event
  → listeners (queued): notify manager, write audit log
  → redirect → Inertia page reload with flash
```

```php
// app/Actions/Leave/SubmitLeaveRequest.php
final class SubmitLeaveRequest
{
    public function __invoke(Employee $employee, LeaveRequestData $data): LeaveRequest
    {
        return DB::transaction(function () use ($employee, $data) {
            $request = $employee->leaveRequests()->create([
                'type' => $data->type,
                'starts_on' => $data->startsOn,
                'ends_on' => $data->endsOn,
                'days' => $data->days,
                'status' => LeaveStatus::Pending,
            ]);

            $employee->balanceFor($data->type)->hold($data->days);

            event(new LeaveRequestSubmitted($request));

            return $request;
        });
    }
}
```

Every architectural choice above (thin controller, action class, tenant middleware first, queued listeners) is a direct application of lifecycle knowledge.

## Interview Questions

1. **Walk me through what happens when a Laravel app receives a request.**
   `public/index.php` loads the Composer autoloader and `bootstrap/app.php`, producing the Application (container). The HTTP kernel runs bootstrappers (env, config, exceptions, facades, providers — register then boot), pipes the request through global middleware, the router matches a route, route middleware runs as an onion, the controller executes and returns a value normalized to a Response, which travels back out through middleware; `terminate()` hooks run after the response is sent.

2. **Where does MVC fall short in large Laravel apps, and what do you add?**
   Cross-cutting business processes (approve leave → balances, notifications, audit) fit neither model nor controller. Add a domain layer: action/service classes, DTOs, events. Controllers stay HTTP translators; models stay persistence/domain state.

3. **What is the difference between global middleware, middleware groups, and route middleware?**
   Global runs on every request; groups (`web`, `api`) bundle middleware applied per routes file; route/aliased middleware is attached to specific routes. In Laravel 12 all three are configured in `bootstrap/app.php` via `withMiddleware`.

4. **Why must the web server document root be `public/`?**
   It is the only directory meant to be web-accessible. Pointing at project root exposes `.env`, `storage/`, `composer.json`, and source — direct credential leakage.

5. **What does `terminate()` on middleware give you?**
   Code that runs after the response is flushed to the client (under FPM with `fastcgi_finish_request`). Ideal for audit logs, metrics, and other slow after-work that shouldn't add latency.

6. **You changed `.env` on production but behavior didn't change. Why?**
   `config:cache` was active; cached config in `bootstrap/cache/config.php` is used and `env()` returns null outside config files. Re-run `php artisan config:cache` after changes, and only ever call `env()` inside `config/*.php`.

7. **Where does route model binding happen and what's its security implication?**
   In the `SubstituteBindings` route middleware, before the controller. It only fetches by key — it does not authorize. In multi-tenant apps you must add scoping (global scope, scoped bindings, or policy) or you have IDOR across tenants.

8. **How does Octane change the lifecycle, and what coding rule follows?**
   The framework boots once and stays in memory; providers don't re-register per request. Any state stored in singletons/static properties leaks across requests (and users). Rule: keep services stateless, inject per-request data explicitly.

## Laravel Documentation References

- https://laravel.com/docs/12.x/lifecycle
- https://laravel.com/docs/12.x/structure
- https://laravel.com/docs/12.x/routing
- https://laravel.com/docs/12.x/middleware
- https://laravel.com/docs/12.x/controllers
- https://laravel.com/docs/12.x/providers
- https://laravel.com/docs/12.x/octane

## Additional Resources

- *Laravel: Up & Running* (Matt Stauffer) — chapters on structure and lifecycle
- *Laravel Beyond CRUD* (Spatie / Brent Roose) — module- and domain-oriented structure for large apps
- Laracasts: "Laravel from Scratch" + "How Laravel Works" (source-diving series)
- Inertia.js official docs (https://inertiajs.com) — the view layer for this course's stack
- Package: `spatie/laravel-ray` — inspect the request pipeline during development
- Article: Laravel News — "Laravel 12 bootstrap/app.php configuration" changes overview
