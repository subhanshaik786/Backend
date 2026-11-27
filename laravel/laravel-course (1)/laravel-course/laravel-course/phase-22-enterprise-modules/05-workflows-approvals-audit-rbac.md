# Phase 22 · Module 5 — Cross-Cutting Engines: Approvals, Workflows, Audit & RBAC

> **Phase 22 — Enterprise Project Modules** · Estimated time: **10 hours**

## Module Overview

Modules 1–4 each needed the same four capabilities. Enterprise codebases that duplicate them per module rot fast; this module extracts them into shared engines:

1. **Approval system** — configurable multi-step chains (sequential and parallel), amount-based routing (a ₹40k PO needs one approver; ₹400k needs three), delegation (out-of-office), all hung off a single polymorphic `approvals` design and a small state machine.
2. **Workflow engine (lightweight)** — definitions, instances, transitions and guards for document lifecycles, so "draft → submitted → approved → posted" is data, not scattered `if` statements.
3. **Audit logging** — observer-driven who/what/when/before/after JSON trails via `spatie/laravel-activitylog`, plus a note on tamper-evidence.
4. **Enterprise RBAC recap** — the permission matrix seeded across every module, per-module gates, and how policies compose with team scoping.

**Actors**: any user can be a requester; approvers are resolved dynamically (role, reporting line, or named user); admins configure chains and workflows; auditors get read-only access to trails.

**Key business rules**

- An approval request is immutable once decided; re-submission creates a new request (versioned).
- Sequential steps activate one at a time; parallel steps activate together and the step completes per its `mode` (`all` must approve, or `any` one).
- A rejection at any step rejects the whole request; remaining steps are cancelled.
- Delegation transfers *pending tasks* within a window; the audit trail records both the delegate and the original approver.
- Workflow transitions are validated against the definition; guards (closures/invokables registered in code) can block a transition with a reason.
- Audit rows are append-only; the application role has no UPDATE/DELETE grant on the activity table in hardened deployments.

## Database Design

### Approval engine

#### `approval_flows` (configuration)

| Column | Type | Notes |
|---|---|---|
| id | bigint PK | |
| company_id | bigint FK | |
| name | varchar(120) | "PO approval" |
| approvable_type | varchar(60) | morph alias: `purchase_order`, `leave_request`, `stock_adjustment` |
| conditions | json | e.g. `{"amount_gte": 50000, "currency": "INR"}` — routing predicate |
| priority | smallint | first matching flow (highest priority) wins |
| is_active | boolean | |

#### `approval_flow_steps`

| Column | Type | Notes |
|---|---|---|
| id | bigint PK | |
| approval_flow_id | bigint FK | index |
| position | smallint | `unique(approval_flow_id, position)` |
| name | varchar(120) | "Finance review" |
| mode | enum('all','any') | parallel completion rule |
| approver_strategy | varchar(30) | `role` `user` `reporting_manager` `department_head` |
| approver_params | json | e.g. `{"role": "finance-controller"}` or `{"user_ids": [4, 9]}` |

#### `approval_requests` (runtime — one per submitted document)

| Column | Type | Notes |
|---|---|---|
| id | bigint PK | |
| company_id | bigint FK | |
| approval_flow_id | bigint FK | snapshot of which flow matched |
| approvable_type / approvable_id | varchar / bigint | polymorphic; index `(approvable_type, approvable_id)` |
| status | varchar(20) | `pending` `approved` `rejected` `cancelled` |
| requested_by | bigint FK users | |
| version | smallint default 1 | increments on resubmission |
| steps_snapshot | json | frozen copy of the flow's steps at submission time |
| decided_at | timestamp nullable | |

`unique(approvable_type, approvable_id, version)` — one live request per document version.

#### `approval_tasks` (one row per approver per active step)

| Column | Type | Notes |
|---|---|---|
| id | bigint PK | |
| approval_request_id | bigint FK | index |
| step_position | smallint | |
| approver_id | bigint FK users | index `(approver_id, status)` — the inbox query |
| delegated_from_id | bigint FK users nullable | set when task arrived via delegation |
| status | varchar(20) | `pending` `approved` `rejected` `skipped` `cancelled` |
| note | text nullable | |
| acted_at | timestamp nullable | |

#### `approval_delegations`

| Column | Type | Notes |
|---|---|---|
| id, company_id, from_user_id, to_user_id | | `from ≠ to`, no chains (a delegate cannot re-delegate) |
| starts_at / ends_at | timestamp | active window |
| reason | varchar(190) | |

### Workflow engine

| Table | Key columns |
|---|---|
| `workflow_definitions` | id, company_id, name, subject_type (morph alias), states json (`["draft","submitted","approved","posted"]`), initial_state, is_active |
| `workflow_transitions` | id, workflow_definition_id FK, name (`submit`, `approve`), from_state, to_state, guards json (list of registered guard keys), permissions json (abilities required), `unique(workflow_definition_id, name, from_state)` |
| `workflow_instances` | id, workflow_definition_id FK, subject_type/subject_id (unique together), current_state, index `(subject_type, subject_id)` |
| `workflow_transition_logs` | id, workflow_instance_id FK, transition_name, from_state, to_state, actor_id, context json, created_at — append-only |

### Audit log (spatie/laravel-activitylog's table, annotated)

| Column | Type | Notes |
|---|---|---|
| id | bigint PK | |
| log_name | varchar | per-module channel: `hrms`, `erp`, `crm`, `payroll` |
| description | varchar | `created` `updated` `deleted` or domain verbs (`posted`, `finalized`) |
| subject_type / subject_id | morph | the audited model |
| causer_type / causer_id | morph | the acting user (null for system/jobs) |
| properties | json | `{"old": {...}, "attributes": {...}}` — before/after diff |
| batch_uuid | uuid nullable | groups multi-model operations |
| created_at | timestamp | index `(subject_type, subject_id)`, `(causer_id, created_at)`, `(log_name, created_at)` |

### ASCII ERD

```
approval_flows ──< approval_flow_steps
      │ (matched at submit; steps frozen into snapshot)
      ▼
approval_requests ──< approval_tasks >── users (approver, delegated_from)
      │ approvable_type/id ──> purchase_orders | leave_requests | stock_adjustments | ...
approval_delegations (from_user → to_user, window)

workflow_definitions ──< workflow_transitions
      │
workflow_instances (subject morph) ──< workflow_transition_logs

activity_log (subject morph, causer morph) ──> any audited model
```

## Model Relationships

```php
// The contract any approvable document implements.
interface Approvable
{
    public function approvalAmount(): ?string;      // routing input (decimal string) or null
    public function approvalCompany(): int;
    public function onApprovalApproved(): void;     // e.g. flip PO to 'sent'
    public function onApprovalRejected(): void;
}

trait HasApprovals
{
    public function approvalRequests(): MorphMany
    {
        return $this->morphMany(ApprovalRequest::class, 'approvable')->orderByDesc('version');
    }

    public function currentApproval(): ?ApprovalRequest
    {
        return $this->approvalRequests->first();
    }
}

class ApprovalRequest extends Model
{
    protected $casts = ['steps_snapshot' => 'array', 'decided_at' => 'datetime'];

    public function approvable(): MorphTo { return $this->morphTo(); }
    public function tasks(): HasMany { return $this->hasMany(ApprovalTask::class); }
    public function flow(): BelongsTo { return $this->belongsTo(ApprovalFlow::class, 'approval_flow_id'); }
}

class ApprovalTask extends Model
{
    public function request(): BelongsTo { return $this->belongsTo(ApprovalRequest::class, 'approval_request_id'); }
    public function approver(): BelongsTo { return $this->belongsTo(User::class, 'approver_id'); }

    public function scopeInboxFor(Builder $q, User $user): Builder
    {
        return $q->where('approver_id', $user->id)->where('status', 'pending');
    }
}

class WorkflowInstance extends Model
{
    public function definition(): BelongsTo { return $this->belongsTo(WorkflowDefinition::class, 'workflow_definition_id'); }
    public function subject(): MorphTo { return $this->morphTo(); }
    public function logs(): HasMany { return $this->hasMany(WorkflowTransitionLog::class); }
}
```

## Controller & Service Flow

```php
// routes/engine.php
Route::middleware(['auth'])->group(function () {
    Route::get('approvals/inbox', ApprovalInboxController::class)->name('approvals.inbox');
    Route::post('approvals/tasks/{task}/act', ActOnApprovalTaskController::class)->name('approvals.act');
    Route::post('approvals/delegations', StoreDelegationController::class)->name('approvals.delegate');
    Route::get('audit/{subjectType}/{subjectId}', AuditTrailController::class)->name('audit.trail');
});
```

Submitting a document for approval — flow matching, snapshot, first step activation:

```php
// app/Services/Approvals/ApprovalEngine.php
class ApprovalEngine
{
    public function submit(Model&Approvable $document, User $requester): ApprovalRequest
    {
        return DB::transaction(function () use ($document, $requester) {
            $flow = ApprovalFlow::where('company_id', $document->approvalCompany())
                ->where('approvable_type', $document->getMorphClass())
                ->where('is_active', true)
                ->orderByDesc('priority')
                ->get()
                ->first(fn ($f) => $this->matches($f->conditions, $document));

            abort_if(!$flow, 422, 'No approval flow configured for this document.');

            $version = 1 + (int) $document->approvalRequests()->max('version');

            $request = ApprovalRequest::create([
                'company_id' => $document->approvalCompany(),
                'approval_flow_id' => $flow->id,
                'approvable_type' => $document->getMorphClass(),
                'approvable_id' => $document->getKey(),
                'status' => 'pending',
                'requested_by' => $requester->id,
                'version' => $version,
                'steps_snapshot' => $flow->steps()->orderBy('position')->get()->toArray(),
            ]);

            $this->activateStep($request, position: 1);
            return $request;
        });
    }

    private function matches(array $conditions, Approvable $doc): bool
    {
        if (isset($conditions['amount_gte'])
            && bccomp((string) $doc->approvalAmount(), (string) $conditions['amount_gte'], 2) < 0) {
            return false;
        }
        return true; // extend: currency, department, custom predicates
    }

    private function activateStep(ApprovalRequest $request, int $position): void
    {
        $step = collect($request->steps_snapshot)->firstWhere('position', $position);

        foreach ($this->resolveApprovers($request, $step) as $approver) {
            $effective = $this->applyDelegation($approver, $request->company_id);
            $request->tasks()->create([
                'step_position' => $position,
                'approver_id' => $effective->id,
                'delegated_from_id' => $effective->id === $approver->id ? null : $approver->id,
                'status' => 'pending',
            ]);
        }
        // Notify via the notification system (Module 6).
    }
}
```

Acting on a task — the state machine core:

```php
// app/Services/Approvals/ApprovalEngine.php (continued)
public function act(ApprovalTask $task, User $actor, bool $approve, ?string $note): void
{
    DB::transaction(function () use ($task, $actor, $approve, $note) {
        $task = ApprovalTask::whereKey($task->id)->lockForUpdate()->firstOrFail();
        abort_unless($task->status === 'pending', 422, 'Task already actioned.');
        abort_unless($task->approver_id === $actor->id, 403);

        $task->update([
            'status' => $approve ? 'approved' : 'rejected',
            'note' => $note, 'acted_at' => now(),
        ]);

        $request = ApprovalRequest::whereKey($task->approval_request_id)
            ->lockForUpdate()->firstOrFail();

        if (! $approve) {
            $request->tasks()->where('status', 'pending')->update(['status' => 'cancelled']);
            $request->update(['status' => 'rejected', 'decided_at' => now()]);
            $request->approvable->onApprovalRejected();
            return;
        }

        $step = collect($request->steps_snapshot)->firstWhere('position', $task->step_position);
        $stepTasks = $request->tasks()->where('step_position', $task->step_position)->get();

        $stepComplete = $step['mode'] === 'any'
            ? true
            : $stepTasks->whereIn('status', ['pending'])->isEmpty();

        if (! $stepComplete) return;

        if ($step['mode'] === 'any') { // sibling tasks no longer needed
            $request->tasks()->where('step_position', $task->step_position)
                ->where('status', 'pending')->update(['status' => 'skipped']);
        }

        $nextPosition = $task->step_position + 1;
        $hasNext = collect($request->steps_snapshot)->contains('position', $nextPosition);

        if ($hasNext) {
            $this->activateStep($request, $nextPosition);
        } else {
            $request->update(['status' => 'approved', 'decided_at' => now()]);
            $request->approvable->onApprovalApproved();
        }
    });
}
```

The workflow engine is the same shape, generalized:

```php
// app/Services/Workflow/WorkflowEngine.php
class WorkflowEngine
{
    /** @var array<string, class-string<Guard>> populated in a service provider */
    public static array $guards = [];

    public function apply(Model $subject, string $transitionName, User $actor, array $context = []): void
    {
        DB::transaction(function () use ($subject, $transitionName, $actor, $context) {
            $instance = WorkflowInstance::where([
                'subject_type' => $subject->getMorphClass(),
                'subject_id' => $subject->getKey(),
            ])->lockForUpdate()->firstOrFail();

            $transition = WorkflowTransition::where('workflow_definition_id', $instance->workflow_definition_id)
                ->where('name', $transitionName)
                ->where('from_state', $instance->current_state)
                ->first();

            abort_unless($transition, 422,
                "Cannot '{$transitionName}' from state '{$instance->current_state}'.");

            foreach ($transition->permissions ?? [] as $ability) {
                abort_unless($actor->can($ability), 403);
            }

            foreach ($transition->guards ?? [] as $key) {
                $guard = app(self::$guards[$key]);
                if (($reason = $guard->blocks($subject, $actor, $context)) !== null) {
                    throw ValidationException::withMessages(['transition' => $reason]);
                }
            }

            $from = $instance->current_state;
            $instance->update(['current_state' => $transition->to_state]);
            $instance->logs()->create([
                'transition_name' => $transitionName, 'from_state' => $from,
                'to_state' => $transition->to_state, 'actor_id' => $actor->id,
                'context' => $context,
            ]);

            event(new WorkflowTransitioned($subject, $transitionName, $from, $transition->to_state, $actor));
        });
    }
}
```

Guards are tiny invokable classes registered by key — e.g. `stock_available` for delivery posting, `period_open` for journal posting, `balance_sufficient` for leave. Definitions stay data; behavior stays code.

Audit logging wires on via the Spatie trait plus explicit domain events:

```php
class PurchaseOrder extends Model implements Approvable
{
    use HasApprovals, LogsActivity;

    public function getActivitylogOptions(): LogOptions
    {
        return LogOptions::defaults()
            ->useLogName('erp')
            ->logOnly(['status', 'supplier_id', 'grand_total'])
            ->logOnlyDirty()
            ->dontSubmitEmptyLogs();
    }
}

// Domain verbs beyond CRUD, recorded where they happen:
activity('payroll')
    ->performedOn($run)
    ->causedBy($actor)
    ->withProperties(['totals' => $run->totals])
    ->event('finalized')
    ->log('Payroll run finalized');
```

**Tamper-evidence note**: an audit table the app can rewrite is evidence, not proof. Hardening ladder: (1) revoke UPDATE/DELETE on `activity_log` from the app DB user; (2) hash-chain rows (store `sha256(prev_hash || row_payload)` per row, verify in a scheduled job); (3) ship logs to WORM storage (S3 object lock) for regulated environments. Teach auditors to trust the chain verification, not the table.

## Authorization

The engines themselves have a small permission surface; the RBAC recap below covers the modules.

| Ability | User | Manager | Module Admin | Auditor | Super Admin |
|---|---|---|---|---|---|
| act on own approval tasks | Y | Y | Y | | Y |
| view approval status of own documents | Y | Y | Y | Y | Y |
| create delegations (self) | Y | Y | Y | | Y |
| configure approval flows / workflows | | | Y | | Y |
| view audit trails (module) | | own team | Y | Y | Y |
| verify audit hash chain | | | | Y | Y |

**Enterprise RBAC recap.** Permissions are namespaced strings seeded per module: `hrms.employee.view`, `hrms.leave.decide-all`, `payroll.finalize`, `erp.invoice.post`, `crm.view-team`, `engine.flows.manage`. A single seeder builds the matrix:

```php
// database/seeders/PermissionMatrixSeeder.php
class PermissionMatrixSeeder extends Seeder
{
    private const MATRIX = [
        'employee'           => ['hrms.self.*', 'crm.view-own'],
        'manager'            => ['hrms.self.*', 'hrms.team.view', 'hrms.leave.decide-team', 'crm.view-team'],
        'hr-admin'           => ['hrms.*'],
        'payroll-officer'    => ['payroll.runs.create', 'payroll.runs.compute', 'payroll.structures.*'],
        'finance-controller' => ['payroll.*', 'erp.accounting.*', 'erp.period.close'],
        'warehouse-operator' => ['erp.delivery.post', 'erp.grn.post', 'erp.stock.view'],
        'sales-rep'          => ['crm.view-own', 'crm.leads.*', 'crm.deals.move-own', 'erp.quotation.*'],
        'auditor'            => ['audit.view-all', 'audit.verify-chain'],
    ];

    public function run(): void
    {
        foreach (Registry::allPermissions() as $name) {   // each module registers its permission list
            Permission::findOrCreate($name);
        }
        foreach (self::MATRIX as $role => $patterns) {
            Role::findOrCreate($role)->syncPermissions(
                collect(Registry::allPermissions())
                    ->filter(fn ($p) => Str::is($patterns, $p))
            );
        }
    }
}
```

Per-module gates compose with policies: `Gate::before` grants super-admin; policies check the namespaced permission *and* row-level scope (ownership/team/company). Rule of thumb taught across this phase: **permissions answer "can this role do this kind of thing"; policies answer "to this specific row"; scopes answer "which rows exist for you at all."**

## Validation

```php
// app/Http/Requests/Engine/StoreDelegationRequest.php
public function rules(): array
{
    return [
        'to_user_id' => ['required', 'different:from_user_id',
            Rule::exists('users', 'id')->where('company_id', $this->user()->company_id),
            function ($attr, $value, $fail) {
                // No delegation chains: target must not be actively delegating out.
                $active = ApprovalDelegation::where('from_user_id', $value)
                    ->where('starts_at', '<=', $this->date('ends_at'))
                    ->where('ends_at', '>=', $this->date('starts_at'))
                    ->exists();
                if ($active) $fail('That user is delegating their own approvals in this window.');
            }],
        'starts_at' => ['required', 'date', 'after_or_equal:now'],
        'ends_at' => ['required', 'date', 'after:starts_at',
            'before:' . now()->addDays(90)->toDateString()],
        'reason' => ['required', 'string', 'max:190'],
    ];
}
```

Flow-configuration validation (admin): steps array validated for contiguous positions starting at 1; `approver_params` validated *per strategy* (a `role` strategy requires an existing role name; `user` requires company-scoped user ids) using a `sometimes()` + match construct in `after()`. The subtle rule: an active flow whose strategy resolves to zero approvers must be rejected at config time — discovering it at submit time strands documents.

## API Design

| Method | Endpoint | Purpose |
|---|---|---|
| GET | /approvals/inbox | Pending tasks for me (+ delegated origin) |
| POST | /approvals/tasks/{id}/act | `{approve: bool, note}` |
| GET | /approvals/requests/{id} | Timeline: steps, tasks, decisions |
| POST | /approvals/delegations | Out-of-office delegation |
| GET | /audit/{type}/{id} | Audit trail for a record (policy-gated) |
| POST | /workflows/{subjectType}/{id}/transition | `{transition, context}` generic transition endpoint |

`ApprovalRequestResource` renders the timeline the UI needs: each snapshot step with its tasks (approver name, delegated-from, status, note, acted_at) plus a computed `current_step`. The audit endpoint returns Spatie activity rows mapped to `{event, causer, changes: [{field, old, new}], at}` — diff rendering happens client-side from the `properties` JSON.

## Vue + Inertia Integration

Pages: `Approvals/Inbox.vue`, `Approvals/Show.vue` (timeline), `Admin/Flows/Edit.vue`, `Audit/Trail.vue`.

```vue
<!-- resources/js/Pages/Approvals/Inbox.vue -->
<script setup>
import { useForm } from '@inertiajs/vue3'
import { ref } from 'vue'

const props = defineProps({
  tasks: Object, // paginated: { data: [{ id, document: {type_label, title, url, amount}, step_name, requested_by, delegated_from, requested_at }] }
})

const acting = ref(null)
const form = useForm({ approve: null, note: '' })

function act(task, approve) {
  acting.value = task.id
  form.approve = approve
  form.post(route('approvals.act', task.id), {
    preserveScroll: true,
    onFinish: () => { acting.value = null; form.reset() },
  })
}
</script>

<template>
  <div class="space-y-3">
    <h1 class="text-xl font-semibold">Approvals inbox</h1>

    <div v-for="task in tasks.data" :key="task.id" class="rounded border bg-white p-4">
      <div class="flex items-start justify-between">
        <div>
          <p class="text-sm font-medium">
            <a :href="task.document.url" class="text-indigo-600 hover:underline">
              {{ task.document.type_label }} — {{ task.document.title }}
            </a>
          </p>
          <p class="text-xs text-gray-500">
            Step: {{ task.step_name }} · Requested by {{ task.requested_by }} · {{ task.requested_at }}
          </p>
          <p v-if="task.delegated_from" class="text-xs text-amber-600">
            Delegated from {{ task.delegated_from }}
          </p>
          <p v-if="task.document.amount" class="mt-1 text-sm">{{ task.document.amount }}</p>
        </div>
        <div class="flex gap-2">
          <button class="rounded bg-green-600 px-3 py-1.5 text-sm text-white"
                  :disabled="acting === task.id" @click="act(task, true)">Approve</button>
          <button class="rounded bg-red-600 px-3 py-1.5 text-sm text-white"
                  :disabled="acting === task.id" @click="act(task, false)">Reject</button>
        </div>
      </div>
      <textarea v-if="acting === task.id" v-model="form.note" rows="2" placeholder="Note (required to reject)"
                class="mt-3 w-full rounded border-gray-300 text-sm" />
    </div>

    <p v-if="!tasks.data.length" class="text-sm text-gray-500">Nothing waiting on you.</p>
  </div>
</template>
```

The inbox is deliberately document-agnostic: the backend resolves each `approvable` into a uniform `document` shape (`type_label`, `title`, `url`, `amount`) via a per-model presenter, so new approvable types need zero frontend changes.

## Performance Considerations

- The inbox query is `approval_tasks (approver_id, status)` — index hit, paginated; badge counts via a cached `COUNT` invalidated on task writes for that user.
- Resolving the `approvable` for N inbox rows is a classic polymorphic N+1: use `->with('request.approvable')` and constrain eager-loaded columns via `MorphTo::morphWith([...])`.
- `activity_log` grows fastest of all engine tables (every update everywhere): monthly partitions or scheduled archival (>18 months to cold storage), and always query it by subject or causer index, never unfiltered by date alone.
- Snapshotting flow steps into the request costs a few KB per request but removes joins from every subsequent read and makes historical requests immune to flow edits — the right trade at this volume.
- Workflow transition lookup is `(definition, name, from_state)` unique — cache active definitions per company (they change rarely, read constantly).
- Delegation resolution runs at task creation, not at read time — an out-of-office toggle must not require rewriting existing rows (only pending tasks are transferred by an explicit command).

## Security Considerations

- **Approval integrity is the point.** Enforce approver identity server-side (`task.approver_id === actor.id`), forbid self-approval at flow level (requester excluded from resolved approvers), and record delegation provenance on every task.
- Config changes to flows are themselves high-privilege mutations — audit-log them and consider requiring approval for flow edits in regulated deployments (the engine can approve its own configuration changes).
- The generic workflow transition endpoint must resolve `subjectType` through an allowlist morph map — never instantiate a class from user input.
- Guards run inside the transaction; they must be side-effect free (pure checks) so a blocked transition leaves no trace but the log.
- Audit `properties` can contain sensitive before/after values (salaries): apply attribute-level redaction (`logExcept(['ssn'])`) and gate trail visibility per log_name.

## Testing Strategy

```php
it('routes to the correct flow by amount', function () {
    seedFlow('PO small', amountGte: 0, priority: 1, steps: 1);
    seedFlow('PO large', amountGte: 100000, priority: 2, steps: 3);

    $po = PurchaseOrder::factory()->create(['grand_total' => 250000]);
    $request = app(ApprovalEngine::class)->submit($po, actor());

    expect($request->flow->name)->toBe('PO large')
        ->and(collect($request->steps_snapshot))->toHaveCount(3);
});

it('completes an any-mode step on first approval and skips siblings', function () {
    $request = submitWithParallelStep(mode: 'any', approvers: 3);
    $task = $request->tasks->first();

    app(ApprovalEngine::class)->act($task, $task->approver, true, null);

    expect($request->tasks()->where('status', 'skipped')->count())->toBe(2)
        ->and($request->fresh()->status)->toBe('approved');
});

it('rejects the whole request when any step rejects', function () {
    $request = submitWithSequentialSteps(2);
    $task = $request->tasks()->where('step_position', 1)->first();

    app(ApprovalEngine::class)->act($task, $task->approver, false, 'Budget exceeded');

    expect($request->fresh()->status)->toBe('rejected')
        ->and($request->tasks()->where('status', 'pending')->count())->toBe(0);
});

it('routes new tasks to the delegate inside the window', function () {
    $approver = User::factory()->create();
    $delegate = User::factory()->create();
    ApprovalDelegation::factory()->create([
        'from_user_id' => $approver->id, 'to_user_id' => $delegate->id,
        'starts_at' => now()->subDay(), 'ends_at' => now()->addWeek(),
    ]);

    $request = submitWithNamedApprover($approver);
    $task = $request->tasks->first();

    expect($task->approver_id)->toBe($delegate->id)
        ->and($task->delegated_from_id)->toBe($approver->id);
});

it('blocks workflow transitions failing a guard', function () {
    WorkflowEngine::$guards['always_blocks'] = AlwaysBlocksGuard::class;
    $invoice = Invoice::factory()->withWorkflow('draft', transition: 'post', guards: ['always_blocks'])->create();

    expect(fn () => app(WorkflowEngine::class)->apply($invoice, 'post', actor()))
        ->toThrow(ValidationException::class);
});
```

## Common Pitfalls

1. **Reading approver lists live from the flow at decision time** — an admin editing a flow mid-request silently changes who must approve in-flight documents. Snapshot steps at submission.
2. **Approval state on the document itself** (`po.approval_status`) as the only record — you lose who approved which step, when, with what note. The document keeps a denormalized status; the request/tasks are the truth.
3. **Forgetting the rejection cascade** — pending parallel-sibling tasks left `pending` forever clutter inboxes and double-fire notifications. Every terminal decision must settle all outstanding tasks.
4. **Allowing delegation chains** — A→B→C makes provenance ambiguous and enables approval laundering. One hop, recorded.
5. **A "workflow engine" that's actually hardcoded** `if ($status === 'draft')` in twelve controllers — the definitions table exists precisely so a new document type or an extra state is config plus one guard class, not a sprint.
6. **Audit log via model events only** — bulk queries (`update()`, `upsert()`, raw SQL) bypass Eloquent events silently. Route bulk mutations through services that log explicitly, and document which paths are audited.
7. **Trusting `causer` in queued jobs** — `auth()->user()` is null in workers; pass the actor id into jobs explicitly and set `causedBy` manually.

## Exercises

1. **Escalations**: add `escalate_after_hours` to flow steps; a scheduled job reassigns (or duplicates) overdue pending tasks to the approver's manager, with an `escalated` marker in the timeline.
2. **Conditional steps**: support a `condition` JSON on steps (e.g. skip "Finance review" when amount < 10k) evaluated at activation, writing `skipped` tasks so the timeline stays complete.
3. **Approval analytics**: build a report of average time-per-step and per-approver throughput/bottlenecks from `approval_tasks`, as two grouped queries and a bar chart page.
4. **Hash-chained audit**: implement the tamper-evidence ladder — add `row_hash`/`prev_hash` to a wrapper table around activity rows, a verification artisan command, and a test proving an UPDATE breaks the chain.
5. **Workflow designer UI**: an admin page that edits a definition's states and transitions as a table (bonus: simple SVG graph), validating reachability (every state reachable from initial; no dead ends except terminal states).
