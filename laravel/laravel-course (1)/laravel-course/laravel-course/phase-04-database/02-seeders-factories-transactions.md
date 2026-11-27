# Phase 4 · Lesson 2 — Seeders, Factories & Transactions

> **Phase 4 — Database** · Estimated time: **5 hours**

## Learning Objectives

- [ ] Build ordered, environment-aware, idempotent seeders that are safe to re-run in production
- [ ] Master factories: definitions, states, sequences, relationship helpers, and callbacks
- [ ] Use `DB::transaction()` correctly, including manual control, nesting, and savepoints
- [ ] Handle deadlocks with the retry `attempts` argument and understand when retries are safe
- [ ] Avoid the transactions-plus-queues race condition using `afterCommit` and `dispatchAfterCommit`
- [ ] Know exactly what happens on rollback — and what does not get rolled back

## Why This Topic Exists

Three separate problems share this lesson because they all revolve around controlled data mutation:

1. **Seeders** exist because "set up the database by hand" does not scale past one developer. Reference data (leave types, tax brackets, roles) must be identical in every environment, and demo data must be reproducible for QA and sales demos.
2. **Factories** exist because tests need realistic object graphs — an `Invoice` with a `Customer`, lines, and a `Tenant` — in two lines, not forty lines of manual inserts that break every time the schema grows a column.
3. **Transactions** exist because business operations span multiple rows. Approving a leave request means updating the request, decrementing a balance, and writing an audit row. If the server dies between steps two and three, you have corrupted payroll-relevant data. Transactions make multi-step operations all-or-nothing.

The subtle intersection — jobs dispatched inside transactions that run before the commit — has caused production incidents at almost every Laravel shop. This lesson covers it head-on.

## Theory

### 1. Seeders: Structure and Ordering

`DatabaseSeeder` is the entry point; it orchestrates order explicitly, because foreign keys make order matter:

```php
class DatabaseSeeder extends Seeder
{
    public function run(): void
    {
        $this->call([
            RoleSeeder::class,          // no dependencies
            LeaveTypeSeeder::class,     // no dependencies
            TenantSeeder::class,
            DepartmentSeeder::class,    // needs tenants
            EmployeeSeeder::class,      // needs departments
            LeaveRequestSeeder::class,  // needs employees + leave types
        ]);
    }
}
```

```bash
php artisan db:seed                        # runs DatabaseSeeder
php artisan db:seed --class=LeaveTypeSeeder
php artisan migrate:fresh --seed           # rebuild + seed (dev only)
php artisan db:seed --force                # required in production
```

### 2. Environment-Specific and Idempotent Seeders

Split seed data into two categories and treat them completely differently:

- **Reference data** (leave types, roles, countries): belongs in every environment including production; must be idempotent.
- **Demo/fake data** (500 fake employees): local, CI, and staging only; never production.

```php
class DatabaseSeeder extends Seeder
{
    public function run(): void
    {
        // Reference data: every environment, always safe to re-run
        $this->call([
            RoleSeeder::class,
            LeaveTypeSeeder::class,
        ]);

        // Demo data: never in production
        if (! app()->environment('production')) {
            $this->call(DemoDataSeeder::class);
        }
    }
}
```

Idempotency means running the seeder twice produces the same database state. `updateOrCreate` / `upsert` keyed on a natural key is the standard tool:

```php
class LeaveTypeSeeder extends Seeder
{
    public function run(): void
    {
        $types = [
            ['code' => 'annual',    'name' => 'Annual Leave',    'days_per_year' => 20, 'is_paid' => true],
            ['code' => 'sick',      'name' => 'Sick Leave',      'days_per_year' => 10, 'is_paid' => true],
            ['code' => 'unpaid',    'name' => 'Unpaid Leave',    'days_per_year' => 0,  'is_paid' => false],
            ['code' => 'parental',  'name' => 'Parental Leave',  'days_per_year' => 90, 'is_paid' => true],
        ];

        foreach ($types as $type) {
            LeaveType::updateOrCreate(
                ['code' => $type['code']],   // natural key — never match on id
                $type
            );
        }
    }
}
```

Because it is idempotent, this seeder can run on **every deploy** — which is exactly how enterprises ship new reference data: add a row to the array, deploy, done. No hand-run SQL in production.

Tip: `WithoutModelEvents` trait on a seeder suppresses model events during seeding — you rarely want 500 "welcome email" observer firings while seeding demo employees.

### 3. Factories: Definitions

A factory describes how to build one valid model instance with fake data:

```php
class EmployeeFactory extends Factory
{
    public function definition(): array
    {
        return [
            'department_id' => Department::factory(),
            'employee_code' => strtoupper($this->faker->unique()->bothify('EMP-####')),
            'first_name'    => $this->faker->firstName(),
            'last_name'     => $this->faker->lastName(),
            'email'         => $this->faker->unique()->companyEmail(),
            'hired_on'      => $this->faker->dateTimeBetween('-8 years', '-1 month'),
            'employment_type' => 'full_time',
            'base_salary'   => $this->faker->numberBetween(45_000, 180_000),
        ];
    }
}
```

```php
Employee::factory()->create();                    // persist one
Employee::factory()->count(50)->create();         // persist fifty
Employee::factory()->make();                      // build without saving
Employee::factory()->create(['email' => 'cfo@acme.test']);  // override attributes
Employee::factory()->raw();                       // just the attribute array
```

### 4. Factory States

States name meaningful variations so tests read like requirements:

```php
class EmployeeFactory extends Factory
{
    public function terminated(): static
    {
        return $this->state(fn (array $attributes) => [
            'terminated_on' => $this->faker->dateTimeBetween($attributes['hired_on'], 'now'),
        ]);
    }

    public function contractor(): static
    {
        return $this->state(fn (array $attributes) => [
            'employment_type' => 'contractor',
            'annual_leave_days' => 0,
        ]);
    }

    public function manager(): static
    {
        return $this->afterCreating(function (Employee $employee) {
            $employee->department->update(['manager_id' => $employee->id]);
        });
    }
}

// Reads like a spec:
$exManager = Employee::factory()->manager()->terminated()->create();
```

### 5. Sequences

Sequences rotate values across a generated set — ideal for distributing records across parents or statuses:

```php
use Illuminate\Database\Eloquent\Factories\Sequence;

// Alternate statuses deterministically
LeaveRequest::factory()
    ->count(9)
    ->state(new Sequence(
        ['status' => 'pending'],
        ['status' => 'approved'],
        ['status' => 'rejected'],
    ))
    ->create();

// Sequence with a closure — index-aware
Employee::factory()
    ->count(30)
    ->state(new Sequence(
        fn (Sequence $sequence) => ['department_id' => Department::all()->random()->id],
    ))
    ->create();

// sequence() shorthand
Invoice::factory()->count(4)->sequence(
    ['currency' => 'USD'],
    ['currency' => 'EUR'],
)->create();
```

### 6. Relationships in Factories

```php
// Parent from child ("belongs to") — three equivalent styles
Employee::factory()
    ->for(Department::factory()->state(['name' => 'Engineering']))
    ->create();

Employee::factory()->forDepartment(['name' => 'Engineering'])->create(); // magic method

// Children from parent ("has many")
Department::factory()
    ->has(Employee::factory()->count(10))
    ->create();

Department::factory()->hasEmployees(10)->create();  // magic method

// Deep graphs in one expression
Tenant::factory()
    ->has(
        Department::factory()
            ->count(3)
            ->has(Employee::factory()->count(10))
    )
    ->create();

// Many-to-many with pivot data
Employee::factory()
    ->hasAttached(
        Project::factory()->count(2),
        ['role' => 'lead', 'allocated_percent' => 50]
    )
    ->create();

// Reuse ONE parent for many children (avoids 50 accidental departments)
$department = Department::factory()->create();
Employee::factory()->count(50)->for($department)->create();

// recycle(): reuse given models anywhere they appear in the graph
$tenant = Tenant::factory()->create();
Invoice::factory()->count(20)->recycle($tenant)->create();
```

`recycle()` is the enterprise workhorse: in a multi-tenant test, every factory in the graph that needs a `Tenant` reuses the one you passed, keeping the whole object graph inside one tenant.

### 7. Factory Callbacks

`afterMaking` and `afterCreating` run after build/persist — the place for derived data and required side-objects:

```php
class InvoiceFactory extends Factory
{
    public function configure(): static
    {
        return $this
            ->afterMaking(function (Invoice $invoice) {
                $invoice->number = $invoice->number ?? 'INV-'.now()->format('Y').'-'.fake()->unique()->numberBetween(1000, 99999);
            })
            ->afterCreating(function (Invoice $invoice) {
                InvoiceLine::factory()->count(3)->for($invoice)->create();
                $invoice->update([
                    'total_amount' => $invoice->lines()->sum(DB::raw('quantity * unit_price')),
                ]);
            });
    }
}
```

### 8. Database Transactions

The closure form commits on success and rolls back on any thrown exception:

```php
use Illuminate\Support\Facades\DB;

$leaveRequest = DB::transaction(function () use ($employee, $data) {
    $request = $employee->leaveRequests()->create($data);

    $employee->leaveBalance($data['leave_type_id'])
        ->decrement('remaining_days', $data['days_requested']);

    AuditLog::record('leave.requested', $request);

    return $request;   // returned from DB::transaction
});
```

Manual control when the flow cannot be expressed as one closure:

```php
DB::beginTransaction();

try {
    $invoice = Invoice::create($header);
    $invoice->lines()->createMany($lines);
    DB::commit();
} catch (\Throwable $e) {
    DB::rollBack();
    throw $e;   // never swallow — let the caller/handler see it
}
```

**Nesting and savepoints.** Nested `DB::transaction()` calls do not open real nested transactions (MySQL has none). Laravel tracks a transaction level: level 1 is a real `BEGIN`; deeper levels become `SAVEPOINT trans2`, `SAVEPOINT trans3`… An inner rollback rolls back to its savepoint only; the outer transaction decides the final fate.

```
DB::transaction A            ── BEGIN
   DB::transaction B         ── SAVEPOINT trans2
   (B throws)                ── ROLLBACK TO SAVEPOINT trans2
A continues, succeeds        ── COMMIT   (A's work persists; B's does not)
```

This matters when a service method that opens a transaction is called from another service that also opens one — the code composes safely, but an inner "rollback" does not abort the outer work unless the exception propagates.

**Deadlock retry.** MySQL resolves deadlocks by killing one transaction. The closure form accepts an attempts argument that re-runs the whole closure on deadlock:

```php
DB::transaction(function () use ($employeeIds) {
    // lock rows in a CONSISTENT ORDER to reduce deadlocks in the first place
    $employees = Employee::whereIn('id', $employeeIds)
        ->orderBy('id')
        ->lockForUpdate()
        ->get();

    foreach ($employees as $employee) {
        $employee->increment('annual_leave_days');
    }
}, attempts: 3);
```

Retries are only safe if the closure is free of non-database side effects — an email sent inside the closure goes out once per attempt.

### 9. Transactions + Queued Jobs: the afterCommit Trap

The classic race:

```php
DB::transaction(function () use ($data) {
    $invoice = Invoice::create($data);
    GenerateInvoicePdf::dispatch($invoice);   // ❌ dispatched IMMEDIATELY
});
```

```
Request process                     Queue worker
──────────────                      ────────────
BEGIN
INSERT invoices …
dispatch job  ────────────────────► picks up job
                                    Invoice::findOrFail($id)  ← NOT COMMITTED YET
COMMIT                              ModelNotFoundException / stale read
```

Fixes, in order of preference:

```php
// 1. Per-dispatch
GenerateInvoicePdf::dispatch($invoice)->afterCommit();

// 2. Per-job class
class GenerateInvoicePdf implements ShouldQueue
{
    public $afterCommit = true;
}

// 3. Global default in config/queue.php per connection
'redis' => [
    // ...
    'after_commit' => true,
],
```

With `afterCommit`, Laravel holds the job until the outermost transaction commits — and **discards it** if the transaction rolls back, which is almost always what the business logic intended. The same option exists for events (`ShouldDispatchAfterCommit`), listeners, mail, and notifications.

### 10. What Rollback Does Not Undo

A rollback reverts row changes — nothing else. It does not: un-send an email, un-call a payment API, un-write a file to S3, un-increment a Redis counter, or reset `AUTO_INCREMENT` (gaps in IDs after rollbacks are normal — never build logic that assumes contiguous IDs). Keep external side effects out of transactions, or defer them with `afterCommit`.

## Real-World Use Cases

- **HRMS**: `LeaveTypeSeeder` runs on every deploy to sync new leave categories; approving a leave request wraps request-update + balance-decrement + audit-log in one transaction with `attempts: 3` because managers bulk-approve concurrently.
- **ERP**: month-end invoice generation creates an `Invoice` plus 200 `InvoiceLine` rows atomically; the PDF job and the "invoice ready" customer email both use `afterCommit`.
- **CRM demo environments**: sales asks for "a realistic tenant with 50 customers, open deals and activity history" — one `DemoTenantSeeder` composed of factories with `recycle()` produces it in seconds.
- **Multi-tenant SaaS onboarding**: provisioning a tenant (tenant row + admin user + default settings + role assignments) is one transaction; a failure at any step leaves zero half-provisioned tenants.
- **Payroll run**: a deadlock-prone batch touching thousands of employee rows locks rows in `ORDER BY id` and relies on transaction retries for the residue.

## Best Practices

| Practice | Why |
|---|---|
| Reference-data seeders are idempotent (`updateOrCreate` on natural keys) | Safe to run on every deploy; no drift between environments |
| Gate demo data behind `app()->environment()` | Fake employees in production is a compliance incident |
| Never match seed rows on `id` | IDs differ across environments; codes/slugs do not |
| Keep transactions short — queries only | Locks held for the transaction's whole life block other writers |
| No HTTP calls, mail, or file I/O inside transactions | Rollback cannot undo them; latency stretches lock time |
| `afterCommit` on anything queued from transactional code | Kills the worker-reads-uncommitted-row race |
| Lock rows in consistent order (`orderBy('id')` + `lockForUpdate`) | Deadlock prevention beats deadlock retry |
| One factory state per business concept | `->terminated()->contractor()` reads like the spec it tests |
| Use `recycle()` for tenant-scoped test graphs | Prevents every sub-factory creating its own tenant |
| Rethrow after manual `DB::rollBack()` | Swallowed exceptions turn data corruption into silence |

## Common Mistakes

**Non-idempotent seeder** ❌

```php
public function run(): void
{
    Role::create(['name' => 'hr_admin']);   // second run: unique violation or duplicate
}
```

✅

```php
public function run(): void
{
    Role::updateOrCreate(['name' => 'hr_admin'], ['label' => 'HR Administrator']);
}
```

**Factory creating a new parent per child** ❌

```php
// 50 employees in 50 different departments — not what the test meant
Employee::factory()->count(50)->create();
```

✅

```php
$department = Department::factory()->create();
Employee::factory()->count(50)->for($department)->create();
```

**Dispatching inside a transaction without afterCommit** ❌

```php
DB::transaction(function () use ($data) {
    $invoice = Invoice::create($data);
    SendInvoiceEmail::dispatch($invoice);   // worker may beat the COMMIT
});
```

✅

```php
DB::transaction(function () use ($data) {
    $invoice = Invoice::create($data);
    SendInvoiceEmail::dispatch($invoice)->afterCommit();
});
```

**Swallowing the exception after rollback** ❌

```php
try {
    DB::beginTransaction();
    // ...
    DB::commit();
} catch (\Throwable $e) {
    DB::rollBack();
    Log::error($e->getMessage());   // caller believes the operation succeeded
}
```

✅

```php
} catch (\Throwable $e) {
    DB::rollBack();
    throw $e;
}
```

**Side effects inside a retried transaction** ❌

```php
DB::transaction(function () use ($employee) {
    $employee->decrementBalance();
    Mail::to($employee)->send(new BalanceChanged());  // sent once PER ATTEMPT
}, attempts: 3);
```

✅

```php
DB::transaction(function () use ($employee) {
    $employee->decrementBalance();
}, attempts: 3);

Mail::to($employee)->send(new BalanceChanged());   // after commit, outside
```

## Performance Considerations

- **Bulk seeding**: `Employee::factory()->count(10_000)->create()` fires 10k inserts and 10k model events. For volume, generate arrays with `->raw()` (or `make()`) and `DB::table('employees')->insert($chunks)` in chunks of 500–1000.
- **Transactions batch fsyncs**: wrapping 1 000 inserts in one transaction is dramatically faster than 1 000 autocommitted inserts (one durable commit instead of a thousand). Seeders benefit hugely.
- **But keep OLTP transactions small**: a transaction holding row locks for 3 seconds serializes every other writer touching those rows. Move computation out; keep only queries in.
- **`lockForUpdate` scope**: lock the narrowest set of rows possible, and always through an index — a locking read without an index gap-locks far more than you expect on MySQL.
- **Faker `unique()` degrades** as the pool exhausts; for very large datasets generate codes from a counter instead.
- **Deadlock retries are exponential pain at scale**: if a job needs `attempts: 5` to survive, redesign the locking order instead of raising the number.

## Security Considerations

- **Never seed real personal data**: HR demo databases with real employee names/salaries leak in screenshots and staging breaches. Faker only; GDPR applies to staging too.
- **Production seeding is deploy-pipeline-only**: developers should not have credentials to run `db:seed --force` by hand against production; the pipeline runs it with audited credentials.
- **Default passwords in seeders**: the classic `'password'` for every seeded user must never ship in reference seeders that run in production; gate any credentialed demo users behind non-production checks.
- **Factories in tests can bypass authorization**: creating an approved `LeaveRequest` via factory skips the policy checks a real approval requires — fine for setup, but never let a factory shortcut stand in for testing the authorization path itself.
- **Transaction retries can amplify abuse**: a retried closure that increments a login counter or writes an audit row triples entries under deadlock. Keep security-relevant counters idempotent or outside the retry loop.

## Hands-On Exercises

1. **Idempotent reference seeder**: Write `RoleSeeder` for six HR roles using `updateOrCreate` on `name`. Run it three times; assert row count stays six and updated labels propagate.
2. **Factory states and sequences**: Give `LeaveRequestFactory` `pending()`, `approved()` (sets `decided_at` and `approved_by`), and `rejected()` states. Seed 30 requests split evenly across statuses using a `Sequence`. Verify 10/10/10 with one query.
3. **Graph building with recycle**: Build one `Tenant` with 3 departments × 8 employees each, and 40 leave requests spread over those employees — all inside a single tenant using `recycle()`. Assert no second tenant exists.
4. **Transaction anatomy**: Implement `LeaveApprovalService::approve()` that updates the request, decrements `leave_balances.remaining_days`, and inserts an audit row in one `DB::transaction(..., attempts: 3)`. Write a test that forces an exception after the decrement and proves the balance is untouched.
5. **The afterCommit race, reproduced**: With a `database` queue driver and `after_commit => false`, dispatch a job inside a transaction that sleeps 2 seconds before commit while a worker runs. Observe the `ModelNotFoundException`, then fix it with `->afterCommit()` and prove the job now succeeds — and is discarded when the transaction rolls back.

## Mini Project

**"Demo Tenant Builder" — one command that provisions a realistic demo environment.**

Build `php artisan demo:build {--employees=50}` which internally uses seeders + factories.

Requirements checklist:

- [ ] Reference data (roles, leave types) seeded idempotently first
- [ ] One `Tenant` with 4 departments, N employees (option-driven), each with a leave balance per leave type
- [ ] 20% of employees terminated (state), 10% contractors (state)
- [ ] 100 leave requests with realistic date ranges, statuses via `Sequence`
- [ ] Entire build wrapped in a single transaction — a mid-build failure leaves an empty database
- [ ] Command refuses to run when `app()->environment('production')`
- [ ] Re-running the command tears down the previous demo tenant first (idempotent overall)
- [ ] Uses `recycle()` so exactly one tenant exists afterward — assert in a feature test

## Enterprise Project Example

Payroll disbursement in an HRMS — the canonical "must be atomic, must survive deadlocks, must not email before commit" flow:

```php
class PayrollDisbursementService
{
    public function disburse(PayrollRun $run): void
    {
        DB::transaction(function () use ($run) {
            $employees = $run->tenant->employees()
                ->active()
                ->orderBy('id')            // consistent lock order
                ->lockForUpdate()
                ->get();

            foreach ($employees as $employee) {
                $net = $this->calculator->netPay($employee, $run->period);

                $run->payslips()->create([
                    'employee_id' => $employee->id,
                    'gross_amount' => $net->gross,
                    'net_amount'   => $net->net,
                    'tax_amount'   => $net->tax,
                ]);
            }

            $run->update(['status' => 'disbursed', 'disbursed_at' => now()]);

            AuditLog::record('payroll.disbursed', $run);
        }, attempts: 3);

        // Only reached after COMMIT — and each job also declares afterCommit
        // for safety when this service is composed into a larger transaction.
        foreach ($run->payslips as $payslip) {
            SendPayslipNotification::dispatch($payslip)->afterCommit();
        }
    }
}
```

The corresponding test setup is two lines because the factories carry the weight:

```php
$run = PayrollRun::factory()
    ->for($tenant = Tenant::factory()->create())
    ->create();

Employee::factory()->count(25)->recycle($tenant)->create();
```

## Interview Questions

1. **How do you make a seeder safe to run in production on every deploy?**
   Make it idempotent: `updateOrCreate`/`upsert` keyed on a natural key (code/slug), never `create()` and never keyed on `id`. Gate demo data behind environment checks.

2. **What actually happens when you nest `DB::transaction()` calls on MySQL?**
   Only the outermost opens a real transaction; inner levels create savepoints (`SAVEPOINT trans2`…). An inner failure rolls back to its savepoint; the final commit/rollback belongs to the outermost level.

3. **When is the `attempts` argument to `DB::transaction` dangerous?**
   When the closure has non-database side effects (mail, HTTP, file writes) — each retry repeats them. Retries are only safe for pure database work.

4. **Explain the race between transactions and queued jobs, and its fix.**
   A job dispatched inside a transaction can be picked up by a worker before the commit, so the worker sees no row (or stale data). Fix with `->afterCommit()`, `public $afterCommit = true`, or `after_commit => true` on the queue connection — the job is held until commit and discarded on rollback.

5. **What is the difference between `for()` and `has()` in factories?**
   `for()` sets the parent of a belongs-to relation ("this employee is for this department"); `has()` creates children of a has-many relation ("this department has ten employees").

6. **What does `recycle()` solve?**
   Deep factory graphs where multiple nested factories each need the same parent (typically `Tenant`). Without it, each nested factory creates its own parent; `recycle($tenant)` makes every factory in the graph reuse the given instance.

7. **A transaction rolled back but the customer still received an email. Why?**
   The email was sent inside the transaction. Rollback reverts rows only — external side effects (mail, APIs, files, cache) are not transactional. Send after commit or use `afterCommit`-aware dispatching.

8. **Why do auto-increment IDs have gaps after rollbacks, and does it matter?**
   `AUTO_INCREMENT` values are allocated outside transactional rollback semantics for concurrency; a rolled-back insert burns its ID. It matters only if you wrongly treat IDs as a gapless sequence — invoice numbering needs its own counter table.

## Laravel Documentation References

- https://laravel.com/docs/12.x/seeding — seeders, `call()`, `WithoutModelEvents`
- https://laravel.com/docs/12.x/eloquent-factories — definitions, states, sequences, relationships, `recycle`
- https://laravel.com/docs/12.x/database#database-transactions — closure form, deadlock attempts, manual control
- https://laravel.com/docs/12.x/queues#jobs-and-database-transactions — `afterCommit` and `after_commit` config
- https://laravel.com/docs/12.x/eloquent#upserts — `updateOrCreate` / `upsert`

## Additional Resources

- Book: *Designing Data-Intensive Applications* (Martin Kleppmann) — chapter 7 on transactions and isolation is the best treatment in print
- Article: MySQL Reference Manual, "InnoDB Locking" and "Deadlocks" sections — read once per career, minimum
- Package: `fakerphp/faker` documentation — formatters you did not know existed (`iban`, `creditCardNumber`, locale-specific names)
- Package: `worksome/request-factories` — the factory pattern applied to form request test data
- Video: Laracasts "Eloquent Factories" and "Queues in Depth" series
- Article: "Laravel queues and database transactions" — the afterCommit pitfall write-ups on the official Laravel blog/News
