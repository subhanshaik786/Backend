# Phase 22 · Module 2 — Payroll & Recruitment

> **Phase 22 — Enterprise Project Modules** · Estimated time: **10 hours**

## Module Overview

Two modules that sit on opposite ends of the employee lifecycle:

- **Payroll** turns salary structures + attendance + leave into money. It is batch-oriented (a *payroll run* per company per month), compliance-heavy (tax slabs, statutory deductions), and demands **immutability**: once a run is finalized, its numbers can never change — corrections happen in the *next* run as arrears/adjustments.
- **Recruitment** manages job openings and a candidate pipeline modeled as a **state machine** (`applied → screening → interview → offer → hired/rejected`), interview scheduling, and the offer flow that converts a candidate into an `Employee` record (bridging into Module 1).

**Actors**

| Actor | Payroll | Recruitment |
|---|---|---|
| Employee | View own payslips | — |
| Payroll Officer | Draft runs, review, compute | — |
| Finance Admin | Finalize runs, void payslips (pre-finalize) | — |
| Recruiter | — | Manage openings, move candidates, schedule interviews |
| Interviewer | — | View assigned interviews, submit feedback |
| Hiring Manager | — | Approve offers, final hire decision |

**Key business rules**

- Every employee has exactly one *active* salary structure at a time; structures are versioned with `effective_from`, never edited in place.
- A payroll run progresses `draft → computing → computed → approved → finalized` and only moves forward. Finalized payslips are frozen; the stored JSON snapshot — not live joins — is the legal record.
- Tax is computed from versioned slab tables so a re-run of an old period reproduces identical numbers.
- Candidate stage transitions are whitelisted; skipping stages (e.g., `applied → offer`) requires a `recruitment.override-stage` permission and is audit-logged.
- Accepting an offer triggers `ConvertCandidateToEmployee`, which is idempotent — a double click must not create two employees.

## Database Design

### Payroll tables

#### `salary_components`

| Column | Type | Notes |
|---|---|---|
| id | bigint PK | |
| company_id | bigint FK | |
| name | varchar(100) | "Basic", "HRA", "Provident Fund" |
| code | varchar(20) | `unique(company_id, code)` |
| type | enum('earning','deduction') | |
| calc_type | enum('fixed','percent_of_basic','formula') | |
| is_taxable | boolean | |
| is_statutory | boolean | PF/ESI etc. — cannot be removed from structures |

#### `salary_structures` (versioned per employee)

| Column | Type | Notes |
|---|---|---|
| id | bigint PK | |
| employee_id | bigint FK | index |
| effective_from | date | `unique(employee_id, effective_from)` |
| ctc_annual | decimal(14,2) | |
| created_by | bigint FK → users | |

#### `salary_structure_lines`

| Column | Type | Notes |
|---|---|---|
| id | bigint PK | |
| salary_structure_id | bigint FK | index |
| salary_component_id | bigint FK | |
| amount | decimal(12,2) nullable | for `fixed` |
| percent | decimal(6,3) nullable | for `percent_of_basic` |
| formula | varchar(255) nullable | for `formula` (whitelisted variables only) |

#### `payroll_runs`

| Column | Type | Notes |
|---|---|---|
| id | bigint PK | |
| company_id | bigint FK | `unique(company_id, period_year, period_month)` |
| period_year / period_month | smallint | |
| status | varchar(20) | `draft` `computing` `computed` `approved` `finalized` |
| computed_at / approved_at / finalized_at | timestamp nullable | |
| approved_by / finalized_by | bigint FK → users nullable | |
| totals | json | gross/net/deduction totals snapshot |

#### `payslips`

| Column | Type | Notes |
|---|---|---|
| id | bigint PK | |
| payroll_run_id | bigint FK | `unique(payroll_run_id, employee_id)` |
| employee_id | bigint FK | index |
| gross / total_deductions / net_pay / tax | decimal(12,2) | |
| lop_days | decimal(5,2) | loss-of-pay days from attendance/leave |
| snapshot | json | full line items + structure + tax working — the legal record |
| pdf_path | varchar(255) nullable | private disk path |
| status | varchar(20) | `draft` `finalized` `voided` (void only pre-finalize) |

#### `tax_slabs` (versioned by regime + fiscal year)

| Column | Type | Notes |
|---|---|---|
| id | bigint PK | |
| regime | varchar(30) | e.g. `IN-new-2026` |
| fiscal_year | varchar(9) | `2026-2027` |
| lower / upper | decimal(14,2) | upper nullable = open-ended top slab |
| rate | decimal(5,2) | percent |

### Recruitment tables

| Table | Key columns |
|---|---|
| `job_openings` | id, company_id, department_id, designation_id, title, headcount smallint, status (`open`/`on_hold`/`closed`), hiring_manager_id FK employees, published_at |
| `candidates` | id, job_opening_id FK, first_name, last_name, email, phone, resume_path, source (`career_site`/`referral`/`agency`), stage (`applied`/`screening`/`interview`/`offer`/`hired`/`rejected`), stage_changed_at, fingerprint varchar(64) — `sha256(lower(email))`, index `(job_opening_id, stage)`, index `(fingerprint)` for dedup |
| `candidate_stage_events` | id, candidate_id, from_stage, to_stage, note, actor_id FK users, created_at — append-only audit of the state machine |
| `interviews` | id, candidate_id FK, round smallint, scheduled_at timestamp, duration_minutes, mode (`onsite`/`video`), meeting_url nullable, status (`scheduled`/`completed`/`cancelled`/`no_show`), index `(scheduled_at)` |
| `interview_panelists` | interview_id FK, employee_id FK, feedback text nullable, rating tinyint nullable (1–5), submitted_at nullable, PK `(interview_id, employee_id)` |
| `offers` | id, candidate_id FK unique, salary_structure json (proposed), joining_date date, status (`draft`/`sent`/`accepted`/`declined`/`withdrawn`), sent_at, decided_at, approved_by FK users, employee_id FK employees nullable — set on conversion |

### ASCII ERD

```
salary_components ──< salary_structure_lines >── salary_structures >── employees
                                                                          │
payroll_runs ──< payslips >───────────────────────────────────────────────┤
tax_slabs (referenced by computation service, no FK)                      │
                                                                          │
job_openings ──< candidates ──< candidate_stage_events                    │
                    │      └──< interviews ──< interview_panelists >── employees
                    └──── offers ── employee_id ──────────────────────────┘
```

## Model Relationships

```php
class PayrollRun extends Model
{
    protected $casts = [
        'status' => PayrollRunStatus::class,
        'totals' => 'array',
        'finalized_at' => 'datetime',
    ];

    public function payslips(): HasMany { return $this->hasMany(Payslip::class); }
    public function company(): BelongsTo { return $this->belongsTo(Company::class); }

    public function isLocked(): bool
    {
        return $this->status === PayrollRunStatus::Finalized;
    }
}

class Payslip extends Model
{
    protected $casts = ['snapshot' => AsArrayObject::class];

    public function run(): BelongsTo { return $this->belongsTo(PayrollRun::class, 'payroll_run_id'); }
    public function employee(): BelongsTo { return $this->belongsTo(Employee::class); }

    protected static function booted(): void
    {
        // Hard guard: finalized payslips are immutable at the ORM layer.
        static::updating(function (Payslip $payslip) {
            if ($payslip->getOriginal('status') === 'finalized') {
                throw new DomainException('Finalized payslips cannot be modified.');
            }
        });
        static::deleting(fn () => throw new DomainException('Payslips are never deleted.'));
    }
}

class Candidate extends Model
{
    protected $casts = ['stage' => CandidateStage::class, 'stage_changed_at' => 'datetime'];

    public function opening(): BelongsTo { return $this->belongsTo(JobOpening::class, 'job_opening_id'); }
    public function stageEvents(): HasMany { return $this->hasMany(CandidateStageEvent::class); }
    public function interviews(): HasMany { return $this->hasMany(Interview::class); }
    public function offer(): HasOne { return $this->hasOne(Offer::class); }
}
```

The stage enum owns the transition map — the state machine in one place:

```php
enum CandidateStage: string
{
    case Applied = 'applied';
    case Screening = 'screening';
    case Interview = 'interview';
    case Offer = 'offer';
    case Hired = 'hired';
    case Rejected = 'rejected';

    /** @return self[] */
    public function allowedTransitions(): array
    {
        return match ($this) {
            self::Applied   => [self::Screening, self::Rejected],
            self::Screening => [self::Interview, self::Rejected],
            self::Interview => [self::Offer, self::Rejected],
            self::Offer     => [self::Hired, self::Rejected],
            self::Hired, self::Rejected => [],
        };
    }

    public function canTransitionTo(self $to): bool
    {
        return in_array($to, $this->allowedTransitions(), true);
    }
}
```

## Controller & Service Flow

```php
// routes/payroll.php
Route::middleware(['auth'])->prefix('payroll')->name('payroll.')->group(function () {
    Route::resource('runs', PayrollRunController::class)->only(['index', 'store', 'show']);
    Route::post('runs/{run}/compute', ComputePayrollRunController::class)->name('runs.compute');
    Route::post('runs/{run}/approve', ApprovePayrollRunController::class)->name('runs.approve');
    Route::post('runs/{run}/finalize', FinalizePayrollRunController::class)->name('runs.finalize');
    Route::get('payslips/{payslip}/download', DownloadPayslipController::class)->name('payslips.download');
});

// routes/recruitment.php
Route::middleware(['auth'])->prefix('recruitment')->name('recruitment.')->group(function () {
    Route::resource('openings', JobOpeningController::class);
    Route::resource('candidates', CandidateController::class)->only(['index', 'store', 'show']);
    Route::post('candidates/{candidate}/transition', TransitionCandidateController::class)->name('candidates.transition');
    Route::resource('interviews', InterviewController::class)->only(['store', 'update']);
    Route::post('offers/{offer}/accept', AcceptOfferController::class)->name('offers.accept');
});
```

### Payroll computation as a batch job

Computing a run for thousands of employees cannot happen in a request. `ComputePayrollRunController` flips status to `computing` and dispatches a **job batch**:

```php
// app/Actions/Payroll/StartPayrollComputation.php
public function execute(PayrollRun $run): void
{
    abort_unless($run->status === PayrollRunStatus::Draft, 422, 'Run is not in draft.');

    $run->update(['status' => PayrollRunStatus::Computing]);

    $jobs = Employee::query()
        ->where('company_id', $run->company_id)
        ->whereIn('status', ['probation', 'confirmed', 'notice'])
        ->pluck('id')
        ->chunk(100)
        ->map(fn ($ids) => new ComputePayslipsChunk($run->id, $ids->all()))
        ->all();

    Bus::batch($jobs)
        ->name("payroll-run:{$run->id}")
        ->allowFailures()
        ->finally(function (Batch $batch) use ($run) {
            $failed = $batch->failedJobs > 0;
            $run->fresh()->update([
                'status' => PayrollRunStatus::Computed,
                'computed_at' => now(),
                'totals' => app(PayrollTotalsAggregator::class)->for($run) + ['failed_chunks' => $failed],
            ]);
        })
        ->dispatch();
}
```

```php
// app/Jobs/ComputePayslipsChunk.php  (queued, on the `payroll` queue)
public function handle(PayslipCalculator $calculator): void
{
    $run = PayrollRun::findOrFail($this->runId);

    foreach (Employee::whereIn('id', $this->employeeIds)->cursor() as $employee) {
        $result = $calculator->calculate($employee, $run->period_year, $run->period_month);

        Payslip::updateOrCreate(
            ['payroll_run_id' => $run->id, 'employee_id' => $employee->id],
            [
                'gross' => $result->gross,
                'total_deductions' => $result->deductions,
                'tax' => $result->tax,
                'net_pay' => $result->net,
                'lop_days' => $result->lopDays,
                'snapshot' => $result->snapshot(), // components, structure version, slab version, LOP detail
                'status' => 'draft',
            ]
        );
    }
}
```

`updateOrCreate` on the unique key makes recomputation idempotent — re-running a draft period simply overwrites draft payslips.

### The calculator (simplified)

```php
class PayslipCalculator
{
    public function calculate(Employee $employee, int $year, int $month): PayslipResult
    {
        $periodStart = Carbon::create($year, $month, 1);
        $structure = SalaryStructure::where('employee_id', $employee->id)
            ->where('effective_from', '<=', $periodStart->copy()->endOfMonth())
            ->orderByDesc('effective_from')
            ->with('lines.component')
            ->firstOrFail();

        $lopDays = app(LopDaysResolver::class)->for($employee, $year, $month); // unpaid leave + absences
        $payableRatio = max(0, ($periodStart->daysInMonth - $lopDays) / $periodStart->daysInMonth);

        $basic = $structure->lines->first(fn ($l) => $l->component->code === 'BASIC')->amount;
        $earnings = $deductions = [];

        foreach ($structure->lines as $line) {
            $amount = match ($line->component->calc_type) {
                'fixed' => $line->amount,
                'percent_of_basic' => round($basic * $line->percent / 100, 2),
                'formula' => app(FormulaEvaluator::class)->evaluate($line->formula, ['basic' => $basic]),
            };
            $amount = round($amount * $payableRatio, 2); // prorate for LOP
            $line->component->type === 'earning'
                ? $earnings[$line->component->code] = $amount
                : $deductions[$line->component->code] = $amount;
        }

        $taxable = collect($earnings)->only($this->taxableCodes($structure))->sum();
        $tax = app(TaxCalculator::class)->monthlyTax($taxable, $employee, $year, $month);

        return new PayslipResult($earnings, $deductions, $tax, $lopDays);
    }
}
```

`FormulaEvaluator` is a tiny whitelisted-variable expression parser — never `eval()`.

### Finalization, PDFs and the offer conversion

```php
// app/Actions/Payroll/FinalizePayrollRun.php
public function execute(PayrollRun $run, User $actor): void
{
    DB::transaction(function () use ($run, $actor) {
        $run = PayrollRun::whereKey($run->id)->lockForUpdate()->firstOrFail();
        abort_unless($run->status === PayrollRunStatus::Approved, 422, 'Run must be approved first.');

        $run->payslips()->where('status', 'draft')->update(['status' => 'finalized']);
        $run->update([
            'status' => PayrollRunStatus::Finalized,
            'finalized_at' => now(),
            'finalized_by' => $actor->id,
        ]);
    });

    // PDFs after commit — generation is slow and must not hold the lock.
    $run->payslips()->pluck('id')
        ->each(fn ($id) => GeneratePayslipPdf::dispatch($id)->onQueue('pdf'));
}
```

```php
// app/Jobs/GeneratePayslipPdf.php
public function handle(): void
{
    $payslip = Payslip::with('employee', 'run')->findOrFail($this->payslipId);

    $pdf = Pdf::view('pdf.payslip', ['payslip' => $payslip])   // spatie/laravel-pdf (Browsershot)
        ->format('a4');

    $path = sprintf('payslips/%d/%d-%02d/%s.pdf',
        $payslip->employee_id, $payslip->run->period_year,
        $payslip->run->period_month, Str::uuid());

    Storage::disk('private')->put($path, $pdf->getBrowsershot()->pdf());
    $payslip->updateQuietly(['pdf_path' => $path]);   // quietly: bypasses the immutability guard for this system field
}
```

Downloads always go through a controller that authorizes and streams from the private disk — payslip PDFs are never publicly addressable.

```php
// app/Actions/Recruitment/ConvertCandidateToEmployee.php
public function execute(Offer $offer): Employee
{
    return DB::transaction(function () use ($offer) {
        $offer = Offer::whereKey($offer->id)->lockForUpdate()->with('candidate')->firstOrFail();
        abort_unless($offer->status === 'accepted', 422, 'Offer is not accepted.');

        if ($offer->employee_id) {
            return Employee::findOrFail($offer->employee_id); // idempotent re-entry
        }

        $candidate = $offer->candidate;
        $opening = $candidate->opening;

        $employee = Employee::create([
            'company_id' => $opening->company_id,
            'department_id' => $opening->department_id,
            'designation_id' => $opening->designation_id,
            'first_name' => $candidate->first_name,
            'last_name' => $candidate->last_name,
            'work_email' => $candidate->email,
            'employee_code' => app(EmployeeCodeGenerator::class)->next($opening->company_id),
            'joined_on' => $offer->joining_date,
            'status' => 'probation',
        ]);

        SalaryStructure::create([
            'employee_id' => $employee->id,
            'effective_from' => $offer->joining_date,
            'ctc_annual' => $offer->salary_structure['ctc_annual'],
        ])->lines()->createMany($offer->salary_structure['lines']);

        $offer->update(['employee_id' => $employee->id]);
        app(TransitionCandidate::class)->execute($candidate, CandidateStage::Hired, actor: null, note: 'Offer accepted');

        return $employee;
    });
}
```

## Authorization

| Ability | Employee | Payroll Officer | Finance Admin | Recruiter | Hiring Manager |
|---|---|---|---|---|---|
| view own payslips | Y | Y | Y | Y | Y |
| view all payslips | | Y | Y | | |
| create/compute runs | | Y | Y | | |
| approve runs | | | Y | | |
| finalize runs | | | Y | | |
| manage salary structures | | Y | Y | | |
| manage openings/candidates | | | | Y | Y (own dept) |
| override stage transitions | | | | | Y |
| approve/send offers | | | | | Y |

```php
class PayrollRunPolicy
{
    public function finalize(User $user, PayrollRun $run): bool
    {
        // Segregation of duties: the officer who computed cannot also finalize.
        return $user->can('payroll.finalize')
            && $run->payslips()->exists()
            && $run->approved_by !== null
            && $user->id !== $run->getRawOriginal('computed_by');
    }
}
```

Segregation of duties (maker–checker) is an audit requirement in payroll, not a nice-to-have: model *computed_by*, *approved_by*, *finalized_by* as three distinct users and enforce inequality in the policy.

## Validation

```php
// app/Http/Requests/Recruitment/TransitionCandidateRequest.php
class TransitionCandidateRequest extends FormRequest
{
    public function rules(): array
    {
        return [
            'to_stage' => ['required', Rule::enum(CandidateStage::class), function ($attr, $value, $fail) {
                $candidate = $this->route('candidate');
                $to = CandidateStage::from($value);

                if ($candidate->stage->canTransitionTo($to)) {
                    return;
                }
                if ($this->user()->can('recruitment.override-stage')) {
                    return; // allowed but will be flagged in the stage event
                }
                $fail("Cannot move candidate from {$candidate->stage->value} to {$to->value}.");
            }],
            'note' => ['nullable', 'string', 'max:2000',
                Rule::requiredIf(fn () => $this->input('to_stage') === CandidateStage::Rejected->value)],
        ];
    }
}
```

```php
// app/Http/Requests/Payroll/StoreSalaryStructureRequest.php  (the tricky parts)
public function rules(): array
{
    return [
        'effective_from' => ['required', 'date',
            // No retroactive structure before the last finalized run's period.
            'after:' . $this->lastFinalizedPeriodEnd()->toDateString()],
        'lines' => ['required', 'array', 'min:1'],
        'lines.*.salary_component_id' => ['required', 'distinct',
            Rule::exists('salary_components', 'id')->where('company_id', $this->company()->id)],
        'lines.*.amount' => ['required_if:lines.*.calc_type,fixed', 'nullable', 'decimal:0,2', 'min:0'],
        'lines.*.percent' => ['required_if:lines.*.calc_type,percent_of_basic', 'nullable', 'numeric', 'between:0,100'],
    ];
}

public function after(): array
{
    return [function (Validator $v) {
        // Statutory components must be present; earnings must sum to CTC/12 within a rounding tolerance.
        $required = SalaryComponent::where('company_id', $this->company()->id)
            ->where('is_statutory', true)->pluck('id');
        $given = collect($this->input('lines'))->pluck('salary_component_id');
        if ($required->diff($given)->isNotEmpty()) {
            $v->errors()->add('lines', 'All statutory components must be included.');
        }
    }];
}
```

Tricky rules explained: the **effective-date floor** protects immutability (a structure backdated into a finalized period would make the frozen payslip "wrong" retroactively); `distinct` on component ids prevents duplicate lines; cross-line invariants (statutory presence, sum checks) belong in `after()` hooks, not per-field closures.

## API Design

| Method | Endpoint | Purpose | Notes |
|---|---|---|---|
| GET | /payroll/runs | List runs | badge counts by status |
| POST | /payroll/runs | Create draft run | unique period per company |
| POST | /payroll/runs/{id}/compute | Dispatch batch | 202-style redirect; UI polls |
| GET | /payroll/runs/{id} | Run detail + payslip summary | paginated payslips |
| POST | /payroll/runs/{id}/approve | Approve | policy-gated |
| POST | /payroll/runs/{id}/finalize | Freeze | maker–checker enforced |
| GET | /payroll/payslips/{id}/download | Stream PDF | private disk, signed by policy not URL |
| GET | /recruitment/candidates?stage=&opening= | Pipeline board data | grouped by stage |
| POST | /recruitment/candidates/{id}/transition | Move stage | state machine |
| POST | /recruitment/offers/{id}/accept | Candidate accepts (signed public URL) | triggers conversion |

`PayslipResource` renders from the **snapshot**, not from live relations — the API must show what was frozen:

```php
class PayslipResource extends JsonResource
{
    public function toArray(Request $request): array
    {
        return [
            'id' => $this->id,
            'period' => $this->run->period_year . '-' . str_pad($this->run->period_month, 2, '0', STR_PAD_LEFT),
            'employee' => $this->snapshot['employee'],   // name/code as of the run
            'earnings' => $this->snapshot['earnings'],
            'deductions' => $this->snapshot['deductions'],
            'net_pay' => $this->net_pay,
            'status' => $this->status,
            'downloadable' => $this->pdf_path !== null,
        ];
    }
}
```

## Vue + Inertia Integration

Pages: `Payroll/Runs/Index.vue`, `Payroll/Runs/Show.vue`, `Payroll/Payslips/My.vue`, `Recruitment/Pipeline.vue`, `Recruitment/Candidates/Show.vue`.

The run detail page polls while the batch computes:

```vue
<!-- resources/js/Pages/Payroll/Runs/Show.vue -->
<script setup>
import { router, useForm } from '@inertiajs/vue3'
import { onMounted, onUnmounted } from 'vue'

const props = defineProps({
  run: Object,        // { id, period, status, totals, progress }
  payslips: Object,   // paginated
  can: Object,        // { compute, approve, finalize }
})

let timer = null
onMounted(() => {
  if (props.run.status === 'computing') {
    timer = setInterval(() => {
      router.reload({ only: ['run'] })   // partial reload: just the run prop
    }, 3000)
  }
})
onUnmounted(() => clearInterval(timer))

const finalizeForm = useForm({})
function finalize() {
  if (!confirm('Finalize this run? Payslips become permanent and cannot be edited.')) return
  finalizeForm.post(route('payroll.runs.finalize', props.run.id))
}
</script>

<template>
  <div class="space-y-6">
    <header class="flex items-center justify-between">
      <h1 class="text-xl font-semibold">Payroll — {{ run.period }}</h1>
      <span class="rounded-full px-3 py-1 text-sm"
            :class="{
              'bg-gray-100': run.status === 'draft',
              'bg-amber-100 text-amber-800': run.status === 'computing',
              'bg-blue-100 text-blue-800': run.status === 'computed',
              'bg-green-100 text-green-800': run.status === 'finalized',
            }">
      {{ run.status }}
      </span>
    </header>

    <div v-if="run.status === 'computing'" class="rounded border p-4">
      Computing… {{ run.progress.processed }} / {{ run.progress.total }} chunks
      <div class="mt-2 h-2 rounded bg-gray-200">
        <div class="h-2 rounded bg-indigo-600"
             :style="{ width: (100 * run.progress.processed / run.progress.total) + '%' }" />
      </div>
    </div>

    <dl v-if="run.totals" class="grid grid-cols-3 gap-4">
      <div class="rounded border p-4"><dt class="text-sm text-gray-500">Gross</dt>
        <dd class="text-lg font-semibold">{{ run.totals.gross }}</dd></div>
      <div class="rounded border p-4"><dt class="text-sm text-gray-500">Deductions</dt>
        <dd class="text-lg font-semibold">{{ run.totals.deductions }}</dd></div>
      <div class="rounded border p-4"><dt class="text-sm text-gray-500">Net payout</dt>
        <dd class="text-lg font-semibold">{{ run.totals.net }}</dd></div>
    </dl>

    <table class="w-full text-sm">
      <thead><tr class="text-left text-gray-500">
        <th class="py-2">Employee</th><th>Gross</th><th>Tax</th><th>Net</th><th></th>
      </tr></thead>
      <tbody>
        <tr v-for="p in payslips.data" :key="p.id" class="border-t">
          <td class="py-2">{{ p.employee.name }}</td>
          <td>{{ p.earnings_total }}</td>
          <td>{{ p.tax }}</td>
          <td>{{ p.net_pay }}</td>
          <td><a v-if="p.downloadable" :href="route('payroll.payslips.download', p.id)">PDF</a></td>
        </tr>
      </tbody>
    </table>

    <div class="flex gap-3">
      <button v-if="can.approve" class="rounded bg-blue-600 px-4 py-2 text-white"
              @click="$inertia.post(route('payroll.runs.approve', run.id))">Approve</button>
      <button v-if="can.finalize" class="rounded bg-green-700 px-4 py-2 text-white"
              :disabled="finalizeForm.processing" @click="finalize">Finalize</button>
    </div>
  </div>
</template>
```

Key Inertia techniques here: `router.reload({ only: ['run'] })` for cheap polling of batch progress, and a `can` prop object computed from policies server-side. The recruitment pipeline board reuses the kanban drag-drop pattern covered in depth in Module 4 (CRM) — candidates grouped by stage, `POST /transition` on drop, optimistic update with rollback on 422.

## Performance Considerations

- **Volumes**: payslips = employees × 12/yr (60k rows/yr at 5k employees) — trivial. The cost is *computation*: chunked batch jobs (100 employees/chunk) keep memory flat and parallelize across queue workers.
- Preload per-chunk lookups once (components, tax slabs, holiday calendars) instead of per employee; the calculator should execute ≤4 queries per employee, ideally fewer via chunk-level preloading keyed by structure id.
- `Bus::batch` progress is stored in the `job_batches` table — expose `processed/total` from there rather than counting payslips.
- PDF generation (Browsershot) is the slowest step (~1–2s each): isolate on a dedicated `pdf` queue with its own workers so payroll math is never starved; generate lazily on first download if storage cost matters more than latency.
- Pipeline board query: one query grouped by stage with per-stage `LIMIT` (lateral join / union of per-stage queries), not `Candidate::all()` grouped in PHP.
- Index `(job_opening_id, stage)` serves both the board and headcount checks; `(scheduled_at)` on interviews serves the interviewer calendar.

## Security Considerations

- **Payslip data is the most sensitive data in the company.** Private disk only, policy-checked streaming downloads, no signed URLs with long TTLs, and never cache payslip responses in shared caches. Log every download (who, when, which payslip).
- Immutability must be layered: ORM guard (`updating` hook), policy checks, and — for strict regimes — DB-level triggers or revoked UPDATE grants on finalized rows. Assume a future developer will try `DB::table('payslips')->update(...)`.
- The audit trail for a run (who computed/approved/finalized, when, totals at each step) is a statutory requirement; wire the activity logger from Module 5 onto `PayrollRun` and `SalaryStructure`.
- `FormulaEvaluator` must be an allowlist parser (variables: `basic`, `gross`; operators: `+ - * / ( )`). Using `eval()` on a formula column is remote code execution one SQL injection away.
- Resume uploads: validate MIME by content (not extension), store on a private disk under a random name, scan if a scanner is available, and serve via authorized streaming.
- Offer-acceptance links go to external candidates: temporary **signed URLs** (`URL::temporarySignedRoute('offers.accept', now()->addDays(7), ...)`), single-use (check `status === 'sent'`), no auth session required.

## Testing Strategy

```php
it('prorates earnings for loss-of-pay days', function () {
    $employee = Employee::factory()->withStructure(basic: 60000)->create();
    fakeLopDays($employee, year: 2026, month: 6, days: 3.0); // 30-day month

    $result = app(PayslipCalculator::class)->calculate($employee, 2026, 6);

    expect($result->earnings['BASIC'])->toBe(54000.00); // 60000 * 27/30
});

it('computes tax from the correct slab version', function () {
    seedSlabs('IN-new-2026', [[0, 300000, 0], [300000, 600000, 5], [600000, null, 10]]);

    $tax = app(TaxCalculator::class)->annualTax(700000, 'IN-new-2026');

    expect($tax)->toBe(25000.00); // 0 + 15000 + 10000
});

it('refuses to modify a finalized payslip', function () {
    $payslip = Payslip::factory()->finalized()->create();

    expect(fn () => $payslip->update(['net_pay' => 1]))
        ->toThrow(DomainException::class);
});

it('blocks illegal candidate stage transitions for non-privileged users', function () {
    $candidate = Candidate::factory()->create(['stage' => CandidateStage::Applied]);

    $this->actingAs(User::factory()->recruiter()->create())
        ->post(route('recruitment.candidates.transition', $candidate), ['to_stage' => 'offer'])
        ->assertSessionHasErrors('to_stage');
});

it('converts an accepted offer to an employee exactly once', function () {
    $offer = Offer::factory()->accepted()->create();

    $first = app(ConvertCandidateToEmployee::class)->execute($offer);
    $second = app(ConvertCandidateToEmployee::class)->execute($offer->fresh());

    expect($second->id)->toBe($first->id)
        ->and(Employee::count())->toBe(1)
        ->and($offer->fresh()->candidate->stage)->toBe(CandidateStage::Hired);
});
```

Also assert batch orchestration with `Bus::fake()` (`Bus::assertBatched(...)`) and PDF dispatch with `Queue::fake()` — never render real PDFs in the test suite.

## Common Pitfalls

1. **Computing payslips from live joins at view time** instead of freezing a snapshot. The moment HR fixes a typo in a component name or a structure changes, historical payslips silently rewrite themselves. Snapshot JSON at computation; render history only from snapshots.
2. **Floats for money.** `decimal(12,2)` in the DB and integer-paise/bcmath in PHP. A payroll that is off by ₹0.01 × 5,000 employees is a real incident with the finance team.
3. **One giant `ComputePayroll` job** — times out at 500 employees, retries from scratch, double-processes. Chunked batch + idempotent `updateOrCreate` is the pattern.
4. **No maker–checker** — the same person computing and finalizing payroll fails every serious audit. Model the three actor columns from day one.
5. **Editing salary structures in place** — destroys the ability to explain last year's payslip. Version with `effective_from`; the calculator picks the version active in the period.
6. **Candidate stage as a free string column** updated from the UI with no transition control — pipelines fill with impossible states (`hired` candidates with no offer). Enum + transition map + append-only stage events.
7. **Emailing payslip PDFs as attachments** — they end up in personal inboxes forever. Email a link to an authorized download instead.
8. **Interview scheduling without conflict checks** — validate panelist availability (`interviews` overlapping `scheduled_at ± duration` for the same employee) before saving.

## Exercises

1. **Arrears engine**: when a backdated salary revision is created (effective in an already-finalized period), compute the difference and inject an `ARREARS` earning line into the next draft run, with the working stored in the snapshot.
2. **Bank transfer file export**: from a finalized run, generate a bank-format CSV (account number masked in UI, full in file), gated behind a `payroll.export-bank-file` permission, generated by a queued job with a signed, expiring download.
3. **Payroll reconciliation report**: a page comparing this month's run to last month's per employee (joiners, leavers, deltas > 10%) — implemented as one SQL query with window functions, not PHP loops.
4. **Interview scorecards**: structured feedback forms per opening (JSON schema of criteria), panelist submissions, and an aggregate score on the candidate page; block `interview → offer` until all scheduled rounds have submitted feedback.
5. **Candidate dedup on intake**: on `POST /candidates`, detect an existing fingerprint within the same company in the last 12 months and surface a "possible duplicate" warning flow (allow recruiter to link or proceed), without leaking the other opening's details to unauthorized recruiters.
