# Phase 16 · Lesson 2 — Services, Actions, DTOs & Repositories

> **Phase 16 — Enterprise Architecture** · Estimated time: **5 hours**

## Learning Objectives

- [ ] Build stateless service classes that own transaction boundaries
- [ ] Implement single-purpose Action classes and compose them into workflows
- [ ] Make actions queueable without duplicating business logic
- [ ] Design readonly DTOs with `fromRequest()` factories and explain why they beat arrays
- [ ] Evaluate `spatie/laravel-data` and decide when it earns its dependency
- [ ] Give the honest assessment of the Repository pattern — when it pays and when it's ceremony
- [ ] Use query classes as a lighter alternative to repositories

## Why This Topic Exists

Once business logic leaves controllers (Lesson 1), it needs somewhere to live — and "somewhere" without conventions becomes a new mess: `Services/` folders full of 1,000-line god classes, methods passing `array $data` where nobody knows which keys exist, and repository layers that wrap Eloquent one-to-one while adding nothing.

This lesson gives you four named tools — **services, actions, DTOs, repositories/query classes** — with sharp definitions of what each is for, so your team makes the same structural decision given the same problem. Consistency is the real deliverable: an HRMS maintained for eight years by rotating developers survives on predictable structure, not clever structure.

## Theory

### 1. Service classes — stateless orchestrators with transaction boundaries

A service groups *related* use cases around one domain concept and owns the **transaction boundary** — the guarantee that a multi-step business operation commits or rolls back as a unit.

```php
namespace App\Domains\Leave\Services;

final class LeaveApplicationService
{
    public function __construct(
        private LeaveBalanceCalculator $balances,
        private HolidayCalendar $holidays,
    ) {}

    public function apply(Employee $employee, LeaveRequestData $data): LeaveRequest
    {
        $workingDays = $this->holidays->workingDaysBetween($data->startsAt, $data->endsAt);

        $this->balances->assertSufficient($employee, $data->type, $workingDays);

        return DB::transaction(function () use ($employee, $data, $workingDays) {
            $leave = $employee->leaveRequests()->create([
                'type'      => $data->type,
                'starts_at' => $data->startsAt,
                'ends_at'   => $data->endsAt,
                'days'      => $workingDays,
                'status'    => LeaveStatus::Pending,
            ]);

            $employee->leaveLedger()->create([
                'leave_request_id' => $leave->id,
                'delta_days'       => -$workingDays,
                'reason'           => LedgerReason::Reserved,
            ]);

            LeaveRequestSubmitted::dispatch($leave);

            return $leave;
        });
    }

    public function cancel(LeaveRequest $leave): void { /* ... */ }
    public function reschedule(LeaveRequest $leave, LeaveRequestData $data): LeaveRequest { /* ... */ }
}
```

Non-negotiable rules for services:

1. **Stateless.** No mutable properties set by one method and read by another. A service resolved from the container must behave identically on call 1 and call 1,000 — this is what makes it safe under Octane/queue workers and trivially testable.
2. **Transaction boundary lives here**, not in controllers (too shallow — they don't know the business unit of work) and not deep inside models (too fragmented — nested writes each opening their own transaction can't roll back together).
3. **Constructor dependencies only.** If a method needs something no other method needs, that method probably wants to be an action.

The transaction placement picture:

```
Controller           ── knows HTTP, not the unit of work      ✗
  └─ Service.apply() ── knows exactly which writes are atomic ✓ DB::transaction here
        ├─ create leave request      ┐
        ├─ create ledger entry       │ one atomic unit
        └─ dispatch event            ┘ (use afterCommit listeners)
```

### 2. Action classes — one use case, one class

When a service grows past 3–4 methods or its methods stop sharing dependencies, split into **actions**: one class, one public method, named as an imperative sentence.

```php
namespace App\Domains\Leave\Actions;

final class ApproveLeaveRequestAction
{
    public function __construct(
        private LeaveBalanceCalculator $balances,
    ) {}

    public function execute(LeaveRequest $leave, Employee $approver): LeaveRequest
    {
        if (! $leave->isPending()) {
            throw new LeaveRequestNotPending($leave);
        }

        return DB::transaction(function () use ($leave, $approver) {
            $this->balances->confirmReservation($leave);

            $leave->update([
                'status'      => LeaveStatus::Approved,
                'approved_by' => $approver->id,
                'approved_at' => now(),
            ]);

            LeaveApproved::dispatch($leave);

            return $leave->refresh();
        });
    }
}
```

**Composability** — actions call actions, which is how workflows stay flat:

```php
final class BulkApproveLeaveRequestsAction
{
    public function __construct(private ApproveLeaveRequestAction $approve) {}

    /** @param Collection<int, LeaveRequest> $leaves */
    public function execute(Collection $leaves, Employee $approver): BulkApprovalResult
    {
        $results = $leaves->map(function (LeaveRequest $leave) use ($approver) {
            try {
                return ApprovalOutcome::approved($this->approve->execute($leave, $approver));
            } catch (LeaveDomainException $e) {
                return ApprovalOutcome::skipped($leave, $e->getMessage());
            }
        });

        return new BulkApprovalResult($results);
    }
}
```

**Queueable actions.** Keep the action synchronous and pure; make the *job* a thin wrapper. Business logic stays in one place, and the same action serves web, CLI, and queue:

```php
final class ApproveLeaveRequestJob implements ShouldQueue
{
    use Queueable;

    public function __construct(
        public LeaveRequest $leave,      // SerializesModels re-fetches fresh
        public Employee $approver,
    ) {}

    public function handle(ApproveLeaveRequestAction $action): void
    {
        $action->execute($this->leave, $this->approver);
    }
}
```

(Alternative: `spatie/laravel-queueable-action` lets you call `$action->onQueue()->execute(...)` directly — same idea, less boilerplate, one more dependency.)

**Service vs action decision table:**

| Signal | Use |
|---|---|
| 2–4 tightly related operations sharing dependencies | Service |
| Operation is invoked from web + queue + CLI | Action |
| Workflow composes smaller steps | Action calling actions |
| Team is large / codebase long-lived | Prefer actions (grep-ability: one file per use case) |

### 3. DTOs — typed data across boundaries

A Data Transfer Object is an immutable, typed bag of values that crosses a boundary (HTTP → domain, queue payload → handler). PHP 8.2+ makes them cheap:

```php
namespace App\Domains\Leave\DTOs;

final readonly class LeaveRequestData
{
    public function __construct(
        public LeaveType $type,
        public CarbonImmutable $startsAt,
        public CarbonImmutable $endsAt,
        public ?string $reason = null,
    ) {
        if ($this->endsAt->lt($this->startsAt)) {
            throw new InvalidArgumentException('endsAt must be on/after startsAt');
        }
    }

    public static function fromRequest(StoreLeaveRequestRequest $request): self
    {
        return new self(
            type:     LeaveType::from($request->validated('type')),
            startsAt: CarbonImmutable::parse($request->validated('starts_at')),
            endsAt:   CarbonImmutable::parse($request->validated('ends_at')),
            reason:   $request->validated('reason'),
        );
    }

    public function days(): int
    {
        return $this->startsAt->diffInWeekdays($this->endsAt) + 1;
    }
}
```

**Why DTOs beat arrays:**

| `array $data` | DTO |
|---|---|
| Keys are stringly-typed; typos fail at runtime, silently | Properties fail at construction, loudly |
| No IDE autocomplete, no static analysis | Full phpstan/IDE support |
| Shape is implicit — read every caller to learn it | Shape is the constructor signature |
| Anyone can mutate it in flight | `readonly` — what you validated is what arrives |
| Values arrive as strings ('2026-03-01') | Values arrive as domain types (CarbonImmutable, enums) |
| Refactoring a key = project-wide grep and prayer | Rename refactor is mechanical |

**`spatie/laravel-data` overview.** For apps with many DTOs, the package adds: automatic `from()` creation (requests, models, arrays), validation-rule generation from property types, TypeScript type export (gold for Inertia + Vue), lazy/optional properties, and collection casting. Trade-off: a meta-programming dependency and some magic. Rule of thumb — plain readonly classes for a handful of DTOs; `laravel-data` once DTOs number in the dozens or you want end-to-end types into Vue.

```php
use Spatie\LaravelData\Data;

class LeaveRequestData extends Data
{
    public function __construct(
        public LeaveType $type,
        public CarbonImmutable $starts_at,
        public CarbonImmutable $ends_at,
        public ?string $reason,
    ) {}
}

// Controller: LeaveRequestData::from($request) — validation + casting derived
// artisan typescript:transform → interface LeaveRequestData { ... } for Vue
```

### 4. The Repository pattern — the honest take

A repository mediates between domain and data mapping. The **honest** assessment for Laravel:

**Eloquent already is your data layer.** Active Record means `LeaveRequest::where(...)` *is* the repository for 90% of apps. Wrapping every Eloquent call in `$this->repo->findById($id)` adds a layer that must be maintained, mocked, and taught — and because Eloquent models leak through the interface anyway (you return `LeaveRequest` objects), you rarely get true persistence independence.

**Where repositories genuinely pay:**

1. **Swappable data sources.** The data really does come from two places — e.g., employee records from the local DB for most tenants but from an external HR API for enterprise tenants with SAP.
2. **Complex query encapsulation.** A gnarly reporting query (CTEs, unions, window functions) that multiple consumers need — hide it behind an intention-revealing method.
3. **Contract testing at a real boundary.** You ship a module consumed by other teams and the persistence contract must be explicit.

```php
namespace App\Domains\Payroll\Contracts;

interface InvoiceRepository
{
    public function findOverdueForTenant(Tenant $tenant, int $graceDays = 7): Collection;
    public function totalOutstanding(Tenant $tenant): Money;
    public function save(Invoice $invoice): void;
}
```

```php
namespace App\Domains\Payroll\Repositories;

final class EloquentInvoiceRepository implements InvoiceRepository
{
    public function findOverdueForTenant(Tenant $tenant, int $graceDays = 7): Collection
    {
        return Invoice::query()
            ->where('tenant_id', $tenant->id)
            ->where('status', InvoiceStatus::Issued)
            ->where('due_at', '<', now()->subDays($graceDays))
            ->orderBy('due_at')
            ->get();
    }

    public function totalOutstanding(Tenant $tenant): Money
    {
        $cents = Invoice::query()
            ->where('tenant_id', $tenant->id)
            ->whereIn('status', [InvoiceStatus::Issued, InvoiceStatus::PartiallyPaid])
            ->sum(DB::raw('total_cents - paid_cents'));

        return Money::ofMinor($cents, $tenant->currency);
    }

    public function save(Invoice $invoice): void
    {
        $invoice->save();
    }
}
```

**Where it's ceremonial (skip it):** a `UserRepository` whose methods are `find`, `all`, `create`, `update`, `delete`, each one line of Eloquent, with a single implementation. That is Eloquent with extra steps — you lose scopes, relations, and lazy loading ergonomics, and gain nothing.

### 5. Query classes — the lighter alternative

For "complex read, single data source" — the most common case — skip the interface and write a dedicated query class:

```php
namespace App\Domains\Leave\Queries;

final class PendingApprovalsQuery
{
    public function forManager(Employee $manager): Builder
    {
        return LeaveRequest::query()
            ->whereIn('employee_id', $manager->directReports()->select('id'))
            ->where('status', LeaveStatus::Pending)
            ->with(['employee:id,name,department_id', 'employee.department:id,name'])
            ->orderBy('starts_at');
    }
}

// Controller: $query->forManager($user->employee)->paginate(25)
// Export job: $query->forManager($manager)->lazy()->each(...)
```

Returning `Builder` keeps composition open (paginate vs lazy vs count) while the *intent* and the join/filter logic live in one tested place. This is the 80% tool; full repositories are the 20% tool.

```
Read complexity → low ──────────────────────────→ high
                  │                                │
   inline Eloquent│   model scopes   query classes │ repository (+interface
   in controller  │                                │  only if source can swap)
```

## Real-World Use Cases

- **HRMS:** `LeaveApplicationService` (apply/cancel/reschedule share balance + calendar deps); `RunPayrollAction` composed of `CalculateGrossPayAction`, `ApplyDeductionsAction`, `GeneratePayslipAction`; `PendingApprovalsQuery` powering both the manager dashboard and a daily digest email.
- **ERP:** `InvoiceRepository` with Eloquent + `LegacyOracleInvoiceRepository` implementations during a two-year ERP migration — the dual-source case that justifies the interface.
- **CRM:** `ImportLeadsAction` reused by CSV upload (web), `leads:import` (CLI), and a Zapier webhook (queue) — one implementation, three entry points.
- **SaaS billing:** `SubscriptionData` DTO generated by `laravel-data`, exported to TypeScript so the Vue pricing page and the backend share one type definition.

## Best Practices

| Practice | Why |
|---|---|
| Actions/services return domain objects or result DTOs, never `array` | Callers get types; refactors stay mechanical |
| One `DB::transaction` per use case, owned by the outermost action/service | Nested ad-hoc transactions hide partial-commit bugs |
| Dispatch events inside the transaction, make listeners `afterCommit` | Listeners never see uncommitted (or rolled-back) state |
| DTO constructors validate *invariants* (end ≥ start); FormRequests validate *input* | Two different failure classes: 422 vs programmer error |
| Name actions `VerbNounAction`, queries `NounPurposeQuery` | Grep-ability across a large codebase |
| Repositories only at genuine seams (dual source, external system) | Avoids the ceremonial-wrapper anti-pattern |
| Keep `execute()` as the single public method of an action | Enforces single purpose; simplifies decorators/queueing |

## Common Mistakes

**Mistake 1 — Stateful service**

```php
// ❌ setEmployee() then apply(): order-dependent, unsafe under Octane
class LeaveApplicationService
{
    private Employee $employee;
    public function setEmployee(Employee $e): void { $this->employee = $e; }
    public function apply(LeaveRequestData $data): LeaveRequest { /* uses $this->employee */ }
}
```

```php
// ✅ Everything a method needs arrives as a parameter
public function apply(Employee $employee, LeaveRequestData $data): LeaveRequest
```

**Mistake 2 — Passing arrays through the domain**

```php
// ❌ What keys? What types? Who knows.
$service->apply($employee, $request->all());
```

```php
// ✅ Typed at the boundary
$service->apply($employee, LeaveRequestData::fromRequest($request));
```

**Mistake 3 — Ceremonial repository**

```php
// ❌ One-line pass-throughs, one implementation, interface for "testability"
interface EmployeeRepositoryInterface { public function find(int $id): ?Employee; }
class EmployeeRepository implements EmployeeRepositoryInterface
{
    public function find(int $id): ?Employee { return Employee::find($id); }
}
```

```php
// ✅ Just use Eloquent; add a query class when a read gets complex
Employee::findOrFail($id);
```

**Mistake 4 — Event listeners firing before commit**

```php
// ❌ Listener queues an email referencing a row that may roll back
DB::transaction(function () use ($leave) {
    $leave->approve();
    LeaveApproved::dispatch($leave);   // queued listener may run pre-commit
});
```

```php
// ✅ Listener declares afterCommit (or job uses ShouldQueueAfterCommit)
class SendApprovalEmail implements ShouldQueue
{
    public bool $afterCommit = true;
    // ...
}
```

## Performance Considerations

- **Transaction width = lock time.** Do slow work (HTTP calls, PDF rendering) *outside* `DB::transaction`; keep only the writes inside. A payroll run holding row locks while calling a payment API will deadlock under concurrency.
- Query classes returning `Builder` let each caller pick the right execution: `paginate()` for UI, `lazy()`/`cursor()` for exports — the 100k-row report never materializes in memory.
- DTO hydration cost is negligible; `laravel-data`'s reflection has measurable overhead in tight loops (thousands of objects) — for bulk imports, hydrate plain readonly DTOs or arrays deliberately.
- Composed actions each opening their own transaction are fine (they join the outer one), but be aware `DB::transaction` nesting uses savepoints — deep nesting on MySQL adds round trips.

## Security Considerations

- DTO factories consume `$request->validated(...)` only — never `$request->all()` — so unvalidated keys physically cannot reach the domain.
- Re-assert authorization-critical invariants inside actions (`$leave->isPending()`, tenant ownership): queue workers and artisan commands do not pass through route middleware or policies.
- Result DTOs returned to Inertia are your serialization boundary — expose `EmployeeSummaryData` (name, department) rather than the full model, avoiding accidental leakage of `salary_cents` or `ssn_encrypted` via `toArray()`.
- Jobs wrapping actions serialize model identifiers; validate on `handle()` that the re-fetched model still belongs to the expected tenant (records can be re-assigned or deleted between dispatch and execution).

## Hands-On Exercises

1. **Service extraction.** Build `LeaveApplicationService` with `apply()` and `cancel()`, transaction-wrapped, ledger entries included. Feature-test that a failure in the ledger write rolls back the leave request.
2. **Action composition.** Implement `ApproveLeaveRequestAction` and `BulkApproveLeaveRequestsAction`. Bulk approval must continue past individual failures and return a result DTO listing approved/skipped with reasons.
3. **DTO discipline.** Write `LeaveRequestData` as a plain readonly class with `fromRequest()`, an invariant check, and a `days()` method. Add a phpstan level-8 pass over the domain folder.
4. **Repository at a real seam.** Define `InvoiceRepository` with `EloquentInvoiceRepository` and an `InMemoryInvoiceRepository` for unit tests. Write one contract test class that runs against both implementations (a data provider supplying each binding).
5. **Query class + two consumers.** Build `PendingApprovalsQuery` and consume it from a paginated Inertia page and a `lazy()`-driven CSV export command. Assert via query log that the export never loads more than one chunk into memory.

## Mini Project

**Build: the leave module's application layer, end to end.**

Requirements checklist:

- [ ] `LeaveRequestData` DTO (readonly, `fromRequest`, invariant validation)
- [ ] `LeaveApplicationService::apply()` with transaction + ledger write
- [ ] `ApproveLeaveRequestAction`, `RejectLeaveRequestAction`, `BulkApproveLeaveRequestsAction`
- [ ] `ApproveLeaveRequestJob` thin wrapper; approval works identically sync and queued
- [ ] `PendingApprovalsQuery` powering dashboard + digest email
- [ ] Events dispatched in-transaction; all queued listeners `afterCommit`
- [ ] 90%+ coverage on the domain folder; zero direct `Request` usage below controllers

## Enterprise Project Example

Payroll run in an HRMS — every pattern from this lesson in one flow:

```
POST /payroll/runs                      php artisan payroll:run --period=2026-07
        │                                        │
        ▼                                        ▼
 PayrollRunController ──────────────▶ StartPayrollRunAction.execute(PayrollPeriodData)
                                           │  DB::transaction
                                           │    ├─ create PayrollRun (status: processing)
                                           │    └─ dispatch ProcessEmployeePayrollJob × N (afterCommit)
                                           ▼
                          ProcessEmployeePayrollJob.handle(CalculatePayslipAction)
                                           │
                                           ├─ GrossPayCalculator (pure class)
                                           ├─ DeductionRulesQuery (query class)
                                           └─ create Payslip + ledger rows (transaction)
```

```php
final readonly class PayrollPeriodData
{
    public function __construct(
        public Tenant $tenant,
        public CarbonImmutable $periodStart,
        public CarbonImmutable $periodEnd,
    ) {}
}

final class StartPayrollRunAction
{
    public function __construct(private ActiveEmployeesQuery $employees) {}

    public function execute(PayrollPeriodData $period): PayrollRun
    {
        return DB::transaction(function () use ($period) {
            $run = PayrollRun::create([
                'tenant_id'    => $period->tenant->id,
                'period_start' => $period->periodStart,
                'period_end'   => $period->periodEnd,
                'status'       => PayrollRunStatus::Processing,
            ]);

            $this->employees->forTenant($period->tenant)
                ->pluck('id')
                ->each(fn (int $employeeId) =>
                    ProcessEmployeePayrollJob::dispatch($run->id, $employeeId)->afterCommit()
                );

            return $run;
        });
    }
}
```

Schema sketch:

```sql
payroll_runs (id, tenant_id, period_start, period_end, status, ...)
payslips     (id, tenant_id, payroll_run_id, employee_id,
              gross_cents, deductions_cents, net_cents, ...)
```

The controller and CLI command are five lines each; the entire business is in actions, calculators, and query classes — testable without HTTP, reusable from any entry point.

## Interview Questions

1. **Why must services be stateless?** Container-resolved services may be reused across requests (Octane) and across jobs in a worker; instance state written by one call leaks into the next. Statelessness also makes behavior a pure function of arguments — trivially testable.
2. **Where does the DB transaction belong and why?** In the outermost use-case class (action/service): the controller doesn't know the business unit of work, and the model is too granular to roll back sibling writes. One boundary per use case, slow I/O kept outside it.
3. **What concretely do DTOs buy over associative arrays?** Compile-time shape (constructor signature), static analysis and autocomplete, immutability, domain types instead of strings, and loud failure at construction instead of silent `null` on a typoed key.
4. **When would you introduce a repository in Laravel, honestly?** Only at genuine seams: dual data sources (DB + external API/legacy system), heavy query encapsulation shared by many consumers, or explicit contracts between teams. Wrapping Eloquent CRUD one-to-one with a single implementation is ceremony.
5. **How do you queue an action without duplicating logic?** Keep the action synchronous; add a thin `ShouldQueue` job whose `handle()` resolves the action and calls `execute()`. Web, CLI, and queue all share one implementation.
6. **Why dispatch events inside the transaction but handle them afterCommit?** Dispatching inside keeps event emission atomic with state change; `afterCommit` listeners guarantee consumers only observe committed data — otherwise a queued email can reference a rolled-back row.
7. **Difference between a query class and a scope?** A scope lives on the model and suits single-model, reusable filters. A query class is a standalone unit for multi-model/complex reads with its own dependencies and tests, and returning `Builder` keeps execution strategy (paginate/lazy) with the caller.
8. **How does `spatie/laravel-data` change the Inertia + Vue workflow?** DTOs become the single source of truth: validation rules derive from property types, and TypeScript definitions are generated from the same classes, so backend and Vue props cannot drift.

## Laravel Documentation References

- https://laravel.com/docs/12.x/container — resolving actions/services with dependencies
- https://laravel.com/docs/12.x/database#database-transactions — `DB::transaction`
- https://laravel.com/docs/12.x/queues#jobs-and-database-transactions — `afterCommit`
- https://laravel.com/docs/12.x/events — events and queued listeners
- https://laravel.com/docs/12.x/validation#form-request-validation — `validated()` as DTO input
- https://laravel.com/docs/12.x/eloquent#query-scopes — scopes vs query classes

## Additional Resources

- *Laravel Beyond CRUD* — Spatie (the actions/DTO playbook this lesson pragmatizes)
- *Patterns of Enterprise Application Architecture* — Martin Fowler (Repository, DTO, Unit of Work origins)
- Package: `spatie/laravel-data` — DTOs with validation + TypeScript export
- Package: `spatie/laravel-queueable-action` — queueable action ergonomics
- Package: `spatie/typescript-transformer` — end-to-end types for Inertia/Vue
- Article: "You don't need a repository in Laravel" debates — read both sides (e.g., posts by Adel Fayzrakhmanov and counterpoints) and form the seam-based view taught here
