# Phase 22 · Module 4 — CRM: Leads, Deals, Activities & Reporting

> **Phase 22 — Enterprise Project Modules** · Estimated time: **9 hours**

## Module Overview

The CRM tracks the revenue side of the business before it becomes an ERP document:

- **Leads** — raw inbound interest (web forms, imports, manual entry) with dedup on capture and a simple rule-based score.
- **Contacts & Accounts** — the cleaned "people and companies" graph; one account (company) has many contacts (people).
- **Deals & Pipeline** — qualified opportunities moving through configurable stages, rendered as a kanban board with drag-and-drop persisted through Inertia.
- **Activities** — calls, meetings, emails, and tasks attached **polymorphically** to leads, contacts, accounts, or deals; overdue follow-ups drive the rep's "today" view.
- **Conversion** — a lead converts into contact (+ optional account) + deal in one transaction.
- **Reporting** — funnel conversion, win rate, and pipeline value queries.

**Actors**

| Actor | Capabilities |
|---|---|
| Sales Rep | Own leads/deals/activities; convert leads; move own deals |
| Sales Manager | Team visibility, reassignment, stage overrides, reports |
| Marketing | Create/import leads, view funnel reports |
| CRM Admin | Pipelines/stages config, dedup rules, merge records |

**Key business rules**

- A lead is unique per `(company_id, fingerprint)` while open — duplicate captures attach a "touch" to the existing lead instead of creating a new row.
- Deals always have a stage from *their pipeline*; moving to `won`/`lost` requires `expected_close_date` and, for `lost`, a reason.
- Lead conversion is one transaction: mark lead converted, create/link contact & account, optionally open a deal; re-converting a converted lead is a no-op returning the same records.
- Activities are never deleted; completing or cancelling them preserves history.
- Reps see their own records plus records they're a collaborator on; managers see their team's; visibility is enforced in queries, not the UI.

## Database Design

### `leads`

| Column | Type | Notes |
|---|---|---|
| id | bigint PK | |
| company_id | bigint FK | |
| owner_id | bigint FK → users | index |
| first_name / last_name | varchar(100) | |
| email | varchar(190) nullable | |
| phone | varchar(30) nullable | |
| organization | varchar(190) nullable | free text at this stage |
| source | varchar(30) | `web` `import` `referral` `event` `manual` |
| status | varchar(20) | `new` `working` `nurturing` `converted` `disqualified` |
| score | smallint default 0 | rule-based, recomputed on events |
| fingerprint | varchar(64) | sha256 of normalized email (or phone fallback); index `(company_id, fingerprint)` |
| converted_at | timestamp nullable | |
| contact_id / deal_id | bigint FK nullable | set on conversion |
| custom_fields | json | tenant-defined attributes |

Indexes: `(company_id, status)`, `(owner_id, status)`, `(company_id, fingerprint)`.

### `accounts` (companies) & `contacts` (people)

| Table | Key columns |
|---|---|
| `accounts` | id, company_id, name, domain varchar(190) nullable index, industry, annual_revenue decimal(16,2) nullable, owner_id FK users, `unique(company_id, domain)` where domain not null |
| `contacts` | id, company_id, account_id FK nullable, first_name, last_name, email `index`, phone, title, owner_id FK users, index `(company_id, email)` |

### `pipelines` & `pipeline_stages`

| Column | Type | Notes |
|---|---|---|
| pipelines: id, company_id, name, is_default boolean | | |
| pipeline_stages: id, pipeline_id FK, name, position smallint | `unique(pipeline_id, position)` |
| pipeline_stages.probability | tinyint | 0–100, drives weighted pipeline value |
| pipeline_stages.kind | enum('open','won','lost') | exactly one `won` and one `lost` per pipeline |

### `deals`

| Column | Type | Notes |
|---|---|---|
| id | bigint PK | |
| company_id | bigint FK | |
| pipeline_id | bigint FK | |
| stage_id | bigint FK → pipeline_stages | index `(stage_id, position)` |
| position | int | ordering within the stage column (gap strategy: 1024, 2048, …) |
| account_id | bigint FK nullable | |
| contact_id | bigint FK nullable | |
| owner_id | bigint FK users | index |
| title | varchar(190) | |
| value | decimal(14,2) | |
| currency | char(3) | |
| expected_close_date | date nullable | required at won/lost |
| won_at / lost_at | timestamp nullable | |
| lost_reason | varchar(190) nullable | |
| stage_entered_at | timestamp | for stage-age reporting |

### `deal_stage_events` (append-only)

| Column | Type | Notes |
|---|---|---|
| id, deal_id FK, from_stage_id, to_stage_id, actor_id, created_at | | funnel analytics read this, not `deals` |

### `activities` (polymorphic)

| Column | Type | Notes |
|---|---|---|
| id | bigint PK | |
| company_id | bigint FK | |
| subject_type / subject_id | varchar / bigint | morph → Lead, Contact, Account, Deal; index `(subject_type, subject_id)` |
| type | varchar(20) | `call` `meeting` `email` `task` `note` |
| title | varchar(190) | |
| body | text nullable | |
| due_at | timestamp nullable | index `(assignee_id, status, due_at)` — the "my day" query |
| completed_at | timestamp nullable | |
| assignee_id | bigint FK users | |
| created_by | bigint FK users | |
| status | varchar(20) | `open` `done` `cancelled` |

### ASCII ERD

```
leads ──(convert)──> contacts >── accounts
  │                     │            │
  │                     └────┬───────┘
  │                          ▼
  └──(convert)──────────> deals >── pipeline_stages >── pipelines
                            │  └──< deal_stage_events
                            │
   activities (subject_type/subject_id) ──> leads | contacts | accounts | deals
```

## Model Relationships

```php
class Deal extends Model
{
    protected $casts = [
        'expected_close_date' => 'date',
        'won_at' => 'datetime', 'lost_at' => 'datetime',
        'stage_entered_at' => 'datetime',
    ];

    public function pipeline(): BelongsTo { return $this->belongsTo(Pipeline::class); }
    public function stage(): BelongsTo { return $this->belongsTo(PipelineStage::class, 'stage_id'); }
    public function account(): BelongsTo { return $this->belongsTo(Account::class); }
    public function contact(): BelongsTo { return $this->belongsTo(Contact::class); }
    public function owner(): BelongsTo { return $this->belongsTo(User::class, 'owner_id'); }
    public function stageEvents(): HasMany { return $this->hasMany(DealStageEvent::class); }
    public function activities(): MorphMany { return $this->morphMany(Activity::class, 'subject'); }

    public function scopeVisibleTo(Builder $q, User $user): Builder
    {
        if ($user->can('crm.view-all')) return $q;
        if ($user->can('crm.view-team')) {
            return $q->whereIn('owner_id', $user->teamMemberIds());
        }
        return $q->where('owner_id', $user->id);
    }
}

class Activity extends Model
{
    public function subject(): MorphTo { return $this->morphTo(); }
    public function assignee(): BelongsTo { return $this->belongsTo(User::class, 'assignee_id'); }

    public function scopeOverdue(Builder $q): Builder
    {
        return $q->where('status', 'open')->where('due_at', '<', now());
    }
}

class Lead extends Model
{
    public function activities(): MorphMany { return $this->morphMany(Activity::class, 'subject'); }
    public function contact(): BelongsTo { return $this->belongsTo(Contact::class); }
    public function deal(): BelongsTo { return $this->belongsTo(Deal::class); }

    public static function fingerprintFor(?string $email, ?string $phone): string
    {
        $basis = $email ? mb_strtolower(trim($email)) : preg_replace('/\D+/', '', (string) $phone);
        return hash('sha256', $basis);
    }
}
```

Register morph aliases in a service provider so DB rows never store FQCNs:

```php
Relation::enforceMorphMap([
    'lead' => Lead::class, 'contact' => Contact::class,
    'account' => Account::class, 'deal' => Deal::class,
]);
```

## Controller & Service Flow

```php
// routes/crm.php
Route::middleware(['auth'])->prefix('crm')->name('crm.')->group(function () {
    Route::resource('leads', LeadController::class);
    Route::post('leads/{lead}/convert', ConvertLeadController::class)->name('leads.convert');
    Route::get('board', PipelineBoardController::class)->name('board');
    Route::patch('deals/{deal}/move', MoveDealController::class)->name('deals.move');
    Route::resource('deals', DealController::class)->except(['index']);
    Route::resource('activities', ActivityController::class)->only(['store', 'update']);
    Route::get('reports/funnel', FunnelReportController::class)->name('reports.funnel');
});
```

Lead capture with dedup:

```php
// app/Actions/Crm/CaptureLead.php
public function execute(int $companyId, LeadData $data): Lead
{
    $fingerprint = Lead::fingerprintFor($data->email, $data->phone);

    return DB::transaction(function () use ($companyId, $data, $fingerprint) {
        $existing = Lead::where('company_id', $companyId)
            ->where('fingerprint', $fingerprint)
            ->whereNotIn('status', ['converted', 'disqualified'])
            ->lockForUpdate()
            ->first();

        if ($existing) {
            $existing->activities()->create([
                'company_id' => $companyId, 'type' => 'note', 'status' => 'done',
                'title' => "Duplicate capture from {$data->source}",
                'body' => json_encode($data->raw()), 'completed_at' => now(),
                'assignee_id' => $existing->owner_id, 'created_by' => $existing->owner_id,
            ]);
            app(ScoreLead::class)->bump($existing, 'repeat_touch');
            return $existing;
        }

        $lead = Lead::create([...$data->toArray(), 'company_id' => $companyId,
            'fingerprint' => $fingerprint, 'status' => 'new',
            'owner_id' => app(LeadRouter::class)->assign($companyId, $data)]);
        app(ScoreLead::class)->initial($lead);

        return $lead;
    });
}
```

Scoring stays deliberately boring — a rules table, not ML: `+20` corporate email domain, `+10` phone present, `+15` source=referral, `+5` per repeat touch, capped at 100. Recompute synchronously on capture and via events on activity completion.

Lead conversion — one transaction, idempotent:

```php
// app/Actions/Crm/ConvertLead.php
public function execute(Lead $lead, ConvertLeadData $data, User $actor): ConversionResult
{
    return DB::transaction(function () use ($lead, $data, $actor) {
        $lead = Lead::whereKey($lead->id)->lockForUpdate()->firstOrFail();

        if ($lead->status === 'converted') {
            return new ConversionResult($lead->contact, $lead->contact?->account, $lead->deal);
        }

        $account = null;
        if ($data->accountName) {
            $domain = $lead->email ? Str::after($lead->email, '@') : null;
            $account = Account::firstOrCreate(
                ['company_id' => $lead->company_id, 'domain' => $domain],
                ['name' => $data->accountName, 'owner_id' => $actor->id]
            );
        }

        $contact = Contact::create([
            'company_id' => $lead->company_id,
            'account_id' => $account?->id,
            'first_name' => $lead->first_name, 'last_name' => $lead->last_name,
            'email' => $lead->email, 'phone' => $lead->phone,
            'owner_id' => $lead->owner_id,
        ]);

        $deal = null;
        if ($data->createDeal) {
            $pipeline = Pipeline::where('company_id', $lead->company_id)
                ->where('is_default', true)->with('stages')->firstOrFail();
            $firstStage = $pipeline->stages->where('kind', 'open')->sortBy('position')->first();

            $deal = Deal::create([
                'company_id' => $lead->company_id,
                'pipeline_id' => $pipeline->id, 'stage_id' => $firstStage->id,
                'position' => Deal::nextPositionIn($firstStage->id),
                'account_id' => $account?->id, 'contact_id' => $contact->id,
                'owner_id' => $lead->owner_id,
                'title' => $data->dealTitle ?? "{$contact->last_name} — new opportunity",
                'value' => $data->dealValue ?? 0, 'currency' => $data->currency,
                'stage_entered_at' => now(),
            ]);
        }

        $lead->update(['status' => 'converted', 'converted_at' => now(),
            'contact_id' => $contact->id, 'deal_id' => $deal?->id]);
        $lead->activities()->update(['subject_type' => 'contact', 'subject_id' => $contact->id]);

        return new ConversionResult($contact, $account, $deal);
    });
}
```

Moving a deal on the board:

```php
// app/Actions/Crm/MoveDeal.php
public function execute(Deal $deal, int $stageId, int $position, User $actor, ?array $closePayload): Deal
{
    return DB::transaction(function () use ($deal, $stageId, $position, $actor, $closePayload) {
        $deal = Deal::whereKey($deal->id)->lockForUpdate()->firstOrFail();
        $stage = PipelineStage::whereKey($stageId)
            ->where('pipeline_id', $deal->pipeline_id)   // stage must belong to the deal's pipeline
            ->firstOrFail();

        if ($stage->kind !== 'open') {
            $deal->fill($stage->kind === 'won'
                ? ['won_at' => now()]
                : ['lost_at' => now(), 'lost_reason' => $closePayload['lost_reason'] ?? null]);
        }

        $fromStageId = $deal->stage_id;
        $deal->fill([
            'stage_id' => $stage->id,
            'position' => $position,
            'stage_entered_at' => $fromStageId === $stage->id ? $deal->stage_entered_at : now(),
        ])->save();

        if ($fromStageId !== $stage->id) {
            $deal->stageEvents()->create([
                'from_stage_id' => $fromStageId, 'to_stage_id' => $stage->id, 'actor_id' => $actor->id,
            ]);
        }

        return $deal;
    });
}
```

Positions use a **gap strategy** (new cards get `max(position) + 1024`; a drop between two cards takes the midpoint). When midpoints collide (gap exhausted), renumber the column in one `UPDATE` — rare, cheap, and far better than rewriting every row on every drag.

## Authorization

| Ability | Sales Rep | Sales Manager | Marketing | CRM Admin |
|---|---|---|---|---|
| view own leads/deals | Y | Y | | Y |
| view team leads/deals | | Y | | Y |
| create/import leads | Y | Y | Y | Y |
| convert leads | Y (own) | Y | | Y |
| move deals | Y (own) | Y (team) | | Y |
| reassign owner | | Y | | Y |
| view funnel reports | | Y | Y (anonymized) | Y |
| configure pipelines / merge records | | | | Y |

```php
class DealPolicy
{
    public function move(User $user, Deal $deal): bool
    {
        return $deal->owner_id === $user->id
            || ($user->can('crm.view-team') && $user->teamMemberIds()->contains($deal->owner_id))
            || $user->can('crm.manage-all');
    }
}
```

The important discipline: `visibleTo()` scopes every index/board/report query, and policies guard every mutation. UI hiding is cosmetic; the scope is the security boundary.

## Validation

```php
// app/Http/Requests/Crm/MoveDealRequest.php
class MoveDealRequest extends FormRequest
{
    public function rules(): array
    {
        $deal = $this->route('deal');

        return [
            'stage_id' => ['required', Rule::exists('pipeline_stages', 'id')
                ->where('pipeline_id', $deal->pipeline_id)],
            'position' => ['required', 'integer', 'min:0'],
            'lost_reason' => [Rule::requiredIf(function () use ($deal) {
                $stage = PipelineStage::find($this->integer('stage_id'));
                return $stage?->kind === 'lost';
            }), 'nullable', 'string', 'max:190'],
            'expected_close_date' => [Rule::requiredIf(function () {
                $stage = PipelineStage::find($this->integer('stage_id'));
                return $stage && $stage->kind !== 'open';
            }), 'nullable', 'date'],
        ];
    }
}
```

Tricky rules: the `exists` is scoped to *the deal's pipeline* (a valid stage id from another pipeline is still invalid here); conditional requireds depend on the *target stage's kind*, so the rule closure resolves the stage — cache it in a request property to avoid three lookups. Lead import validation runs per-row inside the queued import with an error-report artifact, never as a single 10k-row Form Request.

## API Design

| Method | Endpoint | Purpose |
|---|---|---|
| GET | /crm/leads?status=&owner=&q= | Lead list, scoped |
| POST | /crm/leads | Capture (dedup inside) |
| POST | /crm/leads/{id}/convert | Convert → contact/account/deal |
| GET | /crm/board?pipeline= | Kanban: stages + deals grouped |
| PATCH | /crm/deals/{id}/move | Persist drag-drop |
| POST | /crm/activities | Log call/task/etc. on any subject |
| PATCH | /crm/activities/{id} | Complete/cancel |
| GET | /crm/reports/funnel?from=&to= | Stage conversion + win rate |

Board payload shape (one query per concern, grouped server-side):

```php
// PipelineBoardController
$stages = $pipeline->stages()->orderBy('position')->get();
$deals = Deal::visibleTo($request->user())
    ->where('pipeline_id', $pipeline->id)
    ->whereHas('stage', fn ($q) => $q->where('kind', 'open'))
    ->with(['account:id,name', 'contact:id,first_name,last_name', 'owner:id,name'])
    ->orderBy('position')
    ->get();

return Inertia::render('Crm/Board', [
    'pipeline' => $pipeline->only('id', 'name'),
    'stages' => $stages->map(fn ($s) => [
        'id' => $s->id, 'name' => $s->name, 'probability' => $s->probability,
        'deals' => DealCardResource::collection($deals->where('stage_id', $s->id)->values()),
        'total_value' => $deals->where('stage_id', $s->id)->sum('value'),
    ]),
]);
```

## Vue + Inertia Integration

The kanban board with drag-drop persistence (using `vuedraggable`), optimistic update + rollback:

```vue
<!-- resources/js/Pages/Crm/Board.vue -->
<script setup>
import draggable from 'vuedraggable'
import { router } from '@inertiajs/vue3'
import { ref, watch } from 'vue'

const props = defineProps({ pipeline: Object, stages: Array })

// Local mutable copy — optimistic UI.
const columns = ref(JSON.parse(JSON.stringify(props.stages)))
watch(() => props.stages, s => (columns.value = JSON.parse(JSON.stringify(s))))

function positionFor(column, index) {
  const prev = column.deals[index - 1]?.position ?? 0
  const next = column.deals[index + 1]?.position
  return next === undefined ? prev + 1024 : Math.floor((prev + next) / 2)
}

function onDrop(evt, column) {
  const moved = evt.added ?? evt.moved
  if (!moved) return

  const deal = moved.element
  const position = positionFor(column, moved.newIndex)
  deal.position = position

  router.patch(route('crm.deals.move', deal.id), {
    stage_id: column.id,
    position,
  }, {
    preserveScroll: true,
    only: ['stages'],               // server sends back the canonical board
    onError: () => router.reload({ only: ['stages'] }),  // rollback to truth
  })
}
</script>

<template>
  <div class="flex gap-4 overflow-x-auto pb-4">
    <div v-for="column in columns" :key="column.id" class="w-72 shrink-0 rounded bg-gray-50 p-3">
      <header class="mb-2 flex items-center justify-between">
        <h2 class="text-sm font-semibold">{{ column.name }}</h2>
        <span class="text-xs text-gray-500">{{ column.deals.length }} · {{ column.total_value }}</span>
      </header>

      <draggable v-model="column.deals" group="deals" item-key="id"
                 class="min-h-24 space-y-2" @change="evt => onDrop(evt, column)">
        <template #item="{ element: deal }">
          <div class="cursor-grab rounded border bg-white p-3 shadow-sm">
            <p class="text-sm font-medium">{{ deal.title }}</p>
            <p class="text-xs text-gray-500">{{ deal.account?.name }}</p>
            <div class="mt-1 flex items-center justify-between text-xs">
              <span>{{ deal.value_formatted }}</span>
              <span class="text-gray-400">{{ deal.owner.name }}</span>
            </div>
          </div>
        </template>
      </draggable>
    </div>
  </div>
</template>
```

The pattern to internalize: mutate local state instantly, PATCH the minimal change, let the server respond with the canonical `stages` prop (partial reload), and on error reload from the server. Never try to keep a second client-side source of truth in sync by hand.

## Performance Considerations

- **Volumes**: leads 10^5–10^6/yr with imports; activities ~10× deals; deals 10^4–10^5. The board and the "my day" list are the hot paths.
- The board loads **open-stage deals only** and caps each column (e.g. 50 + "load more") — a mature pipeline has thousands of won/lost deals that must never ride along.
- `(assignee_id, status, due_at)` makes the "my day / overdue" query an index range scan; it runs on every rep's dashboard load.
- Funnel reports read `deal_stage_events` (append-only, indexed by `(to_stage_id, created_at)`), aggregated monthly into a rollup for multi-year views.
- Lead list search: start with indexed `LIKE 'term%'` on name/email; graduate to MySQL FULLTEXT or Meilisearch/Scout when prefix search stops being enough — do not ship `%term%` scans.
- Dedup fingerprint lookup is a point query on `(company_id, fingerprint)` — it must stay an index hit; imports call it per row.
- Activity timelines paginate (`morphMany` + cursor pagination); a 3-year-old account can carry thousands of activities.

## Security Considerations

- Visibility scoping (`visibleTo`) on *every* read path including reports and exports — the classic leak is a manager-only report endpoint that forgets the scope and shows all reps' pipelines.
- Web-form lead capture is a public endpoint: rate-limit by IP, honeypot field, validate strictly, and treat `custom_fields` as untrusted JSON (size-cap it, never render unescaped).
- CSV import: cap rows/size, stream-parse, and prefix-escape cells starting with `= + - @` on *export* to prevent CSV formula injection into Excel.
- Record merge (admin) rewrites polymorphic subject ids — wrap in a transaction and audit-log both source and target snapshots.
- Lost reasons and activity bodies often contain competitor/customer intel — include them in the audit/retention policy and exclude from marketing-role responses.

## Testing Strategy

```php
it('attaches duplicate captures to the existing open lead', function () {
    $lead = Lead::factory()->create(['email' => 'jane@acme.com', 'status' => 'working']);

    $result = app(CaptureLead::class)->execute($lead->company_id,
        LeadData::from(['email' => 'JANE@acme.com', 'source' => 'web']));

    expect($result->id)->toBe($lead->id)
        ->and(Lead::count())->toBe(1)
        ->and($lead->activities()->count())->toBe(1);
});

it('converts a lead into contact, account and deal atomically', function () {
    $lead = Lead::factory()->create(['email' => 'cto@bigco.io']);

    $r = app(ConvertLead::class)->execute($lead, ConvertLeadData::from([
        'accountName' => 'BigCo', 'createDeal' => true, 'dealValue' => 50000, 'currency' => 'USD',
    ]), actor());

    expect($lead->fresh()->status)->toBe('converted')
        ->and($r->contact->account->name)->toBe('BigCo')
        ->and($r->deal->stage->kind)->toBe('open');
});

it('is idempotent on double conversion', function () {
    $lead = Lead::factory()->create();
    $first = app(ConvertLead::class)->execute($lead, defaultConvertData(), actor());
    $second = app(ConvertLead::class)->execute($lead->fresh(), defaultConvertData(), actor());

    expect($second->contact->id)->toBe($first->contact->id)
        ->and(Contact::count())->toBe(1);
});

it('rejects moving a deal to a stage from another pipeline', function () {
    $deal = Deal::factory()->create();
    $foreignStage = PipelineStage::factory()->create(); // different pipeline

    $this->actingAs($deal->owner)
        ->patch(route('crm.deals.move', $deal), ['stage_id' => $foreignStage->id, 'position' => 1024])
        ->assertSessionHasErrors('stage_id');
});

it('hides other reps deals from the board', function () {
    $rep = User::factory()->role('sales-rep')->create();
    Deal::factory()->count(2)->create();                       // other owners
    $mine = Deal::factory()->for($rep, 'owner')->create();

    $this->actingAs($rep)->get(route('crm.board'))
        ->assertInertia(fn ($page) => $page
            ->where('stages.0.deals', fn ($deals) => collect($deals)->pluck('id')->all() === [$mine->id]));
});
```

## Common Pitfalls

1. **Skipping the leads table** ("just create contacts directly") — the contact database fills with junk from every trade-show CSV. Leads are a quarantine zone; only conversion promotes clean data.
2. **Renumbering every card on every drag** — an `UPDATE` per row per drop melts under two users on the same column. Gap positions + occasional renumber.
3. **Storing the deal's stage history only as the current `stage_id`** — funnel/velocity reporting becomes impossible. Append `deal_stage_events` on every move.
4. **Polymorphic activities without a morph map** — FQCNs in `subject_type` break on refactor. `Relation::enforceMorphMap` from day one.
5. **Dedup by raw string equality** — `Jane@Acme.com` vs `jane@acme.com` creates duplicates. Normalize before hashing, and fall back to phone digits when email is absent.
6. **Trusting the client's board state** — reps drag simultaneously; the PATCH must carry only (stage, position) and the server must re-emit the canonical board.
7. **Win-rate computed from the current deals table** including still-open deals in the denominator — win rate = won / (won + lost) over deals *closed in the period*, derived from stage events.

## Exercises

1. **Collaborators**: add a `deal_collaborators` pivot granting non-owners visibility, integrate it into `visibleTo()`, and cover with policy tests.
2. **Weighted forecast report**: pipeline value × stage probability grouped by expected close month, as one SQL query plus a stacked bar chart page.
3. **Record merge**: admin merges two contacts — reassign activities and deals, union field values with a conflict-resolution UI, snapshot both records into the audit log, and redirect the loser's id.
4. **Stale-deal nudges**: nightly job flags deals sitting in a stage > N days (per-stage threshold), creates a follow-up activity for the owner, and rolls up counts into the manager digest.
5. **Public web-to-lead endpoint**: a signed, embeddable form endpoint with per-tenant keys, rate limiting, honeypot, and an import-style validation report visible to marketing.
