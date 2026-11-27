# Phase 1 · Lesson 3 — The Service Container & Dependency Injection

> **Phase 1 — Laravel Fundamentals** · Estimated time: **5 hours**

## Learning Objectives

- [ ] Explain what the service container is and why inversion of control matters in large codebases
- [ ] Use `bind`, `singleton`, `scoped`, and `instance` correctly and know the lifetime of each
- [ ] Bind interfaces to implementations and switch implementations per environment or context
- [ ] Apply contextual binding to give different consumers different dependencies
- [ ] Explain automatic resolution via reflection and where it stops working (primitives, interfaces)
- [ ] Use constructor vs method injection appropriately, and articulate when DI beats facades
- [ ] Swap container bindings in tests to isolate the unit under test

## Why This Topic Exists

Enterprise code changes constantly: today payroll tax is calculated with in-house rules, next quarter Germany requires a certified external engine; today notifications go through one SMS vendor, tomorrow procurement switches vendors. If classes construct their own dependencies (`new SmsClient(...)` scattered through the code), every such change is a shotgun refactor and nothing can be tested in isolation.

The service container solves this by **inverting control**: classes *declare* what they need (preferably as interfaces), and one central registry decides *which concrete object* satisfies each need and *how long it lives*. Swapping a payroll engine becomes a one-line binding change. Testing becomes trivial because the container can hand out fakes. Every major Laravel feature — middleware resolution, controller injection, queued job hydration, facades — is built on this container, so understanding it is understanding Laravel.

## Theory

### 1. What the container is

The container (`Illuminate\Container\Container`, exposed as `app()`) is a registry mapping **abstract names** (class/interface strings) to **recipes** (closures or class names) for building objects.

```php
$container->bind(TaxService::class, fn () => new TaxService(config('billing.tax_rate')));

$tax = $container->make(TaxService::class); // or app(TaxService::class), resolve(...)
```

```
 "I need X"                       CONTAINER                      object graph
──────────────►  ┌────────────────────────────────────────┐ ───────────────►
 Controller,     │ bindings:  Abstract → recipe            │  new PayrollRunner(
 Job, Command,   │ singletons: Abstract → cached instance  │    new DbEmployeeRepo(...),
 Middleware      │ contextual: (Consumer, Abstract) → impl │    new UsPayrollCalculator(...)
                 │ + reflection for anything unbound       │  )
                 └────────────────────────────────────────┘
```

### 2. Binding types and lifetimes

```php
// app/Providers/AppServiceProvider.php — register()

// bind: NEW instance every resolution (transient)
$this->app->bind(InvoiceNumberGenerator::class, function ($app) {
    return new InvoiceNumberGenerator($app->make(SequenceRepository::class));
});

// singleton: ONE instance for the process lifetime
$this->app->singleton(FeatureFlagClient::class, function () {
    return new FeatureFlagClient(config('services.flags.key'));
});

// scoped: ONE instance per REQUEST/JOB lifecycle — resets between them.
// Identical to singleton under PHP-FPM; critically different under Octane/queues.
$this->app->scoped(CurrentTenant::class, function () {
    return CurrentTenant::fromRequest(request());
});

// instance: register an already-built object
$this->app->instance(Clock::class, new SystemClock());
```

| Method | Lifetime | Typical use |
|---|---|---|
| `bind` | New object each `make()` | Stateless services, cheap objects |
| `singleton` | Process-wide | Expensive clients (HTTP SDKs), config-derived services |
| `scoped` | Per request / per queued job | Anything holding request state: current tenant, current user context, per-request cache |
| `instance` | Process-wide (pre-built) | Tests (`instance` a mock), values computed during boot |

**The Octane/queue rule:** if a service holds *per-request state* (tenant, user, locale), it must be `scoped`, not `singleton`. A `singleton` CurrentTenant under Octane leaks tenant A's context into tenant B's request — a catastrophic multi-tenant bug.

### 3. Automatic resolution (zero-config DI)

Anything with resolvable constructor parameters needs **no binding at all**. The container reflects on the constructor and recursively builds the graph:

```php
class LeaveApprovalService
{
    public function __construct(
        private LeaveBalanceRepository $balances,   // concrete → auto-resolved
        private NotificationDispatcher $notifier,   // concrete → auto-resolved
    ) {}
}

app(LeaveApprovalService::class); // works with zero configuration
```

Reflection stops working when a parameter is:

- **An interface** — the container can't guess the implementation → explicit binding required.
- **A primitive** (`string $apiKey`, `int $timeout`) with no default → contextual binding or a closure binding must supply it.

```php
// Supplying a primitive via contextual binding
$this->app->when(HolidayApiClient::class)
    ->needs('$apiKey')
    ->give(fn () => config('services.holiday_api.key'));
```

### 4. Interface-to-implementation binding

The core enterprise pattern — depend on contracts, bind concretes:

```php
// app/Contracts/PayslipStorage.php
interface PayslipStorage
{
    public function store(Payslip $payslip, string $pdfContents): string; // returns path
    public function url(Payslip $payslip): string;
}

// Implementations: S3PayslipStorage, LocalPayslipStorage

// AppServiceProvider::register()
$this->app->bind(
    \App\Contracts\PayslipStorage::class,
    $this->app->environment('production')
        ? \App\Storage\S3PayslipStorage::class
        : \App\Storage\LocalPayslipStorage::class,
);
```

Consumers only ever see the interface:

```php
class GeneratePayslipsJob implements ShouldQueue
{
    public function handle(PayslipStorage $storage, PayslipRenderer $renderer): void
    {
        // which storage? The job neither knows nor cares.
    }
}
```

### 5. Contextual binding

Different consumers can receive different implementations of the same abstract:

```php
use Illuminate\Contracts\Filesystem\Filesystem;
use Illuminate\Support\Facades\Storage;

// Payslips go to the private HR disk; marketing exports to the public disk
$this->app->when(GeneratePayslipsJob::class)
    ->needs(Filesystem::class)
    ->give(fn () => Storage::disk('hr-private'));

$this->app->when(ExportCampaignReport::class)
    ->needs(Filesystem::class)
    ->give(fn () => Storage::disk('exports'));
```

Laravel 12 also supports contextual **attributes** for common cases — the dependency states its own context at the injection site:

```php
use Illuminate\Container\Attributes\Storage;
use Illuminate\Container\Attributes\Config;

class GeneratePayslipsJob implements ShouldQueue
{
    public function __construct(
        #[Storage('hr-private')] private Filesystem $disk,
        #[Config('hrms.payroll.currency')] private string $currency,
    ) {}
}
```

### 6. Enterprise example: payroll calculator per country

The canonical use case — one contract, one implementation per jurisdiction, selected at runtime:

```php
// app/Contracts/PayrollCalculatorInterface.php
interface PayrollCalculatorInterface
{
    public function calculate(Employee $employee, PayrollPeriod $period): PayrollResult;
    public function supports(string $countryCode): bool;
}

// app/Services/Payroll/Calculators/UsPayrollCalculator.php   (FICA, federal/state tax)
// app/Services/Payroll/Calculators/DePayrollCalculator.php   (Lohnsteuer, social insurance)
// app/Services/Payroll/Calculators/InPayrollCalculator.php   (PF, ESI, TDS)

// app/Providers/PayrollServiceProvider.php
public function register(): void
{
    // Each calculator is a singleton — stateless, config-derived
    $this->app->singleton(UsPayrollCalculator::class);
    $this->app->singleton(DePayrollCalculator::class);
    $this->app->singleton(InPayrollCalculator::class);

    // A resolver picks the right one per employee at runtime
    $this->app->singleton(PayrollCalculatorResolver::class, function ($app) {
        return new PayrollCalculatorResolver([
            $app->make(UsPayrollCalculator::class),
            $app->make(DePayrollCalculator::class),
            $app->make(InPayrollCalculator::class),
        ]);
    });

    // Default binding for single-country installs, driven by config
    $this->app->bind(PayrollCalculatorInterface::class, function ($app) {
        return $app->make(PayrollCalculatorResolver::class)
            ->for(config('hrms.payroll.default_country', 'US'));
    });
}
```

```php
// app/Services/Payroll/PayrollCalculatorResolver.php
final class PayrollCalculatorResolver
{
    /** @param list<PayrollCalculatorInterface> $calculators */
    public function __construct(private array $calculators) {}

    public function for(string $countryCode): PayrollCalculatorInterface
    {
        foreach ($this->calculators as $calculator) {
            if ($calculator->supports($countryCode)) {
                return $calculator;
            }
        }

        throw new UnsupportedPayrollCountryException($countryCode);
    }
}

// Usage inside the runner
$calculator = $this->resolver->for($employee->country_code);
$result = $calculator->calculate($employee, $period);
```

Adding Brazil next year = one new class + one line in the provider. No consumer changes.

### 7. Method injection & when DI beats facades

Controller/job/listener **methods** also receive container-resolved parameters:

```php
public function update(UpdateInvoiceRequest $request, Invoice $invoice, InvoiceRecalculator $recalc)
{
    $recalc->recalculate($invoice, $request->validated());
    return to_route('invoices.show', $invoice);
}
```

Constructor injection = dependency of the *class* (used by most methods). Method injection = dependency of *one action*.

**DI vs facades vs `app()`:**

| Approach | Visibility of deps | Testability | Best place |
|---|---|---|---|
| Constructor DI | Explicit in signature | Mock via constructor — no framework needed | Domain services, actions, jobs |
| Facades (`Cache::`, `Log::`) | Hidden in method bodies | Good (`Cache::shouldReceive`), but framework-coupled | Controllers, thin glue code |
| `app()->make()` inside methods | Hidden (service locator) | Poor — hides the graph | Avoid outside factories/providers |

Rule of thumb: the deeper into your domain layer, the stronger the case for constructor DI. A `PayrollCalculator` full of facades cannot be reused outside Laravel and its dependencies are invisible in its API.

### 8. The container in tests

```php
// Swap a real implementation for a fake — the whole app now uses the fake
it('stores payslips when payroll runs', function () {
    $fake = new InMemoryPayslipStorage();
    $this->app->instance(PayslipStorage::class, $fake);

    $this->artisan('payroll:run 2026-07')->assertSuccessful();

    expect($fake->stored)->toHaveCount(Employee::active()->count());
});

// Laravel's sugar over instance() + Mockery:
$this->mock(PayrollCalculatorInterface::class)
    ->shouldReceive('calculate')->andReturn(PayrollResult::zero());

$this->partialMock(...);  // real object, some methods mocked
$this->spy(...);          // record calls, assert afterwards
$this->swap(Abstract::class, $fake); // alias for instance()
```

Because *everything* resolves through the container, tests never need to monkey-patch — they re-bind.

## Real-World Use Cases

- **Multi-country payroll (HRMS)**: `PayrollCalculatorInterface` with US/DE/IN implementations resolved per employee country — new jurisdictions are additive, not invasive.
- **Multi-tenant context (SaaS)**: a `scoped` `CurrentTenant` object injected everywhere tenant identity matters; under Octane the scope reset is what prevents cross-tenant leakage.
- **Vendor swap (CRM)**: `SmsGatewayInterface` bound to `TwilioSmsGateway`; procurement switches to MSG91 → write one adapter, change one binding, all reminder/OTP flows continue working.
- **Certified components (ERP)**: an e-invoicing contract bound to a government-certified provider in production and a fake in dev/staging — developers work without touching the real fiscal API.
- **Feature-flagged rollout**: bind an interface to either `LegacyLeaveAccrual` or `PolicyEngineLeaveAccrual` based on a feature flag, enabling gradual migration of business rules.

## Best Practices

| Practice | Why |
|---|---|
| Depend on interfaces at module boundaries (payments, storage, external APIs) | Swappable vendors, testable seams |
| Don't create an interface for every class | Concrete auto-resolution is fine for internal services with one implementation |
| `singleton` only for stateless/config-derived objects | Stateful singletons are hidden global state |
| `scoped` for anything carrying request/tenant/user context | Correct under Octane and queue workers |
| Bind in `register()`, use bindings in `boot()` | Binding during boot risks consumers resolving too early |
| Keep binding logic in dedicated providers per module (`PayrollServiceProvider`) | Discoverability in large apps |
| Constructor DI in domain code; facades acceptable at the HTTP edge | Explicit dependency graphs where logic lives |
| Type against `PayrollResult`-style value objects, not arrays | Container wiring + typed contracts = compiler-grade refactoring safety |

## Common Mistakes

**❌ Service locator disguised as DI**

```php
class InvoiceMailer
{
    public function send(Invoice $invoice): void
    {
        $renderer = app(InvoiceRenderer::class);   // hidden dependency
        $mailer = app('mailer');                    // stringly-typed, worse
        $mailer->send($renderer->render($invoice));
    }
}
```

**✅ Declare dependencies in the constructor**

```php
class InvoiceMailer
{
    public function __construct(
        private InvoiceRenderer $renderer,
        private Mailer $mailer,
    ) {}

    public function send(Invoice $invoice): void
    {
        $this->mailer->send($this->renderer->render($invoice));
    }
}
```

---

**❌ Singleton holding per-request state**

```php
$this->app->singleton(CurrentTenant::class, fn () => CurrentTenant::fromRequest(request()));
// Under Octane: tenant A's instance served to tenant B. Data breach.
```

**✅ Scoped lifetime for request state**

```php
$this->app->scoped(CurrentTenant::class, fn () => CurrentTenant::fromRequest(request()));
```

---

**❌ Resolving inside a loop**

```php
foreach ($employees as $employee) {
    app(PayrollCalculatorResolver::class)->for($employee->country_code)->calculate(...);
}
```

**✅ Resolve once, reuse**

```php
$resolver = $this->resolver; // injected once via constructor
foreach ($employees as $employee) {
    $resolver->for($employee->country_code)->calculate($employee, $period);
}
```

---

**❌ `new`-ing a class that has container-managed dependencies**

```php
$service = new LeaveApprovalService(new LeaveBalanceRepository(/* ??? */), ...);
```

**✅ Let the container build the graph (or inject it)**

```php
public function __construct(private LeaveApprovalService $approvals) {}
```

## Performance Considerations

- **Reflection has a cost** but it's small and cached per class; container overhead is almost never your bottleneck — queries are. Don't prematurely classmap-bind everything.
- **`singleton` expensive constructions**: HTTP SDK clients, parsed rule sets, compiled regex tables. Constructing a vendor SDK per resolution in a 10k-employee payroll loop is real waste.
- **Avoid work in binding closures that may never be used** — closures are lazy (good); `instance()` at boot is eager (only for cheap objects).
- **Octane**: singletons persist across requests — this is a *feature* for stateless services (zero re-construction) and a *bug* for stateful ones. Audit every `singleton` for state before enabling Octane.
- **Deferred providers** (next lesson) postpone binding registration until first resolution — pairs with container knowledge to cut boot time.

## Security Considerations

- **Scoped-vs-singleton is a security boundary in multi-tenant apps**: a mis-scoped tenant or user context object is an authorization bypass, not just a bug. Add a test that resolves `CurrentTenant` twice across two simulated requests and asserts isolation.
- **Never bind implementations based on user input** (`app(request('driver'))` is an object-injection vector). Bindings are decided by config/code, never by request data.
- **Secrets in closures**: binding closures capture config values; ensure exception renderers don't dump container state (another reason `APP_DEBUG=false` in production).
- **Test doubles in production**: guard against `FakePaymentGateway` being bound outside testing — assert in the provider: `if ($this->app->isProduction() && $impl instanceof FakeGateway) throw ...`.

## Hands-On Exercises

1. **Lifetimes lab**: Bind a `RequestCounter` class three ways (`bind`, `singleton`, `scoped`) under different keys. Resolve each twice in one request and across two requests; log object IDs (`spl_object_id`) and explain every difference you observe.
2. **Interface swap**: Define `ExchangeRateProvider` with `rate(string $from, string $to): float`. Implement `EcbExchangeRateProvider` (HTTP) and `FixedExchangeRateProvider` (config array). Bind per environment; prove via tinker in `local` and a feature test that the fixed provider is used outside production.
3. **Contextual binding**: Two report exporters — `PayrollAuditExport` must receive the `hr-private` disk, `HeadcountExport` the `exports` disk. Wire with `when()->needs()->give()`, then rewrite using the `#[Storage]` attribute. Assert with tests using `Storage::fake()`.
4. **Country calculators**: Implement the `PayrollCalculatorInterface` resolver from Theory §6 with US and DE calculators (simplified: flat tax % from config each). Include an exception path for unsupported countries and unit tests for all three cases.
5. **Test double drill**: For `EmployeeOnboardingService` (depends on `DirectorySync` interface that pushes to Azure AD), write a feature test that swaps in an in-memory fake via `$this->swap()`, runs the onboarding endpoint, and asserts the fake received the new employee — no HTTP calls anywhere.

## Mini Project

**Build: pluggable notification routing for an HRMS**

Requirements checklist:

- [ ] Contract `MessageChannel` with `send(Employee $to, OutboundMessage $message): DeliveryResult`
- [ ] Three implementations: `SmtpEmailChannel`, `TwilioSmsChannel` (HTTP client injected), `LogChannel` (dev fallback)
- [ ] `ChannelResolver` selects a channel per employee preference (`employees.preferred_channel`)
- [ ] Bindings live in a dedicated `MessagingServiceProvider`; `LogChannel` bound automatically in `local`/`testing`
- [ ] Twilio API key supplied via contextual primitive binding from `config/services.php` — `env()` appears nowhere outside config
- [ ] A `notify:employee {id} {message}` Artisan command exercises the full path
- [ ] Unit tests for the resolver; feature test swapping `MessageChannel` fakes; static analysis (larastan level 6+) passes

## Enterprise Project Example

**HRMS payroll run across 3 countries, wired entirely through the container.**

```sql
employees        (id, tenant_id, country_code, base_salary_cents, currency, ...)
payroll_periods  (id, tenant_id, period, status, locked_at)
payroll_results  (id, payroll_period_id, employee_id, gross_cents, tax_cents,
                  deductions_cents, net_cents, calculator, calculated_at)
```

```php
// app/Services/Payroll/PayrollRunner.php
final class PayrollRunner
{
    public function __construct(
        private PayrollCalculatorResolver $calculators,
        private PayslipStorage $payslips,           // interface — S3 in prod
        private EmployeeRepository $employees,       // interface — Eloquent impl
    ) {}

    public function runFor(Tenant $tenant, PayrollPeriod $period): void
    {
        foreach ($this->employees->activeFor($tenant) as $employee) {
            $calculator = $this->calculators->for($employee->country_code);
            $result = $calculator->calculate($employee, $period);

            PayrollResult::create([
                ...$result->toArray(),
                'employee_id' => $employee->id,
                'payroll_period_id' => $period->id,
                'calculator' => $calculator::class,   // audit which engine ran
            ]);
        }
    }
}
```

Note the audit column `calculator`: because implementations are container-selected, recording *which* class produced each number is how enterprise audits answer "why is this German payslip different from March?" after an engine upgrade.

## Interview Questions

1. **What problem does the service container solve?**
   Centralizes object construction and lifetime (inversion of control): classes declare dependencies, the container supplies them. Enables swapping implementations, contextual wiring, and test doubles without touching consumers.

2. **`bind` vs `singleton` vs `scoped` — differences and when each is wrong?**
   `bind`: new instance per resolution. `singleton`: one per process — wrong for per-request state (leaks under Octane/queues). `scoped`: one per request/job, reset between — wrong only in that it's needless for stateless services. `instance` registers a pre-built object (singleton semantics).

3. **How does automatic resolution work and where does it fail?**
   Reflection reads constructor type-hints and recursively resolves them. It fails on interfaces (ambiguous) and un-defaulted primitives — both need explicit or contextual bindings.

4. **What is contextual binding? Give a real example.**
   Different consumers get different implementations of the same abstract: a payslip job gets the private HR disk while an export job gets the public disk via `when()->needs(Filesystem::class)->give()`, or Laravel 12's `#[Storage('hr-private')]` attribute.

5. **When would you inject a dependency into a method instead of the constructor?**
   When only one action needs it (e.g., a recalculator used by a single controller method), keeping the constructor focused on class-wide dependencies. FormRequests and route models are method-injected by design.

6. **Why is a singleton holding the "current tenant" dangerous?**
   Under long-lived workers (Octane, queue workers) the instance survives across requests/jobs, so tenant A's context can serve tenant B — an authorization/data-isolation failure. Use `scoped`.

7. **How do you test code that depends on an external payment gateway?**
   Depend on a gateway interface; in tests, `$this->app->instance()`/`swap()`/`mock()` binds a fake so the full HTTP flow runs with no network. The container is the seam.

8. **Interface for everything — good idea?**
   No. Interfaces earn their cost at volatility points (vendors, jurisdictions, storage). Internal single-implementation services should rely on auto-resolution; extract an interface when the second implementation or a hard test seam appears.

## Laravel Documentation References

- https://laravel.com/docs/12.x/container
- https://laravel.com/docs/12.x/providers
- https://laravel.com/docs/12.x/contracts
- https://laravel.com/docs/12.x/mocking
- https://laravel.com/docs/12.x/octane#dependency-injection-and-octane

## Additional Resources

- *Dependency Injection in PHP* — PHP-DI documentation's concepts section (framework-agnostic grounding)
- *Laravel Beyond CRUD* (Spatie) — service and action wiring at scale
- Laracasts: "Laravel Core Concepts: Service Container" series
- Martin Fowler — "Inversion of Control Containers and the Dependency Injection pattern" (the canonical article)
- Package source worth reading: `illuminate/container` (small, readable — `Container::resolve()` and `build()`)
- PHPStan/Larastan — catches container misuse (unknown classes, bad type-hints) statically
