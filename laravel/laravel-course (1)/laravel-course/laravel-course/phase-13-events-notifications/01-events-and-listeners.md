# Phase 13 · Lesson 1 — Events & Listeners

> **Phase 13 — Events, Notifications & Mail** · Estimated time: **4 hours**

## Learning Objectives

- [ ] Explain event-driven decoupling: core action vs side effects
- [ ] Define events and listeners; use auto-discovery and manual registration correctly
- [ ] Queue listeners with `ShouldQueue` and handle their failures
- [ ] Choose confidently between events, observers, and direct job dispatch
- [ ] Group related listeners in subscriber classes
- [ ] Test event flows with `Event::fake` without running side effects
- [ ] Recognize when event-driven architecture becomes over-engineering

## Why This Topic Exists

Look at what "approve a leave request" means to the business: the status changes. Now look at what it means to the codebase: notify the employee, recalculate the balance, write an audit entry, sync to payroll, maybe ping a Slack channel. The first is the **core action**; everything else is a **side effect** that will change every quarter — legal wants audit retention, ops wants Slack, a customer wants webhooks.

If all of that lives in the controller, the controller grows a new paragraph per quarter, every test drags all side effects along, and adding one more reaction means editing (and re-risking) working approval code. Events invert this: the core action announces *what happened* (`LeaveRequestApproved`), and any number of listeners independently decide *what to do about it*. New reaction = new listener file; approval code untouched.

## Theory

### 1. Event-Driven Thinking

```
WITHOUT EVENTS — controller knows every consequence
POST /leave-requests/42/approve
  └── LeaveRequestController::approve()
        ├─ $leave->approve($user)
        ├─ Notification::send(...)          ◄ knows about notifications
        ├─ $balances->recalculate(...)      ◄ knows about balances
        ├─ AuditLog::record(...)            ◄ knows about auditing
        └─ $payroll->syncAbsence(...)       ◄ knows about payroll
        (every new consequence edits THIS method)

WITH EVENTS — controller announces; listeners react
POST /leave-requests/42/approve
  └── LeaveRequestController::approve()
        ├─ $leave->approve($user)
        └─ LeaveRequestApproved::dispatch($leave, $user)
                          │
        ┌─────────────────┼──────────────────┬───────────────────┐
        ▼                 ▼                  ▼                   ▼
NotifyEmployee    RecalculateBalance   RecordAuditEntry   SyncAbsenceToPayroll
(queued)          (queued)             (sync, same txn)   (queued, rate-limited)
        (new consequence = new listener; approval code never changes)
```

The event is a **fact, named in past tense** (`LeaveRequestApproved`, `InvoicePaid`, `EmployeeOnboarded`) — not a command (`SendApprovalEmail`). Facts have many consumers; commands have one executor. This naming discipline is what keeps the design honest.

### 2. Defining Events and Listeners

```bash
php artisan make:event LeaveRequestApproved
php artisan make:listener NotifyEmployeeOfApproval --event=LeaveRequestApproved
```

```php
// app/Events/LeaveRequestApproved.php — a data carrier, no behavior
final class LeaveRequestApproved
{
    use Dispatchable, SerializesModels;

    public function __construct(
        public LeaveRequest $leaveRequest,
        public User $approvedBy,
    ) {}
}

// app/Listeners/NotifyEmployeeOfApproval.php
final class NotifyEmployeeOfApproval implements ShouldQueue
{
    use InteractsWithQueue;

    public string $queue = 'notifications';

    public function handle(LeaveRequestApproved $event): void
    {
        $event->leaveRequest->employee->user->notify(
            new LeaveDecisionNotification($event->leaveRequest, 'approved')
        );
    }
}

// Firing — from a controller, action class, or model method
LeaveRequestApproved::dispatch($leave, $request->user());
// equivalent: event(new LeaveRequestApproved($leave, $request->user()));
```

Keep events **thin**: models + the few scalars describing the transition. Listeners contain the logic (or better, delegate to services). An event with methods doing work is a design smell.

### 3. Registration — Auto-Discovery vs Manual

Laravel 12 auto-discovers: any class in `app/Listeners` whose `handle()` type-hints an event is wired automatically. Nothing to register for the standard layout.

Manual registration still matters when:

```php
// AppServiceProvider::boot() — closure listeners, external classes, ordering needs
use Illuminate\Support\Facades\Event;

Event::listen(InvoicePaid::class, UpdateCashflowForecast::class);

Event::listen(function (TenantProvisioned $event) {   // quick closure listener
    Cache::tags('tenants')->flush();
});
```

Verify what is actually wired — the first debugging move when "my listener doesn't fire":

```bash
php artisan event:list
php artisan event:list --event=LeaveRequestApproved
```

Discovery scans directories at runtime; in production, cache it (`php artisan event:cache`, included in `optimize`) — and remember `event:clear` when listeners mysteriously don't update in a long-lived container.

### 4. Queued Listeners — ShouldQueue and Failure Handling

Adding `implements ShouldQueue` moves the listener to a worker. Everything from Phase 12 applies **per listener**:

```php
final class SyncAbsenceToPayroll implements ShouldQueue
{
    use InteractsWithQueue;

    public string $queue = 'integrations';
    public int $tries = 5;
    public function backoff(): array { return [30, 120, 600]; }

    public function handle(LeaveRequestApproved $event): void
    {
        app(PayrollGateway::class)->reportAbsence($event->leaveRequest);
    }

    // Listener-level terminal failure — same contract as a job's failed()
    public function failed(LeaveRequestApproved $event, \Throwable $e): void
    {
        $event->leaveRequest->update(['payroll_synced' => false]);
        report($e);
    }

    // Conditional execution — don't even queue it when irrelevant
    public function shouldQueue(LeaveRequestApproved $event): bool
    {
        return $event->leaveRequest->employee->isOnPayroll();
    }
}
```

Critical mental model: **one event, independent listener executions.** If `NotifyEmployee` succeeds and `SyncAbsenceToPayroll` fails, only the sync retries — the employee does not get a second email. Each queued listener is its own queue job with its own tries/backoff/failed handling.

Two traps:

- The event's models are serialized per listener (`SerializesModels`): each queued listener re-fetches fresh state. A listener needing dispatch-time values must receive them as event scalars.
- Sync listeners run **inside the dispatching request** — and if you dispatch inside a DB transaction, inside that transaction too. A slow sync listener slows the response; a throwing sync listener rolls back your transaction (sometimes that is exactly what you want — see audit logging below).

### 5. Events vs Observers vs Jobs — Decision Table

| Question | Event + listeners | Model observer | Direct job dispatch |
|---|---|---|---|
| Triggered by | An explicit **domain fact** you dispatch | Eloquent lifecycle (created/updated/deleted) | Caller decides imperatively |
| Semantic level | Business language ("leave approved") | Persistence language ("row updated") | Task language ("generate PDF") |
| Consumers | Many, open-ended | One class per model | Exactly one |
| Fires on mass updates / raw SQL | Only where you dispatch it | **No** — `Query::update()` skips observers | n/a |
| Best for | Cross-module reactions to business moments | Data hygiene tied to the model itself (slugs, cache-busting, cascading soft deletes) | One known consequence, no fan-out |
| Risk | Indirection: "who reacts to this?" | Hidden magic on every save; painful in bulk ops | Coupling: caller lists all consequences |

Rules of thumb that hold up in large codebases:

- `EmployeeCreated` (business onboarding began) is an **event you dispatch from the onboarding action** — not an observer on `created`, because seeding, imports, and admin fixes also insert rows and must NOT trigger onboarding.
- Slug generation, normalized phone formatting, clearing a cached org chart → **observer** (it is about the row, whatever caused the write).
- "After payroll finalizes, generate the bank file" — one consumer, imperative → just **dispatch the job**; an event would be ceremony.

### 6. Subscriber Classes

When one domain area listens to many events, a subscriber groups them:

```php
// app/Listeners/AuditTrailSubscriber.php
final class AuditTrailSubscriber
{
    public function handleLeaveApproved(LeaveRequestApproved $event): void
    {
        $this->record('leave.approved', $event->leaveRequest, $event->approvedBy);
    }

    public function handleLeaveRejected(LeaveRequestRejected $event): void
    {
        $this->record('leave.rejected', $event->leaveRequest, $event->rejectedBy);
    }

    public function handleEmployeeTerminated(EmployeeTerminated $event): void
    {
        $this->record('employee.terminated', $event->employee, $event->terminatedBy);
    }

    public function subscribe(Dispatcher $events): array
    {
        return [
            LeaveRequestApproved::class => 'handleLeaveApproved',
            LeaveRequestRejected::class => 'handleLeaveRejected',
            EmployeeTerminated::class   => 'handleEmployeeTerminated',
        ];
    }

    private function record(string $action, Model $subject, User $causer): void
    {
        AuditEntry::create([
            'tenant_id'    => $subject->tenant_id,
            'action'       => $action,
            'subject_type' => $subject->getMorphClass(),
            'subject_id'   => $subject->getKey(),
            'causer_id'    => $causer->id,
            'occurred_at'  => now(),
        ]);
    }
}

// AppServiceProvider::boot()
Event::subscribe(AuditTrailSubscriber::class);
```

One file answers "what does the audit trail react to?" — far better than fifteen scattered single-method listeners for a cross-cutting concern.

### 7. Testing with Event::fake

Two distinct test layers — do not conflate them:

```php
// Layer 1: the ACTION dispatches the right event (side effects suppressed)
it('dispatches LeaveRequestApproved with the acting manager', function () {
    Event::fake([LeaveRequestApproved::class]);       // fake ONLY this event — others still fire

    $leave = LeaveRequest::factory()->pending()->create();

    $this->actingAs($this->manager)
        ->post(route('leave-requests.approve', $leave))
        ->assertRedirect();

    Event::assertDispatched(LeaveRequestApproved::class,
        fn ($e) => $e->leaveRequest->is($leave) && $e->approvedBy->is($this->manager)
    );
});

// Layer 2: the LISTENER does its work, tested directly — no HTTP, no event system
it('records an audit entry on approval', function () {
    $event = new LeaveRequestApproved(
        LeaveRequest::factory()->approved()->create(),
        User::factory()->create()
    );

    (new AuditTrailSubscriber)->handleLeaveApproved($event);

    expect(AuditEntry::where('action', 'leave.approved')->count())->toBe(1);
});
```

- Always pass the array to `Event::fake([...])`. A bare `Event::fake()` swallows **every** event — including Eloquent model events, which silently disables observers and can turn your test into a lie.
- `Event::fakeFor(fn () => ..., [X::class])` scopes faking to a closure.
- `Event::assertListening(LeaveRequestApproved::class, SyncAbsenceToPayroll::class)` pins the wiring itself — useful protection when relying on auto-discovery.

### 8. When Event-Driven Becomes Over-Engineering

Events have a real cost: **indirection**. `grep dispatch` no longer tells you what happens; you need `event:list` and discipline. Signs you have gone too far:

- **One event, one listener, forever.** `InvoiceFinalized` → `GenerateInvoicePdf` and nothing else planned? Dispatch the job directly. Introduce the event when the second consumer actually arrives.
- **Events as function calls.** Dispatching `RecalculateRequested` and listening with `Recalculate` is a method call wearing a costume — with worse stack traces.
- **Chains of events triggering events.** `AApproved` → listener dispatches `BUpdated` → listener dispatches `CChanged`... Nobody can trace a request anymore. Business workflows with steps belong in an explicit orchestrator (action class, job chain, or state machine) where the sequence is written down in one place.
- **Events for in-request data flow.** Events return nothing to the dispatcher. If the caller needs a result, it is a service call, not an event.

Litmus test: an event earns its existence when you can name **two genuinely independent consumers today**, or the consequence must be pluggable per deployment/tenant. Otherwise call the code directly — you can always extract an event later; un-extracting one is much harder.

## Real-World Use Cases

| Domain fact (event) | Independent listeners |
|---|---|
| HRMS: `LeaveRequestApproved` | Notify employee (queued) · recalc balance (queued, non-overlapping) · audit entry (sync, in-txn) · payroll sync (queued, rate-limited) |
| HRMS: `EmployeeTerminated` | Revoke system access · notify IT asset return · final settlement job · remove from org chart cache |
| ERP: `InvoicePaid` | Update AR ledger · release credit hold on customer · thank-you receipt mail · cashflow forecast refresh |
| CRM: `DealWon` | Create onboarding project · notify implementation team · update sales dashboards · trigger commission calc |
| SaaS: `TenantSubscriptionUpgraded` | Unlock feature flags · prorated billing adjustment · CS team notification |

## Best Practices

| Practice | Why |
|---|---|
| Past-tense fact names (`InvoicePaid`, not `PayInvoice`) | Keeps events as announcements, not disguised commands |
| Thin events: models + transition scalars, zero behavior | Serializable, testable, no hidden logic |
| Queue any listener that does I/O (mail, HTTP, heavy DB) | Sync listeners inherit request latency and transaction scope |
| Sync + in-transaction only for atomic invariants (audit row) | Rollback of the action must roll back the audit too |
| One listener = one reaction; delegate real work to services | Retries stay granular; services stay reusable outside events |
| Subscriber class per cross-cutting concern | "What does auditing react to?" answered in one file |
| `Event::fake([Specific::class])`, never bare `fake()` | Bare fake silently kills model events/observers in the test |
| Pin critical wiring with `assertListening` | Auto-discovery typos fail silently; this test catches them |
| Dispatch after state is persisted | Listeners must observe the fact, not a hope |

## Common Mistakes

**Command-shaped events**

```php
// ❌ An imperative wearing an event costume — one true consumer, hidden control flow
SendWelcomeEmail::dispatch($employee);            // as an "event" with one listener

// ✅ Either a real fact with plural consumers...
EmployeeOnboarded::dispatch($employee);
// ...or an honest direct job dispatch
SendWelcomeEmailJob::dispatch($employee);
```

**Business logic inside the event**

```php
// ❌ Side effect in a constructor — untestable, runs at construction time
final class InvoicePaid
{
    public function __construct(public Invoice $invoice)
    {
        $invoice->customer->releaseCreditHold();
    }
}

// ✅ Event carries facts; the listener acts
final class InvoicePaid
{
    public function __construct(public Invoice $invoice, public string $paymentRef) {}
}
```

**Relying on observers for business moments**

```php
// ❌ Observer fires onboarding for seeders, imports, and admin data fixes too
class EmployeeObserver { public function created(Employee $e) { EmployeeOnboarded::dispatch($e); } }

// ✅ The onboarding ACTION dispatches the business event explicitly
class OnboardEmployee {
    public function __invoke(array $data): Employee {
        $employee = Employee::create($data);
        EmployeeOnboarded::dispatch($employee);
        return $employee;
    }
}
```

**Expecting shared state across queued listeners**

```php
// ❌ Listener A sets a property on the event; listener B reads it — works sync, breaks queued
// (each queued listener gets its own deserialized event instance)

// ✅ Listeners are independent; shared derived state goes through the database
```

**Bare Event::fake in feature tests**

```php
// ❌ Also fakes Eloquent "creating" events → observer that sets tenant_id never runs
Event::fake();

// ✅ Fake precisely what you assert on
Event::fake([LeaveRequestApproved::class]);
```

## Performance Considerations

- **Sync listener cost is response-time cost.** Five sync listeners × 40 ms = 200 ms added to every approval. Queue anything not required for the response or transaction.
- **Each queued listener is a separate queue job** — an event with 4 queued listeners enqueues 4 payloads. At high event volume (attendance punches: thousands/minute), consider whether every listener needs every event or a batched/scheduled aggregate is smarter.
- **`shouldQueue()` runs at dispatch time** and prevents pointless queue traffic — cheap filter, use it (e.g., skip payroll sync for contractors).
- **Event discovery** is filesystem scanning — cached by `php artisan optimize` in production; without it, every cold boot pays the scan.
- **Beware listeners that query broadly** (e.g., recalculating a whole department on every leave event). Aggregate triggers (debounce via unique jobs) beat per-event recompute at scale.

## Security Considerations

- **Queued listeners run without the request's auth context.** The event must carry the acting user (`approvedBy`) explicitly — `auth()->user()` is null in the worker.
- **Re-verify authorization for sensitive listener actions**: permissions may change between dispatch and execution (approver demoted, tenant suspended). A payroll-sync listener should re-check the leave request is still approved.
- **Audit listeners must be sync and transactional** when compliance requires the audit row to exist iff the action happened — a queued audit means a window where actions exist unaudited (and can be lost).
- **Event payloads land in queue storage** — same PII rules as job payloads: IDs and scalars, no secrets, no full personal records.
- **Tenant scoping**: listeners receiving a model must operate strictly within that model's tenant; a listener that queries across tenants after a tenant-scoped event is a cross-tenant bug waiting to happen.

## Hands-On Exercises

1. **First decoupling.** Take a fat `approve()` controller (notification + audit inline) and refactor to `LeaveRequestApproved` with two listeners. Verify with `php artisan event:list` and a manual approval that both fire.
2. **Queued vs sync semantics.** Make the audit listener sync and the notification listener queued. Throw an exception in each (one at a time) and document what happens to the HTTP response and the DB state in each case.
3. **Subscriber consolidation.** Build `AuditTrailSubscriber` reacting to three HR events, registered via `Event::subscribe`. Add `Event::assertListening` tests pinning all three wirings.
4. **Failure handling.** Give `SyncAbsenceToPayroll` a fake gateway failing 100% of the time; configure `tries=3`, backoff, and `failed()` marking the leave row. Run a worker, observe retries, assert the compensation state.
5. **Over-engineering audit (hard).** For each of: password-reset email, invoice PDF after finalize, org-chart cache bust on employee update, DealWon reactions — decide event vs observer vs direct dispatch with a two-line justification. Compare against the decision table.

## Mini Project — HR Domain Events Backbone

Requirements checklist:

- [ ] Events: `EmployeeOnboarded`, `LeaveRequestApproved`, `LeaveRequestRejected`, `EmployeeTerminated` (thin, past-tense, acting user included)
- [ ] Listeners: notifications (queued, `notifications` queue), balance recalc (queued, `WithoutOverlapping` per employee), payroll sync (queued, `integrations`, tries/backoff/failed), audit (sync via subscriber)
- [ ] `shouldQueue` filter: payroll sync skipped for contractor employees
- [ ] `event:list` output committed to docs/ as the wiring reference
- [ ] Tests: action-dispatches-event (targeted fake), each listener in isolation, `assertListening` for all wirings
- [ ] One-page ADR: which reactions were deliberately NOT made events, and why

## Enterprise Project Example — Leave Approval, Full Wiring

```php
// Action (single writer of the fact)
final class ApproveLeaveRequest
{
    public function __invoke(LeaveRequest $leave, User $manager): void
    {
        DB::transaction(function () use ($leave, $manager) {
            $leave->update([
                'status'      => LeaveStatus::Approved,
                'approved_by' => $manager->id,
                'approved_at' => now(),
            ]);

            // Sync listener (audit) runs here, inside the transaction — atomic with the approval
            LeaveRequestApproved::dispatch($leave, $manager);
        });
    }
}
```

| Listener | Mode | Queue | Failure story |
|---|---|---|---|
| `RecordAuditEntry` (subscriber) | sync, in-txn | — | Throws ⇒ approval rolls back — auditing is an invariant |
| `NotifyEmployeeOfApproval` | queued | notifications | 3 tries; terminal failure → ops alert; employee still sees status in-app |
| `RecalculateLeaveBalance` | queued | default | `WithoutOverlapping($employeeId)`; idempotent recompute |
| `SyncAbsenceToPayroll` | queued | integrations | 5 tries, growing backoff; `failed()` flags `payroll_synced=false` for a reconciliation screen |

A quarter later, a customer wants Teams alerts for approvals in the Finance department: one new listener with a `shouldQueue` department filter. The action class diff: zero lines.

## Interview Questions

1. **What problem do events solve in application design?** They decouple a core action from its open-ended set of side effects: the action announces a fact; consumers react independently — new reactions don't modify (or re-risk) the action.
2. **Sync vs queued listener — practical differences?** Sync runs in the dispatching request (and its transaction): adds latency; exceptions can roll back/fail the request. Queued becomes an independent queue job with its own retries, backoff, and `failed()`; runs without request auth context.
3. **Event vs observer — when each?** Observers react to persistence lifecycle regardless of cause (good for data hygiene; skipped by mass updates). Events mark business moments dispatched explicitly from actions — so seeding or imports don't accidentally trigger onboarding flows.
4. **One of four queued listeners fails — what happens to the others?** Nothing; each queued listener executes as an isolated job. Only the failed one retries per its own policy — no duplicate side effects from siblings.
5. **How does `Event::fake` work, and its classic pitfall?** Replaces the dispatcher with a recorder so listeners never run; you assert on dispatches. Pitfall: faking everything also swallows Eloquent model events, disabling observers mid-test — pass an explicit event array.
6. **What is a subscriber and when is it better than separate listeners?** One class subscribing multiple events to named methods — ideal for cross-cutting concerns (audit trail) where seeing all triggers together beats fifteen scattered files.
7. **Where do events go wrong architecturally?** Single-consumer events (ceremony), events dispatching events (untraceable workflows), events used as function calls needing return values. Multi-step business flows want explicit orchestration; events want genuine fan-out.
8. **What exactly is serialized in a queued listener's payload?** The event object: models become class+ID identifiers (refetched fresh per listener at run time); other properties are plainly serialized. Point-in-time values must be captured as scalars at dispatch.

## Laravel Documentation References

- https://laravel.com/docs/12.x/events
- https://laravel.com/docs/12.x/events#registering-events-and-listeners
- https://laravel.com/docs/12.x/events#queued-event-listeners
- https://laravel.com/docs/12.x/events#event-subscribers
- https://laravel.com/docs/12.x/events#testing
- https://laravel.com/docs/12.x/eloquent#observers

## Additional Resources

- Book: "Laravel Beyond CRUD" (Spatie) — actions + domain events chapters
- Article: Martin Fowler, "Domain Event" — the pattern's origin and intent
- Package: `spatie/laravel-event-sourcing` — when events become the source of truth (contrast with this lesson's notification-style events)
- Package: `spatie/laravel-activitylog` — production-grade audit trail to compare with the subscriber approach
- Talk: "Event-driven Laravel" — Laracon (watch a recent edition)
