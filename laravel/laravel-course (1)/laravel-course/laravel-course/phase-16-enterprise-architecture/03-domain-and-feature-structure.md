# Phase 16 · Lesson 3 — Domain & Feature-Based Project Structure

> **Phase 16 — Enterprise Architecture** · Estimated time: **5 hours**

## Learning Objectives

- [ ] Explain why the default `app/Http`-centric layout stops scaling and at what size
- [ ] Compare feature-based and domain-driven structures with full directory trees
- [ ] Define module boundaries and choose between events and direct calls for cross-domain communication
- [ ] Map clean architecture layers onto Laravel — and name what to deliberately skip
- [ ] Describe hexagonal (ports & adapters) architecture and where it fits a Laravel app
- [ ] Execute a stepwise migration from default structure to domains without a big-bang rewrite
- [ ] Keep factories, policies, and auto-discovery working inside a custom structure

## Why This Topic Exists

Laravel's default skeleton organizes code by **technical role**: all controllers together, all models together, all jobs together. At 15 models this is fine. At 120 models — a real HRMS with employees, departments, leave, payroll, attendance, recruitment, assets, expenses — it collapses: a single feature change ("add half-day leave") touches eight sibling-less files scattered across `app/Models`, `app/Http/Controllers`, `app/Jobs`, `app/Notifications`, and nothing tells a new developer which files form the leave feature.

Organizing by **domain** flips the axis: code that changes together lives together. The payoff is locality of change, clear ownership per team, and boundaries you can enforce. The cost is fighting some framework defaults. This lesson shows both structures, the boundary rules that make them work, and a migration path that doesn't stop feature delivery.

## Theory

### 1. The scaling problem, concretely

```
app/                              ← default layout at ~120 models
├── Http/Controllers/             ← 90 controllers, alphabetical soup
│   ├── AttendanceController.php
│   ├── DepartmentController.php
│   ├── EmployeeController.php
│   ├── InvoiceController.php
│   ├── LeaveRequestController.php
│   └── ... (85 more)
├── Models/                       ← 120 models, every domain interleaved
├── Jobs/                         ← whose job is SyncLedgerJob? payroll? expenses?
├── Notifications/
└── Services/                     ← the junk drawer
```

Question a reviewer cannot answer here: *"What is the complete surface of the leave feature?"* Grep is your only map. Team ownership ("payroll team owns these files") is unenforceable. That is the problem structure must solve.

### 2. Feature-based structure

Group by user-facing feature, keep Laravel's technical names inside each feature:

```
app/
├── Features/
│   ├── LeaveManagement/
│   │   ├── Controllers/
│   │   │   ├── LeaveRequestController.php
│   │   │   └── LeaveBalanceController.php
│   │   ├── Requests/StoreLeaveRequestRequest.php
│   │   ├── Models/LeaveRequest.php
│   │   ├── Jobs/AccrueMonthlyLeaveJob.php
│   │   ├── Notifications/LeaveApprovedNotification.php
│   │   └── routes.php
│   ├── Payroll/
│   └── EmployeeDirectory/
└── Shared/
    ├── Models/User.php
    └── Support/Money.php
```

Strengths: minimal concept count, easy to teach, one folder = one feature. Weakness: "feature" tracks the UI, and UI features overlap domains (the "manager dashboard" feature touches leave, attendance, payroll). Feature structure suits apps whose features map 1:1 onto data ownership.

### 3. Domain-driven structure

Group by **business domain** (bounded context), and separately keep a thin application layer for delivery concerns:

```
app/
├── Domains/                          ← business logic, no HTTP knowledge
│   ├── Leave/
│   │   ├── Models/
│   │   │   ├── LeaveRequest.php
│   │   │   └── LeaveLedgerEntry.php
│   │   ├── Actions/
│   │   │   ├── SubmitLeaveRequestAction.php
│   │   │   └── ApproveLeaveRequestAction.php
│   │   ├── DTOs/LeaveRequestData.php
│   │   ├── Events/LeaveApproved.php
│   │   ├── Listeners/
│   │   ├── Queries/PendingApprovalsQuery.php
│   │   ├── Exceptions/InsufficientLeaveBalance.php
│   │   ├── Enums/LeaveStatus.php
│   │   ├── Policies/LeaveRequestPolicy.php
│   │   └── LeaveServiceProvider.php
│   ├── Payroll/
│   │   ├── Models/{PayrollRun,Payslip}.php
│   │   ├── Actions/
│   │   ├── Contracts/PaymentGateway.php
│   │   └── PayrollServiceProvider.php
│   ├── Employees/
│   │   ├── Models/{Employee,Department}.php
│   │   └── ...
│   └── Shared/                       ← cross-domain primitives only
│       ├── ValueObjects/Money.php
│       └── Enums/Currency.php
├── App/                              ← delivery layer (a.k.a. application layer)
│   ├── Web/
│   │   ├── Leave/
│   │   │   ├── LeaveRequestController.php     ← Inertia responses
│   │   │   └── StoreLeaveRequestRequest.php
│   │   └── Payroll/
│   ├── Api/
│   │   └── V1/Leave/LeaveRequestApiController.php
│   └── Console/Leave/ImportLeaveCommand.php
└── Infrastructure/                   ← vendor SDK adapters
    ├── Payments/StripeGateway.php
    └── Hr/SapEmployeeDirectory.php
```

Dependency rules (enforce with deptrac):

```
App (delivery)  ──▶  Domains  ◀──  Infrastructure
                        │
                        ▼
                     Shared
Allowed:   App → Domains, Infrastructure → Domains (implements contracts)
Forbidden: Domains → App, Domains → Infrastructure, Domain A ↔ Domain B (direct)
```

### 4. Module boundaries and cross-domain communication

The hard part is not folders — it is deciding how Payroll learns about approved leave without reaching into Leave's tables.

**Option A — events (default for notifications between domains):**

```php
// Domains/Leave — publisher owns the event
final class LeaveApproved
{
    public function __construct(public readonly LeaveRequest $leave) {}
}

// Domains/Payroll — subscriber reacts, Leave knows nothing about Payroll
final class RecordUnpaidLeaveDeduction implements ShouldQueue
{
    public bool $afterCommit = true;

    public function handle(LeaveApproved $event): void
    {
        if ($event->leave->type !== LeaveType::Unpaid) {
            return;
        }
        // create a pending deduction for the next payroll run
    }
}
```

**Option B — direct call through a public API (default for queries):**

```php
// Domains/Leave/PublicApi/LeaveBalances.php — the ONLY class other domains may import
final class LeaveBalances
{
    public function remainingDays(int $employeeId, LeaveType $type): int { /* ... */ }
}
```

Decision rule:

| Situation | Use |
|---|---|
| Domain B must *react* to something Domain A did | Event (fire-and-forget, decoupled, queueable) |
| Domain B needs an *answer right now* | Direct call to A's public API class |
| B's reaction must be atomic with A's write | Direct call inside A's transaction — and question whether it's really two domains |
| Many domains react to one fact | Event (N listeners, publisher untouched) |

Anti-rule: never let Domain B query Domain A's *tables or models* directly. `Payslip::join('leave_requests', ...)` welds the domains together at the schema level — the exact coupling the structure exists to prevent. Cross-domain reads go through the public API class or a read-model the owning domain maintains.

### 5. Clean architecture layers mapped to Laravel — and what to skip

Textbook clean architecture: Entities → Use Cases → Interface Adapters → Frameworks. Mapped honestly onto Laravel:

| Clean layer | Laravel equivalent | Verdict |
|---|---|---|
| Entities | Eloquent models + enums + value objects | **Keep**, but accept Active Record: models know the DB. Purists demand persistence-free entities; in Laravel that fight costs more than it pays. |
| Use cases | Actions / services | **Keep** — the highest-value layer |
| Interface adapters | Controllers, resources, CLI commands | **Keep** — this is `app/App` |
| Frameworks & drivers | Laravel itself + Infrastructure adapters | **Keep adapters** for vendor SDKs only |
| Repository interfaces everywhere | — | **Skip** by default (Lesson 2's seam rule) |
| Mapping entities ↔ persistence models | — | **Skip** — double bookkeeping with Eloquent |

The pragmatic core to preserve: *dependencies point inward; the domain never imports delivery or vendor code.* Everything else is negotiable.

### 6. Hexagonal / ports-and-adapters, briefly

Hexagonal architecture says: the application core exposes **ports** (interfaces) and the outside world plugs in **adapters**.

```
            ┌────────────────────────────────────────┐
 driving    │            APPLICATION CORE            │   driven
 adapters   │                                        │   adapters
            │   ports (in)          ports (out)      │
 Inertia ──▶│ SubmitLeaveRequest   PaymentGateway ───┼──▶ StripeGateway
 REST API ─▶│ ApproveLeaveRequest  ManagerNotifier ──┼──▶ SlackNotifier
 CLI ──────▶│                      EmployeeDirectory ┼──▶ SapAdapter
            └────────────────────────────────────────┘
```

In Laravel terms: driving ports are your action classes (controllers/commands/jobs are the driving adapters); driven ports are the contracts in `Domains/*/Contracts`; driven adapters live in `Infrastructure` and are wired by the container. You have been doing hexagonal architecture since Lesson 1 — the value of the name is vocabulary for code review: "that's an adapter concern, keep it out of the core."

### 7. Migration path — default structure → domains, without stopping delivery

Big-bang restructures die in code review. Migrate in slices:

```
Step 0  Baseline guardrails
        - composer.json already maps "App\\": "app/" — new namespaces are free
        - add deptrac with an empty ruleset; tighten as layers appear
Step 1  Carve out ONE domain (pick the most painful, e.g. Leave)
        - create app/Domains/Leave/{Models,Actions,DTOs,Events}
        - git mv app/Models/LeaveRequest.php app/Domains/Leave/Models/
        - update namespace; fix imports (IDE or rector handles this mechanically)
Step 2  Extract use cases into Actions as you touch them (boy-scout rule)
        - no dedicated "refactor sprint"; each feature ticket moves its own code
Step 3  Repeat per domain: Payroll, Employees, Attendance...
        - order by change frequency: hot domains first, dormant CRUD last
Step 4  Introduce app/App delivery layer once 2-3 domains exist
        - move controllers under App/Web/<Domain>; register domain route files
Step 5  Turn on enforcement
        - deptrac rules forbidding Domains → Http and cross-domain model imports
        - CI fails on new violations; legacy violations on a shrinking baseline list
```

Two rules keep this safe: **every step ships independently** (the app runs after each `git mv` + namespace fix), and **dormant code may stay in the legacy layout forever** — migrating a stable settings CRUD has negative ROI.

### 8. Keeping Laravel conventions working in a custom structure

Laravel's magic assumes default locations. Each assumption has a clean override:

**Factories.** `HasFactory` guesses `Database\Factories\<Model>Factory` from the model's class name; with `App\Domains\Leave\Models\LeaveRequest` the guess fails. Fix by pointing the factory at the model (Laravel 12 resolves via the factory's `$model`), or override discovery:

```php
// database/factories/LeaveRequestFactory.php
class LeaveRequestFactory extends Factory
{
    protected $model = \App\Domains\Leave\Models\LeaveRequest::class;
}

// Or colocate factories per domain and teach the model:
class LeaveRequest extends Model
{
    use HasFactory;

    protected static function newFactory(): LeaveRequestFactory
    {
        return LeaveRequestFactory::new();   // App\Domains\Leave\Factories\...
    }
}
```

**Policies.** Auto-discovery expects `App\Policies\<Model>Policy`. Register explicitly per domain instead — explicit beats convention at this scale:

```php
// Domains/Leave/LeaveServiceProvider.php
public function boot(): void
{
    Gate::policy(LeaveRequest::class, LeaveRequestPolicy::class);

    $this->loadMigrationsFrom(__DIR__.'/Database/Migrations');

    Route::middleware(['web', 'auth'])
        ->group(__DIR__.'/Routes/web.php');
}
```

**Providers.** Register each domain provider in `bootstrap/providers.php`. One provider per domain is the domain's composition root: bindings, policies, routes, migrations, event listeners (Laravel 12 auto-discovers listeners by type-hint, which works in any namespace).

**Commands & migrations.** `withCommands()`/`loadMigrationsFrom` accept arbitrary paths. Inertia page components can mirror the domain layout (`resources/js/Pages/Leave/...`) — the Vue side benefits from the same locality.

**Composer.** No new autoload entries needed — `"App\\": "app/"` already covers `App\Domains\...`. Resist inventing a second root namespace; it breaks tooling assumptions for zero benefit.

## Real-World Use Cases

- **HRMS at 3 teams:** Leave/Attendance owned by team A, Payroll by team B, Recruitment by team C — CODEOWNERS maps directly onto `app/Domains/*`, review routing becomes automatic.
- **ERP migration:** `Domains/Inventory` keeps a `Contracts/StockLevelProvider` port; during the SAP cutover the adapter flips from `SapStockAdapter` to `LocalStockAdapter` per warehouse without touching domain code.
- **CRM acquisition scenario:** the acquired product's lead-scoring module is dropped in as `Domains/Scoring` with events as its only integration surface — evaluated for six months, then merged or deleted cleanly.
- **Multi-tenant SaaS:** `Domains/Billing` publishes `SubscriptionCancelled`; Leave, Storage, and Notifications domains each react (freeze accruals, schedule data export, email owner) without Billing knowing any of them exist.

## Best Practices

| Practice | Why |
|---|---|
| One service provider per domain = its composition root | Single place for bindings, routes, policies, migrations |
| `Shared` contains primitives only (Money, enums, base classes) — no business logic | A fat Shared is the old junk drawer reborn |
| Cross-domain imports allowed only from `PublicApi`/`Events` folders | Boundary is grep-able and deptrac-enforceable |
| Start with coarse domains (5–8), split later | 40 micro-domains at day one is architecture cosplay |
| Keep the delivery layer thin and domain-mirrored (`App/Web/Leave`) | Controllers stay findable by feature |
| Enforce with deptrac from day one, baseline legacy violations | Rules without CI enforcement decay in weeks |
| Migrate hot domains first; leave dormant CRUD in legacy layout | ROI-ordered migration; no big bang |

## Common Mistakes

**Mistake 1 — Cross-domain model reach-through**

```php
// ❌ Payroll importing Leave's model and joining its tables
use App\Domains\Leave\Models\LeaveRequest;

$unpaidDays = LeaveRequest::where('employee_id', $employeeId)
    ->where('type', 'unpaid')->where('status', 'approved')
    ->whereBetween('starts_at', [$start, $end])->sum('days');
```

```php
// ✅ Ask Leave's public API
use App\Domains\Leave\PublicApi\LeaveBalances;

$unpaidDays = $this->leaveBalances->unpaidDaysInPeriod($employeeId, $period);
```

**Mistake 2 — The god Shared folder**

```php
// ❌ app/Domains/Shared/Services/EmployeeHelper.php — business logic hiding in Shared
```

```php
// ✅ Business logic belongs to exactly one domain; Shared holds Money, Currency,
//    base DTO/exception classes, and nothing that changes for business reasons.
```

**Mistake 3 — Splitting one transaction across domains via events**

```php
// ❌ Ledger entry created by a queued listener — approval commits even if it fails
DB::transaction(fn () => $leave->approve());
// listener in another domain writes the ledger... eventually... maybe
```

```php
// ✅ Atomic writes live in ONE domain's action; events carry only reactions
//    that may lag (notifications, read-model sync, analytics).
```

**Mistake 4 — Factories silently broken after the move** — `Employee::factory()` throwing `Class "Database\Factories\..."` in CI only. Fix with `newFactory()` per model (see Theory §8) and add one smoke test that calls `factory()->create()` on every domain model.

## Performance Considerations

- Structure is compile-time; runtime cost is zero. Composer's classmap-authoritative autoloader (`composer dump-autoload -o` in deploy) makes namespace depth irrelevant.
- Per-domain route files register through providers; route caching (`route:cache`) still works and is mandatory in production with many domain route files.
- Event-based cross-domain sync trades consistency for throughput: queued listeners mean Payroll's deduction row appears milliseconds-to-seconds after leave approval. Design read paths to tolerate that lag or use direct calls.
- Beware listener fan-out: one `LeaveApproved` with six queued listeners is six jobs per approval. Batch-heavy operations (annual accrual for 10,000 employees) should dispatch one batch job per domain, not 60,000 listener jobs.

## Security Considerations

- Domain boundaries double as authorization review surfaces: `LeaveRequestPolicy` lives beside the model it guards, so a security review of the leave module is one folder, not a grep.
- Public API classes are choke points — enforce tenant scoping and authorization *inside* them, since callers from other domains bypass HTTP middleware.
- Events crossing domains carry models; a listener in a less-privileged context receives the full model. Prefer slim event payloads (IDs + the fields consumers need) for sensitive aggregates like payroll.
- The Infrastructure layer is where secrets concentrate (API keys, SDK configs) — keep credentials in config/env consumed only by adapters, never passed through domain code.

## Hands-On Exercises

1. **Boundary audit.** In any existing project, pick two would-be domains and list every file where one touches the other's models or tables. Classify each as future event, public API call, or "actually one domain".
2. **Carve out a domain.** Move the Leave feature into `app/Domains/Leave` (models, actions, policy, routes) with a `LeaveServiceProvider`. All tests must stay green; fix factories with `newFactory()`.
3. **Cross-domain event.** Implement `LeaveApproved` → `RecordUnpaidLeaveDeduction` in Payroll, `afterCommit`, queued. Feature-test with `Event::fake` on the publisher side and a real dispatch integration test on the listener side.
4. **Enforcement.** Add deptrac with layers App/Domains/Infrastructure/Shared and the rules from Theory §3. Introduce a deliberate violation; verify CI fails; add it to a baseline; verify CI passes.
5. **Public API refactor.** Find one cross-domain query (or write one), then refactor it behind a `PublicApi` class with its own unit tests and a deptrac rule that only `PublicApi` and `Events` are importable across domains.

## Mini Project

**Build: a two-domain skeleton (Leave + Payroll) with enforced boundaries.**

Requirements checklist:

- [ ] `app/Domains/{Leave,Payroll,Shared}`, `app/App/Web`, `app/Infrastructure` created and autoloading
- [ ] One service provider per domain registering routes, policies, migrations
- [ ] Leave publishes `LeaveApproved`; Payroll listener creates a `payroll_adjustments` row (queued, afterCommit)
- [ ] `LeaveBalances` public API consumed by Payroll for a synchronous balance read
- [ ] Factories working for all domain models (`newFactory()` override + smoke test)
- [ ] deptrac config committed; CI job failing on new boundary violations
- [ ] README section (5 lines) telling contributors where new code goes

## Enterprise Project Example

An HRMS after migration — the leave slice from route to ledger:

```
routes: Domains/Leave/Routes/web.php  (registered by LeaveServiceProvider)
   POST /leave-requests → App\App\Web\Leave\LeaveRequestController@store

App\App\Web\Leave\LeaveRequestController          (delivery)
   └─ SubmitLeaveRequestAction::execute(LeaveRequestData)      (Domains/Leave)
         ├─ LeaveBalanceCalculator                             (Domains/Leave)
         ├─ writes: leave_requests + leave_ledger (one tx)
         └─ LeaveRequestSubmitted event
               ├─ Domains/Leave/Listeners/NotifyManager        (same domain)
               └─ Domains/Attendance/Listeners/BlockRosterDays (cross-domain, queued)
```

```php
// Domains/Leave/LeaveServiceProvider.php — the domain's composition root
final class LeaveServiceProvider extends ServiceProvider
{
    public function register(): void
    {
        $this->app->bind(ManagerNotifier::class, MailManagerNotifier::class);
    }

    public function boot(): void
    {
        Gate::policy(LeaveRequest::class, LeaveRequestPolicy::class);
        $this->loadMigrationsFrom(__DIR__.'/Database/Migrations');
        Route::middleware(['web', 'auth'])->group(__DIR__.'/Routes/web.php');
    }
}
```

Schema note: tables stay in one database and keep plain names (`leave_requests`, `payroll_adjustments`); domain structure is a *code* boundary, not a database boundary — until Phase 17 adds tenancy on top.

## Interview Questions

1. **When does the default Laravel structure stop working?** When "what files make up feature X" requires grep — typically 40+ models or multiple teams. The failure is locality: code that changes together is scattered by technical role.
2. **Feature-based vs domain-based — how do you choose?** Feature-based when UI features map 1:1 to data ownership (smaller apps, single team). Domain-based when multiple delivery surfaces (web/API/CLI) share business logic, or teams own business areas. The tell: if two "features" fight over the same models, you need domains.
3. **How should two domains communicate?** Reactions via events (decoupled, queueable, afterCommit); synchronous questions via the owning domain's public API class; never via direct model/table access from the other domain. Atomic cross-domain writes signal a wrongly drawn boundary.
4. **Which clean-architecture practices do you skip in Laravel and why?** Persistence-independent entities and blanket repository interfaces: Eloquent's Active Record makes them double bookkeeping. Keep the load-bearing rule — dependencies point inward, domain never imports delivery/vendor code.
5. **How do factories work with models outside `app/Models`?** `HasFactory` guesses the factory namespace from the model name and fails; override `newFactory()` on the model (or `$model` on the factory) to wire them explicitly. Same theme for policies: register with `Gate::policy()` in the domain provider.
6. **Describe a safe migration path to a domain structure.** Guardrails first (deptrac, autoload already covers `App\`), carve one hot domain via `git mv` + namespace fix, extract actions opportunistically per ticket, repeat per domain by change frequency, enforce boundaries in CI with a shrinking baseline. Every step ships.
7. **What belongs in Shared?** Business-agnostic primitives: Money, Currency, base exceptions/DTOs, ID types. If it changes for a business reason, it belongs to exactly one domain — a fat Shared recreates the junk drawer.
8. **What is a port and an adapter in a Laravel app?** Port: an interface the core owns (`PaymentGateway` in `Domains/Payroll/Contracts`). Adapter: the vendor-specific implementation in Infrastructure (`StripeGateway`), bound in a provider. Controllers/commands are driving adapters invoking the core's actions.

## Laravel Documentation References

- https://laravel.com/docs/12.x/providers — per-domain service providers
- https://laravel.com/docs/12.x/packages#routes — loading routes/migrations from custom paths
- https://laravel.com/docs/12.x/eloquent-factories#factory-and-model-discovery-conventions — `newFactory()`
- https://laravel.com/docs/12.x/authorization#registering-policies — explicit `Gate::policy`
- https://laravel.com/docs/12.x/events — event/listener discovery and queued listeners
- https://laravel.com/docs/12.x/structure — the defaults you are deviating from, and why they exist

## Additional Resources

- *Laravel Beyond CRUD* — Spatie (the domain/application layer split this lesson adapts)
- *Domain-Driven Design Distilled* — Vaughn Vernon (bounded contexts without the ceremony)
- *Monolith to Microservices* — Sam Newman (module boundaries; most advice applies pre-microservices)
- Package: `qossmic/deptrac` — layer enforcement
- Package: `internachi/modular` — module scaffolding if you prefer package-per-module
- Article: Alistair Cockburn's original hexagonal architecture essay
- Talks: "Laravel at scale" Laracon sessions on modular monoliths
