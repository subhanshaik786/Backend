# Phase 5 · Lesson 4 — Model Events, Observers & Boot Lifecycle

> **Phase 5 — Eloquent ORM** · Estimated time: **5 hours**

## Learning Objectives

- [ ] Name every model lifecycle event from `retrieved` to `forceDeleted` and when each fires
- [ ] Write and register observers, and recognize the point where observers become a code smell
- [ ] Distinguish `boot()`, `booted()`, and the `bootTraitName()` pattern, and use each correctly
- [ ] Combine model events with transactions safely using `ShouldHandleEventsAfterCommit`
- [ ] Mute events deliberately with `withoutEvents`, `saveQuietly`, and friends — and know the cost
- [ ] Build a production-grade audit log with observers, including the mass-operation blind spot

## Why This Topic Exists

Some behavior must happen *every* time a model changes, no matter which controller, command, or job triggered the change: stamping `tenant_id`, writing an audit row, invalidating a cache, syncing a search index. Scattering that behavior across call sites guarantees a missed one. Model events are Eloquent's hook system for "always do X when Y happens to this model", and observers are the organizing pattern that keeps those hooks out of the model class.

The same mechanism is also one of the most abused features in Laravel. Codebases where saving an `Employee` triggers five observers which send mail, call APIs, and update six other models become impossible to reason about — action at a distance, invisible in the controller, agony to test. So this lesson teaches both faces: how to use lifecycle hooks well, and the judgment for when the "magic" has crossed into liability. The transaction interplay (events firing before commit) is a recurring production incident generator and gets dedicated treatment.

## Theory

### 1. The Lifecycle Event Map

For a single `save()` of a new model:

```
retrieved                       (only on hydration from DB — queries, find)
   │
   ▼  (new model save path)
saving      ──► creating ──► [INSERT] ──► created ──► saved
   │
   ▼  (existing model save path)
saving      ──► updating ──► [UPDATE] ──► updated ──► saved

delete():        deleting ──► [soft or hard delete] ──► deleted
restore():       restoring ──► [UPDATE deleted_at=null] ──► restored
forceDelete():   deleting ──► [DELETE] ──► deleted ──► forceDeleted
replicate():     replicating (before the copy is returned)
```

The complete list: `retrieved`, `creating`, `created`, `updating`, `updated`, `saving`, `saved`, `deleting`, `deleted`, `trashed`, `restoring`, `restored`, `replicating`, `forceDeleting`, `forceDeleted`.

Semantics that matter in practice:

- `saving`/`saved` wrap **both** create and update — the place for "always" logic like normalization.
- `creating`/`updating` fire **before** the SQL; mutating the model here changes what is written. Returning `false` from a "before" hook **aborts** the operation (save/delete returns false — silent unless you check).
- `updating`/`updated` fire only when the model is dirty; a no-change `save()` skips them (but `saving`/`saved` still run).
- `trashed` fires on soft delete specifically (after `deleted`); `forceDeleted` fires only on a real row removal, letting you distinguish the two cleanly.
- `retrieved` fires per hydrated model — an expensive listener here turns a 1 000-row query into 1 000 listener invocations.

Subscribing inline (fine for one or two small hooks):

```php
class Employee extends Model
{
    protected static function booted(): void
    {
        static::creating(function (Employee $employee) {
            $employee->employee_code ??= EmployeeCode::next($employee->tenant_id);
        });

        static::saving(function (Employee $employee) {
            $employee->email = mb_strtolower(trim($employee->email));
        });
    }
}
```

### 2. Observers

An observer collects a model's event handlers into one class:

```php
class EmployeeObserver
{
    public function creating(Employee $employee): void
    {
        $employee->employee_code ??= EmployeeCode::next($employee->tenant_id);
    }

    public function updated(Employee $employee): void
    {
        if ($employee->wasChanged('department_id')) {
            OrgChartCache::invalidate($employee->tenant_id);
        }
    }

    public function deleted(Employee $employee): void
    {
        if (! $employee->isForceDeleting()) {
            $employee->leaveRequests()->delete();   // cascade soft delete
        }
    }

    public function forceDeleted(Employee $employee): void
    {
        Storage::deleteDirectory("employees/{$employee->id}");
    }
}
```

Registration — attribute form (preferred, discoverable from the model) or explicit:

```php
use Illuminate\Database\Eloquent\Attributes\ObservedBy;

#[ObservedBy(EmployeeObserver::class)]
class Employee extends Model { }

// or in AppServiceProvider::boot():
Employee::observe(EmployeeObserver::class);
```

Observers resolve from the container, so constructor-inject services:

```php
class EmployeeObserver
{
    public function __construct(
        private readonly SearchIndexer $indexer,
        private readonly OrgChartCache $cache,
    ) {}
}
```

### 3. When Observers Become a Code Smell

Heuristics that separate healthy hooks from a haunted codebase:

| Healthy in an observer | Smell — move it out |
|---|---|
| Attribute derivation (codes, slugs, stamps) | Business workflow ("when approved, pay out") |
| Cache/search-index invalidation | Sending mail/notifications to humans |
| Audit logging | Calling external APIs synchronously |
| Cascading soft deletes | Updating unrelated aggregates across modules |
| Enforcing invariants (throwing) | Long chains: observer saves model B, whose observer saves C… |

The underlying test: **would a developer reading the controller be dangerously surprised?** `create()` also writing an audit row surprises no one. `update(['status' => 'approved'])` silently transferring money is a trap. Workflows deserve explicit orchestration — a service/action class that *visibly* does the steps:

```php
// Instead of hiding payout in LeaveRequestObserver::updated()...
class ApproveLeaveRequest
{
    public function execute(LeaveRequest $request, Employee $approver): void
    {
        DB::transaction(function () use ($request, $approver) {
            $request->update(['status' => LeaveStatus::Approved, 'approved_by' => $approver->id]);
            $this->balances->deduct($request);
        });

        LeaveApproved::dispatch($request);   // explicit domain event, visible here
    }
}
```

Observer-driven side effects also silently **don't** run on mass operations (`Query->update()`, `upsert`, mass `delete`) — the more business logic lives in observers, the more dangerous every bulk statement becomes. Keep observers to infrastructure concerns and the blind spot stays survivable.

### 4. boot(), booted(), and Trait Booting

Eloquent initializes each model class once per request lifecycle:

```
Model first used
   └── static::boot()          // framework wiring; traits booted here
         ├── bootSoftDeletes(), bootBelongsToTenant(), ... (each used trait)
         └── static::booted()  // your hook — scopes, event listeners
```

```php
class Employee extends Model
{
    // Rarely override boot(); if you do, ALWAYS call parent first
    protected static function boot(): void
    {
        parent::boot();          // forgetting this breaks trait booting entirely
        // low-level wiring only
    }

    // The normal extension point:
    protected static function booted(): void
    {
        static::addGlobalScope(new TenantScope);
        static::creating(fn (self $m) => $m->public_id ??= (string) Str::ulid());
    }
}
```

**Trait booting** is the mechanism behind every "just use the trait" package feature: a trait named `Xyz` may define `bootXyz()` (called once per class using it) and `initializeXyz()` (called per instance — for setting `$casts`/`$hidden` additions):

```php
trait Auditable
{
    protected static function bootAuditable(): void
    {
        static::observe(AuditObserver::class);
    }

    public function initializeAuditable(): void
    {
        $this->hidden[] = 'internal_audit_ref';
    }
}

class Invoice extends Model
{
    use Auditable;   // wiring happens automatically — no boot() edits
}
```

This is how `SoftDeletes` (`bootSoftDeletes` adds the scope), `HasUuids`, and your own `BelongsToTenant` compose without collisions. It is the pattern to reach for whenever the same lifecycle wiring must apply to many models.

### 5. Events + Transactions: afterCommit

The hazard: `created` fires right after the INSERT — **inside** the enclosing transaction. A listener that talks to the outside world acts on data that may never commit:

```
BEGIN
INSERT employees ...
  └─ created event ──► listener queues welcome mail / indexes to search
...more work... ──► ROLLBACK
                     └─ mail already queued for an employee that never existed
```

Fixes:

```php
// 1. Model-level: hold this model's event DISPATCH until the transaction commits
use Illuminate\Contracts\Database\Events\ShouldHandleEventsAfterCommit;

class Employee extends Model implements ShouldHandleEventsAfterCommit { }

// 2. Listener/job-level: the listener runs only after commit
class IndexEmployee implements ShouldQueue, ShouldQueueAfterCommit { }

// 3. Ad-hoc:
DB::afterCommit(fn () => SearchIndexer::index($employee));
```

With `ShouldHandleEventsAfterCommit`, events raised inside a transaction are buffered; on commit they dispatch, on rollback they are discarded. Outside a transaction, behavior is unchanged (immediate). Caveats: "before" hooks (`creating`, `saving`) are unaffected — they must run pre-SQL by definition; and code that *relies* on a `created` listener running synchronously before the next line will break when you add the interface, so audit listeners when adopting it.

### 6. Muting Events

```php
// All events for all models inside the closure:
$employees = Employee::withoutEvents(fn () => Employee::factory()->count(500)->create());

// Per-operation quiet variants:
$employee->saveQuietly();
$employee->updateQuietly(['last_seen_at' => now()]);
$employee->deleteQuietly();
$employee->restoreQuietly();
$employee->forceDeleteQuietly();
```

Legitimate uses: data repairs and imports (observer side effects would spam), touching bookkeeping columns from *inside* an observer (prevents recursion — `saveQuietly` in a `saved` handler is the standard recursion breaker), and seeding (`WithoutModelEvents` on seeders).

The cost: every muted write is invisible to whatever the observers guaranteed — audit logs, search sync, cache busting. In an audited HR system, `saveQuietly` on business data is itself an audit finding unless the compensating action (manual audit entry, reindex command) is part of the change. Treat quiet writes like `withoutGlobalScope`: grep-able, justified, rare.

### 7. Enterprise Audit Log via Observers

The canonical legitimate observer. Requirements: who, what, before/after, when, from where — for every change to sensitive models.

```php
Schema::create('audit_logs', function (Blueprint $table) {
    $table->id();
    $table->foreignUlid('tenant_id')->index();
    $table->string('action', 20);                    // created|updated|deleted|restored|force_deleted
    $table->morphs('auditable');                     // auditable_type, auditable_id + index
    $table->foreignId('actor_id')->nullable();       // null = system/console
    $table->json('old_values')->nullable();
    $table->json('new_values')->nullable();
    $table->string('ip_address', 45)->nullable();
    $table->string('user_agent', 512)->nullable();
    $table->timestamp('created_at')->useCurrent();   // append-only: no updated_at
});
```

```php
class AuditObserver
{
    public function created(Model $model): void
    {
        $this->write('created', $model, [], $this->auditable($model, $model->getAttributes()));
    }

    public function updated(Model $model): void
    {
        $changes = $this->auditable($model, $model->getChanges());
        if ($changes === []) {
            return;                                   // e.g. only ignored columns changed
        }
        $old = array_intersect_key($model->getOriginal(), $changes);
        $this->write('updated', $model, $old, $changes);
    }

    public function deleted(Model $model): void
    {
        $this->write($model->exists ? 'deleted' : 'force_deleted', $model, [], []);
    }

    private function write(string $action, Model $model, array $old, array $new): void
    {
        AuditLog::create([
            'tenant_id'      => $model->tenant_id,
            'action'         => $action,
            'auditable_type' => $model->getMorphClass(),
            'auditable_id'   => $model->getKey(),
            'actor_id'       => Auth::id(),
            'old_values'     => $old,
            'new_values'     => $new,
            'ip_address'     => Request::ip(),
            'user_agent'     => Str::limit((string) Request::userAgent(), 500),
        ]);
    }

    private function auditable(Model $model, array $attributes): array
    {
        // Never persist secrets/PII into the audit trail
        return Arr::except($attributes, [
            'password', 'remember_token', 'ssn', 'bank_account_number', 'updated_at',
        ]);
    }
}
```

Wire it with the `Auditable` trait from §4 so any model opts in with one `use`. Production hardening notes:

- The audit write should share the business transaction (same connection, no `afterCommit`) so a rollback also discards the audit row — you audit what *happened*, not what was attempted. If your compliance regime requires attempt-logging, that is a separate log.
- Mass operations bypass observers — pair the observer with either a team rule ("no mass updates on audited models") enforced in review, or periodic reconciliation.
- `AuditLog` itself must be append-only: no `updated_at`, no fillable `id`, write access denied to the app's normal flows, retention handled by `MassPrunable`.
- At serious write volume, buffer: observer pushes to a queue (`afterCommit` then acceptable — the business data committed) and a worker bulk-inserts.

## Real-World Use Cases

- **HRMS**: `AuditObserver` on `Employee`, `LeaveRequest`, `Payslip` satisfies the "who changed this salary" question in every HR dispute; cascade soft deletes ride `deleted`; `employee_code` assignment rides `creating`.
- **ERP**: `InvoiceObserver::updated` invalidates the receivables dashboard cache when `status` changes; sequential invoice-number assignment lives in `creating` behind a locked counter table.
- **CRM**: `ContactObserver::saved` re-syncs the contact into the search index via a `ShouldQueueAfterCommit` job; dedupe fingerprints computed in `saving`.
- **SaaS**: `BelongsToTenant::bootBelongsToTenant` stamps `tenant_id` on `creating` — the single most load-bearing model event in the codebase; `TenantObserver::created` provisions default roles and settings.
- **Ops reality**: a data-repair command uses `withoutEvents` to fix 80k rows without triggering 80k search reindexes, then dispatches one full-reindex job and inserts one manual audit entry describing the repair.

## Best Practices

| Practice | Rationale |
|---|---|
| Observers for infrastructure (audit, cache, index); services for workflows | Keeps business steps visible where they are invoked |
| Prefer `#[ObservedBy]` on the model | The model file reveals its own attached behavior |
| One observer per concern, not one giant observer per model | `AuditObserver` + `SearchObserver` compose; a 400-line `EmployeeObserver` does not |
| Guard `updated` logic with `wasChanged('column')` | Most updates don't touch the column you care about |
| `ShouldHandleEventsAfterCommit` / `ShouldQueueAfterCommit` for outward side effects | Rollback must cancel the side effect |
| Audit writes share the business transaction | Atomic: the change and its trail commit or vanish together |
| Break observer recursion with `saveQuietly` on bookkeeping columns | `saved` → `save()` → `saved` is a stack overflow |
| Never bulk-operate on observer-dependent models without a plan | Mass ops fire no events — the observer's guarantees vanish |
| Quiet writes require a justification comment + compensating action | They punch holes in every observer guarantee |
| Always `parent::boot()` when overriding `boot()` | Skipping it silently disables all trait booting |

## Common Mistakes

**Business workflow hidden in an observer** ❌

```php
class LeaveRequestObserver
{
    public function updated(LeaveRequest $request): void
    {
        if ($request->wasChanged('status') && $request->status === LeaveStatus::Approved) {
            $this->balances->deduct($request);          // invisible money-adjacent logic
            Mail::to($request->employee)->send(...);    // fires even from data repairs
        }
    }
}
```

✅

```php
// Explicit action invoked by the controller/job; observer keeps only audit/cache
class ApproveLeaveRequest
{
    public function execute(LeaveRequest $request, Employee $approver): void { /* §3 */ }
}
```

**Side effect before commit** ❌

```php
public function created(Employee $employee): void
{
    WelcomeEmail::dispatch($employee);   // transaction may still roll back
}
```

✅

```php
class WelcomeEmail implements ShouldQueue, ShouldQueueAfterCommit { }
// or: class Employee extends Model implements ShouldHandleEventsAfterCommit { }
```

**Observer recursion** ❌

```php
public function saved(Employee $employee): void
{
    $employee->search_vector = $this->vectorize($employee);
    $employee->save();                    // fires saved → infinite loop
}
```

✅

```php
public function saved(Employee $employee): void
{
    if ($employee->wasChanged('search_vector')) {
        return;                            // belt
    }
    $employee->search_vector = $this->vectorize($employee);
    $employee->saveQuietly();              // suspenders
}
```

**Assuming events on mass operations** ❌

```php
// "The observer will audit these terminations"
Employee::where('department_id', $closed->id)->update(['terminated_on' => now()]);
// zero events, zero audit rows
```

✅

```php
Employee::where('department_id', $closed->id)
    ->cursor()
    ->each(fn (Employee $e) => $e->update(['terminated_on' => now()]));
// or: keep the mass update and write the audit entries explicitly in the same transaction
```

**Overriding boot without parent** ❌

```php
protected static function boot(): void
{
    static::creating(fn ($m) => $m->code = Str::ulid());
    // parent::boot() missing → SoftDeletes, tenant trait, everything: dead
}
```

✅

```php
protected static function booted(): void   // use booted(); parent handled for you
{
    static::creating(fn ($m) => $m->code = Str::ulid());
}
```

## Performance Considerations

- **`retrieved` is a per-row multiplier**: a listener costing 1ms turns a 2 000-row report query into 2 seconds of listener time. Almost nothing belongs on `retrieved`.
- **Synchronous observers extend request latency and lock time**: an audit INSERT is fine; a 300ms search-index HTTP call inside `saved` — inside a transaction — holds row locks for 300ms. Queue outward calls (`ShouldQueueAfterCommit`).
- **Import paths**: 50k `create()` calls run 50k× every registered hook. Use `withoutEvents` + bulk insert + one reconciliation job (reindex, single audit entry) for bulk loads.
- **Event overhead itself is small** (an in-process dispatch) — the listeners are the cost. Measure listeners, not the mechanism.
- **Buffered audit at high volume**: queue-and-bulk-insert audit rows once sustained write rates make one-INSERT-per-change measurable; keep the synchronous path for low-volume, high-sensitivity models like `Payslip`.
- **`getChanges()`/`getOriginal()` are in-memory** — dirty-diff auditing adds no queries beyond the audit INSERT itself.

## Security Considerations

- **Audit logs are security infrastructure**: append-only table, no update path in the app, separate retention, and excluded columns (passwords, tokens, SSNs) filtered *before* JSON-encoding into `old_values`/`new_values` — an audit log full of password hashes is a second breach surface.
- **Attribute `Auth::id()` and request context at write time**: console/queue contexts yield `null` actor — record the cause (`artisan:command-name`, job class) instead of leaving it blank, or forensic value drops sharply.
- **Muting events can erase the trail**: `saveQuietly` on an audited model is the insider-threat pattern (change data, skip the log). Restrict quiet writes on audited models via code review policy and, for high-stakes tables, database-level triggers as a backstop the application cannot mute.
- **Invariant enforcement in `creating`/`updating` is a control**: throwing on a missing `tenant_id` (rather than defaulting) converts a scoping bug into a loud failure instead of silent cross-tenant data.
- **`forceDeleted` hooks that clean storage must be idempotent and safe against path injection** — derive paths from the model key, never from user-supplied attributes.

## Hands-On Exercises

1. **Event tracer**: Register listeners for all fifteen events on a scratch model that append `event:id` to a log. Run create, no-change save, dirty update, soft delete, restore, force delete; predict the exact sequence first, then verify. Keep the output table — it is a better reference than any doc.
2. **Observer + trait wiring**: Build the `Auditable` trait (`bootAuditable` registering `AuditObserver`) and apply it to `Employee` and `LeaveRequest`. Test created/updated/deleted paths write correct diff rows and that `password`-like fields never appear.
3. **The rollback drill**: In one test, wrap `Employee::create()` in a transaction that then throws. With a naive `created` listener, assert the fake queue received the welcome job anyway; add `ShouldQueueAfterCommit`; assert it no longer does — and still does on the commit path.
4. **Recursion breaker**: Write a `saved` hook maintaining a computed `search_name` column. First implement it wrong (plain `save()`), watch the loop guard trip, then fix with `wasChanged` + `saveQuietly` and assert exactly two queries per update.
5. **Mass-op blind spot**: Bulk-terminate a department via query `update()`, show zero audit rows; refactor to the per-model path and then to the "mass update + explicit audit insert in one transaction" path; benchmark all three on 10k rows and write up which you'd ship and why.

## Mini Project

**"Change History" panel for an HRMS employee profile.**

Requirements checklist:

- [ ] `audit_logs` schema as in §7, append-only, `MassPrunable` after 3 years
- [ ] `Auditable` trait with `bootAuditable`; applied to `Employee`, `LeaveRequest`, `Department`
- [ ] Redaction list per model (`ssn`, salary fields) honored in both old and new values
- [ ] Actor attribution covers web (user id + IP), queue (job class), and console (command name)
- [ ] Audit rows share the business transaction; a rolled-back update leaves no trail — proven by test
- [ ] Timeline endpoint: paginated, per-employee, morph-resolved, showing "R. Sharma changed Department from Sales to Marketing, 2 Mar 2026 14:03"
- [ ] Repair command demonstrates the sanctioned quiet-write pattern: `withoutEvents` + single explanatory audit entry
- [ ] Test greps forbid `saveQuietly`/`updateQuietly` on audited models outside the sanctioned namespace

## Enterprise Project Example

How the pieces stack on one model in a multi-tenant HRMS — every attached behavior declared and discoverable at the top of the file:

```php
#[ObservedBy([AuditObserver::class, SearchSyncObserver::class])]
#[ScopedBy(TenantScope::class)]
class Employee extends Model implements ShouldHandleEventsAfterCommit
{
    use SoftDeletes;          // bootSoftDeletes → soft-delete scope + events
    use BelongsToTenant;      // bootBelongsToTenant → creating stamp + scope
    use Auditable;            // bootAuditable → (already covered by ObservedBy here)
    use HasFactory;

    protected static function booted(): void
    {
        static::creating(function (self $employee) {
            $employee->public_id ??= (string) Str::ulid();
            $employee->employee_code ??= EmployeeCode::next($employee->tenant_id);
        });
    }
}
```

The division of labor a reviewer should be able to recite: **traits** carry reusable lifecycle wiring; **observers** carry infrastructure side effects (audit, search) and are listed on the model; **`booted()`** carries model-specific derivations; **action classes** (not shown, deliberately) carry every business workflow; **`ShouldHandleEventsAfterCommit`** guarantees no observer talks to the outside world about uncommitted data. When a new developer asks "what happens when I save an Employee?", the answer is read off the class header — that discoverability is the difference between event-driven design and event-driven archaeology.

## Interview Questions

1. **Walk through the events fired by `$model->save()` for a new model inside a transaction.**
   `saving`, then `creating`, then the INSERT executes, then `created`, then `saved` — all inside the transaction, before commit. With `ShouldHandleEventsAfterCommit`, the after-hooks' dispatch is deferred to commit and discarded on rollback; `saving`/`creating` still run pre-SQL regardless.

2. **What does returning `false` from a `creating` listener do?**
   Aborts the operation: no INSERT runs and `save()` returns `false`. It is a silent veto — callers must check the return value or use hooks that throw exceptions instead for loud failure.

3. **When do observers become an anti-pattern?**
   When they carry business workflow (payments, approvals, human-facing notifications) rather than infrastructure — producing action-at-a-distance the calling code doesn't reveal, breaking on mass operations, and firing during imports/repairs. Workflows belong in explicit action/service classes; observers keep audit, cache, and index concerns.

4. **Explain `boot()` vs `booted()` vs `bootTraitName()`.**
   `boot()` is the framework's once-per-class initializer that also boots traits — override rarely and always call `parent::boot()`. `booted()` is the intended user hook, running after boot completes. A trait named `Xyz` can define `bootXyz()` (once per using class) and `initializeXyz()` (per instance) — the composition mechanism behind SoftDeletes, HasUuids, and custom tenant traits.

5. **Why is dispatching a queued job from a `created` listener risky, and what are the fixes?**
   The event fires before the transaction commits; a worker can process the job against an uncommitted or rolled-back row. Fix with `ShouldHandleEventsAfterCommit` on the model, `ShouldQueueAfterCommit` on the listener/job, or `DB::afterCommit()`.

6. **Which operations fire no model events at all?**
   Anything not hydrating models: query-builder mass `update`/`delete`, `upsert`, `insert`, `truncate`, raw SQL, and increment/decrement executed as mass operations. Observer-guaranteed behavior must account for these paths explicitly.

7. **When is `saveQuietly` appropriate?**
   Inside observers to update bookkeeping columns without re-triggering events (recursion breaker), and in sanctioned data-repair/import paths paired with compensating actions (manual audit entry, reindex). On audited business data outside those cases it is a governance problem, not a convenience.

8. **Design constraints for an observer-based audit log?**
   Append-only storage; diff via `getChanges()`/`getOriginal()`; redact secrets before persisting; write within the business transaction for atomicity; attribute actor across web/queue/console contexts; handle the mass-operation blind spot by policy or reconciliation; prune on a retention schedule.

## Laravel Documentation References

- https://laravel.com/docs/12.x/eloquent#events — the event list, closures, `ObservedBy`, observers
- https://laravel.com/docs/12.x/eloquent#muting-events — `withoutEvents`, quiet methods
- https://laravel.com/docs/12.x/eloquent#events-and-transactions — `ShouldHandleEventsAfterCommit`
- https://laravel.com/docs/12.x/events — listeners, queued listeners, `ShouldQueueAfterCommit`
- https://laravel.com/docs/12.x/queues#jobs-and-database-transactions — the commit-race mechanics

## Additional Resources

- Package: `owen-it/laravel-auditing` — mature audit package; compare its design against your hand-rolled observer
- Package: `spatie/laravel-activitylog` — lighter activity trail with the same observer underpinnings
- Article: "Action classes in Laravel" write-ups (freek.dev and Laravel News) — the observer-to-action refactor
- Book: *Laravel Beyond CRUD* (Spatie) — actions/domains chapters formalize where workflow logic lives
- Video: Laracasts "Eloquent Model Events and Observers" module
- Reference: `Illuminate\Database\Eloquent\Concerns\HasEvents` source — read `fireModelEvent` once; the whole mechanism demystifies in twenty lines
