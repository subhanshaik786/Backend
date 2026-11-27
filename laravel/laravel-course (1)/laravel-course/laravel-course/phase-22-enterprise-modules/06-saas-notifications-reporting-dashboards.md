# Phase 22 · Module 6 — Making It SaaS: Tenancy, Notifications, Reporting & Dashboards

> **Phase 22 — Enterprise Project Modules** · Estimated time: **11 hours**

## Module Overview

The final module turns the single-company suite from Modules 1–5 into a sellable multi-tenant product and adds the three horizontal features every tenant expects:

1. **SaaS packaging** — tenants (organizations) with plans and subscriptions (Laravel Cashier/Stripe overview), per-plan **feature flags with Laravel Pennant**, and a tenant onboarding wizard (org → admin user → seed defaults → pick plan).
2. **Notification system** — an in-app notification center, per-user channel preferences, and scheduled digests instead of notification spam.
3. **Reporting engine** — filterable, exportable reports; chunked CSV/Excel exports via queued jobs; report result caching.
4. **Dashboard analytics** — KPI cards from aggregate queries with caching, chart-data endpoints feeding Vue charts, and real-time updates over **Laravel Reverb**.

This course uses **single-database, row-scoped tenancy**: every tenant-owned table carries `tenant_id` (the `company_id` you have seen since Module 1 generalizes to it), enforced by a global scope plus DB-level composite indexes. The trade-offs versus database-per-tenant are discussed under Security.

**Actors**

| Actor | Capabilities |
|---|---|
| Platform Owner (you) | Plans, prices, feature gates, tenant suspension |
| Tenant Owner | Billing, subscription changes, onboarding, member invites |
| Tenant Admin | Module settings, notification defaults |
| Member | Uses modules per RBAC; manages own notification preferences |

**Key business rules**

- Every request after login is bound to exactly one tenant; cross-tenant reads/writes are impossible at the query layer, not just the UI.
- Feature access = plan features + per-tenant overrides, resolved by Pennant; UI and API check the same flag.
- A lapsed subscription degrades to read-only (grace period), never data deletion.
- Notification preferences are per user × category × channel; `security` category cannot be muted.
- Exports never run inline: every export is a queued job producing a private file with an expiring download link.
- Dashboard numbers may be up to N minutes stale (cached) except real-time tiles explicitly fed by Reverb.

## Database Design

### Tenancy & billing

#### `tenants`

| Column | Type | Notes |
|---|---|---|
| id | bigint PK | |
| name | varchar(160) | |
| slug | varchar(60) | unique; subdomain/URL key |
| status | varchar(20) | `active` `trial` `suspended` `read_only` |
| trial_ends_at | timestamp nullable | |
| onboarded_at | timestamp nullable | wizard completion |
| stripe_id / pm_type / pm_last_four | Cashier columns | via `Billable` trait |
| settings | json | locale, timezone, branding |

#### `plans` & `plan_features`

| Column | Type | Notes |
|---|---|---|
| plans: id, name, slug, stripe_price_id_monthly / _yearly, is_active | | catalog, managed by platform owner |
| plan_features: id, plan_id FK, feature varchar(60), value varchar(60) | `unique(plan_id, feature)` | value: `"true"`, `"false"`, or a limit like `"25"` (seats), `"10000"` (leads/mo) |

#### `subscriptions` / `subscription_items`

Cashier's standard tables (`subscriptions`: tenant morph, type, stripe_id, stripe_status, stripe_price, quantity, trial_ends_at, ends_at). The app never trusts its own copy blindly — webhooks (`invoice.paid`, `customer.subscription.updated/deleted`) keep it in sync, and `subscribed()` checks drive gating.

#### `tenant_feature_overrides`

| Column | Type | Notes |
|---|---|---|
| id, tenant_id FK, feature varchar(60), value varchar(60), reason, expires_at nullable | `unique(tenant_id, feature)` | sales exceptions, beta access |

### Notifications

#### `notifications` (Laravel's table + tenant column)

| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| type | varchar | notification class morph |
| notifiable_type / notifiable_id | morph → users | index |
| tenant_id | bigint FK | index `(notifiable_id, read_at, created_at)` |
| data | json | `{category, title, body, action_url, icon}` — a stable contract for the UI |
| read_at | timestamp nullable | |
| created_at | timestamp | |

#### `notification_preferences`

| Column | Type | Notes |
|---|---|---|
| id | bigint PK | |
| user_id | bigint FK | `unique(user_id, category, channel)` |
| category | varchar(40) | `approvals` `leave` `deals` `billing` `security` `digest` |
| channel | varchar(20) | `database` `mail` `broadcast` |
| enabled | boolean | |

#### `notification_digests` (pending items rolled into scheduled digests)

| Column | Type | Notes |
|---|---|---|
| id, user_id FK, category, payload json, digest_frequency (`daily`/`weekly`), queued_for date, sent_at nullable | index `(user_id, sent_at, queued_for)` | |

### Reporting & dashboards

| Table | Key columns |
|---|---|
| `report_definitions` | id, tenant_id nullable (null = built-in), key varchar(60), name, base_query varchar(60) (registered builder key), default_filters json, columns json |
| `report_exports` | id, tenant_id, user_id, report_key, filters json, format (`csv`/`xlsx`), status (`queued`/`running`/`done`/`failed`), row_count int nullable, file_path nullable, error text nullable, expires_at, created_at — index `(tenant_id, user_id, created_at)` |
| `kpi_snapshots` | id, tenant_id, key varchar(60), period date, value decimal(18,4), meta json, `unique(tenant_id, key, period)` — nightly-computed history for trend sparklines |

### ASCII ERD

```
plans ──< plan_features
  │
  └──< subscriptions >── tenants ──< tenant_feature_overrides
                            │
        users >─────────────┤ (membership via employees/roles from earlier modules)
          │                 │
          ├──< notifications (notifiable morph, tenant_id)
          ├──< notification_preferences
          ├──< notification_digests
          ├──< report_exports >── report_definitions (key)
          └── kpi_snapshots (tenant-level)
```

## Model Relationships

```php
class Tenant extends Model
{
    use Billable; // Laravel Cashier

    protected $casts = ['settings' => 'array', 'trial_ends_at' => 'datetime'];

    public function users(): HasMany { return $this->hasMany(User::class); }
    public function featureOverrides(): HasMany { return $this->hasMany(TenantFeatureOverride::class); }

    public function plan(): ?Plan
    {
        $priceId = $this->subscription('default')?->stripe_price;
        return $priceId ? Plan::forStripePrice($priceId) : null;
    }
}

// app/Models/Concerns/BelongsToTenant.php — applied to every tenant-owned model
trait BelongsToTenant
{
    protected static function bootBelongsToTenant(): void
    {
        static::addGlobalScope('tenant', function (Builder $q) {
            if ($tenantId = app(TenantContext::class)->idOrNull()) {
                $q->where($q->getModel()->getTable() . '.tenant_id', $tenantId);
            }
        });

        static::creating(function (Model $model) {
            $model->tenant_id ??= app(TenantContext::class)->id();
        });
    }

    public function tenant(): BelongsTo { return $this->belongsTo(Tenant::class); }
}
```

`TenantContext` is a request-scoped singleton set by middleware from the authenticated user (or subdomain), and set explicitly inside queued jobs — **jobs must carry `tenant_id` in their payload and rebind the context in `handle()`**, since global scopes read it.

Feature flags with Pennant resolve plan + override in one place:

```php
// app/Providers/AppServiceProvider.php
Feature::define('advanced-reports', function (User $user) {
    $tenant = $user->tenant;

    $override = $tenant->featureOverrides
        ->first(fn ($o) => $o->feature === 'advanced-reports'
            && (! $o->expires_at || $o->expires_at->isFuture()));
    if ($override) return $override->value === 'true';

    return $tenant->plan()?->featureValue('advanced-reports') === 'true';
});

Feature::define('seat-limit', fn (User $user) =>
    (int) ($user->tenant->plan()?->featureValue('seats') ?? 3));
```

Checked identically server-side (`Feature::active('advanced-reports')`, middleware `EnsureFeature:advanced-reports`) and shared to Vue via Inertia middleware:

```php
// HandleInertiaRequests::share()
'features' => fn () => $request->user()
    ? Feature::for($request->user())->all(['advanced-reports', 'api-access', 'crm-module'])
    : [],
```

## Controller & Service Flow

```php
// routes/saas.php
Route::middleware(['auth'])->group(function () {
    Route::get('onboarding', [OnboardingController::class, 'show'])->name('onboarding.show');
    Route::post('onboarding/{step}', [OnboardingController::class, 'store'])->name('onboarding.store');

    Route::get('notifications', NotificationIndexController::class)->name('notifications.index');
    Route::post('notifications/read', MarkNotificationsReadController::class)->name('notifications.read');
    Route::put('notification-preferences', UpdatePreferencesController::class)->name('notifications.preferences');

    Route::get('reports/{report}', ShowReportController::class)->name('reports.show');
    Route::post('reports/{report}/export', ExportReportController::class)->name('reports.export');
    Route::get('exports/{export}/download', DownloadExportController::class)->name('exports.download');

    Route::get('dashboard', DashboardController::class)->name('dashboard');
    Route::get('dashboard/chart/{key}', ChartDataController::class)->name('dashboard.chart');
});
```

Onboarding is a resumable server-driven wizard — each step persists, `onboarded_at` marks completion, middleware redirects unfinished tenants back:

```php
// app/Actions/Saas/CompleteOnboardingStep.php (dispatch table)
public function execute(Tenant $tenant, string $step, array $data, User $actor): string
{
    return DB::transaction(fn () => match ($step) {
        'organization' => $this->saveOrgProfile($tenant, $data),        // name, timezone, locale
        'modules'      => $this->enableModules($tenant, $data),          // seeds COA, pipelines, leave types
        'team'         => $this->inviteTeam($tenant, $data, $actor),     // invites within seat-limit
        'plan'         => $this->startSubscription($tenant, $data),      // Cashier checkout/trial
        default        => abort(404),
    });
}

private function startSubscription(Tenant $tenant, array $data): string
{
    $plan = Plan::where('slug', $data['plan'])->where('is_active', true)->firstOrFail();

    if ($data['billing'] === 'trial') {
        $tenant->update(['trial_ends_at' => now()->addDays(14), 'status' => 'trial', 'onboarded_at' => now()]);
        return route('dashboard');
    }

    return $tenant->newSubscription('default', $plan->stripe_price_id_monthly)
        ->checkout([
            'success_url' => route('onboarding.done'),
            'cancel_url' => route('onboarding.show'),
        ])->url; // redirect to Stripe Checkout — card data never touches the app
}
```

Module seeding on onboarding is what makes the suite feel like a product: enabling "ERP" seeds the default chart of accounts with `system_tag`s; "CRM" seeds the default pipeline and stages; "HRMS" seeds leave types and a holiday calendar template.

### Notifications with preference-aware channels

```php
// app/Notifications/ApprovalTaskAssigned.php
class ApprovalTaskAssigned extends Notification implements ShouldQueue
{
    use Queueable;

    public function __construct(private ApprovalTask $task) {}

    public function via(User $notifiable): array
    {
        return app(ChannelResolver::class)->for($notifiable, category: 'approvals');
        // → subset of ['database', 'mail', 'broadcast'] per preferences;
        //   or ['digest'] pseudo-channel that writes a notification_digests row instead.
    }

    public function toArray(User $notifiable): array
    {
        return [
            'category' => 'approvals',
            'title' => 'Approval needed',
            'body' => "{$this->task->request->approvable->title} awaits your review.",
            'action_url' => route('approvals.inbox'),
            'icon' => 'clipboard-check',
        ];
    }

    public function toBroadcast(User $notifiable): BroadcastMessage
    {
        return new BroadcastMessage($this->toArray($notifiable));
    }
}
```

Digests are assembled by a scheduled job (`daily at tenant-local 08:00`, using `schedule->job(...)->dailyAt()` per timezone group): it groups unsent `notification_digests` rows per user, renders one summary mail ("7 approvals pending, 3 deals idle"), and marks rows sent — the anti-spam design that keeps enterprise users from muting everything.

### Reporting engine

Reports are registered query builders keyed by `base_query`; filters are declarative and validated against the definition:

```php
// app/Reports/Builders/LeaveBalanceReport.php
class LeaveBalanceReport implements ReportBuilder
{
    public function query(array $filters): Builder
    {
        return LeaveLedgerEntry::query()
            ->join('employees', 'employees.id', '=', 'leave_ledger_entries.employee_id')
            ->join('leave_types', 'leave_types.id', '=', 'leave_ledger_entries.leave_type_id')
            ->when($filters['department_id'] ?? null,
                fn ($q, $d) => $q->where('employees.department_id', $d))
            ->when($filters['as_of'] ?? null,
                fn ($q, $date) => $q->where('effective_on', '<=', $date))
            ->groupBy('employees.id', 'employees.first_name', 'employees.last_name', 'leave_types.name')
            ->selectRaw('employees.employee_code, employees.first_name, employees.last_name,
                         leave_types.name AS leave_type, SUM(days) AS balance');
    }
}
```

The export job streams in chunks — constant memory at any row count:

```php
// app/Jobs/RunReportExport.php
public function handle(ReportRegistry $registry): void
{
    $export = ReportExport::findOrFail($this->exportId);
    app(TenantContext::class)->set($export->tenant_id);          // rebind scope in the worker
    $export->update(['status' => 'running']);

    try {
        $builder = $registry->get($export->report_key);
        $query = $builder->query($export->filters);

        $path = "exports/{$export->tenant_id}/" . Str::uuid() . '.csv';
        $rows = 0;

        Storage::disk('private')->writeStream($path, $this->csvStream($query, $builder->columns(), $rows));

        $export->update([
            'status' => 'done', 'file_path' => $path,
            'row_count' => $rows, 'expires_at' => now()->addDays(7),
        ]);
        $export->user->notify(new ExportReady($export));
    } catch (Throwable $e) {
        $export->update(['status' => 'failed', 'error' => $e->getMessage()]);
        throw $e;
    }
}

private function csvStream(Builder $query, array $columns, int &$rows)
{
    $stream = fopen('php://temp', 'r+');
    fputcsv($stream, array_column($columns, 'label'));

    foreach ($query->lazyById(1000) as $row) {           // keyset chunking, no OFFSET
        fputcsv($stream, array_map(
            fn ($c) => ExportSanitizer::cell($row->{$c['key']}),  // prefix-escapes =,+,-,@
            $columns
        ));
        $rows++;
    }

    rewind($stream);
    return $stream;
}
```

XLSX uses `maatwebsite/excel`'s `FromQuery` + `WithChunkReading` queued export — same shape, library-managed. On-screen report pages run the same builder with `paginate()`, and cache the aggregate footer row (`Cache::remember("report:{$key}:{$hash}", 300, ...)` where `$hash = md5(json_encode($filters) . $tenantId)`).

### Dashboards & Reverb

```php
// app/Http/Controllers/DashboardController.php
public function __invoke(Request $request): Response
{
    $tenantId = $request->user()->tenant_id;

    return Inertia::render('Dashboard', [
        'kpis' => Cache::remember("dash:kpis:{$tenantId}", 300, fn () => [
            'headcount' => Employee::whereIn('status', ['probation', 'confirmed'])->count(),
            'pending_approvals' => ApprovalTask::where('status', 'pending')->count(),
            'open_pipeline' => Deal::whereHas('stage', fn ($q) => $q->where('kind', 'open'))->sum('value'),
            'mtd_revenue' => Invoice::where('status', 'paid')
                ->whereBetween('invoice_date', [now()->startOfMonth(), now()])->sum('grand_total'),
        ]),
        'trends' => KpiSnapshot::whereIn('key', ['headcount', 'mtd_revenue'])
            ->where('period', '>=', now()->subDays(30))
            ->orderBy('period')
            ->get()
            ->groupBy('key'),
    ]);
}

// Chart endpoints return Chart.js-ready series, cached per tenant+range:
// GET /dashboard/chart/revenue-by-month → { labels: [...], datasets: [{ label, data }] }
```

Real-time tiles ride Reverb via a private tenant channel:

```php
// app/Events/KpiTicked.php
class KpiTicked implements ShouldBroadcast
{
    public function __construct(public int $tenantId, public string $key, public string $value) {}

    public function broadcastOn(): PrivateChannel
    {
        return new PrivateChannel("tenant.{$this->tenantId}.dashboard");
    }
}

// routes/channels.php — the authorization line that keeps tenants apart:
Broadcast::channel('tenant.{tenantId}.dashboard',
    fn (User $user, int $tenantId) => $user->tenant_id === $tenantId);
```

## Authorization

| Ability | Member | Tenant Admin | Tenant Owner | Platform Owner |
|---|---|---|---|---|
| own notifications & preferences | Y | Y | Y | — |
| run reports (feature-gated) | per RBAC | Y | Y | — |
| download own exports | Y | Y | Y | — |
| manage members / seats | | Y | Y | — |
| billing & plan changes | | | Y | — |
| tenant suspension / overrides | | | | Y |

Three layers stack on every request: **tenant binding** (middleware + global scope), **subscription state** (`EnsureTenantActive` middleware maps `read_only`/`suspended` to blocked writes/403), and **module RBAC** from Module 5. Feature gates sit beside them: `Route::middleware(['feature:advanced-reports'])`. Platform-owner screens live on a separate guard and subdomain, and platform staff never impersonate without an audited, time-boxed impersonation token.

## Validation

```php
// app/Http/Requests/Reports/ExportReportRequest.php
class ExportReportRequest extends FormRequest
{
    public function rules(): array
    {
        $definition = app(ReportRegistry::class)->definition($this->route('report'));

        return [
            'format' => ['required', Rule::in(['csv', 'xlsx'])],
            'filters' => ['array', function ($attr, $value, $fail) use ($definition) {
                // Only filters the definition declares are accepted — arbitrary keys
                // must never reach the query builder.
                $unknown = array_diff(array_keys($value), $definition->allowedFilterKeys());
                if ($unknown) $fail('Unknown filters: ' . implode(', ', $unknown));
            }],
            'filters.department_id' => ['sometimes', Rule::exists('departments', 'id')],  // tenant scope applies
            'filters.as_of' => ['sometimes', 'date', 'before_or_equal:today'],
        ];
    }

    public function after(): array
    {
        return [function (Validator $v) {
            $running = ReportExport::where('user_id', $this->user()->id)
                ->whereIn('status', ['queued', 'running'])->count();
            if ($running >= 3) {
                $v->errors()->add('format', 'You already have 3 exports in progress.');
            }
        }];
    }
}
```

Tricky rules: the **filter allowlist** is the security boundary of the reporting engine (filters become WHERE clauses — unknown keys are how attackers probe); the `exists` rules run *with* the tenant global scope so cross-tenant ids fail naturally; the per-user concurrent-export cap prevents queue flooding. Preference updates validate that `security` category rows cannot be disabled (`Rule::prohibitedIf($category === 'security' && !$enabled)`).

## API Design

| Method | Endpoint | Purpose |
|---|---|---|
| GET | /notifications?unread=1 | Paginated center + unread count |
| POST | /notifications/read | Mark ids (or all) read |
| PUT | /notification-preferences | Bulk upsert matrix |
| GET | /reports/{key}?filters[...]= | On-screen report (paginated) |
| POST | /reports/{key}/export | Queue export → returns export id |
| GET | /exports/{id}/download | Stream file (auth + ownership + expiry) |
| GET | /dashboard | KPI cards + trends |
| GET | /dashboard/chart/{key}?range= | Chart.js series |
| POST | /webhooks/stripe | Cashier webhook (signature-verified, CSRF-exempt) |

API Resource notes: notification payloads pass the stored `data` JSON through untouched (it is already the UI contract — rendering must escape, not trust it); `ReportExportResource` exposes `status` + `download_url` only when `done` and unexpired; chart endpoints return `Cache-Control: private, max-age=60` since staleness is declared acceptable.

## Vue + Inertia Integration

Pages: `Onboarding/Wizard.vue`, `Notifications/Index.vue`, `Reports/Show.vue`, `Dashboard.vue`. The notification bell + real-time dashboard tile:

```vue
<!-- resources/js/Components/NotificationBell.vue -->
<script setup>
import { router, usePage } from '@inertiajs/vue3'
import { ref, onMounted, onUnmounted } from 'vue'

const page = usePage()
const unread = ref(page.props.notifications.unread_count)
const items = ref(page.props.notifications.latest)   // shared via HandleInertiaRequests
const open = ref(false)
let channel = null

onMounted(() => {
  channel = window.Echo.private(`App.Models.User.${page.props.auth.user.id}`)
    .notification((n) => {
      unread.value++
      items.value = [n, ...items.value].slice(0, 10)
    })
})
onUnmounted(() => channel?.stopListening('.notification'))

function markAllRead() {
  router.post(route('notifications.read'), { all: true }, {
    preserveScroll: true,
    onSuccess: () => { unread.value = 0 },
  })
}
</script>

<template>
  <div class="relative">
    <button class="relative rounded p-2 hover:bg-gray-100" @click="open = !open">
      <span class="sr-only">Notifications</span>
      <svg class="h-5 w-5"><!-- bell icon --></svg>
      <span v-if="unread" class="absolute -right-0.5 -top-0.5 rounded-full bg-red-600 px-1.5 text-xs text-white">
        {{ unread > 99 ? '99+' : unread }}
      </span>
    </button>

    <div v-if="open" class="absolute right-0 z-20 mt-2 w-96 rounded border bg-white shadow-lg">
      <header class="flex items-center justify-between border-b p-3">
        <span class="text-sm font-semibold">Notifications</span>
        <button class="text-xs text-indigo-600" @click="markAllRead">Mark all read</button>
      </header>
      <ul class="max-h-96 divide-y overflow-y-auto">
        <li v-for="n in items" :key="n.id">
          <a :href="n.data.action_url" class="block p-3 hover:bg-gray-50"
             :class="{ 'bg-indigo-50/50': !n.read_at }">
            <p class="text-sm font-medium">{{ n.data.title }}</p>
            <p class="text-xs text-gray-500">{{ n.data.body }}</p>
          </a>
        </li>
        <li v-if="!items.length" class="p-4 text-sm text-gray-500">All caught up.</li>
      </ul>
      <footer class="border-t p-2 text-center">
        <a :href="route('notifications.index')" class="text-xs text-indigo-600">View all</a>
      </footer>
    </div>
  </div>
</template>
```

The dashboard subscribes similarly to `tenant.{id}.dashboard` and patches individual KPI refs on `KpiTicked` events — no full Inertia reload for ticker-style updates; charts re-fetch their endpoint on a coarse interval instead.

## Performance Considerations

- Every tenant-owned table's indexes lead with `tenant_id` (`(tenant_id, status)`, `(tenant_id, created_at)`) — with row-scoped tenancy the scope column is in *every* query, so it belongs at the front of composite indexes.
- The unread-count query runs on every page load: `(notifiable_id, read_at, created_at)` index plus a short-TTL cache busted on notification writes for that user.
- Prune read notifications past 90 days (`model:prune` / a `PruneNotifications` command) — the table otherwise becomes the new attendance_punches.
- Exports: `lazyById()` (keyset) not offset chunking; write through streams; put exports on a dedicated low-priority queue so a 2M-row export never delays approval notifications. Same for digest assembly.
- KPI cards: 5-minute cache per tenant; nightly `kpi_snapshots` for trends so month charts never aggregate raw tables at request time. Invalidate event-driven where freshness matters (`Cache::forget` in the relevant domain event listeners).
- Reverb fan-out: broadcast *facts* (`key`, `value`), never query payloads; if a KPI is expensive, broadcast "stale" and let clients re-fetch the cached endpoint, collapsing N clients into one recompute.
- Webhooks are queued (Cashier's queued webhook jobs) — Stripe retries on slow responses, and a slow handler blocks their delivery worker.

## Security Considerations

- **Tenant isolation is the product's existential risk.** The global scope is the seatbelt, not the guarantee: raw `DB::` queries, `withoutGlobalScopes()`, and cross-tenant ids in payloads are the leak paths. Mitigations: scoped `exists` validation everywhere (as practiced since Module 1), a CI test suite that logs in as tenant A and requests every route with tenant B's ids, and code-review rules around `withoutGlobalScope`.
- Row-scoped vs database-per-tenant: row-scoped is operationally simpler (one migration run, cross-tenant platform analytics) but one bug leaks data; db-per-tenant isolates harder but multiplies ops. Enterprise buyers will ask — know your answer and your compensating controls.
- Queued jobs and scheduled commands run outside a request: every job asserts its tenant context before touching models; a job without a tenant id that touches tenant data should throw, not default to "all tenants".
- Export files: private disk, ownership-checked streaming download, 7-day expiry sweep job. Export contents inherit the *requesting user's* permissions — build the query through the same `visibleTo`/policy scopes as the on-screen report.
- Stripe webhooks: signature verification (Cashier middleware), idempotent handlers (Stripe redelivers), and never trust client-side "payment succeeded" redirects — state changes only from webhooks.
- Broadcast channel auth callbacks are authorization code — test them like policies; a missing `tenant_id` comparison on a channel is a silent cross-tenant feed.

## Testing Strategy

```php
it('scopes every query to the bound tenant', function () {
    [$a, $b] = Tenant::factory()->count(2)->create();
    Deal::factory()->for($a)->count(3)->create();
    Deal::factory()->for($b)->count(2)->create();

    app(TenantContext::class)->set($a->id);

    expect(Deal::count())->toBe(3)
        ->and(Deal::withoutGlobalScope('tenant')->count())->toBe(5);
});

it('resolves features from plan with tenant override winning', function () {
    $tenant = Tenant::factory()->onPlan('starter')->create();   // starter: advanced-reports = false
    $user = User::factory()->for($tenant)->create();

    expect(Feature::for($user)->active('advanced-reports'))->toBeFalse();

    TenantFeatureOverride::create([
        'tenant_id' => $tenant->id, 'feature' => 'advanced-reports',
        'value' => 'true', 'reason' => 'beta',
    ]);
    Feature::flushCache();

    expect(Feature::for($user)->active('advanced-reports'))->toBeTrue();
});

it('respects channel preferences and never mutes security', function () {
    $user = User::factory()->create();
    $user->preferences()->create(['category' => 'approvals', 'channel' => 'mail', 'enabled' => false]);

    expect(app(ChannelResolver::class)->for($user, 'approvals'))->not->toContain('mail')
        ->and(app(ChannelResolver::class)->for($user, 'security'))->toContain('mail');
});

it('produces a complete csv export via the queued job', function () {
    Storage::fake('private');
    $export = ReportExport::factory()->create(['report_key' => 'leave-balance', 'format' => 'csv']);
    LeaveLedgerEntry::factory()->count(2500)->create(['tenant_id' => $export->tenant_id]);

    (new RunReportExport($export->id))->handle(app(ReportRegistry::class));

    $export->refresh();
    expect($export->status)->toBe('done')->and($export->row_count)->toBeGreaterThan(0);
    Storage::disk('private')->assertExists($export->file_path);
});

it('rejects export filters outside the definition allowlist', function () {
    $this->actingAs(memberUser())
        ->post(route('reports.export', 'leave-balance'), [
            'format' => 'csv',
            'filters' => ['employee_id' => 1, 'raw_sql' => 'x'],
        ])
        ->assertSessionHasErrors('filters');
});
```

Add one cross-tenant smoke test per module route group (the "tenant B ids everywhere" sweep) — it is the highest-value test in the whole SaaS layer.

## Common Pitfalls

1. **Applying the tenant scope "except this one query"** — every `withoutGlobalScopes()` call is a future incident. Restrict it to platform-owner code paths behind a dedicated guard, and grep for it in CI.
2. **Forgetting tenant context in queues and schedulers** — the nightly digest that emails tenant A's data to tenant B users is the canonical SaaS horror story. Jobs carry `tenant_id`; scheduled commands iterate tenants explicitly.
3. **Gating features in the UI only** — hiding the "Advanced reports" button while the endpoint stays open means the plan is a suggestion. Middleware/Pennant checks on routes and actions, mirrored to Vue for display.
4. **Trusting the local subscription cache** — subscription state changed by Stripe (failed payment, cancellation) arrives via webhook; a tenant paying nothing keeps full access if webhooks are broken. Monitor webhook health explicitly.
5. **Real-time everything** — broadcasting every deal update to every dashboard melts Reverb and browsers alike. Cache with declared staleness; reserve broadcasts for genuinely live tiles and notifications.
6. **Synchronous exports** — the 500k-row CSV generated in a request: memory limit, gateway timeout, duplicated retries. Queue, stream, notify.
7. **One notification per event forever** — 40 approval emails a day trains users to filter you to spam. Digest-by-default for high-volume categories, immediate only for actionable items.
8. **Unbounded notification/export tables** — schedule pruning from day one.

## Exercises

1. **Seat enforcement**: block invites beyond the plan's `seats` feature value, surface usage on the billing page (`used/limit`), and handle downgrade-below-current-usage with a grace flow instead of hard failure.
2. **Usage-based limits**: implement a monthly `leads-created` counter per tenant (cache + nightly reconcile), enforce the plan limit in `CaptureLead`, and emit an in-app "80% of quota" notification once per period.
3. **Scheduled reports**: let users subscribe to a report + filters on a cron-like schedule; a scheduler fans out per-tenant queued jobs that run the export and deliver via the notification/digest system.
4. **Tenant data export (offboarding)**: a tenant-owner action that queues a full JSON/CSV bundle of the tenant's data (all modules), zipped on the private disk with a 72-hour signed link — and a test proving it contains zero rows from any other tenant.
5. **Platform admin panel**: a separate-guard mini-panel listing tenants (plan, MRR from Stripe, last activity), with suspend/read-only toggles and an audited, time-boxed "support access" impersonation flow.
