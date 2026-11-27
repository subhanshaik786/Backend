# Phase 1 · Lesson 4 — Service Providers & Facades

> **Phase 1 — Laravel Fundamentals** · Estimated time: **4 hours**

## Learning Objectives

- [ ] Explain what service providers are and why all framework/package/app bootstrapping flows through them
- [ ] Use `register()` vs `boot()` correctly and explain the two-phase boot sequence
- [ ] Create deferred providers and know when deferral pays off
- [ ] Decide when an app needs its own provider and structure module providers in an enterprise codebase
- [ ] Explain how a facade call resolves through the container, step by step
- [ ] Use real-time facades and articulate the facades vs DI vs helpers trade-offs
- [ ] Recognize what package providers do (publishing config, migrations, commands)

## Why This Topic Exists

A framework is a pile of independent services — database, cache, queue, mail, auth — plus dozens of third-party packages, plus your own modules. Something has to wire all of that together in a deterministic order before the first request is handled. That "something" is the **service provider system**: every component ships a provider that tells the container what it offers and how to build it. It is the single, uniform extension point — which is why installing a Laravel package is usually just `composer require` and done.

**Facades** exist for the opposite reason: once everything is in the container, you need ergonomic access to it. `Cache::get()` is shorter than injecting a cache repository into a controller that uses it once. The cost is a hidden dependency — so an enterprise team must know exactly what a facade does under the hood to decide where the ergonomics are worth it and where explicit DI is mandatory.

## Theory

### 1. What a service provider is

A class with two lifecycle hooks, called on every boot (web request, Artisan command, queue worker):

```php
namespace App\Providers;

use Illuminate\Support\ServiceProvider;

class PayrollServiceProvider extends ServiceProvider
{
    public function register(): void
    {
        // Phase 1: put recipes into the container. NOTHING else.
        $this->app->singleton(PayrollCalculatorResolver::class, fn ($app) => /* ... */);
    }

    public function boot(): void
    {
        // Phase 2: every provider is registered; safe to USE services.
        Gate::define('run-payroll', fn (User $user) => $user->hasRole('payroll-admin'));

        Event::listen(PayrollCompleted::class, NotifyFinanceTeam::class);
    }
}
```

**The two-phase rule and why it exists:**

```
Boot sequence:
  register() on Provider A ─┐
  register() on Provider B  ├─ ALL registers first
  register() on Provider C ─┘
  boot() on Provider A ─┐
  boot() on Provider B  ├─ then ALL boots
  boot() on Provider C ─┘
```

If Provider A's `register()` *used* a service from Provider C, it would depend on registration order — fragile. So: `register()` only binds; `boot()` may resolve anything, because by then every binding exists. Violating this ("resolving in register") works until a package reorders providers, then breaks mysteriously.

App providers are listed in `bootstrap/providers.php` (Laravel 12):

```php
return [
    App\Providers\AppServiceProvider::class,
    App\Providers\PayrollServiceProvider::class,
    App\Providers\BillingServiceProvider::class,
];
```

Package providers are auto-discovered from each package's `composer.json` (`extra.laravel.providers`) — no manual registration since Laravel 5.5.

### 2. What belongs in boot() — the common cases

```php
public function boot(): void
{
    // Route model binding customization
    Route::bind('invoice', fn (string $number) => Invoice::where('number', $number)->firstOrFail());

    // Model strictness (catch lazy-loading in dev)
    Model::shouldBeStrict(! $this->app->isProduction());

    // Macros
    Collection::macro('toMoney', fn () => $this->map(fn ($cents) => Money::ofMinor($cents, 'USD')));

    // Rate limiters
    RateLimiter::for('api', fn (Request $r) => Limit::perMinute(60)->by($r->user()?->id ?: $r->ip()));

    // View/Inertia shared data, Blade directives, policies, observers, event listeners
    Employee::observe(EmployeeAuditObserver::class);
}
```

### 3. Deferred providers

If a provider only registers bindings (no boot-time side effects), Laravel can skip loading it until one of its services is actually resolved:

```php
use Illuminate\Contracts\Support\DeferrableProvider;

class ExchangeRateServiceProvider extends ServiceProvider implements DeferrableProvider
{
    public function register(): void
    {
        $this->app->singleton(ExchangeRateProvider::class, EcbExchangeRateProvider::class);
    }

    /** Which abstracts trigger loading this provider */
    public function provides(): array
    {
        return [ExchangeRateProvider::class];
    }
}
```

Laravel caches a manifest of deferred providers (`bootstrap/cache/services.php`). When `app(ExchangeRateProvider::class)` is first called, the provider is loaded and registered on demand.

**When deferral pays off:** heavy, rarely used services — a currency service used only by month-end billing shouldn't cost every request its registration. **When it can't be used:** any provider needing `boot()` side effects (routes, listeners, macros) — those must run every boot.

### 4. When to create your own provider

| Signal | Action |
|---|---|
| `AppServiceProvider` exceeds ~50 lines of unrelated wiring | Split by module: `PayrollServiceProvider`, `BillingServiceProvider` |
| A module has interfaces + implementations + config | Dedicated provider is that module's composition root |
| You're building an internal shared package | Package provider with `publishes()` for config/migrations |
| Bindings differ per environment | Provider is the one sanctioned place for that `if` |

Enterprise pattern — one provider per bounded context, each ≤100 lines, listed together in `bootstrap/providers.php`, so "how is Billing wired?" has exactly one answer.

### 5. Package providers

A well-built package provider does four things — recognize them when you read vendor code:

```php
class HrmsAuditServiceProvider extends ServiceProvider
{
    public function register(): void
    {
        // 1. Merge default config so the package works with zero setup
        $this->mergeConfigFrom(__DIR__.'/../config/audit.php', 'audit');

        $this->app->singleton(AuditLogger::class);
    }

    public function boot(): void
    {
        // 2. Publish artifacts the app may customize
        $this->publishes([__DIR__.'/../config/audit.php' => config_path('audit.php')], 'audit-config');

        // 3. Load package resources
        $this->loadMigrationsFrom(__DIR__.'/../database/migrations');
        $this->loadRoutesFrom(__DIR__.'/../routes/audit.php');

        // 4. Register console commands
        if ($this->app->runningInConsole()) {
            $this->commands([PruneAuditLogCommand::class]);
        }
    }
}
```

`php artisan vendor:publish --tag=audit-config` copies the config into the app; `mergeConfigFrom` means unpublished keys still resolve to package defaults.

### 6. How facades work internally

`Cache::get('key')` is not a static call on a cache class. `Cache` is a tiny class with one meaningful method:

```php
class Cache extends Facade
{
    protected static function getFacadeAccessor(): string
    {
        return 'cache';   // the container binding key
    }
}
```

The base `Facade` class implements `__callStatic`, which resolves the accessor from the container and forwards the call:

```
  Cache::get('payroll:2026-07')
        │
        ▼
┌───────────────────────────────┐    static call hits __callStatic()
│ Facade::__callStatic('get',…) │    because no static get() exists
└───────────────┬───────────────┘
                ▼
┌───────────────────────────────┐    getFacadeAccessor() → 'cache'
│ static::getFacadeRoot()       │    app('cache') → CacheManager
│   resolved instance is cached │    (facade instance cache)
└───────────────┬───────────────┘
                ▼
┌───────────────────────────────┐
│ $instance->get('payroll:…')   │    a NORMAL instance method call
│   CacheManager → store()      │    on the container-resolved object
│   → RedisStore::get()         │
└───────────────┬───────────────┘
                ▼
            return value
```

Consequences of this design:

- A facade is **container access with static syntax** — same object DI would give you.
- That's why facades are mockable: `Cache::shouldReceive('get')` swaps the underlying container binding for a Mockery instance (impossible with real static methods).
- `Facade::clearResolvedInstances()` exists because facades cache the resolved root — relevant in Octane and long-running tests.

### 7. Real-time facades

Prefix any of *your own* classes with `Facades\` in the import and Laravel generates a facade for it on the fly:

```php
use Facades\App\Services\Hr\SeniorityCalculator;   // note the Facades\ prefix

$years = SeniorityCalculator::yearsOfService($employee);
// equivalent to: app(SeniorityCalculator::class)->yearsOfService($employee)
```

Useful for expressive one-off calls and easy mocking (`SeniorityCalculator::shouldReceive(...)`), but the dependency is invisible in any signature — keep real-time facades out of your domain layer for the same reason as regular ones.

### 8. Facades vs DI vs helpers — the decision table

| Criterion | Constructor DI | Facade | Helper (`cache()`, `logger()`) |
|---|---|---|---|
| Dependency visible in API | ✅ Yes | ❌ No | ❌ No |
| Mockable in tests | ✅ Plain mocks | ✅ `shouldReceive` | ⚠️ Only via container swap |
| Works outside Laravel | ✅ | ❌ | ❌ |
| Verbosity | Higher | Low | Lowest |
| Static analysis friendliness | ✅ Native | ⚠️ Needs IDE helper/larastan | ⚠️ Same |
| Right place | Domain services, actions, jobs | Controllers, migrations, tests, tinker | Quick reads in HTTP-edge code |

House rule that scales: **facades stop at the application boundary.** Inside `app/Services`, `app/Actions`, `app/Domain` — constructor injection only. Controllers, commands, and tests may use facades freely.

## Real-World Use Cases

- **Module composition roots (ERP)**: `BillingServiceProvider` binds invoice numbering, tax calculators, and PDF rendering for the billing bounded context — new developers read one file to see the module's wiring.
- **Multi-tenant SaaS boot**: a `TenancyServiceProvider` registers the tenant resolver in `register()` and hooks `booted()` callbacks to switch database connections per request in `boot()`.
- **Internal package ecosystem**: a platform team ships `acme/audit`, `acme/sso`, `acme/reporting` as Composer packages; auto-discovered providers mean product teams integrate with zero boilerplate.
- **Gradual vendor migration (CRM)**: during a mail-provider migration, the provider binds the mailer per tenant flag — provider-level wiring makes the rollout invisible to feature code.
- **Test ergonomics**: `Queue::fake()`, `Mail::fake()`, `Storage::fake()` — facade infrastructure is what makes Laravel's testing story exceptional; understanding the container-resolution chain explains why fakes work app-wide.

## Best Practices

| Practice | Why |
|---|---|
| `register()` binds only; `boot()` uses | Order-independence of providers |
| One provider per module/bounded context | Discoverable wiring, small files |
| Defer providers that only bind rarely-used heavy services | Cheaper boot on every request |
| Never query the DB or call HTTP in any provider | Providers run on every boot including `artisan` in CI |
| Facades at the edge, DI in the core | Visible dependencies where logic lives |
| Use `$this->app->runningInConsole()` guards for console-only wiring | Skip needless work on web requests |
| Read vendor providers of packages you adopt | The provider *is* the package's integration contract |
| Keep `AppServiceProvider` nearly empty | It's a lobby, not a warehouse |

## Common Mistakes

**❌ Resolving services inside register()**

```php
public function register(): void
{
    $rate = $this->app->make(ExchangeRateProvider::class)->rate('USD', 'EUR'); // other providers
    $this->app->instance('billing.rate', $rate);                               // may not exist yet
}
```

**✅ Bind lazily; resolve in boot() or later**

```php
public function register(): void
{
    $this->app->singleton('billing.rate', function ($app) {
        return $app->make(ExchangeRateProvider::class)->rate('USD', 'EUR'); // runs on first use
    });
}
```

---

**❌ Heavy work in boot() on every request**

```php
public function boot(): void
{
    $this->plans = Http::get('https://billing.internal/plans')->json(); // HTTP call per boot
}
```

**✅ Lazy singleton + cache**

```php
$this->app->singleton(PlanCatalog::class, fn () =>
    new PlanCatalog(Cache::remember('billing:plans', 3600, fn () => Http::get(...)->json()))
);
```

---

**❌ Facades buried in domain services**

```php
class LeaveAccrualService
{
    public function accrue(Employee $employee): void
    {
        $policy = Cache::get("policy:{$employee->tenant_id}");   // hidden deps,
        Log::info('accruing');                                    // framework-locked domain
        DB::table('leave_balances')->increment(/* ... */);
    }
}
```

**✅ Inject collaborators; domain stays framework-light**

```php
class LeaveAccrualService
{
    public function __construct(
        private PolicyRepository $policies,
        private LeaveBalanceRepository $balances,
        private LoggerInterface $logger,
    ) {}

    public function accrue(Employee $employee): void
    {
        $policy = $this->policies->forTenant($employee->tenant_id);
        $this->balances->accrue($employee, $policy);
        $this->logger->info('leave.accrued', ['employee' => $employee->id]);
    }
}
```

---

**❌ Deferring a provider that has boot() side effects**

```php
class AuditServiceProvider extends ServiceProvider implements DeferrableProvider
{
    public function boot(): void
    {
        Employee::observe(AuditObserver::class); // never runs until someone resolves
    }                                            // a provided service — observers silently missing
}
```

**✅ Keep providers with boot side effects eager; defer pure-binding providers only**

## Performance Considerations

- **Every provider's `register()` runs on every boot** (FPM request, artisan call, queue job pickup). 40 lean providers are fine; one provider doing I/O is not. Budget: microseconds, not milliseconds.
- **Deferred providers** skip both phases until first resolution — measurable when heavy SDK wiring (AWS, GDS, tax engines) is used by a fraction of requests.
- **Facade resolution cost is one container lookup, then cached** in `Facade::$resolvedInstance` — performance is a non-argument in the facades vs DI debate; visibility is the argument.
- **Octane**: providers boot once per worker, not per request. Boot-time work amortizes to ~zero, but anything cached in provider properties persists — same statefulness audit as singletons.
- **`php artisan optimize`** includes the deferred-provider manifest; a stale `bootstrap/cache/services.php` after adding providers causes "binding not found" — clear caches when provider lists change.

## Security Considerations

- **Providers run with full privileges before any auth exists.** Never make trust decisions there based on request data; the request isn't even routed yet.
- **Gate definitions in boot() are your authorization source of truth** — review provider diffs as security-sensitive (a changed `Gate::define('run-payroll', ...)` is an access-control change).
- **`vendor:publish` blindly copies vendor files into your app** — review published config/migrations like any third-party code; they now run with app privileges.
- **Package auto-discovery means `composer require` executes vendor provider code on next boot.** Supply-chain discipline (audit, lock files, private mirror) from Lesson 2 applies doubly here. Opt out per package via `extra.laravel.dont-discover` when vetting.
- **Real-time facades on internal classes** can expose service methods to casual "just call it statically" use in controllers, bypassing invariants a coordinating action would enforce. Keep destructive operations behind explicit, injected APIs.

## Hands-On Exercises

1. **Boot-order proof**: Create two providers, `AlphaProvider` and `OmegaProvider`, each logging entry into `register()` and `boot()`. Reorder them in `bootstrap/providers.php` and confirm from the log that all registers precede all boots regardless of order.
2. **Module provider extraction**: Given an `AppServiceProvider` containing billing bindings, a `Gate::define('manage-invoices')`, an `Invoice::observe()`, and a rate limiter — extract everything billing-related into `BillingServiceProvider`. All existing feature tests must stay green.
3. **Deferred provider with proof**: Build `ReportingServiceProvider` (deferred) binding a `WarehouseClient` whose constructor logs "warehouse client constructed". Show the log line is absent for a normal page load and present the first time a report endpoint resolves the client.
4. **Facade autopsy**: Without running the app, write the resolution chain for `Queue::push(new GeneratePayslipsJob)` — facade class, accessor string, container binding, manager class, driver class. Then verify with `dd(get_class(Queue::getFacadeRoot()))`.
5. **Real-time facade + mock**: Use `Facades\App\Services\Hr\SeniorityCalculator` in a controller, then write a feature test using `SeniorityCalculator::shouldReceive('yearsOfService')->andReturn(7)`. Afterwards refactor the controller to constructor injection and rewrite the test with `$this->mock()` — compare both diffs and note which you would enforce in review.

## Mini Project

**Build: an internal `acme/activity-log` package wired entirely through a provider**

Requirements checklist:

- [ ] Package skeleton under `packages/acme/activity-log` with its own `composer.json` (PSR-4: `Acme\ActivityLog\`), path-repository linked into the app
- [ ] `ActivityLogServiceProvider`: merges default config, publishes config with a tag, loads package migrations (`activity_logs` table)
- [ ] `register()` binds `ActivityLogger` contract to a `DatabaseActivityLogger` (singleton)
- [ ] `boot()` registers an `activity-log:prune {--days=90}` console command (console-only guard)
- [ ] An `ActivityLog` facade with accessor pointing at the contract binding
- [ ] Auto-discovery via `extra.laravel.providers` in the package composer.json — no manual provider registration in the app
- [ ] App-side usage: an observer on `LeaveRequest` records status changes through the facade
- [ ] Tests: provider registers binding, publish works, prune command deletes old rows only

## Enterprise Project Example

**HRMS: the Payroll module's composition root and its facade boundary.**

```sql
payroll_engines  (id, tenant_id, country_code, engine, activated_at)  -- audit of wiring
employees        (id, tenant_id, country_code, ...)
payroll_results  (id, employee_id, period, net_cents, calculator, ...)
```

```php
// app/Providers/PayrollServiceProvider.php — the ONLY place payroll wiring exists
class PayrollServiceProvider extends ServiceProvider
{
    public function register(): void
    {
        $this->app->singleton(PayrollCalculatorResolver::class, fn ($app) => new PayrollCalculatorResolver([
            $app->make(UsPayrollCalculator::class),
            $app->make(DePayrollCalculator::class),
            $app->make(InPayrollCalculator::class),
        ]));

        $this->app->bind(PayslipStorage::class, fn ($app) => $app->isProduction()
            ? $app->make(S3PayslipStorage::class)
            : $app->make(LocalPayslipStorage::class));
    }

    public function boot(): void
    {
        Gate::define('run-payroll', fn (User $u) => $u->hasPermissionTo('payroll.run'));

        RateLimiter::for('payroll-exports', fn (Request $r) => Limit::perMinute(5)->by($r->user()->id));

        Event::listen(PayrollCompleted::class, [NotifyFinanceTeam::class, LockPayrollPeriod::class]);

        if ($this->app->runningInConsole()) {
            $this->commands([RunPayroll::class, ReconcilePayroll::class]);
        }
    }
}
```

Facade boundary in practice: the Inertia controller uses `Gate::authorize('run-payroll')` and `Bus::dispatch(...)` (edge — facades fine); `PayrollRunner` and every calculator receive all collaborators by constructor (core — DI only). A reviewer can enforce the rule mechanically: no `use Illuminate\Support\Facades\*` under `app/Services` or `app/Actions`.

## Interview Questions

1. **register() vs boot() — what goes where and why?**
   `register()`: container bindings only. `boot()`: anything that *uses* services (gates, listeners, macros, routes, observers). All registers run before any boot, so boot code can safely resolve services from any provider without ordering concerns.

2. **What is a deferred provider and its constraint?**
   A provider implementing `DeferrableProvider` with a `provides()` list; it is not loaded until one of its abstracts is resolved, cutting boot cost. Constraint: it cannot rely on `boot()` side effects running on every request — pure binding providers only.

3. **Explain, step by step, what happens on `Cache::get('x')`.**
   No static `get` exists → `__callStatic` on the base Facade → `getFacadeAccessor()` returns `'cache'` → container resolves `app('cache')` (CacheManager, instance cached on the facade) → the call is forwarded as a normal instance method → manager delegates to the configured store driver.

4. **Why are facades mockable when true static methods are not?**
   Because the static call is a pass-through to a container-resolved instance. `Cache::shouldReceive()` swaps that underlying instance for a Mockery mock; the static surface never held logic.

5. **What are real-time facades?**
   Import any class prefixed with `Facades\` and Laravel generates a facade proxy on the fly — static ergonomics plus mockability for your own services, at the cost of hiding the dependency from signatures.

6. **How does a Composer package hook into Laravel without you registering anything?**
   Auto-discovery: the package's `composer.json` lists providers under `extra.laravel.providers`; Laravel reads the composer manifest and registers them at boot. Opt out with `dont-discover`.

7. **Your team debates "facades everywhere" vs "DI everywhere". Your ruling?**
   Neither. Facades at the application edge (controllers, commands, tests) where brevity wins and coupling to Laravel is already total; constructor DI inside domain services/actions where dependency visibility, portability, and static analysis matter. Encode it as an architectural test (no facade imports under `app/Services`).

8. **A model observer registered in a provider "sometimes" doesn't fire. First hypothesis?**
   The provider is deferred (or conditionally registered), so `boot()` — where the observer is attached — didn't run for that code path (e.g., a queue worker resolving nothing from the provider). Observers and listeners belong in eager providers.

## Laravel Documentation References

- https://laravel.com/docs/12.x/providers
- https://laravel.com/docs/12.x/facades
- https://laravel.com/docs/12.x/container
- https://laravel.com/docs/12.x/packages
- https://laravel.com/docs/12.x/mocking#mocking-facades

## Additional Resources

- Framework source: `Illuminate\Support\Facades\Facade` (~350 readable lines — the whole mechanism) and `Illuminate\Foundation\ProviderRepository`
- *Laravel: Up & Running* (Matt Stauffer) — providers and facades chapters
- Laracasts: "Laravel Core Concepts" — service provider and facade episodes
- Article: Taylor Otwell — "Facades vs. Dependency Injection" (the original trade-off framing)
- Package examples to study: `spatie/laravel-permission` and `laravel/sanctum` service providers (model package integration)
- Tool: `barryvdh/laravel-ide-helper` — generates facade docblocks so IDEs and static analysis understand facade calls
