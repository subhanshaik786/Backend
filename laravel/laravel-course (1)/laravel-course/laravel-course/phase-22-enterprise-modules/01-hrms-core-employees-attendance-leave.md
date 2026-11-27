# Phase 22 · Module 1 — HRMS Core: Employees, Attendance & Leave

> **Phase 22 — Enterprise Project Modules** · Estimated time: **10 hours**

## Module Overview

The HRMS core is the foundation every other people-module (payroll, recruitment, performance) builds on. It covers three tightly-coupled domains:

1. **Employee management** — the organizational structure (companies → departments → designations → employees) and the employment lifecycle (probation → confirmed → resigned → terminated), tracked as an immutable status history.
2. **Attendance** — daily check-in/check-out punches, shift definitions, and computed timesheets. This is the highest-volume table in the system: a 5,000-employee company generates ~2.5M punch rows per year.
3. **Leave management** — leave types, per-type policies, accrual of balances, leave requests with date-overlap validation, and holiday calendars that affect working-day counting.

**Actors**

| Actor | Capabilities |
|---|---|
| Employee | View own profile, punch in/out, apply for leave, view balances |
| Manager | Approve/reject team leave, view team attendance, view team profiles |
| HR Officer | CRUD employees, adjust attendance, manage leave policies, run accruals |
| HR Admin | Everything above + org structure, holiday calendars, terminations |

**Key business rules**

- An employee belongs to exactly one department and one designation at a time; changes are recorded in `employment_events` (never overwritten).
- A leave request may not overlap another *pending or approved* request for the same employee.
- Leave duration counts **working days only**: weekends (per shift definition) and holidays (per assigned calendar) are excluded.
- Leave balance is never stored as a single mutable number; it is derived from `leave_ledger_entries` (accruals, consumptions, adjustments, carry-forwards) so it is always auditable.
- Attendance punches are append-only; corrections create a new punch flagged `is_correction` with a reference to the corrected punch and an actor id.

## Database Design

### `companies`

| Column | Type | Notes |
|---|---|---|
| id | bigint PK | |
| name | varchar(160) | |
| code | varchar(20) | unique |
| timezone | varchar(64) | e.g. `Asia/Kolkata` |
| created_at / updated_at | timestamps | |

### `departments`

| Column | Type | Notes |
|---|---|---|
| id | bigint PK | |
| company_id | bigint FK → companies | index |
| parent_id | bigint FK → departments, nullable | tree structure |
| name | varchar(160) | |
| code | varchar(20) | unique per company: `unique(company_id, code)` |

### `designations`

| Column | Type | Notes |
|---|---|---|
| id | bigint PK | |
| company_id | bigint FK → companies | index |
| title | varchar(160) | |
| grade | varchar(20) | pay-grade band, used later by payroll |

### `employees`

| Column | Type | Notes |
|---|---|---|
| id | bigint PK | |
| user_id | bigint FK → users, nullable, unique | login account; nullable for workers without system access |
| company_id | bigint FK → companies | index |
| department_id | bigint FK → departments | index |
| designation_id | bigint FK → designations | index |
| manager_id | bigint FK → employees, nullable | reporting line |
| employee_code | varchar(30) | `unique(company_id, employee_code)` |
| first_name / last_name | varchar(100) | |
| work_email | varchar(190) | unique |
| joined_on | date | |
| status | varchar(20) | `probation` `confirmed` `notice` `resigned` `terminated` — **denormalized current value**; history lives in `employment_events` |
| shift_id | bigint FK → shifts | current default shift |
| holiday_calendar_id | bigint FK → holiday_calendars | |
| deleted_at | timestamp nullable | soft delete (HR data is never hard-deleted) |

Indexes: `(company_id, status)`, `(department_id)`, `(manager_id)`.

### `employment_events` (status history — append-only)

| Column | Type | Notes |
|---|---|---|
| id | bigint PK | |
| employee_id | bigint FK | index |
| event_type | varchar(30) | `hired` `confirmed` `promoted` `transferred` `resignation_submitted` `terminated` |
| from_status / to_status | varchar(20) | |
| payload | json | e.g. old/new department for transfers |
| effective_on | date | |
| created_by | bigint FK → users | |
| created_at | timestamp | no `updated_at` — rows are immutable |

### `shifts`

| Column | Type | Notes |
|---|---|---|
| id | bigint PK | |
| company_id | bigint FK | |
| name | varchar(100) | e.g. "General 9–6" |
| starts_at / ends_at | time | |
| grace_minutes | smallint | late-mark tolerance |
| weekend_days | json | e.g. `[6, 0]` (Sat, Sun) |
| is_night_shift | boolean | ends_at < starts_at ⇒ crosses midnight |

### `attendance_punches` (highest-volume table)

| Column | Type | Notes |
|---|---|---|
| id | bigint PK | |
| employee_id | bigint FK | part of composite index |
| punched_at | timestamp | UTC |
| direction | enum('in','out') | |
| source | varchar(20) | `web` `mobile` `biometric` `import` |
| latitude / longitude | decimal(10,7) nullable | mobile punches |
| is_correction | boolean default false | |
| corrects_punch_id | bigint nullable FK → attendance_punches | |
| created_by | bigint FK → users nullable | set when HR corrects |
| created_at | timestamp | append-only, no updated_at |

Indexes: **`(employee_id, punched_at)`** (the workhorse), `(punched_at)` for date-range admin views. At millions of rows, consider monthly partitioning (MySQL 8 `PARTITION BY RANGE (TO_DAYS(punched_at))`) or archiving punches older than 2 years into `attendance_punches_archive`.

### `timesheets` (daily computed rollup — one row per employee per day)

| Column | Type | Notes |
|---|---|---|
| id | bigint PK | |
| employee_id | bigint FK | `unique(employee_id, work_date)` |
| work_date | date | |
| first_in / last_out | timestamp nullable | |
| worked_minutes | int | |
| status | varchar(20) | `present` `absent` `half_day` `on_leave` `holiday` `weekend` |
| is_late | boolean | |
| computed_at | timestamp | recomputed by nightly job |

### `leave_types`, `leave_policies`, `leave_ledger_entries`, `leave_requests`, `holiday_calendars`, `holidays`

| Table | Key columns |
|---|---|
| `leave_types` | id, company_id, name, code (`AL`, `SL`, `LWP`), is_paid boolean |
| `leave_policies` | id, leave_type_id, accrual_frequency (`monthly`/`yearly`), accrual_amount decimal(5,2), max_carry_forward decimal(5,2), max_balance decimal(5,2), applicable_after_months smallint |
| `leave_ledger_entries` | id, employee_id, leave_type_id, entry_type (`accrual`/`consumption`/`adjustment`/`carry_forward`/`expiry`), days decimal(5,2) signed, reference_type/reference_id (polymorphic, e.g. LeaveRequest), effective_on date, created_by. Index `(employee_id, leave_type_id, effective_on)`. Append-only. |
| `leave_requests` | id, employee_id, leave_type_id, starts_on date, ends_on date, start_half boolean, end_half boolean, working_days decimal(5,2), reason text, status (`pending`/`approved`/`rejected`/`cancelled`), approved_by nullable, decided_at nullable. Index `(employee_id, status, starts_on, ends_on)`. |
| `holiday_calendars` | id, company_id, name, year smallint |
| `holidays` | id, holiday_calendar_id, holiday_on date, name, is_optional boolean. `unique(holiday_calendar_id, holiday_on)`. |

### ASCII ERD

```
companies ──< departments ──< (self: parent_id)
    │             │
    │             └──────────────┐
    ├──< designations ──────────┐│
    │                           ▼▼
    ├──< shifts ──────────< employees >── manager_id (self)
    │                        │  │  │
    ├──< holiday_calendars ──┘  │  ├──< employment_events
    │         │                 │  ├──< attendance_punches
    │         └──< holidays     │  ├──< timesheets
    │                           │  ├──< leave_requests >── leave_types
    └──< leave_types ──< leave_policies              │
                    └────────< leave_ledger_entries <┘ (polymorphic reference)
```

## Model Relationships

```php
// app/Models/Employee.php
class Employee extends Model
{
    use SoftDeletes;

    protected $casts = [
        'joined_on' => 'date',
        'status' => EmploymentStatus::class, // backed enum
    ];

    public function user(): BelongsTo { return $this->belongsTo(User::class); }
    public function company(): BelongsTo { return $this->belongsTo(Company::class); }
    public function department(): BelongsTo { return $this->belongsTo(Department::class); }
    public function designation(): BelongsTo { return $this->belongsTo(Designation::class); }
    public function manager(): BelongsTo { return $this->belongsTo(self::class, 'manager_id'); }
    public function reports(): HasMany { return $this->hasMany(self::class, 'manager_id'); }
    public function shift(): BelongsTo { return $this->belongsTo(Shift::class); }
    public function holidayCalendar(): BelongsTo { return $this->belongsTo(HolidayCalendar::class); }
    public function events(): HasMany { return $this->hasMany(EmploymentEvent::class)->latest('effective_on'); }
    public function punches(): HasMany { return $this->hasMany(AttendancePunch::class); }
    public function timesheets(): HasMany { return $this->hasMany(Timesheet::class); }
    public function leaveRequests(): HasMany { return $this->hasMany(LeaveRequest::class); }
    public function leaveLedger(): HasMany { return $this->hasMany(LeaveLedgerEntry::class); }

    public function leaveBalance(int $leaveTypeId): float
    {
        return (float) $this->leaveLedger()
            ->where('leave_type_id', $leaveTypeId)
            ->where('effective_on', '<=', today())
            ->sum('days');
    }
}
```

```php
// app/Models/Department.php — adjacency-list tree
class Department extends Model
{
    public function parent(): BelongsTo { return $this->belongsTo(self::class, 'parent_id'); }
    public function children(): HasMany { return $this->hasMany(self::class, 'parent_id'); }
    public function employees(): HasMany { return $this->hasMany(Employee::class); }

    // Recursive CTE for full subtree (MySQL 8 / Postgres)
    public static function subtreeIds(int $rootId): array
    {
        return DB::select(<<<'SQL'
            WITH RECURSIVE tree AS (
                SELECT id FROM departments WHERE id = ?
                UNION ALL
                SELECT d.id FROM departments d JOIN tree t ON d.parent_id = t.id
            ) SELECT id FROM tree
        SQL, [$rootId]);
    }
}
```

```php
// app/Models/LeaveRequest.php
class LeaveRequest extends Model
{
    protected $casts = [
        'starts_on' => 'date',
        'ends_on' => 'date',
        'status' => LeaveStatus::class,
        'decided_at' => 'datetime',
    ];

    public function employee(): BelongsTo { return $this->belongsTo(Employee::class); }
    public function type(): BelongsTo { return $this->belongsTo(LeaveType::class, 'leave_type_id'); }
    public function approver(): BelongsTo { return $this->belongsTo(User::class, 'approved_by'); }
    public function ledgerEntries(): MorphMany
    {
        return $this->morphMany(LeaveLedgerEntry::class, 'reference');
    }

    public function scopeOverlapping(Builder $q, int $employeeId, Carbon $from, Carbon $to): Builder
    {
        return $q->where('employee_id', $employeeId)
            ->whereIn('status', [LeaveStatus::Pending, LeaveStatus::Approved])
            ->where('starts_on', '<=', $to)
            ->where('ends_on', '>=', $from);
    }
}
```

## Controller & Service Flow

Routes (module route file, loaded by a `RouteServiceProvider` per module):

```php
// routes/hrms.php
Route::middleware(['auth', 'verified'])->prefix('hrms')->name('hrms.')->group(function () {
    Route::resource('employees', EmployeeController::class);
    Route::post('employees/{employee}/transfer', TransferEmployeeController::class)->name('employees.transfer');

    Route::post('attendance/punch', PunchController::class)->name('attendance.punch');
    Route::get('attendance/timesheet', TimesheetController::class)->name('attendance.timesheet');

    Route::resource('leave-requests', LeaveRequestController::class)->only(['index', 'store', 'show']);
    Route::post('leave-requests/{leaveRequest}/decide', DecideLeaveRequestController::class)->name('leave-requests.decide');
});
```

Business logic lives in single-purpose action classes, keeping controllers thin:

```php
// app/Actions/Hrms/ApplyForLeave.php
class ApplyForLeave
{
    public function __construct(
        private WorkingDayCalculator $calculator,
    ) {}

    public function execute(Employee $employee, LeaveApplicationData $data): LeaveRequest
    {
        return DB::transaction(function () use ($employee, $data) {
            // Lock the employee row to serialize concurrent applications
            Employee::whereKey($employee->id)->lockForUpdate()->first();

            if (LeaveRequest::overlapping($employee->id, $data->startsOn, $data->endsOn)->exists()) {
                throw ValidationException::withMessages([
                    'starts_on' => 'The requested dates overlap an existing leave request.',
                ]);
            }

            $workingDays = $this->calculator->between(
                $employee, $data->startsOn, $data->endsOn, $data->startHalf, $data->endHalf
            );

            $type = LeaveType::findOrFail($data->leaveTypeId);
            if ($type->is_paid && $employee->leaveBalance($type->id) < $workingDays) {
                throw ValidationException::withMessages([
                    'leave_type_id' => 'Insufficient leave balance.',
                ]);
            }

            return LeaveRequest::create([
                'employee_id' => $employee->id,
                'leave_type_id' => $type->id,
                'starts_on' => $data->startsOn,
                'ends_on' => $data->endsOn,
                'start_half' => $data->startHalf,
                'end_half' => $data->endHalf,
                'working_days' => $workingDays,
                'reason' => $data->reason,
                'status' => LeaveStatus::Pending,
            ]);
        });
    }
}
```

```php
// app/Services/Hrms/WorkingDayCalculator.php
class WorkingDayCalculator
{
    public function between(Employee $e, Carbon $from, Carbon $to, bool $startHalf = false, bool $endHalf = false): float
    {
        $weekend = $e->shift->weekend_days;         // e.g. [6, 0]
        $holidays = Holiday::where('holiday_calendar_id', $e->holiday_calendar_id)
            ->whereBetween('holiday_on', [$from, $to])
            ->pluck('holiday_on')
            ->map(fn ($d) => $d->toDateString())
            ->all();

        $days = 0.0;
        foreach (CarbonPeriod::create($from, $to) as $day) {
            if (in_array($day->dayOfWeek, $weekend, true)) continue;
            if (in_array($day->toDateString(), $holidays, true)) continue;
            $days += 1.0;
        }
        if ($startHalf) $days -= 0.5;
        if ($endHalf && !$from->isSameDay($to)) $days -= 0.5;

        return max($days, 0.0);
    }
}
```

Approval writes the ledger consumption atomically:

```php
// app/Actions/Hrms/DecideLeaveRequest.php
public function execute(LeaveRequest $request, User $actor, bool $approve, ?string $note): LeaveRequest
{
    return DB::transaction(function () use ($request, $actor, $approve, $note) {
        $request = LeaveRequest::whereKey($request->id)->lockForUpdate()->firstOrFail();

        if ($request->status !== LeaveStatus::Pending) {
            throw new DomainException('Request already decided.');
        }

        $request->update([
            'status' => $approve ? LeaveStatus::Approved : LeaveStatus::Rejected,
            'approved_by' => $actor->id,
            'decided_at' => now(),
        ]);

        if ($approve && $request->type->is_paid) {
            $request->ledgerEntries()->create([
                'employee_id' => $request->employee_id,
                'leave_type_id' => $request->leave_type_id,
                'entry_type' => 'consumption',
                'days' => -$request->working_days,
                'effective_on' => $request->starts_on,
                'created_by' => $actor->id,
            ]);
        }

        event(new LeaveRequestDecided($request));
        return $request;
    });
}
```

Monthly accrual runs as a scheduled queued job that iterates policies and inserts `accrual` ledger rows idempotently (guard with `unique(employee_id, leave_type_id, entry_type, effective_on)` or a `firstOrCreate`).

## Authorization

Permissions matrix (seeded via spatie/laravel-permission):

| Ability | Employee | Manager | HR Officer | HR Admin |
|---|---|---|---|---|
| view own profile / balances | Y | Y | Y | Y |
| view team profiles | | Y (reports only) | Y | Y |
| create/update employees | | | Y | Y |
| transfer / terminate employees | | | | Y |
| punch in/out (self) | Y | Y | Y | Y |
| correct attendance | | | Y | Y |
| apply leave (self) | Y | Y | Y | Y |
| decide leave (team) | | Y | Y | Y |
| manage leave policies / calendars | | | | Y |

```php
// app/Policies/LeaveRequestPolicy.php
class LeaveRequestPolicy
{
    public function view(User $user, LeaveRequest $request): bool
    {
        return $user->employee?->id === $request->employee_id
            || $this->managesEmployee($user, $request->employee)
            || $user->can('hrms.leave.view-all');
    }

    public function decide(User $user, LeaveRequest $request): bool
    {
        // A manager cannot decide their own leave.
        if ($user->employee?->id === $request->employee_id) {
            return false;
        }
        return $this->managesEmployee($user, $request->employee)
            || $user->can('hrms.leave.decide-all');
    }

    private function managesEmployee(User $user, Employee $employee): bool
    {
        return $user->employee !== null
            && $employee->manager_id === $user->employee->id;
    }
}
```

Note the self-approval guard — the single most commonly missed rule in HRMS authorization.

## Validation

```php
// app/Http/Requests/Hrms/StoreLeaveRequest.php
class StoreLeaveRequest extends FormRequest
{
    public function rules(): array
    {
        return [
            'leave_type_id' => ['required', Rule::exists('leave_types', 'id')
                ->where('company_id', $this->user()->employee->company_id)],
            'starts_on' => ['required', 'date', 'after_or_equal:' . now()->subDays(30)->toDateString()],
            'ends_on' => ['required', 'date', 'gte:starts_on',
                'before:' . now()->addYear()->toDateString()],
            'start_half' => ['boolean'],
            'end_half' => ['boolean', function ($attr, $value, $fail) {
                if ($value && $this->boolean('start_half')
                    && $this->date('starts_on')->isSameDay($this->date('ends_on'))) {
                    $fail('A one-day leave cannot be half-day at both ends.');
                }
            }],
            'reason' => ['required', 'string', 'max:1000'],
        ];
    }
}
```

Tricky rules explained:

- **Tenant-scoped `exists`** — `Rule::exists()->where('company_id', ...)` prevents submitting a leave type id belonging to another company. Every FK in a multi-company system must be scoped this way.
- **Backdated window** — employees forget to apply; allowing 30 days of backdating (configurable) avoids constant admin overrides, while `before: +1 year` blocks absurd future dates.
- **Overlap is NOT validated here.** Overlap and balance checks require row locks, so they live in the action inside the DB transaction, thrown as `ValidationException` so Inertia renders them like normal field errors. Form Requests can only do dirty pre-checks; never trust them for race-sensitive invariants.
- The punch endpoint validates `direction` server-side by inspecting the last punch (an "in" must follow an "out" or nothing), rather than trusting a client-claimed direction.

## API Design

| Method | Endpoint | Purpose | Notes |
|---|---|---|---|
| GET | /hrms/employees | Paginated directory | filters: department, status, search |
| POST | /hrms/employees | Create employee | HR only |
| GET | /hrms/employees/{id} | Profile + events | eager loads dept, designation, manager |
| POST | /hrms/employees/{id}/transfer | Dept/designation change | writes employment_event |
| POST | /hrms/attendance/punch | Punch in/out | rate-limited 1/min per user |
| GET | /hrms/attendance/timesheet?month= | Monthly timesheet | reads `timesheets`, never raw punches |
| GET | /hrms/leave-requests | Own + (if manager) team requests | |
| POST | /hrms/leave-requests | Apply | |
| POST | /hrms/leave-requests/{id}/decide | Approve/reject | policy: `decide` |

API Resources keep payloads lean and stable:

```php
class EmployeeResource extends JsonResource
{
    public function toArray(Request $request): array
    {
        return [
            'id' => $this->id,
            'code' => $this->employee_code,
            'name' => $this->first_name . ' ' . $this->last_name,
            'status' => $this->status->value,
            'department' => new DepartmentResource($this->whenLoaded('department')),
            'designation' => $this->whenLoaded('designation', fn () => $this->designation->title),
            'manager' => new self($this->whenLoaded('manager')),
            'joined_on' => $this->joined_on->toDateString(),
            'can' => [
                'update' => $request->user()->can('update', $this->resource),
                'transfer' => $request->user()->can('transfer', $this->resource),
            ],
        ];
    }
}
```

Embedding a `can` block per resource is the standard way to drive UI visibility in Inertia without duplicating policy logic in Vue.

## Vue + Inertia Integration

Pages: `Hrms/Employees/Index.vue`, `Hrms/Employees/Show.vue`, `Hrms/Attendance/Timesheet.vue`, `Hrms/Leave/Index.vue`, `Hrms/Leave/Apply.vue`.

Props shape for the leave application page:

```php
// LeaveRequestController@create
return Inertia::render('Hrms/Leave/Apply', [
    'leaveTypes' => LeaveTypeResource::collection(
        LeaveType::where('company_id', $employee->company_id)->get()
    ),
    'balances' => $employee->leaveLedger()
        ->selectRaw('leave_type_id, SUM(days) as balance')
        ->groupBy('leave_type_id')
        ->pluck('balance', 'leave_type_id'),
    'holidays' => Holiday::where('holiday_calendar_id', $employee->holiday_calendar_id)
        ->whereBetween('holiday_on', [now(), now()->addYear()])
        ->pluck('holiday_on'),
]);
```

```vue
<!-- resources/js/Pages/Hrms/Leave/Apply.vue -->
<script setup>
import { useForm } from '@inertiajs/vue3'
import { computed } from 'vue'

const props = defineProps({
  leaveTypes: Object,
  balances: Object,
  holidays: Array,
})

const form = useForm({
  leave_type_id: null,
  starts_on: '',
  ends_on: '',
  start_half: false,
  end_half: false,
  reason: '',
})

const selectedBalance = computed(() =>
  form.leave_type_id ? (props.balances[form.leave_type_id] ?? 0) : null
)

function submit() {
  form.post(route('hrms.leave-requests.store'), {
    preserveScroll: true,
    onSuccess: () => form.reset(),
  })
}
</script>

<template>
  <form class="max-w-xl space-y-4" @submit.prevent="submit">
    <div>
      <label class="block text-sm font-medium">Leave type</label>
      <select v-model="form.leave_type_id" class="mt-1 w-full rounded border-gray-300">
        <option v-for="t in leaveTypes.data" :key="t.id" :value="t.id">
          {{ t.name }}
        </option>
      </select>
      <p v-if="selectedBalance !== null" class="mt-1 text-sm text-gray-500">
        Balance: {{ selectedBalance }} day(s)
      </p>
      <p v-if="form.errors.leave_type_id" class="text-sm text-red-600">
        {{ form.errors.leave_type_id }}
      </p>
    </div>

    <div class="grid grid-cols-2 gap-4">
      <div>
        <label class="block text-sm font-medium">From</label>
        <input v-model="form.starts_on" type="date" class="mt-1 w-full rounded border-gray-300" />
        <label class="mt-1 inline-flex items-center gap-1 text-sm">
          <input v-model="form.start_half" type="checkbox" /> Half day
        </label>
        <p v-if="form.errors.starts_on" class="text-sm text-red-600">{{ form.errors.starts_on }}</p>
      </div>
      <div>
        <label class="block text-sm font-medium">To</label>
        <input v-model="form.ends_on" type="date" class="mt-1 w-full rounded border-gray-300" />
        <label class="mt-1 inline-flex items-center gap-1 text-sm">
          <input v-model="form.end_half" type="checkbox" /> Half day
        </label>
        <p v-if="form.errors.ends_on" class="text-sm text-red-600">{{ form.errors.ends_on }}</p>
      </div>
    </div>

    <div>
      <label class="block text-sm font-medium">Reason</label>
      <textarea v-model="form.reason" rows="3" class="mt-1 w-full rounded border-gray-300" />
      <p v-if="form.errors.reason" class="text-sm text-red-600">{{ form.errors.reason }}</p>
    </div>

    <button :disabled="form.processing" class="rounded bg-indigo-600 px-4 py-2 text-white">
      Submit request
    </button>
  </form>
</template>
```

Server-thrown `ValidationException` messages (overlap, insufficient balance) surface through `form.errors` exactly like rule failures — one error pipeline for the whole flow.

## Performance Considerations

- **Volumes**: employees ~10^4, leave_requests ~10^5/yr, attendance_punches ~10^6–10^7/yr. Design reads around the rollup table, not the punch table.
- **Never aggregate raw punches at request time.** The nightly `ComputeTimesheets` job (queued, chunked by employee, `upsert()` on `unique(employee_id, work_date)`) turns punch pairs into one row/day. Monthly timesheet views read at most 31 rows per employee.
- Composite index `(employee_id, punched_at)` makes "today's punches for employee X" an index range scan; the punch endpoint's last-punch lookup is `->latest('punched_at')->first()` on that index.
- Eager load everything the directory renders: `Employee::with(['department', 'designation', 'manager'])->paginate(25)` — three queries instead of 76.
- Leave balances via one grouped query (`GROUP BY leave_type_id`), never a `leaveBalance()` call per type in a loop.
- Cache holiday lists per calendar per year (`Cache::remember("holidays:$calendarId:$year", ...)`) — read on every working-day calculation, changes rarely.
- Archive/partition punches by month once past ~10M rows; keep the hot 24 months online.

## Security Considerations

- **IDOR on employee data** is the #1 HRMS risk: every query must scope by company and by viewer's authority. Route-model binding alone is not scoping — pair it with policies on `show` as well as mutations.
- Punch spoofing: rate-limit the punch endpoint, record `source` and IP, and never accept a client-supplied timestamp for web/mobile punches (`punched_at = now()` server-side; only the biometric import path may carry device timestamps).
- Geolocation from mobile punches is personal data — restrict visibility to HR, and document retention.
- Employment events and ledger entries are append-only; revoke `UPDATE`/`DELETE` at the DB-grant level for the app user on those tables if compliance posture requires it.
- Salary-adjacent fields (grade) leak pay information — exclude from `EmployeeResource` unless the viewer holds `hrms.compensation.view`.

## Testing Strategy

Unit-test the calculators and actions; feature-test the HTTP flows with policies engaged.

```php
it('excludes weekends and holidays from working days', function () {
    $employee = Employee::factory()
        ->for(Shift::factory()->state(['weekend_days' => [6, 0]]))
        ->create();
    Holiday::factory()->create([
        'holiday_calendar_id' => $employee->holiday_calendar_id,
        'holiday_on' => '2026-08-12', // Wednesday
    ]);

    $days = app(WorkingDayCalculator::class)
        ->between($employee, Carbon::parse('2026-08-10'), Carbon::parse('2026-08-14'));

    expect($days)->toBe(4.0); // Mon-Fri minus Wed holiday
});

it('rejects overlapping leave requests', function () {
    $employee = Employee::factory()->create();
    LeaveRequest::factory()->approved()->create([
        'employee_id' => $employee->id,
        'starts_on' => '2026-09-01', 'ends_on' => '2026-09-03',
    ]);

    expect(fn () => app(ApplyForLeave::class)->execute($employee, LeaveApplicationData::from([
        'leaveTypeId' => LeaveType::factory()->create()->id,
        'startsOn' => Carbon::parse('2026-09-03'),
        'endsOn' => Carbon::parse('2026-09-05'),
        'startHalf' => false, 'endHalf' => false, 'reason' => 'trip',
    ])))->toThrow(ValidationException::class);
});

it('writes a consumption ledger entry on approval', function () {
    $request = LeaveRequest::factory()->pending()->create(['working_days' => 2.5]);
    $manager = User::factory()->create();
    $request->employee->update(['manager_id' => Employee::factory()->for($manager)->create()->id]);

    app(DecideLeaveRequest::class)->execute($request, $manager, approve: true, note: null);

    expect($request->fresh()->status)->toBe(LeaveStatus::Approved)
        ->and((float) $request->ledgerEntries()->where('entry_type', 'consumption')->sum('days'))
        ->toBe(-2.5);
});

it('forbids a manager from approving their own leave', function () {
    $user = User::factory()->create();
    $employee = Employee::factory()->for($user)->create();
    $request = LeaveRequest::factory()->pending()->for($employee)->create();

    $this->actingAs($user)
        ->post(route('hrms.leave-requests.decide', $request), ['approve' => true])
        ->assertForbidden();
});

it('infers punch direction from the previous punch', function () {
    $user = User::factory()->create();
    Employee::factory()->for($user)->create();

    $this->actingAs($user)->post(route('hrms.attendance.punch'))->assertRedirect();
    $this->actingAs($user)->post(route('hrms.attendance.punch'))->assertRedirect();

    expect(AttendancePunch::pluck('direction')->all())->toBe(['in', 'out']);
});
```

Also run a concurrency test (two parallel `ApplyForLeave` calls with overlapping dates) in CI against MySQL, not SQLite — SQLite's locking model will not reproduce the race.

## Common Pitfalls

1. **Storing leave balance as a column on `employees`** and mutating it — it drifts, cannot be audited, and breaks on cancellations. The ledger pattern costs one `SUM()` and eliminates the entire bug class.
2. **Overlap checks in the Form Request only** — two simultaneous submissions both pass validation, both insert. The invariant must be enforced inside a transaction with a lock (or a DB exclusion constraint on Postgres).
3. **Aggregating raw punches on dashboards** — the "monthly attendance report" that scans 2M rows per page load. Roll up nightly; report from the rollup.
4. **Overwriting employee status/department** with no history — the first payroll audit or dispute will demand "what department was she in on March 3?" and you won't be able to answer. Append events; denormalize current values.
5. **Ignoring timezones** — punches stored in server-local time break the moment a second office opens. Store UTC, convert using `company.timezone` at the edge, and be deliberate about which "day" a night-shift punch belongs to.
6. **Half-day logic bolted on late** — model `start_half`/`end_half` and decimal `working_days` from day one; retrofitting fractions into an integer-days schema is painful.
7. **Deleting employees** — soft delete only. Payroll, attendance, and ledger history must survive offboarding.

## Exercises

1. **Comp-off (compensatory leave)**: when an approved timesheet shows work on a weekend/holiday, allow HR to grant a `comp_off` accrual ledger entry with a 90-day expiry, and implement the scheduled job that writes `expiry` entries for unused grants.
2. **Leave cancellation flow**: allow employees to cancel a *pending* request outright and request cancellation of an *approved future* request (manager must re-approve), reversing ledger consumption correctly.
3. **Regularization requests**: employees whose timesheet shows `absent` may request a correction with a reason; on manager approval, insert correction punches and recompute that day's timesheet row.
4. **Department tree endpoint**: build `GET /hrms/departments/tree` returning the nested tree from a single recursive CTE query, plus a Vue tree component with headcount per node (counts from one grouped query, not N+1).
5. **Punch partitioning benchmark**: seed 5M punches, measure the monthly timesheet computation before and after adding monthly partitions, and write up which queries improve and why.
