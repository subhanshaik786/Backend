# Phase 16 · Lesson 1 — SOLID Principles & Code Organization in Laravel

> **Phase 16 — Enterprise Architecture** · Estimated time: **4 hours**

## Learning Objectives

- [ ] Explain each SOLID principle in plain language and identify violations in Laravel code
- [ ] Refactor a fat controller into single-responsibility collaborators
- [ ] Design payment gateways that respect Open/Closed and Liskov Substitution
- [ ] Use interfaces and the service container to invert dependencies without ceremony
- [ ] Decide where business logic belongs — model, service, or action — with a defensible rule
- [ ] Recognize premature abstraction and know when to deliberately skip a pattern

## Why This Topic Exists

Laravel makes it trivially easy to ship features fast: a route, a controller method, some Eloquent calls, done. That speed is exactly why enterprise Laravel codebases rot. Nothing in the framework stops a controller from growing to 900 lines, or a `User` model from accumulating payroll logic, notification logic, and CSV export logic.

SOLID is not academic dogma. It is a set of pressure-tested answers to one question: **"When this code changes — and in an HRMS or ERP it will change monthly — how much of the system do I have to touch, retest, and risk breaking?"** Well-organized code localizes change. Badly organized code turns every payroll rule tweak into a regression lottery.

This lesson grounds each principle in a concrete Laravel refactor, then settles the perennial "fat model vs service class" argument pragmatically.

## Theory

### 1. Single Responsibility Principle (SRP) — the fat controller refactor

A class should have **one reason to change**. The classic Laravel violation is the controller that validates, authorizes, executes business logic, sends notifications, and formats responses.

**Before — one class, five reasons to change:**

```php
class LeaveRequestController extends Controller
{
    public function store(Request $request)
    {
        // Reason 1: validation rules change
        $validated = $request->validate([
            'employee_id' => 'required|exists:employees,id',
            'starts_at'   => 'required|date|after:today',
            'ends_at'     => 'required|date|after:starts_at',
            'type'        => 'required|in:annual,sick,unpaid',
        ]);

        // Reason 2: balance calculation rules change
        $employee = Employee::findOrFail($validated['employee_id']);
        $days = Carbon::parse($validated['starts_at'])
            ->diffInWeekdays(Carbon::parse($validated['ends_at'])) + 1;
        $taken = $employee->leaveRequests()
            ->where('type', 'annual')
            ->whereYear('starts_at', now()->year)
            ->where('status', 'approved')
            ->sum('days');
        if ($validated['type'] === 'annual' && ($taken + $days) > $employee->annual_leave_allowance) {
            return back()->withErrors(['ends_at' => 'Insufficient leave balance.']);
        }

        // Reason 3: persistence shape changes
        $leave = LeaveRequest::create([...$validated, 'days' => $days, 'status' => 'pending']);

        // Reason 4: notification policy changes
        $employee->manager->notify(new LeaveRequestedNotification($leave));

        // Reason 5: response format changes
        return redirect()->route('leave.index')->with('success', 'Leave requested.');
    }
}
```

**After — each concern in its own home:**

```php
class LeaveRequestController extends Controller
{
    public function store(
        StoreLeaveRequestRequest $request,          // validation
        SubmitLeaveRequest $submitLeaveRequest,     // business logic
    ) {
        $leave = $submitLeaveRequest->execute(
            LeaveRequestData::fromRequest($request) // typed input
        );

        return redirect()
            ->route('leave.index')
            ->with('success', "Leave request #{$leave->id} submitted.");
    }
}
```

```php
final class SubmitLeaveRequest
{
    public function __construct(
        private LeaveBalanceCalculator $balances,
    ) {}

    public function execute(LeaveRequestData $data): LeaveRequest
    {
        $this->balances->assertSufficient($data->employee, $data->type, $data->days());

        $leave = LeaveRequest::create([
            'employee_id' => $data->employee->id,
            'starts_at'   => $data->startsAt,
            'ends_at'     => $data->endsAt,
            'type'        => $data->type,
            'days'        => $data->days(),
            'status'      => LeaveStatus::Pending,
        ]);

        LeaveRequestSubmitted::dispatch($leave); // listeners handle notifications

        return $leave;
    }
}
```

The controller is now HTTP glue — nothing more. Balance rules live in `LeaveBalanceCalculator` and can be unit-tested without an HTTP request. Notifications are event listeners, so adding a Slack ping later touches zero existing classes.

```
HTTP Request
    │
    ▼
FormRequest ──── validation rules
    │
    ▼
Controller  ──── HTTP concerns only (thin)
    │
    ▼
Action/Service ─ business rules, transaction boundary
    │
    ├──▶ Model ──── persistence + domain state
    └──▶ Event ──── side effects (listeners: notify, audit, sync)
```

### 2. Open/Closed Principle (OCP) — payment gateways

Software should be **open for extension, closed for modification**: add new behavior by adding code, not editing working code.

**Before — every new gateway edits this switch:**

```php
class PayrollDisbursementService
{
    public function disburse(Invoice $invoice): void
    {
        switch ($invoice->tenant->payment_provider) {
            case 'stripe':
                // 30 lines of Stripe SDK calls
                break;
            case 'razorpay':
                // 30 lines of Razorpay SDK calls
                break;
            // Adding PayPal means editing (and re-testing) this class
        }
    }
}
```

**After — new gateways are new classes:**

```php
interface PaymentGateway
{
    public function charge(Money $amount, PaymentDetails $details): PaymentResult;
    public function refund(string $transactionId, Money $amount): PaymentResult;
}

final class StripeGateway implements PaymentGateway { /* ... */ }
final class RazorpayGateway implements PaymentGateway { /* ... */ }

class PayrollDisbursementService
{
    public function __construct(private PaymentGateway $gateway) {}

    public function disburse(Invoice $invoice): void
    {
        $result = $this->gateway->charge(
            $invoice->totalAsMoney(),
            PaymentDetails::forTenant($invoice->tenant),
        );

        $invoice->markPaid($result->transactionId);
    }
}
```

Bind per tenant in a service provider:

```php
$this->app->bind(PaymentGateway::class, function (Application $app) {
    return match ($app->make(TenantContext::class)->tenant()->payment_provider) {
        'stripe'   => $app->make(StripeGateway::class),
        'razorpay' => $app->make(RazorpayGateway::class),
    };
});
```

One `match` remains — but it lives in a composition root (the provider), which is *allowed* to change. Business code never does.

### 3. Liskov Substitution Principle (LSP) — subtypes must honor the contract

Any `PaymentGateway` implementation must be usable wherever the interface is expected, without the caller knowing which one it got. Violations are subtle:

```php
// ❌ LSP violation: throws for a documented, expected operation
final class BankTransferGateway implements PaymentGateway
{
    public function refund(string $transactionId, Money $amount): PaymentResult
    {
        throw new RuntimeException('Bank transfers cannot be refunded'); // surprise!
    }
}
```

Callers written against `PaymentGateway` now explode at runtime for one implementation. Fixes:

```php
// ✅ Option A: model the capability in the contract
interface PaymentGateway
{
    public function charge(Money $amount, PaymentDetails $details): PaymentResult;
}

interface RefundableGateway extends PaymentGateway
{
    public function refund(string $transactionId, Money $amount): PaymentResult;
}

// ✅ Option B: return a result object instead of throwing
public function refund(string $transactionId, Money $amount): PaymentResult
{
    return PaymentResult::unsupported('Bank transfers require manual reversal.');
}
```

The LSP litmus test: *could a caller with only the interface's docblock write correct code against every implementation?* If one implementation needs special-casing, the hierarchy is lying.

### 4. Interface Segregation Principle (ISP) — small contracts

Clients should not depend on methods they don't use. A common enterprise smell is the mega-interface:

```php
// ❌ Every consumer depends on all 9 methods; every fake must stub all 9
interface EmployeeRepositoryInterface
{
    public function find(int $id): ?Employee;
    public function all(): Collection;
    public function create(array $data): Employee;
    public function update(Employee $e, array $data): Employee;
    public function delete(Employee $e): void;
    public function findByDepartment(Department $d): Collection;
    public function exportToCsv(): string;
    public function syncToLdap(Employee $e): void;
    public function anonymizeForGdpr(Employee $e): void;
}
```

```php
// ✅ Segregated by consumer need
interface ResolvesEmployees   { public function find(int $id): ?Employee; }
interface ExportsEmployees    { public function exportToCsv(Collection $employees): string; }
interface AnonymizesEmployees { public function anonymize(Employee $employee): void; }
```

The GDPR job depends on `AnonymizesEmployees` only. Its test fake is three lines. When the export format changes, the GDPR job's dependency graph is untouched.

### 5. Dependency Inversion Principle (DIP) — the container is your inverter

High-level policy (leave approval rules) must not depend on low-level detail (Slack SDK, Stripe SDK). Both depend on abstractions. Laravel's container makes this nearly free:

```php
// Domain code depends on the abstraction it *owns*
namespace App\Domains\Leave\Contracts;

interface ManagerNotifier
{
    public function notifyPendingApproval(LeaveRequest $leave): void;
}
```

```php
// Infrastructure implements it
namespace App\Infrastructure\Notifications;

final class SlackManagerNotifier implements ManagerNotifier { /* ... */ }
```

```php
// AppServiceProvider (composition root)
$this->app->bind(ManagerNotifier::class, SlackManagerNotifier::class);
```

**Dependency direction rule:** arrows point *inward*, from volatile detail to stable policy.

```
 ┌────────────────────────────────────────────┐
 │  Infrastructure (Slack, Stripe, S3, LDAP)  │  volatile
 └───────────────┬────────────────────────────┘
                 │ implements
                 ▼
 ┌────────────────────────────────────────────┐
 │  Domain contracts + services + models      │  stable
 └────────────────────────────────────────────┘
      Domain code NEVER `use`s an SDK class.
```

Quick audit: `grep -r "use Stripe\\" app/Domains` should return nothing.

### 6. Where business logic belongs — the debate, settled pragmatically

The eternal argument: fat models (Rails heritage) vs anemic models + services (DDD heritage). The pragmatic ruling for enterprise Laravel:

| Logic type | Home | Example |
|---|---|---|
| State + invariants of **one** record | **Model** | `$leave->isPending()`, `$invoice->markPaid()`, accessors, casts |
| Query logic for one model | **Model scope / query class** | `LeaveRequest::pendingFor($manager)` |
| A use case touching **multiple** models / external systems | **Action or Service** | `ApproveLeaveRequestAction` (updates leave, decrements balance, notifies) |
| Pure calculation with no persistence | **Plain PHP class** | `ProRataSalaryCalculator` |
| Side effects reacting to a use case | **Event listener** | audit log entry on `LeaveApproved` |

Rules of thumb:

1. A model may know everything about *itself* and nothing about Slack, Stripe, or other aggregates' workflows.
2. If a method needs three injected dependencies, it is not a model method.
3. Controllers, jobs, and commands all call the *same* action — the use case has exactly one implementation.

### 7. When abstraction is premature

Every principle above has a cost: indirection. Skip the pattern when:

- **One implementation, no second in sight.** Don't create `EmployeeServiceInterface` with a single `EmployeeService` implementer "for testing" — Laravel can fake concretes fine, and Eloquent models are testable against a real database.
- **CRUD is really just CRUD.** A settings page that saves a row does not need an action, a DTO, and a repository. `$tenant->update($request->validated())` in the controller is *correct* code.
- **The abstraction would have one caller.** Extract when the second caller appears (job + controller), not before.

The rule: **abstract at proven change points** (payment providers change; leave rules change) **and at test pain points** (external HTTP APIs). Everywhere else, write the boring direct code and refactor when reality demands it — Laravel makes that refactor cheap.

## Real-World Use Cases

- **HRMS leave module:** `SubmitLeaveRequest`, `ApproveLeaveRequest`, `CancelLeaveRequest` actions share `LeaveBalanceCalculator`; the mobile API, Inertia web UI, and an HR bulk-import command all reuse them.
- **ERP invoicing:** `PaymentGateway` interface with Stripe/Razorpay/wire-transfer implementations chosen per tenant; adding a regional gateway for a new market is a new class + one binding line.
- **CRM lead routing:** routing strategies (`RoundRobinAssigner`, `TerritoryAssigner`, `LoadBalancedAssigner`) behind a `LeadAssigner` contract; each tenant configures which strategy runs.
- **Multi-tenant SaaS billing:** `TaxCalculator` contract with `EuVatCalculator`, `UsSalesTaxCalculator`, `GstCalculator` — compliance changes stay isolated per jurisdiction.

## Best Practices

| Practice | Why |
|---|---|
| Controllers ≤ ~20 lines per method, no business rules | Localizes HTTP concerns; use cases stay reusable |
| Name classes after use cases (`ApproveLeaveRequest`), not layers (`LeaveManager`) | Vocabulary matches the business; discoverability |
| Domain code never imports vendor SDK namespaces | DIP enforced mechanically; grep-auditable |
| Interfaces owned by the consumer's domain, not by the implementation | Keeps dependency arrows pointing inward |
| One composition root per concern (service providers) for bindings | The only place allowed to know about all implementations |
| Extract on the second caller, not the first | Avoids speculative abstraction |
| Enforce with tooling: `phpstan`, `deptrac`/`arkitect` layer rules in CI | Architecture that isn't enforced erodes |

## Common Mistakes

**Mistake 1 — "Service" as a junk drawer**

```php
// ❌ 1,400-line EmployeeService with 32 unrelated methods
class EmployeeService
{
    public function onboard(...) {}
    public function calculatePayroll(...) {}
    public function exportCsv(...) {}
    public function terminate(...) {}
    // ...
}
```

```php
// ✅ One class per use case
final class OnboardEmployee { public function execute(OnboardEmployeeData $data): Employee {} }
final class TerminateEmployee { public function execute(Employee $employee, TerminationData $data): void {} }
```

**Mistake 2 — Interface for everything**

```php
// ❌ Ceremony with zero benefit: one implementation, internal code
interface DepartmentServiceInterface { /* ... */ }
class DepartmentService implements DepartmentServiceInterface { /* ... */ }
```

```php
// ✅ Concrete class; introduce the interface when a second implementation exists
final class DepartmentTreeBuilder { /* ... */ }
```

**Mistake 3 — Logic leaking side effects into accessors**

```php
// ❌ Notification decision inside an accessor (runs on every serialization)
public function getShouldEscalateAttribute(): bool
{
    Notification::send($this->manager, new EscalationNotice($this)); // side effect!
    return $this->created_at->lt(now()->subDays(3));
}
```

```php
// ✅ Accessors are pure; side effects live in scheduled jobs/listeners
public function isOverdueForApproval(): bool
{
    return $this->status === LeaveStatus::Pending
        && $this->created_at->lt(now()->subDays(3));
}
```

**Mistake 4 — Violating LSP with "not supported" exceptions** (see Theory §3 — model capability with a separate interface or a result object instead).

## Performance Considerations

- Indirection is free at runtime by PHP standards: an interface-bound resolution is microseconds. Do **not** justify fat controllers with performance.
- Container resolution cost matters only in hot loops — resolve once, then loop; never `app(Gateway::class)` inside a `foreach` over 10,000 payroll rows.
- Events dispatched from actions default to synchronous. Push slow side effects (emails, webhooks) to `ShouldQueue` listeners so the use case's transaction commits fast and lock time stays low.
- Layer boundaries make caching decisions clean: a `LeaveBalanceCalculator` is a natural memoization point, whereas balance math smeared across three controllers cannot be cached coherently.

## Security Considerations

- Thin controllers force authorization to be explicit: keep `$this->authorize('approve', $leave)` (policy) in the HTTP layer, and **assert invariants again inside the action** — jobs and commands bypass controllers.
- Actions accepting DTOs (not `Request`) can't accidentally mass-assign raw input; the DTO whitelist is the boundary.
- LSP discipline prevents a class of authz bugs: if an implementation silently widens permissions compared to its interface contract, substitution becomes privilege escalation.
- Bind tenant-scoped implementations in providers carefully — a singleton holding tenant state across Octane requests leaks data between tenants (covered in Phase 17).

## Hands-On Exercises

1. **Spot the violations.** Take any 100+ line controller method from a past project (or the fat example above) and list every "reason to change" it contains. Map each to a target class.
2. **SRP refactor.** Extract the leave-balance check into `LeaveBalanceCalculator` with `assertSufficient(Employee $e, LeaveType $t, int $days): void` throwing `InsufficientLeaveBalance`. Unit-test it with a factory-built employee — no HTTP.
3. **OCP gateway.** Implement `PaymentGateway` with a `FakeGateway` (records calls, always succeeds) and a `StripeGateway` (wraps `stripe/stripe-php`). Bind `FakeGateway` in tests via `$this->app->bind()`. Prove `PayrollDisbursementService` tests never hit the network.
4. **LSP audit.** Add `BankTransferGateway`. First make it throw on `refund()`, write a test that exposes the substitution break, then fix it with the `RefundableGateway` split. Keep both tests green.
5. **Premature-abstraction judgment call.** Write a one-paragraph ADR for your project answering: which three modules get full action/DTO treatment, and which stay controller-direct CRUD? Justify each with expected change frequency.

## Mini Project

**Build: a leave-approval core that three entry points share.**

Requirements checklist:

- [ ] `SubmitLeaveRequest` and `ApproveLeaveRequest` action classes, each with a single `execute()` method
- [ ] `LeaveBalanceCalculator` as a pure, unit-tested collaborator
- [ ] `ManagerNotifier` contract + `MailManagerNotifier` implementation, bound in a provider
- [ ] Three callers using the same actions: Inertia controller, `php artisan leave:import {csv}` command, queued `ProcessLeaveWebhookJob`
- [ ] Feature test proving a submission over the balance limit fails identically through all three entry points
- [ ] `deptrac` (or a simple grep-based CI step) asserting `app/Domains` never imports `Illuminate\Http` or vendor SDKs

## Enterprise Project Example

An HRMS approval flow assembled from this lesson's parts:

```php
// app/Domains/Leave/Actions/ApproveLeaveRequestAction.php
final class ApproveLeaveRequestAction
{
    public function __construct(
        private LeaveBalanceCalculator $balances,
        private ManagerNotifier $notifier,
    ) {}

    public function execute(LeaveRequest $leave, Employee $approver): LeaveRequest
    {
        if (! $leave->isPending()) {
            throw new LeaveRequestNotPending($leave);
        }
        if (! $approver->manages($leave->employee)) {
            throw new UnauthorizedApprover($approver, $leave);
        }

        return DB::transaction(function () use ($leave, $approver) {
            $this->balances->deduct($leave->employee, $leave->type, $leave->days);

            $leave->update([
                'status'      => LeaveStatus::Approved,
                'approved_by' => $approver->id,
                'approved_at' => now(),
            ]);

            LeaveApproved::dispatch($leave); // audit log + payroll sync listeners

            return $leave->refresh();
        });
    }
}
```

Schema sketch:

```sql
employees      (id, tenant_id, department_id, manager_id, annual_leave_allowance, ...)
leave_requests (id, tenant_id, employee_id, type, starts_at, ends_at, days,
                status, approved_by, approved_at, ...)
leave_ledger   (id, tenant_id, employee_id, leave_request_id, delta_days, reason, ...)
```

Note the pattern: the model (`LeaveRequest`) owns `isPending()`; the action owns the multi-model workflow and the transaction; the listener owns side effects; the ledger table makes balance math auditable rather than recomputed ad hoc — each piece has one reason to change.

## Interview Questions

1. **Explain SRP with a Laravel example.** A class should have one reason to change. A controller that validates, computes leave balances, and sends notifications has three; extracting a FormRequest, a calculator, and event listeners gives each concern one home, so changing notification policy can't break balance math.
2. **How does the service container enable DIP?** Domain code type-hints an interface it owns; a service provider (the composition root) binds the concrete implementation. High-level policy never imports low-level detail, and swapping implementations (per tenant, per environment, per test) is a binding change.
3. **Fat models or services — which is right?** Both, scoped: models own single-record state and invariants (`markPaid()`, scopes); actions/services own multi-model use cases, transactions, and orchestration. The tell: a method needing external services or touching multiple aggregates doesn't belong on a model.
4. **Give an LSP violation you'd realistically hit in payments.** A gateway implementation that throws `UnsupportedOperation` from `refund()` while the interface promises refunds. Callers coded to the interface break for one subtype. Fix by segregating a `RefundableGateway` interface or returning an explicit unsupported result.
5. **When is the repository/interface layer premature?** When there is one implementation, no external-system boundary, and Eloquent's testability already suffices — the interface adds indirection with no axis of change. Introduce abstractions at proven change points or test pain points.
6. **How do you keep architecture rules from eroding?** Enforce mechanically: static analysis layer rules (deptrac/phparkitect), CI greps for forbidden imports, and code review conventions ("no SDK imports in Domains"). Unenforced architecture is a suggestion.
7. **Why dispatch an event from an action instead of calling the notifier directly?** Events decouple the use case from its side effects (audit, notify, sync), letting you add listeners without editing tested code (OCP), and letting side effects queue independently of the transaction.
8. **What's the cost of over-applying SOLID?** Indirection: more files, harder onboarding, jump-to-definition chains. For genuine CRUD, direct Eloquent in a thin controller is the correct amount of architecture.

## Laravel Documentation References

- https://laravel.com/docs/12.x/container — binding interfaces to implementations
- https://laravel.com/docs/12.x/providers — composition roots for bindings
- https://laravel.com/docs/12.x/validation#form-request-validation — extracting validation
- https://laravel.com/docs/12.x/events — decoupling side effects from use cases
- https://laravel.com/docs/12.x/eloquent#query-scopes — model-owned query logic

## Additional Resources

- *Clean Architecture* — Robert C. Martin (dependency direction, component principles)
- *Laravel Beyond CRUD* — Brent Roose / Spatie (actions, DTOs, domain organization in Laravel)
- Article: "The value objects & actions pattern" — stitcher.io
- Package: `qossmic/deptrac` — enforce layer dependencies in CI
- Package: `phparkitect/phparkitect` — architecture rules as PHP tests
- Video: Laracon talks by Freek Van der Herten on Laravel Beyond CRUD patterns
