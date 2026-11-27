# Phase 19 · Lesson 1 — Testing Fundamentals: Pest & PHPUnit

> **Phase 19 — Testing** · Estimated time: **4 hours**

## Learning Objectives

- [ ] Explain why automated testing is non-negotiable in enterprise Laravel systems
- [ ] Describe the testing pyramid and place unit, feature, and browser tests on it
- [ ] Compare PHPUnit and Pest syntax and justify why Pest is Laravel's default
- [ ] Structure tests with Arrange–Act–Assert and write pure unit tests
- [ ] Use datasets (Pest) / data providers (PHPUnit) to cover edge cases cheaply
- [ ] Configure `phpunit.xml`, `Pest.php`, and `.env.testing` for a clean test environment

## Why This Topic Exists

Enterprise applications encode money and law: payroll math, leave accrual, invoice tax, tenant isolation. A regression in `LeaveBalanceCalculator` does not throw a stack trace — it silently pays someone the wrong salary, and you discover it when HR escalates three payroll cycles later.

Manual QA cannot re-verify every payroll rule on every deploy. Automated tests can, in seconds. Tests are also the only executable specification your team has: when the tax rule changes in April, the failing test tells the next developer exactly which behavior was intentional.

Laravel 12 ships with Pest as the default test runner. Pest is a layer on top of PHPUnit — every PHPUnit concept still applies — but its functional syntax removes ceremony, which measurably increases how many tests teams actually write.

## Theory

### 1. The Testing Pyramid

```
            ▲  Browser / E2E (Dusk, Playwright)   — few, slow, brittle, high confidence
           ▲▲  Feature / HTTP tests               — many, fast enough, hit the framework
        ▲▲▲▲▲  Unit tests                         — most, milliseconds, pure logic
```

| Layer | Scope | Speed | Typical count in an HRMS |
|---|---|---|---|
| Unit | One class, no framework, no DB | ~1 ms | 60–70% of suite |
| Feature | HTTP request → response, real container, test DB | ~20–100 ms | 25–35% |
| Browser/E2E | Real browser, JS, full stack | seconds | 5% — only critical flows (login, submit leave, checkout) |

The pyramid is an economic argument: push assertions as low as possible. Test payroll *math* in unit tests; test that the payroll *endpoint* is wired, authorized, and validated in feature tests; test one happy-path payroll run in a browser test.

### 2. PHPUnit vs Pest

Pest wraps PHPUnit. Same assertions, same runner internals, same `phpunit.xml`. What changes is authoring style.

| Concern | PHPUnit | Pest |
|---|---|---|
| Test definition | Class + `test`-prefixed method | `it()` / `test()` closure |
| Setup | `setUp(): void` | `beforeEach()` |
| Assertions | `$this->assertSame(...)` | `expect($x)->toBe(...)` (or `$this->` still works) |
| Data providers | `#[DataProvider('cases')]` + static method | `->with([...])` dataset |
| Shared helpers | Base `TestCase` methods | `Pest.php` (`uses()`, custom expectations) |
| Skipping | `$this->markTestSkipped()` | `->skip()` / `->todo()` |
| Grouping | `#[Group('payroll')]` | `->group('payroll')` |

```php
// PHPUnit style — tests/Unit/LeaveBalanceCalculatorTest.php
final class LeaveBalanceCalculatorTest extends TestCase
{
    public function test_accrues_one_and_a_quarter_days_per_month(): void
    {
        $calculator = new LeaveBalanceCalculator(annualEntitlement: 15);

        $balance = $calculator->accruedThrough(monthsWorked: 4);

        $this->assertSame(5.0, $balance);
    }
}
```

```php
// Pest style — same file, same behavior
it('accrues 1.25 days per month worked', function () {
    $calculator = new LeaveBalanceCalculator(annualEntitlement: 15);

    $balance = $calculator->accruedThrough(monthsWorked: 4);

    expect($balance)->toBe(5.0);
});
```

Why Pest is the default in Laravel 12:

- **Less ceremony** → lower activation energy → more tests written.
- **Readable failure output** and test names that read as specifications.
- **Datasets, higher-order tests, architecture testing** (`arch()`) built in.
- **Full PHPUnit interop** — you can migrate file by file; both coexist in one suite.

### 3. Arrange–Act–Assert

Every test has three phases. Keep them visually separated; one blank line between phases is a strong convention.

```php
it('does not accrue leave during unpaid sabbatical months', function () {
    // Arrange — build the world
    $calculator = new LeaveBalanceCalculator(annualEntitlement: 24);
    $employment = EmploymentPeriod::of(months: 12, unpaidMonths: 3);

    // Act — one action under test
    $balance = $calculator->accruedFor($employment);

    // Assert — verify outcomes, not implementation
    expect($balance)->toBe(18.0);
});
```

Rules of thumb:

- **One Act per test.** Two actions means two tests.
- **Assert outcomes**, not internal calls — tests coupled to implementation break on refactors that change nothing observable.
- A test name should complete the sentence *"it …"* with a business rule, not a method name: `it('rounds accrual to nearest half day')`, not `it('tests accruedThrough')`.

### 4. Unit Tests for Pure Logic

The highest-value unit tests target framework-free classes. Extract calculations out of models and controllers precisely so they can be tested in isolation:

```php
// app/Domain/Leave/LeaveBalanceCalculator.php
final readonly class LeaveBalanceCalculator
{
    public function __construct(
        private int $annualEntitlement,
        private float $carryOverCap = 5.0,
    ) {}

    public function accruedThrough(int $monthsWorked): float
    {
        $accrued = ($this->annualEntitlement / 12) * min($monthsWorked, 12);

        return round($accrued * 2) / 2; // nearest half day
    }

    public function carryOver(float $unusedBalance): float
    {
        return min($unusedBalance, $this->carryOverCap);
    }
}
```

```php
// tests/Unit/Domain/Leave/LeaveBalanceCalculatorTest.php
// Note: pure unit tests must NOT extend Laravel's TestCase — no app boot, no DB.
use App\Domain\Leave\LeaveBalanceCalculator;

it('caps carry-over at the configured maximum', function () {
    $calculator = new LeaveBalanceCalculator(annualEntitlement: 24, carryOverCap: 5.0);

    expect($calculator->carryOver(9.5))->toBe(5.0)
        ->and($calculator->carryOver(3.0))->toBe(3.0);
});
```

Because this test never boots Laravel, a thousand of them run in under a second. That is what makes running the suite on every save viable.

### 5. Datasets and Data Providers

Edge cases are where payroll bugs live. Datasets multiply one test body across many cases:

```php
it('accrues correctly across the year boundary', function (int $months, float $expected) {
    $calculator = new LeaveBalanceCalculator(annualEntitlement: 15);

    expect($calculator->accruedThrough($months))->toBe($expected);
})->with([
    'zero months'        => [0, 0.0],
    'one month'          => [1, 1.5],   // 1.25 rounded to nearest half
    'mid-year'           => [6, 7.5],
    'full year'          => [12, 15.0],
    'beyond a year caps' => [18, 15.0],
]);
```

Named keys make failures self-explanatory: `✗ it accrues correctly across the year boundary with data set "beyond a year caps"`. Shared datasets live in `tests/Datasets/` and are referenced by name: `->with('leave-accrual-cases')`.

PHPUnit equivalent uses `#[DataProvider('accrualCases')]` pointing at a `public static function` returning an iterable — same idea, more ceremony.

### 6. Test Organization

```
tests/
├── Pest.php                 # global config: uses(), expectations, helpers
├── TestCase.php             # base for feature tests (boots the app)
├── Unit/
│   └── Domain/
│       ├── Leave/LeaveBalanceCalculatorTest.php
│       └── Payroll/GrossToNetCalculatorTest.php
├── Feature/
│   ├── Leave/SubmitLeaveRequestTest.php
│   └── Payroll/RunPayrollTest.php
└── Datasets/
    └── LeaveAccrual.php
```

`tests/Pest.php` binds base classes and traits per directory:

```php
// tests/Pest.php
pest()->extend(Tests\TestCase::class)
    ->use(Illuminate\Foundation\Testing\RefreshDatabase::class)
    ->in('Feature');

// Custom expectation reused across the suite
expect()->extend('toBeMoney', function () {
    return $this->toBeInt(); // store money as integer minor units
});

// Global helper
function actingAsAdmin(): Tests\TestCase
{
    return test()->actingAs(App\Models\User::factory()->admin()->create());
}
```

Directory conventions: `Unit/` mirrors `app/Domain/…`; `Feature/` mirrors routes/modules, not controllers. Group by business capability (`Feature/Payroll/`) so a payroll change tells you exactly which folder to run.

### 7. phpunit.xml and .env.testing

Laravel 12's default `phpunit.xml` (used by Pest too):

```xml
<?xml version="1.0" encoding="UTF-8"?>
<phpunit xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         bootstrap="vendor/autoload.php" colors="true">
    <testsuites>
        <testsuite name="Unit"><directory>tests/Unit</directory></testsuite>
        <testsuite name="Feature"><directory>tests/Feature</directory></testsuite>
    </testsuites>
    <source>
        <include><directory>app</directory></include>
    </source>
    <php>
        <env name="APP_ENV" value="testing"/>
        <env name="CACHE_STORE" value="array"/>
        <env name="MAIL_MAILER" value="array"/>
        <env name="QUEUE_CONNECTION" value="sync"/>
        <env name="SESSION_DRIVER" value="array"/>
        <env name="DB_CONNECTION" value="sqlite"/>
        <env name="DB_DATABASE" value=":memory:"/>
        <env name="PULSE_ENABLED" value="false"/>
        <env name="TELESCOPE_ENABLED" value="false"/>
    </php>
</phpunit>
```

Key points:

- `<php><env>` values override `.env` **unless** a `.env.testing` file exists — Laravel loads `.env.testing` in preference to `.env` when `APP_ENV=testing`. Use `.env.testing` for machine-specific values (a real MySQL test database in CI) and keep `phpunit.xml` for universal safe defaults.
- `array` drivers for cache/mail/session mean no bleed between tests and no external services.
- `QUEUE_CONNECTION=sync` runs jobs inline so feature tests observe their effects — switch to `Queue::fake()` when you want to assert dispatching instead (Lesson 3).
- Never let the test suite see production credentials. `.env.testing` belongs in `.gitignore` if it contains real DSNs; commit a `.env.testing.example`.

Running the suite:

```bash
php artisan test                      # pretty runner
php artisan test --parallel          # one process per CPU core
php artisan test --filter=LeaveBalance
php artisan test tests/Feature/Payroll
vendor/bin/pest --group=payroll
```

## Real-World Use Cases

| Scenario | What tests buy you |
|---|---|
| **HRMS payroll engine** | 400 unit tests over `GrossToNetCalculator` covering tax slabs, pro-rata joins/exits, arrears. A tax-rule change is a one-line edit plus updated datasets — provably no collateral damage. |
| **ERP invoice posting** | Datasets covering rounding across currencies (JPY has no minor unit) catch the classic off-by-one-cent ledger imbalance before finance does. |
| **CRM lead-scoring rules** | Product managers read Pest test names as the living spec of the scoring model; disputes resolve by pointing at a test. |
| **Multi-tenant SaaS** | An `arch()` test forbids `DB::` facades inside `app/Domain`, keeping tenant-scoping middleware un-bypassable by convention drift. |

## Best Practices

- Default to Pest in new Laravel 12 projects; migrate legacy PHPUnit files opportunistically — they interoperate.
- Keep unit tests framework-free: no `TestCase`, no facades, no DB. If a class can't be constructed with `new`, refactor it before testing it.
- One behavior per test; one Act; name tests as business rules.
- Use named dataset keys — anonymous `[0, 0.0]` cases produce unreadable failures.
- Store money as integer minor units and assert with `toBe()` (strict) — never `assertEquals` on floats for currency; for genuine float math use `toEqualWithDelta()`.
- Make the suite fast enough to run on every commit (< 2–3 minutes with `--parallel`); a slow suite is a skipped suite.
- Treat a flaky test as a P1 defect of the suite: fix or delete, never retry-until-green.

## Common Mistakes

**❌ Unit test that secretly boots the framework**

```php
// tests/Unit/... but extends the app TestCase and touches the DB
uses(Tests\TestCase::class, RefreshDatabase::class);

it('calculates accrual', function () {
    $employee = Employee::factory()->create();          // DB hit — 50ms
    expect($employee->leaveBalance())->toBe(5.0);
});
```

**✅ Pure logic, pure test**

```php
it('calculates accrual', function () {
    $calculator = new LeaveBalanceCalculator(annualEntitlement: 15);

    expect($calculator->accruedThrough(4))->toBe(5.0);  // 1ms, no app boot
});
```

**❌ Multiple behaviors and acts crammed into one test**

```php
it('handles leave', function () {
    $c = new LeaveBalanceCalculator(15);
    expect($c->accruedThrough(4))->toBe(5.0);
    $c2 = new LeaveBalanceCalculator(24, carryOverCap: 5.0);
    expect($c2->carryOver(9.0))->toBe(5.0);   // unrelated rule — hides which failed intent
});
```

**✅ One rule per test, shared setup in `beforeEach` or datasets**

```php
it('accrues pro-rata by month', fn () =>
    expect((new LeaveBalanceCalculator(15))->accruedThrough(4))->toBe(5.0));

it('caps carry-over', fn () =>
    expect((new LeaveBalanceCalculator(24, carryOverCap: 5.0))->carryOver(9.0))->toBe(5.0));
```

**❌ Loose float equality on money**

```php
$this->assertEquals(1520.5, $net); // == comparison; '1520.5' string would pass too
```

**✅ Integer minor units, strict comparison**

```php
expect($netMinorUnits)->toBe(152_050); // cents, exact
```

## Performance Considerations

- **App boot is the tax.** A Laravel `TestCase` boot costs tens of milliseconds per test; pure unit tests skip it entirely. Suite speed is mostly a function of how much logic you managed to test below the framework line.
- `php artisan test --parallel` (Paratest) shards tests across processes; each process gets its own database (`test_1`, `test_2`, …). Ensure setup creates them or use SQLite `:memory:` per process.
- `--profile` lists your ten slowest tests — usually feature tests doing factory over-creation.
- Keep `phpunit.xml` drivers on `array`/`sync` so no test waits on Redis, SMTP, or a real queue.
- Cache config is irrelevant in tests, but Xdebug is not: run coverage with PCOV or Xdebug in coverage-only mode; never leave `xdebug.mode=debug` on for the suite (3–5× slowdown).

## Security Considerations

- **Never point tests at production or shared staging databases.** `RefreshDatabase` will happily wipe whatever `DB_DATABASE` resolves to. Defense in depth: `phpunit.xml` pins SQLite `:memory:`, and Laravel's `RefreshDatabase` refuses to run when `APP_ENV` is `production`.
- Keep real secrets out of `phpunit.xml` (it is committed). Machine-specific credentials go in an uncommitted `.env.testing`.
- Do not paste production PII into fixtures or datasets. Factories with Faker generate realistic-but-fake employees; a copied prod dump in `tests/fixtures/` is a data breach waiting in your git history.
- Use `arch()` tests as security guardrails: forbid `env()` calls outside `config/`, forbid `dd`/`dump` in `app/`, forbid direct `DB::` access in tenant-scoped domains.

```php
arch('no debug statements ship')
    ->expect(['dd', 'dump', 'ray'])->not->toBeUsed();

arch('domain layer stays framework-free')
    ->expect('App\Domain')->not->toUse(['Illuminate\Support\Facades\DB']);
```

- CI secrets used by `.env.testing` (e.g., a MySQL service password) should be repository secrets, not committed files.

## Hands-On Exercises

1. **Convert a PHPUnit class to Pest.** Take a `ProbationPeriodCalculatorTest` written as a PHPUnit class with three methods and rewrite it as Pest `it()` blocks with a shared `beforeEach()`. Confirm both versions pass side by side in one run.
2. **Dataset coverage for payroll rounding.** Write `GrossToNetCalculator::netFor(int $grossMinorUnits): int` applying a 10% flat deduction, rounding half-up to the nearest minor unit. Cover with a named dataset of at least six cases including 0, 1, odd cents, and a JPY-style zero-decimal amount.
3. **Arrange–Act–Assert refactor.** Given a 40-line test that creates three employees, submits two leave requests, and asserts five things, split it into focused tests and measure the readability difference in failure output by intentionally breaking one rule.
4. **Custom expectation.** Add `expect()->extend('toBeBusinessDay', ...)` in `Pest.php` that passes for Mon–Fri `CarbonImmutable` instances, and use it in two tests.
5. **`.env.testing` drill.** Create `.env.testing` pointing at a real local MySQL database `hrms_test`, run `php artisan test`, and verify with a log statement which environment file won. Then delete it and confirm `phpunit.xml` values take over.

## Mini Project

Build the **Leave Accrual Kernel** as a framework-free package inside `app/Domain/Leave`:

- `LeaveBalanceCalculator` — monthly accrual, half-day rounding, 12-month cap.
- `CarryOverPolicy` — cap unused balance, expire carry-over after Q1.
- `SabbaticalAdjuster` — zero accrual for unpaid months.

Deliverables: 100% of branches covered by pure Pest unit tests (no `TestCase`), shared datasets in `tests/Datasets/LeaveAccrual.php`, an `arch()` test locking the namespace framework-free, and a suite that runs in under one second (`php artisan test tests/Unit --profile` as proof).

## Enterprise Project Example

HRMS module slice showing where each test layer bites:

```
app/
├── Domain/Payroll/
│   ├── GrossToNetCalculator.php      ← unit tests (datasets per tax slab)
│   └── TaxSlabTable.php              ← unit tests
├── Models/
│   ├── Employee.php                  ← factory + feature tests
│   ├── LeaveRequest.php
│   ├── Invoice.php                   ← ERP billing for contractor payouts
│   └── Tenant.php                    ← every model above is tenant-scoped
└── Http/Controllers/PayrollRunController.php  ← feature tests (Lesson 2)
```

```php
// tests/Unit/Domain/Payroll/GrossToNetCalculatorTest.php
it('applies slab tax for {gross}', function (int $gross, int $expectedNet) {
    $calc = new GrossToNetCalculator(TaxSlabTable::fy2026());

    expect($calc->netFor($gross))->toBe($expectedNet);
})->with('fy2026-tax-slabs');

// tests/Feature/Payroll/RunPayrollTest.php (preview of Lesson 2)
it('only payroll admins can trigger a run', function () {
    $employee = User::factory()->for(Tenant::factory())->create();

    $this->actingAs($employee)
        ->post('/payroll/runs', ['month' => '2026-07'])
        ->assertForbidden();
});
```

The split is deliberate: tax math never needs a database; authorization never needs tax math.

## Interview Questions

1. **Why is the testing pyramid shaped the way it is?**
   Lower layers are cheaper to write, faster to run, and more precise in failure localization. Confidence per dollar is highest at the bottom; E2E tests are reserved for wiring confidence that lower layers cannot provide.

2. **Is Pest a replacement for PHPUnit?**
   No — Pest runs on top of PHPUnit. It replaces the authoring syntax (closures, `expect()`, datasets, `arch()`), while assertions, the runner, `phpunit.xml`, and extensions remain PHPUnit's. Both styles coexist in one suite.

3. **What does Arrange–Act–Assert give you over ad-hoc test bodies?**
   A single visible action under test, clear failure attribution, and tests that read as specifications. It also exposes design smells: a huge Arrange section signals a class with too many dependencies.

4. **When do `phpunit.xml` env values lose to `.env.testing`?**
   When `.env.testing` exists, Laravel loads it instead of `.env` for the `testing` environment; values defined there override `phpunit.xml`'s `<env>` entries (which are set without force by default). Universal defaults belong in `phpunit.xml`; machine/CI-specific values in `.env.testing`.

5. **Why should money assertions never use `assertEquals` on floats?**
   `assertEquals` uses loose comparison and floats accumulate binary representation error (0.1 + 0.2 !== 0.3). Store currency as integer minor units and assert strictly with `assertSame`/`toBe`.

6. **What is a dataset and when does it beat separate tests?**
   One test body parameterized over named cases. Use it when the *rule* is identical and only inputs/outputs vary (tax slabs, rounding). Distinct rules still deserve distinct tests.

7. **What makes a unit test "pure", and why care?**
   No app boot, no DB, no IO — just `new` and method calls. Purity makes tests millisecond-fast and deterministic, which is what lets a 2,000-test suite run on every save.

8. **How would you stop developers from calling `env()` outside config files?**
   A Pest architecture test: `arch()->expect('env')->not->toBeUsedIn('App')` (or `preset()->laravel()`), failing CI on violation — a convention enforced by the suite instead of code review memory.

## Laravel Documentation References

- Testing: Getting Started — https://laravel.com/docs/12.x/testing
- HTTP Tests — https://laravel.com/docs/12.x/http-tests
- Database Testing — https://laravel.com/docs/12.x/database-testing
- Console Tests — https://laravel.com/docs/12.x/console-tests

## Additional Resources

- Pest documentation — https://pestphp.com/docs
- Pest architecture testing — https://pestphp.com/docs/arch-testing
- PHPUnit 11 documentation — https://docs.phpunit.de/en/11.5/
- Martin Fowler, "The Practical Test Pyramid" — https://martinfowler.com/articles/practical-test-pyramid.html
- Kent Beck, *Test-Driven Development: By Example* — the AAA rhythm's origin
