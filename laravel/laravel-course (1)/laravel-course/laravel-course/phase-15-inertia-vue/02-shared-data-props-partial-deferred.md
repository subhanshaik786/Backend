# Phase 15 · Lesson 2 — Shared Data, Prop Types, Partial and Deferred Loading

> **Phase 15 — Inertia.js + Vue** · Estimated time: **5 hours**

## Learning Objectives

- [ ] Share global data (auth user, permissions, flash, tenant) via `HandleInertiaRequests`
- [ ] Use closures so shared props are evaluated lazily and only when needed
- [ ] Trigger partial reloads with `only` / `except` and explain what the server skips
- [ ] Choose correctly between regular, `optional`/`lazy`, `defer`, and `always` props
- [ ] Render deferred props with `<Deferred>` and load-on-scroll data with `WhenVisible`
- [ ] Use merge props to build infinite-scroll lists
- [ ] Design lean prop payloads for large admin screens using API Resources

## Why This Topic Exists

Every Inertia response is one JSON payload. On a small app that is fine; on an enterprise dashboard with a KPI header, a 50-row table, four filter dropdowns, an activity feed, and a notifications bell, "send everything on every visit" collapses. You end up with slow TTFB (the controller computes everything), huge payloads, and wasted queries when the user only changed a filter.

Inertia's answer is a small vocabulary of **prop types and reload modes** that let you say, per prop: *send always*, *send only on first load*, *send only when asked*, *send after the page renders*, or *append instead of replace*. Mastering this vocabulary is the difference between an Inertia app that scales to ERP screens and one that gets rewritten as an API+SPA "for performance reasons" that were actually payload-design problems.

## Theory

### 1. Shared Data via HandleInertiaRequests

Shared props are merged into **every** page's props. This is where the auth user, permissions, flash messages, and tenant context live.

```php
// app/Http/Middleware/HandleInertiaRequests.php
namespace App\Http\Middleware;

use Illuminate\Http\Request;
use Inertia\Middleware;
use Tighten\Ziggy\Ziggy;

class HandleInertiaRequests extends Middleware
{
    protected $rootView = 'app';

    public function version(Request $request): ?string
    {
        return parent::version($request); // md5 of the Vite manifest
    }

    public function share(Request $request): array
    {
        return array_merge(parent::share($request), [
            // Closure → evaluated per response, only when the response is built
            'auth' => [
                'user' => fn () => $request->user()
                    ? [
                        'id' => $request->user()->id,
                        'name' => $request->user()->name,
                        'email' => $request->user()->email,
                        'avatar_url' => $request->user()->avatar_url,
                      ]
                    : null,
                'permissions' => fn () => $request->user()
                    ?->getAllPermissions()
                    ->pluck('name') ?? [],
            ],
            'tenant' => fn () => $request->user() ? [
                'id' => tenant()->id,
                'name' => tenant()->name,
                'plan' => tenant()->plan,
                'logo_url' => tenant()->logo_url,
            ] : null,
            'flash' => [
                'success' => fn () => $request->session()->get('success'),
                'error' => fn () => $request->session()->get('error'),
            ],
            'ziggy' => fn () => [...(new Ziggy)->toArray(), 'location' => $request->url()],
        ]);
    }
}
```

Access anywhere in Vue via `usePage()`:

```vue
<script setup>
import { usePage } from '@inertiajs/vue3';
import { computed } from 'vue';

const page = usePage();
const user = computed(() => page.props.auth.user);
const can = (permission) => page.props.auth.permissions.includes(permission);
</script>

<template>
    <span>{{ user.name }} — {{ $page.props.tenant.name }}</span>
    <button v-if="can('employees.create')">New Employee</button>
</template>
```

### 2. Lazy Evaluation of Shared Props

The three forms and when each executes:

```php
'stats' => User::count(),          // ❌ runs immediately, on EVERY web request,
                                   //    even redirects and error responses
'stats' => fn () => User::count(), // ✅ runs only when the Inertia response
                                   //    is actually serialized
'stats' => Inertia::lazy(fn () => User::count()),
                                   // ✅✅ never runs unless a partial reload
                                   //    asks for it by name (see §4)
```

Rule: **every shared prop that touches the DB or session must be wrapped in a closure.** The middleware runs on all web requests — including the 302 redirect responses after form submits where the props are never used.

### 3. The Prop Type Spectrum (Inertia v2)

| Prop type | First load | Partial reload (default) | When requested via `only` | Timing |
| --- | --- | --- | --- | --- |
| Regular `'x' => fn () => ...` | ✅ sent | ✅ sent | ✅ sent | with response |
| `Inertia::optional()` (v2 name for `lazy`) | ❌ omitted | ❌ omitted | ✅ sent | with response |
| `Inertia::defer()` | ✅ but **after** initial render (separate request) | ❌ omitted | ✅ sent | post-render XHR |
| `Inertia::always()` | ✅ sent | ✅ sent **even if not in `only`** | ✅ sent | with response |
| `Inertia::merge()` | ✅ sent | appended/merged client-side | ✅ merged | with response |

```php
public function index(Request $request): Response
{
    return Inertia::render('Employees/Index', [
        // Always needed to paint the table
        'employees' => fn () => EmployeeResource::collection(
            Employee::query()->filter($request->only('search', 'department'))
                ->paginate(25)->withQueryString()
        ),
        'filters' => $request->only('search', 'department'),

        // Heavy aggregate: loads AFTER first paint, page is interactive sooner
        'stats' => Inertia::defer(fn () => [
            'headcount' => Employee::count(),
            'avgTenureYears' => round(Employee::avg(
                DB::raw('TIMESTAMPDIFF(YEAR, hired_at, NOW())')
            ) ?? 0, 1),
        ]),

        // Only fetched when the user opens the "Export history" drawer
        'exportHistory' => Inertia::optional(fn () => ExportResource::collection(
            $request->user()->exports()->latest()->limit(20)->get()
        )),

        // Must survive partial reloads (e.g. CSRF-ish tokens, feature flags)
        'featureFlags' => Inertia::always(fn () => Feature::active()),
    ]);
}
```

### 4. Partial Reloads: only / except

A partial reload re-visits the **same page** but asks the server to compute a subset of props.

```
Partial reload request                     Server behavior
──────────────────────                     ───────────────
GET /employees?department=eng              Controller runs, but Inertia
X-Inertia: true                            evaluates ONLY the closures
X-Inertia-Partial-Component: Employees/Index   named in the header:
X-Inertia-Partial-Data: employees,filters      - employees ✅  - stats ❌
                                               - exportHistory ❌
Response props: { employees, filters, ...always props }
Client: merges into existing page props; everything else keeps old values
```

```js
import { router } from '@inertiajs/vue3';

// Refresh only the table after a filter change
router.reload({ only: ['employees', 'filters'] });

// Refresh everything except the heavy aggregates
router.reload({ except: ['stats'] });

// Fetch an optional() prop on demand (drawer open)
router.reload({ only: ['exportHistory'] });
```

Critical detail: props **not** requested are simply not sent; the client keeps its current values. This is why unrequested closures never execute — wrap everything in closures or the work happens anyway during controller execution.

### 5. Deferred Props and WhenVisible

`Inertia::defer()` splits one logical page into two responses automatically: the page renders with core props, then the client immediately issues a partial reload for the deferred group(s).

```
t0 ── GET /dashboard ───────────────► controller (core props only)
t1 ◄─ page object (no 'stats') ──────
t1   Vue renders: table visible, stats show skeleton
t2 ── auto partial reload only=[stats] ─► controller (stats closures only)
t3 ◄─ { stats } ── skeleton replaced
```

Grouping — deferred props in the same group arrive in one request; different groups load in parallel requests:

```php
'stats'        => Inertia::defer(fn () => ..., 'aggregates'),
'chart'        => Inertia::defer(fn () => ..., 'aggregates'),  // same request as stats
'auditTrail'   => Inertia::defer(fn () => ..., 'audit'),       // parallel request
```

```vue
<script setup>
import { Deferred, WhenVisible } from '@inertiajs/vue3';
defineProps({ employees: Object, stats: Object, activityFeed: Array });
</script>

<template>
    <Deferred data="stats">
        <template #fallback>
            <div class="grid grid-cols-3 gap-4">
                <div v-for="i in 3" :key="i" class="h-24 animate-pulse rounded bg-gray-100" />
            </div>
        </template>
        <StatCards :stats="stats" />
    </Deferred>

    <!-- Loads only when scrolled into view: below-the-fold widgets -->
    <WhenVisible data="activityFeed">
        <template #fallback><p>Loading activity…</p></template>
        <ActivityFeed :items="activityFeed" />
    </WhenVisible>
</template>
```

`WhenVisible` wraps an IntersectionObserver around a partial reload — ideal for below-the-fold panels on long admin screens.

### 6. Merge Props for Infinite Scroll

By default a reload **replaces** a prop. `Inertia::merge()` appends instead — the basis for infinite scroll:

```php
'employees' => Inertia::merge(fn () => EmployeeResource::collection(
        Employee::query()->orderBy('last_name')
            ->paginate(30, page: $request->integer('page', 1))->items()
    )),
'page' => $request->integer('page', 1),
'hasMore' => fn () => Employee::count() > $request->integer('page', 1) * 30,
```

```js
const loadMore = () =>
    router.reload({
        data: { page: props.page + 1 },
        only: ['employees', 'page', 'hasMore'],
        // 'employees' is a merge prop → new rows are APPENDED client-side
    });
```

Use `router.reload({ reset: ['employees'] })` (v2) to clear accumulated data when filters change — otherwise filtered results append onto the old list.

### 7. Designing Prop Payloads for Large Admin Screens

Decision checklist per prop on a screen like "Employees Index":

```
Is it needed to paint above-the-fold content?
├── yes → regular closure prop (employees, filters)
├── needed but heavy/slow?            → defer()  (stats, charts)
├── needed only after an interaction? → optional() (drawer, modal data)
├── appended over time?               → merge()  (infinite scroll, feeds)
└── must survive every partial reload? → always() (flags, csrf-ish meta)
```

Pair every collection prop with an API Resource so the payload is a deliberate contract:

```php
class EmployeeIndexResource extends JsonResource
{
    public function toArray(Request $request): array
    {
        return [
            'id' => $this->id,
            'full_name' => $this->full_name,
            'job_title' => $this->job_title,
            'department' => $this->whenLoaded('department',
                fn () => ['id' => $this->department->id, 'name' => $this->department->name]),
            'on_leave' => $this->on_leave,      // computed in query, not per-row
            'can' => [                          // row-level abilities (Lesson 5)
                'update' => $request->user()->can('update', $this->resource),
                'delete' => $request->user()->can('delete', $this->resource),
            ],
        ];
    }
}
```

Separate index resources (lean, 6 fields) from show resources (rich, 30 fields). Reusing one fat resource for both is the most common cause of oversized index payloads.

## Real-World Use Cases

- **HRMS dashboard**: headcount/attrition KPIs as `defer()` in one group, birthdays widget in another — the leave-approvals table paints instantly while aggregates stream in.
- **ERP invoice list**: 10k invoices with infinite scroll via `merge()` + `WhenVisible` sentinel row; totals bar deferred; "audit history" panel `optional()` until opened.
- **CRM contact page**: core contact fields regular; timeline `merge()` (paginated feed); "duplicate detection" scan `optional()` behind a button because it costs 2s.
- **Multi-tenant SaaS**: `tenant` shared prop (closure) drives logo, plan gates, and locale on every screen; `featureFlags` as `always()` so a partial reload never leaves the UI running with stale flags.

## Best Practices

| Practice | Why |
| --- | --- |
| Wrap every shared prop in a closure | Middleware runs on redirects too; unwrapped code executes for nothing |
| Keep `share()` under ~5 cheap items; cache permissions/tenant settings | It is a tax on every single request |
| Never share the full user model | Whitelist fields; `remember_token`, 2FA secrets, salary must not leak |
| Name partial-reload groups after UI regions (`employees`, `stats`) | `only: ['employees']` reads like the intent |
| Default heavy aggregates to `defer()` | First paint speed is the metric users feel |
| Use `optional()` for modal/drawer data | Most users never open them; don't pay for all of them |
| Reset merge props when filters change (`reset: ['employees']`) | Prevents appending filtered results onto stale lists |
| Split Index vs Show resources | Index rows need 5–8 fields, not 30 |
| Assert prop shapes in feature tests | `assertInertia` catches accidental payload growth in CI |

## Common Mistakes

**Unwrapped expensive shared props.**

```php
// ❌ Runs 3 queries on every web request, including every POST redirect
public function share(Request $request): array
{
    return [
        'notifications' => $request->user()?->unreadNotifications()->count(),
        'pendingApprovals' => LeaveRequest::pending()->count(),
    ];
}

// ✅ Closures defer execution until (and unless) the response serializes them
return [
    'notifications' => fn () => $request->user()?->unreadNotifications()->count() ?? 0,
    'pendingApprovals' => fn () => LeaveRequest::pending()->count(),
];
```

**Expecting `optional()` props on first load.**

```js
// ❌ exportHistory is undefined on first render — optional props are omitted
const rows = props.exportHistory.data;   // TypeError

// ✅ Guard, and fetch on demand
const openDrawer = () => router.reload({ only: ['exportHistory'] });
// template: <ExportDrawer v-if="exportHistory" :items="exportHistory.data" />
```

**Partial reload that forgets `always()` semantics.**

```php
// ❌ CSRF-adjacent/meta props defined as regular props disappear from the
// response on partial reloads that don't list them — the client keeps a stale copy
'serverTime' => now()->toIso8601String(),

// ✅ If it must be fresh on every response, mark it always()
'serverTime' => Inertia::always(fn () => now()->toIso8601String()),
```

**Infinite scroll without resetting on filter change.**

```js
// ❌ New search results get APPENDED to the old list (merge prop!)
router.reload({ data: { search: term, page: 1 }, only: ['employees'] });

// ✅ Reset accumulated merge data first
router.reload({ data: { search: term, page: 1 }, only: ['employees'], reset: ['employees'] });
```

## Performance Considerations

- **Measure the page object.** In DevTools, filter XHR by `X-Inertia` and watch response sizes. Budget: an index screen page object should stay under ~100 KB gzipped; shared props under ~5 KB.
- **Cache what `share()` needs**: `Cache::remember("user:{$id}:permissions", 300, ...)` — permission tables are read-heavy and change rarely. Bust the cache on role changes.
- **Deferred groups load in parallel** — but each is a full Laravel request (session, middleware). Three groups = three extra requests; group widgets that always appear together.
- **`optional()` beats `defer()` for rarely-used data**: `defer` always fetches eventually; `optional` may never fetch at all.
- **Partial reloads skip unrequested closures on the server** — so a debounced filter watcher issuing `only: ['employees']` costs one query, not the whole controller's worth. But note the controller body itself still runs; keep per-prop work inside the closures, not inline above the `render()` call.
- **Beware collection resources hiding N+1s** inside closures: `withCount`, `with(...:id,name)` selects, and `whenLoaded` are still mandatory.

## Security Considerations

- **Shared props are broadcast to every page** — the widest possible exposure surface. Audit `share()` in code review like you audit API resources: no internal IDs of other tenants, no secrets, no impersonation metadata.
- **Permissions in props are a UI hint, not enforcement.** A user can edit `page.props.auth.permissions` in DevTools; only server-side policies/gates enforce anything.
- **Tenant isolation**: never derive the tenant from a client-supplied prop or header on the server. The shared `tenant` prop describes the server-resolved tenant; it must never flow back as an input.
- **Partial reload names are user-controllable.** A crafted request can set `X-Inertia-Partial-Data: exportHistory` — so `optional()` props still need the same authorization as everything else in the controller. Never use "it's not requested by my UI" as a security assumption.
- **Flash messages** can reflect user input ("Imported file <name>") — encode via `{{ }}` interpolation, never `v-html`.

## Hands-On Exercises

1. **Shared data audit (easy).** Add `auth.user`, `flash`, and a `notificationsCount` to `HandleInertiaRequests` using closures. Prove with Debugbar that a POST→302 response executes none of them.
2. **Filter with partial reload (easy).** On a `Departments/Index` page add a search input with a 300 ms debounced watcher calling `router.reload({ only: ['departments', 'filters'], data: { search } })`. Confirm in the Network tab that responses contain only those props.
3. **Deferred dashboard (medium).** Build `Dashboard.vue` with an instantly-rendered leave-approvals table and two deferred groups: `aggregates` (headcount, on-leave-today) and `feed` (latest 10 audit events) with skeleton fallbacks. Verify two parallel partial-reload requests fire after render.
4. **Infinite scroll (medium).** Convert an invoices list to `Inertia::merge()` + a `WhenVisible` sentinel that loads the next page. Add a status filter that correctly uses `reset: ['invoices']`.
5. **Payload diet (hard).** Take a deliberately fat index (full models, all columns, eager-loaded everything) of 500 employees, record the page object size, then apply: index resource, column selects, `defer` for stats, `optional` for the detail drawer. Target: >80% payload reduction; document each step's savings.

## Mini Project

**HR Analytics Dashboard** — one screen exercising every prop type.

Requirements:

- [ ] Shared props: `auth.user` (whitelisted fields), `auth.permissions` (cached 5 min), `tenant`, `flash` — all closures
- [ ] Regular props: pending leave requests table (paginated resource)
- [ ] `defer()` group `kpis`: headcount, average tenure, attrition % (simulate cost with `usleep(300000)`) + skeleton cards
- [ ] `defer()` group `charts`: monthly hires array for a bar chart, parallel to `kpis`
- [ ] `optional()`: `employeeDetail` prop fetched when a table row opens a slide-over (`only: ['employeeDetail']`, id passed via `data`)
- [ ] `merge()`: activity feed with a "Load more" button appending 20 events
- [ ] `always()`: `featureFlags` — prove via Network tab it appears in every partial reload
- [ ] Feature tests: first load omits `employeeDetail` and `kpis`; partial reload with `only=['kpis']` includes them

## Enterprise Project Example

A multi-tenant HRMS "Leave Management" screen combines every technique:

```php
class LeaveDashboardController extends Controller
{
    public function __invoke(Request $request): Response
    {
        Gate::authorize('leave.view-dashboard');

        return Inertia::render('Leave/Dashboard', [
            'filters' => $request->only('status', 'department_id'),

            'requests' => fn () => LeaveRequestResource::collection(
                LeaveRequest::query()                      // tenant global scope applied
                    ->with(['employee:id,first_name,last_name,department_id',
                            'employee.department:id,name'])
                    ->when($request->status, fn ($q, $s) => $q->where('status', $s))
                    ->when($request->department_id,
                        fn ($q, $d) => $q->whereRelation('employee', 'department_id', $d))
                    ->latest('starts_at')
                    ->paginate(20)->withQueryString()
            ),

            'balances' => Inertia::defer(fn () => LeaveBalanceService::forDepartments(
                $request->user()->managedDepartmentIds()
            ), 'aggregates'),

            'calendarConflicts' => Inertia::optional(fn () => ConflictResource::collection(
                LeaveConflictDetector::for($request->integer('inspect_id'))
            )),

            'departments' => fn () => Cache::remember(
                'tenant:'.tenant()->id.':departments',
                3600,
                fn () => Department::orderBy('name')->get(['id', 'name'])
            ),
        ]);
    }
}
```

Flow: manager lands → table paints from `requests`; `balances` streams in deferred; clicking a request loads `calendarConflicts` on demand; the department filter triggers `router.reload({ only: ['requests', 'filters'] })`. The `departments` dropdown list is tenant-cached for an hour. One route, one page, five distinct loading strategies.

## Interview Questions

1. **What are shared props and where do they come from?**
   Props merged into every page's payload by `HandleInertiaRequests::share()` (plus any `Inertia::share()` calls). Used for cross-cutting data: auth user, permissions, flash, tenant, locale.
2. **Why wrap shared props in closures?**
   The middleware runs on every web request, including redirects where props are never serialized. Closures defer execution until the response is actually built, and partial reloads can skip unrequested closures entirely.
3. **Explain a partial reload at the protocol level.**
   The client sends `X-Inertia-Partial-Component` (current page) and `X-Inertia-Partial-Data` (comma-separated prop names). The server evaluates only those props (plus `always` props) and returns them; the client shallow-merges into current page props. If the component doesn't match, a full response is returned instead.
4. **`optional()` vs `defer()` — when do you pick each?**
   Both are excluded from standard loads. `defer` is fetched automatically right after first render (data the page will definitely show, but shouldn't block paint). `optional` is fetched only by an explicit `only: [...]` reload (data behind an interaction that may never happen).
5. **What do merge props change about the client's prop handling?**
   On reload the incoming array is appended to (or deep-merged with) the existing prop instead of replacing it — enabling infinite scroll/feeds. `reset: ['prop']` clears accumulation, needed when filters or sorts change.
6. **How would you keep `share()` fast in a large app?**
   Whitelist tiny user fields; cache permissions and tenant settings with explicit invalidation; keep counts approximate or cached; move anything screen-specific out of shared props into that page's controller.
7. **Are lazy/optional props a security boundary?**
   No. The partial-data header is client-controlled, so any prop can be requested by name at any time. Authorization must be enforced in the controller/policy for every prop's data path.
8. **A dashboard controller is slow even for partial reloads that request one cheap prop. Likely cause?**
   Work is executed inline in the controller body (before/outside the prop closures), so it runs regardless of which props were requested. Move each prop's work inside its closure.

## Laravel Documentation References

- https://laravel.com/docs/12.x/eloquent-resources — resource classes and `whenLoaded`
- https://laravel.com/docs/12.x/cache — caching permissions and dropdown data
- https://laravel.com/docs/12.x/session — flash data backing shared flash props
- https://inertiajs.com/shared-data — `HandleInertiaRequests` and `usePage`
- https://inertiajs.com/partial-reloads — `only`, `except`, lazy evaluation rules
- https://inertiajs.com/deferred-props — `Inertia::defer`, groups, `<Deferred>`
- https://inertiajs.com/merging-props — merge/deep-merge, `reset`
- https://inertiajs.com/load-when-visible — `WhenVisible` component
- https://inertiajs.com/the-protocol — partial reload headers

## Additional Resources

- **Package**: `spatie/laravel-permission` — the permissions you'll share into props
- **Package**: `barryvdh/laravel-debugbar` — count queries per partial reload in dev
- **Package**: `laravel/telescope` — inspect which requests deferred groups generate
- **Article**: Inertia v2 release notes — deferred props, merge props, `WhenVisible` (official blog)
- **Video**: Laracasts "Inertia 2 in practice" — partial reloads and deferred props walkthroughs
- **Reference**: Spatie's guidelines on API resource design — apply the same discipline to prop payloads
