# Phase 19 · Lesson 3 — Mocking, Fakes, Factories & Coverage

> **Phase 19 — Testing** · Estimated time: **5 hours**

## Learning Objectives

- [ ] Distinguish mocks, stubs, spies, and fakes and pick the right double
- [ ] Use Laravel's first-party fakes (`Queue`, `Event`, `Notification`, `Mail`, `Bus`) with assertions
- [ ] Mock container services with `mock()`/`partialMock()` and recognize when mocking signals bad design
- [ ] Stub external HTTP APIs with `Http::fake()` including sequences and failure cases
- [ ] Control time with `travel()`/`freezeTime()` to test date-driven business rules
- [ ] Use factory states, relationships, and `recycle()` to build realistic test worlds cheaply
- [ ] Measure and interpret test coverage, and run suites in CI and in parallel

## Why This Topic Exists

Enterprise code is full of edges you must not cross in tests: the payroll bank API, the SMTP server, the 1st-of-month cron, the message queue. Test doubles let you cut those wires while still asserting the interaction happened correctly — "a payslip notification was queued for exactly these 40 employees" — without sending 40 emails.

Time is the sneakiest dependency of all. Leave accrual, probation completion, invoice due dates, and contract expiry all depend on "today". Untested date logic fails once a year, in production, on a holiday. Laravel's time-travel helpers make "it is now March 1st, 2027" a one-liner.

Finally: coverage. Enterprises ask for a number; engineers must know what the number does and does not mean, and how to make the payroll module's 90% a real 90%.

## Theory

### 1. Test Doubles — Definitions

| Double | What it does | Verifies | Example |
|---|---|---|---|
| **Dummy** | Fills a parameter, never used | Nothing | `new NullLogger()` passed to satisfy a constructor |
| **Stub** | Returns canned answers | State (indirectly) | Exchange-rate service that always returns 1.10 |
| **Mock** | Pre-programmed expectations on calls; fails if unmet | Behavior (calls made) | "expects `charge()` once with 45000" |
| **Spy** | Records calls; you assert afterwards | Behavior (after the act) | `Mail::fake()` then `Mail::assertSent(...)` |
| **Fake** | Working lightweight implementation | State | `Storage::fake()` (real temp filesystem), array cache |

Rules of thumb:

- Prefer **fakes** (Laravel ships great ones) — they keep tests state-based and refactor-proof.
- Use **stubs** for queries ("what is the FX rate?"), **mocks/spies** for commands ("charge the card").
- Mock **interfaces you own**, not third-party SDK classes — wrap the SDK in your own gateway interface first.

### 2. Laravel's First-Party Fakes

Each facade fake swaps the underlying service for a recording implementation. Nothing leaves the process; everything becomes assertable.

```php
use Illuminate\Support\Facades\{Bus, Event, Mail, Notification, Queue};

it('queues payslip generation for each active employee', function () {
    Queue::fake();
    $employees = Employee::factory()->count(3)->active()->create();
    Employee::factory()->terminated()->create();

    app(PayrollRunner::class)->dispatchPayslips('2026-07');

    Queue::assertPushed(GeneratePayslip::class, 3);
    Queue::assertPushedOn('payroll', GeneratePayslip::class);
    Queue::assertPushed(fn (GeneratePayslip $job) =>
        $job->period === '2026-07' && $job->employee->is($employees->first()));
});

it('notifies the manager when leave is submitted', function () {
    Notification::fake();
    $manager  = Employee::factory()->create();
    $employee = Employee::factory()->reportingTo($manager)->create();

    app(SubmitLeave::class)->handle($employee, LeaveData::annual('2026-08-03', '2026-08-05'));

    Notification::assertSentTo($manager->user, LeaveRequestSubmitted::class,
        fn ($n, $channels) => in_array('mail', $channels) && $n->leave->employee_id === $employee->id);
    Notification::assertCount(1);
});
```

Common assertion vocabulary across fakes:

| Fake | Key assertions |
|---|---|
| `Queue::fake()` | `assertPushed`, `assertPushedOn`, `assertNotPushed`, `assertNothingPushed`, `assertPushedWithChain` |
| `Event::fake()` | `assertDispatched`, `assertDispatchedTimes`, `assertNotDispatched` — **model events are also faked**, so `created` observers won't run; use `Event::fake([Only::class])` to scope |
| `Mail::fake()` | `assertSent`, `assertQueued` (queued mailables are *not* "sent"), `assertSentCount` |
| `Notification::fake()` | `assertSentTo`, `assertSentOnDemand`, `assertNothingSent`, `assertCount` |
| `Bus::fake()` | `assertDispatched`, `assertDispatchedSync`, `assertBatched`, `assertChained` |

`Bus::fake()` vs `Queue::fake()`: `Bus` intercepts job *dispatch* (including sync, chains, batches); `Queue` intercepts what is *pushed to queues*. For batch/chain workflows (payroll pipelines), `Bus::fake()` with `assertBatched`/`assertChained` is the right tool:

```php
Bus::fake();

app(MonthEndCloser::class)->close('2026-07');

Bus::assertChained([
    LockAttendance::class,
    new ChainedBatch(fn ($batch) => $batch->jobs->count() === 40), // payslips
    NotifyFinance::class,
]);
```

### 3. Mocking Container Services — mock() and partialMock()

Laravel's `mock()` binds a Mockery instance into the container, so constructor-injected dependencies resolve to the mock automatically:

```php
it('books the journal entry when an invoice is posted', function () {
    $this->mock(LedgerGateway::class, function ($mock) {
        $mock->shouldReceive('post')
            ->once()
            ->withArgs(fn (JournalEntry $e) => $e->totalCents() === 150_000 && $e->isBalanced())
            ->andReturn(new LedgerReference('JE-1042'));
    });

    $invoice = Invoice::factory()->draft()->totalCents(150_000)->create();

    app(PostInvoice::class)->handle($invoice);

    expect($invoice->fresh()->ledger_ref)->toBe('JE-1042');
});
```

`partialMock()` mocks only the methods you specify and keeps the rest real — occasionally useful, frequently a smell (you are testing half a real object). `spy()` is Mockery's after-the-fact variant: act first, then `$spy->shouldHaveReceived('post')->once()`.

**When mocking is a design smell:**

- Mocking **your own value objects or calculators** — they are cheap to construct; use the real thing.
- A test needing **4+ mocks** — the class has too many collaborators; split it.
- Mocking **Eloquent models or the query builder** (`shouldReceive('where')->with(...)`) — brittle and meaningless; use a real test database.
- Asserting **exact call sequences** on queries — you are testing implementation, not behavior.

Mock at *architectural boundaries you own*: payment gateways, ledger systems, HR data providers — always behind your own interface.

### 4. Http::fake — External APIs

```php
use Illuminate\Support\Facades\Http;

it('syncs employees from the background-check provider', function () {
    Http::fake([
        'api.checkr.test/v1/candidates/*' => Http::response(['status' => 'clear'], 200),
        'api.checkr.test/*'               => Http::response(['error' => 'not found'], 404),
    ]);

    $result = app(BackgroundCheckClient::class)->statusFor('cand_123');

    expect($result)->toBe(BackgroundCheckStatus::Clear);
    Http::assertSent(fn ($request) =>
        $request->hasHeader('Authorization') &&
        $request->url() === 'https://api.checkr.test/v1/candidates/cand_123');
});

it('retries then surfaces provider outages', function () {
    Http::fake([
        'api.fx.test/*' => Http::sequence()
            ->push(status: 500)
            ->push(status: 500)
            ->push(['rate' => 1.084], 200),
    ]);

    expect(app(FxRateClient::class)->usdToEur())->toBe(1.084);
    Http::assertSentCount(3);
});
```

Patterns that matter in enterprise code: `Http::sequence()` for retry logic, `Http::response(status: 429)` for rate-limit handling, and `Http::preventStrayRequests()` in your base `TestCase` so an unfaked URL throws instead of silently hitting a real vendor from CI.

### 5. Time Travel

```php
it('accrues 1.25 leave days after each completed month', function () {
    $this->freezeTime();                       // pin "now"
    $employee = Employee::factory()->joinedOn(now()->startOfMonth())->create();

    $this->travel(3)->months();                // move the clock

    expect($employee->leaveBalance())->toBe(3.75);

    $this->travelBack();                       // optional; auto-reset between tests
});

it('marks invoices overdue 30 days after issue', function () {
    $invoice = Invoice::factory()->issuedOn(now())->create();

    $this->travelTo(now()->addDays(31));

    expect($invoice->fresh()->isOverdue())->toBeTrue();
});
```

`freezeTime()` stops `now()` from drifting mid-test (kills flakes around midnight/second boundaries). `travelTo()` jumps to an absolute instant — ideal for "on Feb 29" and fiscal-year-boundary cases. This only affects code using Carbon's `now()`; raw `time()` or DB `NOW()` are *not* affected — one more reason business logic should ask Carbon for the time, and a reason date-sensitive SQL belongs behind tested query methods.

### 6. Factories in Depth

States encode business vocabulary; relationships build graphs; `recycle()` prevents accidental fan-out of parents.

```php
// database/factories/EmployeeFactory.php
class EmployeeFactory extends Factory
{
    public function definition(): array
    {
        return [
            'tenant_id'  => Tenant::factory(),
            'name'       => fake()->name(),
            'joined_on'  => fake()->dateTimeBetween('-5 years'),
            'status'     => 'active',
            'salary_cents' => fake()->numberBetween(300_000, 2_000_000),
        ];
    }

    public function active(): static     { return $this->state(['status' => 'active']); }
    public function terminated(): static { return $this->state(['status' => 'terminated']); }
    public function joinedOn($date): static { return $this->state(['joined_on' => $date]); }

    public function reportingTo(Employee $manager): static
    {
        return $this->state([
            'manager_id' => $manager->id,
            'tenant_id'  => $manager->tenant_id,   // keep the graph consistent
        ]);
    }
}
```

```php
// Relationship building
$manager = Employee::factory()
    ->has(LeaveRequest::factory()->count(2)->pending())
    ->create();

// recycle(): share one parent across the whole graph.
// WITHOUT recycle, each factory below would create its OWN tenant — 11 tenants, broken invariants.
$tenant = Tenant::factory()->create();
$employees = Employee::factory()
    ->count(10)
    ->recycle($tenant)                       // every Employee (and nested factory needing a Tenant) reuses it
    ->has(LeaveRequest::factory()->recycle($tenant))
    ->create();
```

Guidelines: factories produce the **minimum valid** record; states express business situations (`->onProbation()`, `->overdue()`); `recycle()` is mandatory hygiene in multi-tenant suites — an accidental second tenant is exactly the bug your isolation tests should catch, not cause.

### 7. Test Coverage

```bash
php artisan test --coverage             # requires Xdebug (XDEBUG_MODE=coverage) or PCOV
php artisan test --coverage --min=80    # fail the build under 80%
php artisan test --coverage-html=build/coverage
php artisan test --type-coverage       # Pest: % of code with type declarations
```

What the % means — and does not:

- **Line coverage** says a line *executed* during tests. It does not say the result was *asserted*. A test with no assertions still "covers" lines.
- 100% coverage with weak assertions is worthless; 70% with sharp assertions on payroll math is gold.
- Coverage's real value is **finding the uncovered**: the `else` branch of the tax-slab edge, the `catch` that swallows bank-API failures.

Covering the payroll module *meaningfully*:

1. Enumerate business rules (tax slabs, pro-rata, arrears, garnishments) — one dataset case per rule boundary.
2. Use branch-level review of the HTML report on `app/Domain/Payroll` only; ignore global %. Set `--min` per critical path via a dedicated CI job running `php artisan test tests/Unit/Domain/Payroll --coverage --min=95`.
3. Pair coverage with **mutation testing** (Infection) on the money paths — mutation score tells you whether assertions would notice a `+` becoming `-`.

### 8. CI Runs and Parallel Testing

```yaml
# .github/workflows/tests.yml (excerpt — full pipeline in Phase 20, Lesson 3)
- name: Run tests
  run: php artisan test --parallel --coverage --min=80
  env:
    XDEBUG_MODE: coverage
```

- `--parallel` (Paratest) runs one process per core; with `RefreshDatabase` each process gets `yourdb_test_1..n` automatically. Ensure the CI DB user may `CREATE DATABASE`, or pre-create them.
- Flaky-under-parallel tests usually share hidden state: fixed IDs, static properties, the real filesystem, or unfrozen time.
- Split CI wall-time further with matrix sharding (`--shard=1/4` via Pest) for suites beyond ~5 minutes.

## Real-World Use Cases

| Scenario | Technique |
|---|---|
| **HRMS payroll dispatch** | `Bus::fake()` asserts the month-end chain: lock attendance → batch of payslip jobs → notify finance. No emails, no PDFs, still proves orchestration. |
| **ERP bank integration** | `LedgerGateway` interface mocked with exact-amount expectations; `Http::fake` sequences test the retry/backoff policy against simulated bank 500s. |
| **CRM enrichment vendor** | `Http::preventStrayRequests()` caught a test that was silently calling the paid Clearbit API 400 times per CI run. |
| **SaaS trial expiry** | `travelTo($trialEnd->addDay())` proves downgrade jobs fire; `freezeTime` kills the midnight flake that had haunted the suite for months. |

## Best Practices

- Reach for fakes first, stubs second, mocks last; spy only when the order act-then-assert reads better.
- Wrap every third-party SDK behind an interface you own; mock the interface, integration-test the adapter separately.
- `Http::preventStrayRequests()` belongs in your base `TestCase` from day one.
- Freeze time in any test touching dates; make "today" an explicit input to domain code where possible (`Clock` injection beats global `now()` in the domain layer).
- Use `recycle()` for every shared parent (tenant, company, currency table) in factory graphs.
- Track coverage per critical module, not one vanity global number; add Infection to payroll/billing paths.
- Keep fakes scoped: `Event::fake([PayslipGenerated::class])` — full `Event::fake()` also silences model observers you may rely on.

## Common Mistakes

**❌ Faking after acting**

```php
app(PayrollRunner::class)->dispatchPayslips('2026-07'); // jobs really pushed (sync!)
Queue::fake();                                          // too late
Queue::assertPushed(GeneratePayslip::class);            // fails — fake saw nothing
```

**✅ Fake first, then act**

```php
Queue::fake();
app(PayrollRunner::class)->dispatchPayslips('2026-07');
Queue::assertPushed(GeneratePayslip::class, 3);
```

**❌ Global Event::fake() silencing model observers your test depends on**

```php
Event::fake();                              // also fakes eloquent.created: observer never runs
$employee = Employee::factory()->create();  // no welcome-package record created
$this->assertDatabaseHas('welcome_packages', [/* ... */]); // fails mysteriously
```

**✅ Scope the fake to the events under test**

```php
Event::fake([PayslipGenerated::class]);
```

**❌ Mocking the query builder**

```php
$this->mock(Employee::class, fn ($m) =>
    $m->shouldReceive('where->count')->andReturn(3)); // brittle, tests nothing real
```

**✅ Real models on a test database**

```php
Employee::factory()->count(3)->active()->create();
expect(Employee::active()->count())->toBe(3);
```

**❌ Factory graph without recycle in a multi-tenant suite**

```php
Employee::factory()->count(10)->has(LeaveRequest::factory())->create();
// 10 employees across 10 accidental tenants — isolation tests now lie
```

**✅ One shared tenant, explicit**

```php
Employee::factory()->count(10)->recycle(Tenant::factory()->create())
    ->has(LeaveRequest::factory())->create();
```

**❌ Date logic tested against the real clock**

```php
expect($invoice->isOverdue())->toBeFalse(); // passes… until the suite runs 31 days later
```

**✅ Absolute time travel**

```php
$this->travelTo('2026-07-01');
$invoice = Invoice::factory()->issuedOn('2026-06-01')->create();
expect($invoice->isOverdue())->toBeFalse();
$this->travelTo('2026-07-02');
expect($invoice->fresh()->isOverdue())->toBeTrue();
```

## Performance Considerations

- Fakes are faster than the real thing by construction (no SMTP, no Redis, no HTTP) — liberal faking usually *speeds up* suites.
- Mockery expectation verification is cheap; the cost of over-mocked tests is human (maintenance), not CPU.
- Coverage instrumentation is the big multiplier: Xdebug coverage can triple runtime; **PCOV** is 5–10× faster for line coverage and is what CI should use. Reserve Xdebug for local branch-coverage inspection.
- Run coverage in a separate CI job from the fast feedback job — developers need red/green in 2 minutes; the coverage gate can take 6.
- `recycle()` cuts factory time materially in graph-heavy suites (one tenant + one currency table instead of hundreds).
- Parallel testing multiplies memory: each process boots the app and holds a DB connection — size CI runners accordingly.

## Security Considerations

- `Http::preventStrayRequests()` is a security control, not just hygiene: it stops CI from leaking employee PII or API keys to real vendor endpoints when a fake pattern misses.
- Never put real vendor credentials in tests or `Http::fake` fixtures; recorded API responses must be scrubbed of tokens and PII before committing.
- Faked notifications prevent the classic incident of a CI run emailing real employees from a seeded scenario.
- Mock boundaries keep secrets out of tests entirely: the test asserts *that* `BankTransferGateway::bulkTransfer` was called, never needing bank credentials.
- Coverage reports (`build/coverage`) embed source code — do not publish them from private repos to public artifact stores.

## Hands-On Exercises

1. **Double taxonomy drill.** For each collaborator of `PostInvoice` (LedgerGateway, TaxCalculator, Invoice model, AuditLogger), write one sentence choosing dummy/stub/mock/spy/fake and why, then implement the test with exactly those doubles.
2. **Chain assertion.** Implement `MonthEndCloser` dispatching `LockAttendance` → payslip batch → `NotifyFinance` and prove the order with `Bus::assertChained`, including a `ChainedBatch` size check.
3. **Retry policy under Http::sequence.** Build `FxRateClient` with `retry(3, 100)`; test success-on-third-try and hard failure after three 500s (assert the thrown exception and `Http::assertSentCount(3)`).
4. **Accrual over a year.** Using `travelTo` + `freezeTime`, table-test leave accrual at months 1, 6, 12, and 13 (cap), including an unpaid-leave month that must not accrue.
5. **Coverage audit.** Generate the HTML report for `app/Domain/Payroll`, find one uncovered branch, write the missing dataset case, then run Infection — record the mutation score before and after.

## Mini Project

Build and test a **Payroll Dispatch Pipeline**:

- `RunPayroll` action: locks attendance, computes net pay per active employee (pure calculator from Lesson 1), dispatches a `GeneratePayslip` batch on the `payroll` queue, then `NotifyFinance`.
- Bank transfers go through a `BankTransferGateway` interface (mocked); FX conversion through `FxRateClient` (`Http::fake` with retries); payslip emails via queued notifications (`Notification::fake`).
- Tests must include: chain/batch assertions, exact-amount mock expectations, a retry test, a time-travel test for a mid-month joiner's pro-rata, and a coverage gate `--min=95` on `app/Domain/Payroll` in a dedicated CI job.

## Enterprise Project Example

HRMS month-end close, exercising every technique in one flow:

```php
it('closes the month end (orchestration only)', function () {
    $this->travelTo('2026-07-31 23:00');
    Bus::fake();
    Notification::fake();
    Http::fake(['api.fx.test/*' => Http::response(['rate' => 1.084])]);
    $this->mock(BankTransferGateway::class, fn ($m) =>
        $m->shouldReceive('bulkTransfer')->once()
          ->withArgs(fn (TransferBatch $b) => $b->totalCents() > 0 && $b->currency === 'EUR')
          ->andReturn(BatchReceipt::accepted('BT-9931')));

    $tenant = Tenant::factory()->create();
    Employee::factory()->count(5)->active()->recycle($tenant)->create();
    Employee::factory()->terminated()->recycle($tenant)->create();

    app(MonthEndCloser::class)->close($tenant, '2026-07');

    Bus::assertBatched(fn ($batch) => $batch->jobs->count() === 5);
});
```

Complementary tests run the batch jobs for real (no `Bus::fake`) against `LeaveRequest`/`Invoice` fixtures to verify effects — orchestration and execution are tested separately, on purpose.

## Interview Questions

1. **Mock vs stub vs fake — one sentence each?**
   A stub returns canned data (verifies nothing); a mock carries pre-set expectations that fail the test if unmet; a fake is a real but lightweight implementation you assert state against.

2. **What does `Queue::fake()` change and what does it prove?**
   The queue manager is replaced with a recorder; jobs never execute. It proves *dispatch* (class, queue, payload, count) — the job's own behavior needs its own test where you run the job directly.

3. **Why is `Event::fake()` without arguments risky?**
   It also fakes Eloquent model events, silently disabling observers your setup relies on. Scope it (`Event::fake([SpecificEvent::class])`) or use `Event::fakeExcept`.

4. **When is heavy mocking a design smell?**
   When a test needs many mocks, mocks its own domain objects, or mocks the ORM — the class under test has too many collaborators or is welded to infrastructure. The fix is architectural (extract, invert dependencies), not more Mockery.

5. **What does `Http::preventStrayRequests()` do and why is it non-negotiable?**
   Any HTTP request not matched by a fake throws. Without it, an unfaked endpoint means CI silently calls real vendors — cost, flakes, and potential data leakage.

6. **How does `travelTo` interact with the database's clock?**
   It only changes Carbon's notion of now inside PHP. SQL `NOW()` and `time()` are untouched — date-critical logic should therefore derive timestamps in PHP (or accept an injected clock), not in SQL defaults.

7. **Line coverage is 95% on the payroll module. Are you safe?**
   Not by itself — coverage proves execution, not assertion quality. Pair it with mutation testing (Infection): if mutants like `>=` → `>` survive, assertions are too weak regardless of coverage.

8. **What does factory `recycle()` solve?**
   It reuses an existing model wherever the factory graph would create a new one — one shared `Tenant` across employees, leave requests, and invoices — preserving invariants and cutting insert volume.

## Laravel Documentation References

- Mocking — https://laravel.com/docs/12.x/mocking
- Interacting with Time — https://laravel.com/docs/12.x/mocking#interacting-with-time
- Queues: Testing — https://laravel.com/docs/12.x/queues#testing
- Notifications: Testing — https://laravel.com/docs/12.x/notifications
- HTTP Client: Testing — https://laravel.com/docs/12.x/http-client#testing
- Eloquent Factories — https://laravel.com/docs/12.x/eloquent-factories

## Additional Resources

- Mockery documentation — https://docs.mockery.io
- Infection mutation testing — https://infection.github.io
- PCOV coverage driver — https://github.com/krakjoe/pcov
- Martin Fowler, "Mocks Aren't Stubs" — https://martinfowler.com/articles/mocksArentStubs.html
- Pest coverage docs — https://pestphp.com/docs/test-coverage
