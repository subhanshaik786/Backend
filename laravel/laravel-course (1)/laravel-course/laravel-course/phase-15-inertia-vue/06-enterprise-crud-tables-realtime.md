# Phase 15 · Lesson 6 — The Enterprise CRUD Pattern: Tables, Bulk Actions, and Real-Time

> **Phase 15 — Inertia.js + Vue** · Estimated time: **6 hours**

## Learning Objectives

- [ ] Build a server-driven index table: search, filters, sorting, pagination as query params with debounced watchers
- [ ] Preserve table state through navigation and the back button
- [ ] Implement create/edit with a shared form component and delete with a confirmation modal
- [ ] Ship bulk actions (select-all across a filtered set) safely
- [ ] Combine merge props + `WhenVisible` for infinite scroll on large datasets
- [ ] Push real-time updates from Echo/Reverb into targeted `router.reload({ only })` calls
- [ ] Extract `useIndexQuery` and `useConfirm` composables reusable across every module
- [ ] Assemble the complete Employees module: controller, routes, and three Vue pages

## Why This Topic Exists

Every enterprise module — employees, invoices, tickets, contracts — is the same screen wearing different clothes: a filterable, sortable, paginated table; a form; a confirm-delete; maybe bulk actions and live updates. Teams that don't standardize this pattern rebuild it slightly differently in every module, and the differences become bugs: one table forgets `withQueryString`, another loses filters on back, a third runs bulk deletes without authorization.

This lesson locks in **one** canonical pattern with the server as the source of truth: the URL encodes the query state, the controller interprets it, and Vue is a thin, stateful veneer. Once the pattern (and its two composables) exists, a new module's index page is an afternoon of work, not a week.

## Theory

### 1. The Server-Driven Table

State lives in the URL. The client's job is to write query params; the server's job is to read them:

```
┌──────────────────────────────────────────────────────────────────┐
│  /employees?search=nair&department=3&sort=-hired_at&page=2       │
│      ▲                                            │              │
│      │ router.get (debounced, preserveState,      │ props        │
│      │ replace)                                   ▼              │
│  Vue: filter inputs, sort headers          Controller: query     │
│  bound to a reactive `params` object       builder + paginator   │
└──────────────────────────────────────────────────────────────────┘
Back button → previous URL → same controller logic → same table state
```

The controller (complete):

```php
// app/Http/Controllers/EmployeeController.php
namespace App\Http\Controllers;

use App\Http\Requests\StoreEmployeeRequest;
use App\Http\Requests\UpdateEmployeeRequest;
use App\Http\Resources\EmployeeIndexResource;
use App\Http\Resources\EmployeeResource;
use App\Models\Department;
use App\Models\Employee;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Gate;
use Inertia\Inertia;
use Inertia\Response;

class EmployeeController extends Controller
{
    public function index(Request $request): Response
    {
        Gate::authorize('viewAny', Employee::class);

        $filters = $request->validate([
            'search' => ['nullable', 'string', 'max:100'],
            'department' => ['nullable', 'integer', 'exists:departments,id'],
            'status' => ['nullable', 'in:active,on_leave,terminated'],
            'sort' => ['nullable', 'in:name,-name,hired_at,-hired_at,department,-department'],
        ]);

        return Inertia::render('Employees/Index', [
            'filters' => (object) $filters,
            'departments' => fn () => Department::orderBy('name')->get(['id', 'name']),
            'employees' => fn () => EmployeeIndexResource::collection(
                Employee::query()
                    ->with('department:id,name')
                    ->when($filters['search'] ?? null, fn ($q, $s) => $q->where(fn ($q) => $q
                        ->where('first_name', 'like', "%{$s}%")
                        ->orWhere('last_name', 'like', "%{$s}%")
                        ->orWhere('email', 'like', "%{$s}%")))
                    ->when($filters['department'] ?? null,
                        fn ($q, $d) => $q->where('department_id', $d))
                    ->when($filters['status'] ?? null, fn ($q, $st) => $q->where('status', $st))
                    ->tap(fn ($q) => $this->applySort($q, $filters['sort'] ?? '-hired_at'))
                    ->paginate(25)
                    ->withQueryString()
            ),
        ]);
    }

    private function applySort($query, string $sort): void
    {
        $direction = str_starts_with($sort, '-') ? 'desc' : 'asc';
        match (ltrim($sort, '-')) {
            'name' => $query->orderBy('last_name', $direction)->orderBy('first_name', $direction),
            'department' => $query->orderBy(
                Department::select('name')->whereColumn('departments.id', 'employees.department_id'),
                $direction
            ),
            default => $query->orderBy('hired_at', $direction),
        };
    }

    public function create(): Response
    {
        Gate::authorize('create', Employee::class);

        return Inertia::render('Employees/Create', [
            'departments' => Department::orderBy('name')->get(['id', 'name']),
        ]);
    }

    public function store(StoreEmployeeRequest $request): RedirectResponse
    {
        $employee = Employee::create($request->validated());

        return to_route('employees.index')
            ->with('success', "{$employee->full_name} added.");
    }

    public function edit(Employee $employee): Response
    {
        Gate::authorize('update', $employee);

        return Inertia::render('Employees/Edit', [
            'employee' => new EmployeeResource($employee->load('department')),
            'departments' => Department::orderBy('name')->get(['id', 'name']),
        ]);
    }

    public function update(UpdateEmployeeRequest $request, Employee $employee): RedirectResponse
    {
        $employee->update($request->validated());

        return to_route('employees.index')
            ->with('success', "{$employee->full_name} updated.");
    }

    public function destroy(Employee $employee): RedirectResponse
    {
        Gate::authorize('delete', $employee);
        $employee->delete();   // soft delete in HR systems

        return back()->with('success', "{$employee->full_name} removed.");
    }
}
```

```php
// routes/web.php
Route::middleware(['auth', 'verified'])->group(function () {
    Route::resource('employees', EmployeeController::class)
        ->except(['show']);
    Route::post('employees/bulk-destroy', [EmployeeBulkController::class, 'destroy'])
        ->name('employees.bulk-destroy');
});
```

### 2. The useIndexQuery Composable

All index pages share the same "params → debounced visit → URL" loop. Extract it once:

```js
// resources/js/Composables/useIndexQuery.js
import { router } from '@inertiajs/vue3';
import { reactive, watch } from 'vue';
import { debounce, pickBy } from 'lodash-es';

export function useIndexQuery(routeName, initialFilters, options = {}) {
    const params = reactive({ ...initialFilters });

    const visit = () =>
        router.get(route(routeName), pickBy(params), {
            preserveState: true,
            preserveScroll: true,
            replace: true,
            only: options.only ?? [],       // e.g. ['employees', 'filters']
        });

    watch(params, debounce(visit, options.debounceMs ?? 300), { deep: true });

    const sort = (column) => {
        params.sort = params.sort === column ? `-${column}` : column;
    };

    const reset = () => {
        Object.keys(params).forEach((key) => (params[key] = null));
    };

    return { params, sort, reset, visit };
}
```

### 3. The useConfirm Composable and Modal

Promise-based confirmation — call sites read like a sentence:

```js
// resources/js/Composables/useConfirm.js
import { reactive } from 'vue';

const state = reactive({ open: false, title: '', body: '', resolve: null });

export function useConfirm() {
    const confirm = (title, body) =>
        new Promise((resolve) => Object.assign(state, { open: true, title, body, resolve }));

    const respond = (answer) => {
        state.open = false;
        state.resolve?.(answer);
        state.resolve = null;
    };

    return { state, confirm, respond };
}
```

```vue
<!-- resources/js/Components/ConfirmDialog.vue — mounted once in AdminLayout -->
<script setup>
import { useConfirm } from '@/Composables/useConfirm';
const { state, respond } = useConfirm();
</script>

<template>
    <Teleport to="body">
        <div v-if="state.open" class="fixed inset-0 z-50 grid place-items-center bg-black/40"
            @keydown.esc="respond(false)">
            <div class="w-full max-w-md rounded-lg bg-white p-6 shadow-xl" role="alertdialog">
                <h2 class="text-lg font-semibold">{{ state.title }}</h2>
                <p class="mt-2 text-gray-600">{{ state.body }}</p>
                <div class="mt-6 flex justify-end gap-3">
                    <button class="btn-secondary" @click="respond(false)">Cancel</button>
                    <button class="btn-danger" @click="respond(true)">Confirm</button>
                </div>
            </div>
        </div>
    </Teleport>
</template>
```

### 4. Bulk Actions Done Safely

Two selection modes: explicit ids, or "all rows matching the current filter" (ids alone break at 10k rows):

```php
// app/Http/Controllers/EmployeeBulkController.php
class EmployeeBulkController extends Controller
{
    public function destroy(Request $request): RedirectResponse
    {
        $validated = $request->validate([
            'mode' => ['required', 'in:ids,filtered'],
            'ids' => ['required_if:mode,ids', 'array', 'max:500'],
            'ids.*' => ['integer'],
            'filters' => ['required_if:mode,filtered', 'array'],
        ]);

        $query = Employee::query()
            ->when($validated['mode'] === 'ids',
                fn ($q) => $q->whereIn('id', $validated['ids']),
                fn ($q) => $q->filter($validated['filters']));   // same scope as index

        // Authorize EVERY affected row, not just the request
        $employees = $query->get();
        $employees->each(fn ($e) => Gate::authorize('delete', $e));

        DB::transaction(fn () => $employees->each->delete());   // fire model events

        return back()->with('success', $employees->count().' employees removed.');
    }
}
```

```js
// Client: track selection; "select all" beyond the page switches to filtered mode
const selected = ref([]);
const allFilteredSelected = ref(false);

const bulkDelete = async () => {
    const count = allFilteredSelected.value ? props.employees.meta.total : selected.value.length;
    if (!(await confirm('Delete employees', `Remove ${count} employees? This can be undone by HR.`))) return;

    router.post(route('employees.bulk-destroy'),
        allFilteredSelected.value
            ? { mode: 'filtered', filters: pickBy(params) }
            : { mode: 'ids', ids: selected.value },
        { preserveScroll: true, onSuccess: () => { selected.value = []; allFilteredSelected.value = false; } });
};
```

### 5. Infinite Scroll: merge props + WhenVisible

For feeds and very long lists, replace numbered pagination:

```php
'employees' => Inertia::merge(fn () => EmployeeIndexResource::collection(
        $query->paginate(40, page: $request->integer('page', 1))->items()
    )),
'page' => $request->integer('page', 1),
'hasMore' => fn () => $query->count() > $request->integer('page', 1) * 40,
```

```vue
<WhenVisible v-if="hasMore" :params="{
        data: { page: page + 1 },
        only: ['employees', 'page', 'hasMore'],
        preserveUrl: true,
    }" always>
    <template #fallback><SpinnerRow /></template>
</WhenVisible>
```

`always` keeps the observer re-triggering as long as new pages report `hasMore`. On any filter change, include `reset: ['employees']` so the accumulated list clears.

### 6. Real-Time: Echo/Reverb → Targeted Reloads

Broadcast domain events; let clients refetch **through the same controller** (no divergent client state math):

```php
// app/Events/EmployeeUpdated.php
class EmployeeUpdated implements ShouldBroadcast
{
    public function __construct(public Employee $employee) {}

    public function broadcastOn(): array
    {
        return [new PrivateChannel('tenants.'.$this->employee->tenant_id.'.employees')];
    }

    public function broadcastWith(): array
    {
        return ['id' => $this->employee->id];   // minimal payload; data comes via reload
    }
}
```

```js
// resources/js/Composables/useLiveIndex.js
import { router, usePage } from '@inertiajs/vue3';
import { onMounted, onUnmounted } from 'vue';
import { throttle } from 'lodash-es';

export function useLiveIndex(channelSuffix, propsToReload) {
    const page = usePage();
    const channel = `tenants.${page.props.tenant.id}.${channelSuffix}`;

    const refresh = throttle(
        () => router.reload({ only: propsToReload, preserveScroll: true, preserveState: true }),
        2000,   // storms of events → at most one reload per 2s
    );

    onMounted(() => window.Echo.private(channel).listen('.EmployeeUpdated', refresh));
    onUnmounted(() => window.Echo.leave(channel));
}
```

```
Reverb flow:
HR saves employee ──► EmployeeUpdated broadcast ──► Reverb ──► all viewing tabs
Each tab: router.reload({ only: ['employees'] }) ──► controller re-runs the
CURRENT URL's filters ──► every viewer sees the change within their own view
```

**Optimistic UI note.** Inertia's flow is pessimistic (server confirms, then UI updates) — correct by default. Reserve optimism for trivial, reversible toggles: flip local state immediately, submit, and roll back in `onError`. Never optimistic-update money, approvals, or anything with server-side side effects.

### 7. The Three Vue Pages

```vue
<!-- resources/js/Pages/Employees/Index.vue -->
<script setup>
import { ref } from 'vue';
import { Head, Link, router } from '@inertiajs/vue3';
import AdminLayout from '@/Layouts/AdminLayout.vue';
import Pagination from '@/Components/Pagination.vue';
import SortHeader from '@/Components/SortHeader.vue';
import { useIndexQuery } from '@/Composables/useIndexQuery';
import { useConfirm } from '@/Composables/useConfirm';
import { useLiveIndex } from '@/Composables/useLiveIndex';

defineOptions({ layout: AdminLayout });

const props = defineProps({
    employees: Object,      // paginator
    departments: Array,
    filters: Object,
});

const { params, sort } = useIndexQuery('employees.index', {
    search: props.filters.search ?? '',
    department: props.filters.department ?? null,
    status: props.filters.status ?? null,
    sort: props.filters.sort ?? '-hired_at',
}, { only: ['employees', 'filters'] });

const { confirm } = useConfirm();
useLiveIndex('employees', ['employees']);

const selected = ref([]);

const destroy = async (employee) => {
    if (!(await confirm('Remove employee', `Remove ${employee.full_name}? HR can restore later.`))) return;
    router.delete(route('employees.destroy', employee.id), { preserveScroll: true });
};
</script>

<template>
    <Head title="Employees" />

    <div class="flex items-center justify-between">
        <h1 class="text-2xl font-semibold">Employees</h1>
        <Link v-if="$page.props.auth.can.employees.create"
            :href="route('employees.create')" class="btn-primary">New employee</Link>
    </div>

    <div class="mt-4 flex flex-wrap gap-3">
        <input v-model="params.search" type="search" placeholder="Search name or email…"
            class="w-64 rounded border-gray-300" />
        <select v-model="params.department" class="rounded border-gray-300">
            <option :value="null">All departments</option>
            <option v-for="d in departments" :key="d.id" :value="d.id">{{ d.name }}</option>
        </select>
        <select v-model="params.status" class="rounded border-gray-300">
            <option :value="null">Any status</option>
            <option value="active">Active</option>
            <option value="on_leave">On leave</option>
            <option value="terminated">Terminated</option>
        </select>
    </div>

    <table class="mt-4 w-full text-left">
        <thead>
            <tr class="border-b text-sm text-gray-500">
                <th class="w-8"><input type="checkbox" /></th>
                <SortHeader label="Name" column="name" :current="params.sort" @sort="sort" />
                <SortHeader label="Department" column="department" :current="params.sort" @sort="sort" />
                <SortHeader label="Hired" column="hired_at" :current="params.sort" @sort="sort" />
                <th />
            </tr>
        </thead>
        <tbody>
            <tr v-for="employee in employees.data" :key="employee.id" class="border-b hover:bg-gray-50">
                <td><input v-model="selected" type="checkbox" :value="employee.id" /></td>
                <td>
                    <p class="font-medium">{{ employee.full_name }}</p>
                    <p class="text-sm text-gray-500">{{ employee.email }}</p>
                </td>
                <td>{{ employee.department?.name ?? '—' }}</td>
                <td>{{ employee.hired_at }}</td>
                <td class="space-x-2 text-right">
                    <Link v-if="employee.can.update" :href="route('employees.edit', employee.id)">Edit</Link>
                    <button v-if="employee.can.delete" class="text-red-600" @click="destroy(employee)">
                        Delete
                    </button>
                </td>
            </tr>
            <tr v-if="!employees.data.length">
                <td colspan="5" class="py-12 text-center text-gray-500">
                    No employees match these filters.
                </td>
            </tr>
        </tbody>
    </table>

    <Pagination class="mt-4" :links="employees.links" />
</template>
```

```vue
<!-- resources/js/Pages/Employees/Create.vue -->
<script setup>
import { Head } from '@inertiajs/vue3';
import AdminLayout from '@/Layouts/AdminLayout.vue';
import EmployeeForm from '@/Components/Employees/EmployeeForm.vue';

defineOptions({ layout: AdminLayout });
defineProps({ departments: Array });
</script>

<template>
    <Head title="New Employee" />
    <h1 class="text-2xl font-semibold">New employee</h1>
    <EmployeeForm class="mt-6" :departments="departments" />
</template>
```

```vue
<!-- resources/js/Pages/Employees/Edit.vue -->
<script setup>
import { Head } from '@inertiajs/vue3';
import AdminLayout from '@/Layouts/AdminLayout.vue';
import EmployeeForm from '@/Components/Employees/EmployeeForm.vue';

defineOptions({ layout: AdminLayout });
const props = defineProps({ employee: Object, departments: Array });
</script>

<template>
    <Head :title="'Edit — ' + employee.full_name" />
    <h1 class="text-2xl font-semibold">Edit {{ employee.full_name }}</h1>
    <EmployeeForm class="mt-6" :employee="employee" :departments="departments" />
</template>
```

(`EmployeeForm` is the create/edit component built in Lesson 3; `SortHeader` emits `sort(column)` and renders ▲/▼ from `current`.)

## Real-World Use Cases

- **HRMS**: this exact module — plus the same pattern cloned for `LeaveRequest` (filters: status/type/date-range) and `Department` in a fraction of the time.
- **ERP**: invoices index where finance staff live all day — server-driven filters mirror saved accounting views; bulk action marks filtered sets as "sent for dunning".
- **CRM**: leads table with live updates — two reps working the same queue see claims appear via Reverb within seconds, preventing double-calling a lead.
- **SaaS admin**: tenant management screen for support staff: search by domain, filter by plan, bulk-suspend trial abusers — every guardrail in this lesson applies.

## Best Practices

| Practice | Why |
| --- | --- |
| URL is the single source of table state | Shareable links, working back button, server-verifiable input |
| Validate filter/sort params with an allowlist | `sort` feeding `orderBy` must never be free-form |
| `withQueryString()` on every paginator | Page 2 keeps the filters; forgetting this is the classic bug |
| Debounce text inputs (300 ms), not selects | Selects should feel instant; text shouldn't spam the server |
| `only: ['employees', 'filters']` on table visits | Dropdown data and stats don't recompute per keystroke |
| Authorize each row in bulk actions | A request body of ids is user input, not a trusted selection |
| Throttle event-driven reloads (≥2 s) | An import broadcasting 5k events must not trigger 5k reloads |
| Broadcast ids, reload data via controller | One data path; policies and resource shaping always apply |
| Empty states and skeletons in every table | Blank tables read as bugs to end users |
| Clone modules from this pattern; don't fork it | Consistency is the enterprise feature |

## Common Mistakes

**Unvalidated sort parameter.**

```php
// ❌ SQL injection via ?sort=; also breaks on unknown columns
$query->orderByRaw($request->input('sort'));

// ✅ Allowlist and parse direction explicitly (see applySort in §1)
'sort' => ['nullable', 'in:name,-name,hired_at,-hired_at'],
```

**Client-side filtering of a paginated set.**

```js
// ❌ Filters only the 25 rows already on screen; users think search is broken
const filtered = computed(() =>
    props.employees.data.filter((e) => e.full_name.includes(search.value)));

// ✅ The server owns filtering — send the query param
const { params } = useIndexQuery('employees.index', { search: '' });
```

**Bulk action trusting the ids blindly.**

```php
// ❌ Any authenticated user can delete arbitrary ids across departments/tenants
Employee::whereIn('id', $request->ids)->delete();

// ✅ Tenant scope + per-row policy + transaction (see §4)
```

**Realtime handler patching props by hand.**

```js
// ❌ Mutating page props locally: bypasses filters/policies, breaks pagination math
Echo.private(channel).listen('.EmployeeUpdated', (e) => {
    const row = props.employees.data.find((r) => r.id === e.id);
    Object.assign(row, e.changes);
});

// ✅ Refetch through the controller with the current URL's filters
Echo.private(channel).listen('.EmployeeUpdated', () =>
    router.reload({ only: ['employees'], preserveScroll: true, preserveState: true }));
```

## Performance Considerations

- **Index queries need indexes**: composite on `(tenant_id, status)`, `(tenant_id, department_id)`, and `(last_name, first_name)` for the sort. `LIKE '%term%'` cannot use them — move heavy search to FULLTEXT or Laravel Scout/Meilisearch past ~100k rows.
- **`paginate()` runs a COUNT on every visit** — on huge tables consider `simplePaginate` (no total) or cursor pagination for infinite scroll.
- **Partial reloads keep filter typing cheap**: only the `employees` closure re-executes; the departments dropdown doesn't.
- **Throttle + `only` makes realtime affordable**: a 2 s throttled targeted reload costs one indexed query per burst, regardless of event volume.
- **Bulk operations**: `each->delete()` fires model events per row (intended, for audit trails) — but beyond ~10k rows queue a job and notify on completion instead.
- **Payload discipline from Lesson 2 applies**: index resource with 6–8 fields; 25 rows should serialize in single-digit kilobytes.

## Security Considerations

- **Every action re-authorizes**: `viewAny` on index, `create`/`update` via Form Requests, `delete` per row — including every row of a bulk request. UI-level `can` booleans are hints only.
- **Filter params are attack surface**: validate with allowlists; the `search` term goes through parameter binding (never raw SQL); escape `%`/`_` wildcards if LIKE abuse matters.
- **Broadcast channels must be authorized** in `routes/channels.php`: verify the user's `tenant_id` matches the channel and the user can `viewAny` — otherwise any user can subscribe to any tenant's event stream.
- **Broadcast payloads are visible to all channel subscribers** — send ids, not attribute diffs containing salaries.
- **Bulk "filtered" mode re-runs the same scoped, validated filter query server-side** — never accept a raw where-clause from the client.
- **Soft deletes for HR data**: labor law and audit requirements usually forbid hard deletes; pair with a restore flow gated to `hr_admin`.

## Hands-On Exercises

1. **Table foundation (easy).** Build the Employees index with search + department filter + pagination using `useIndexQuery`. Verify: URL updates, back button restores state, page 2 keeps filters.
2. **Sorting (easy).** Implement `SortHeader` and the `applySort` allowlist, including the department-name subquery sort. Add a feature test asserting `?sort=-name` orders correctly and `?sort=evil` is rejected (422).
3. **Delete + bulk (medium).** Wire `useConfirm` into single delete, then implement both bulk modes (ids / filtered) with per-row authorization tests: a manager bulk-deleting a set containing another department's employee gets 403 and nothing is deleted.
4. **Infinite activity feed (medium).** Add an `activity` prop (merge + `WhenVisible`) under the table showing recent employee changes; filter changes reset it via `reset: ['activity']`.
5. **Live updates (hard).** Install Reverb, broadcast `EmployeeUpdated` on save, authorize the tenant channel, and use `useLiveIndex` with a 2 s throttle. Test with two browsers: edits in one appear in the other, respecting each browser's own filters.

## Mini Project

**Departments Module Clone**

Prove the pattern is reusable — build the entire Departments module in one sitting:

- [ ] `DepartmentController` (index/create/store/edit/update/destroy) with validated filters (`search`, `sort` by name/employee count) and `withQueryString`
- [ ] `DepartmentIndexResource` with `employees_count` and row-level `can`
- [ ] Index page using `useIndexQuery` + `useConfirm` unchanged (nothing modified beyond names)
- [ ] Guard: departments with employees cannot be deleted (domain rule → flash error)
- [ ] `DepartmentForm` shared by Create/Edit
- [ ] Feature tests: filters, sort allowlist rejection, delete guard, policy 403s
- [ ] Timebox note in README: how long did the clone take vs the original module?

## Enterprise Project Example

The full Employees module file map — the deliverable of this phase:

```
app/
├── Events/EmployeeUpdated.php               # ShouldBroadcast, tenant channel
├── Http/
│   ├── Controllers/
│   │   ├── EmployeeController.php           # §1 — index/create/store/edit/update/destroy
│   │   └── EmployeeBulkController.php       # §4 — bulk destroy, dual mode
│   ├── Requests/
│   │   ├── StoreEmployeeRequest.php         # rules + policy authorize()
│   │   └── UpdateEmployeeRequest.php        # unique email ignoring self
│   └── Resources/
│       ├── EmployeeIndexResource.php        # lean row + can{}
│       └── EmployeeResource.php             # full record for edit
├── Models/Employee.php                      # SoftDeletes, tenant scope, filter scope
└── Policies/EmployeePolicy.php              # viewAny/create/update/delete/viewSalary

resources/js/
├── Composables/
│   ├── useIndexQuery.js                     # §2
│   ├── useConfirm.js                        # §3
│   └── useLiveIndex.js                      # §6
├── Components/
│   ├── ConfirmDialog.vue                    # mounted once in AdminLayout
│   ├── Pagination.vue
│   ├── SortHeader.vue
│   └── Employees/EmployeeForm.vue           # Lesson 3
└── Pages/Employees/
    ├── Index.vue                            # §7
    ├── Create.vue
    └── Edit.vue

routes/web.php                               # resource + bulk route
routes/channels.php                          # tenant channel authorization
```

Every subsequent module (LeaveRequests, Invoices, Assets) copies this map with new nouns. That uniformity — not any single screen — is what makes the codebase maintainable at 40 modules.

## Interview Questions

1. **Why keep table state in the URL instead of component state or a store?**
   URLs are shareable and bookmarkable, the back button works via history, state survives reloads, and the server can validate every parameter. Component/store state gives none of that and desyncs from what the server rendered.
2. **How do you prevent a filter watcher from flooding the server?**
   Debounce text-driven visits (~300 ms), use `only` to limit recomputation to the table props, and `replace: true` so history doesn't accumulate per keystroke.
3. **Design a safe "select all 3,000 matching rows" bulk action.**
   Two modes: explicit ids for page-level selection, or a `filtered` mode sending the current filter params. The server re-runs the same validated, tenant-scoped filter query, authorizes each affected row via policy, and mutates in a transaction (or queues a job beyond a size threshold).
4. **Why reload through the controller on broadcast events instead of patching props from the event payload?**
   The controller reapplies the viewer's own filters, pagination, policies, and resource shaping — client-side patching bypasses all four and corrupts pagination math. Broadcasting just ids also keeps payloads small and non-sensitive.
5. **When is optimistic UI appropriate in an Inertia app?**
   Only for trivial, reversible, low-stakes toggles (pin, read-flag): flip local state, submit, roll back in `onError`. Money, approvals, and anything with side effects stays pessimistic — Inertia's redirect flow makes that the default.
6. **How does infinite scroll work with merge props, and what is the filter-change pitfall?**
   The list prop is `Inertia::merge()`; a `WhenVisible` sentinel requests the next page with `only`, and rows append client-side. On filter/sort change you must pass `reset: ['list']` or new results append onto stale ones.
7. **Where are the N+1 risks in an index screen and how do you eliminate them?**
   Relations rendered per row, per-row policy calls, and counts. Fix with column-limited `with()`, `withCount`, policies that only read in-memory attributes, and Debugbar/Telescope verification per visit.
8. **Sketch the request lifecycle of typing "nair" into the search box.**
   Keystrokes mutate `params.search`; the debounced watcher fires once, 300 ms after the last one: `router.get('/employees?search=nair', ..., { preserveState, preserveScroll, replace, only: ['employees', 'filters'] })`. The server validates the param, executes only the `employees` closure, returns a partial page object; the client merges the rows and updates the URL without a new history entry.

## Laravel Documentation References

- https://laravel.com/docs/12.x/pagination — paginator, `withQueryString`, cursor pagination
- https://laravel.com/docs/12.x/queries — conditional clauses (`when`), subquery ordering
- https://laravel.com/docs/12.x/authorization — policies for row and bulk authorization
- https://laravel.com/docs/12.x/broadcasting — events, `ShouldBroadcast`, channel authorization
- https://laravel.com/docs/12.x/reverb — the WebSocket server
- https://laravel.com/docs/12.x/eloquent — soft deletes, scopes
- https://inertiajs.com/partial-reloads — `only` on table visits
- https://inertiajs.com/merging-props — infinite scroll mechanics
- https://inertiajs.com/load-when-visible — `WhenVisible` params and `always`
- https://inertiajs.com/polling — `usePoll` as a fallback when WebSockets aren't available

## Additional Resources

- **Package**: `laravel/reverb` + `laravel-echo` + `pusher-js` — the realtime stack used here
- **Package**: `spatie/laravel-query-builder` — declarative filter/sort allowlists if you outgrow hand-rolled `when()` chains
- **Package**: `laravel/scout` + Meilisearch — search when `LIKE` stops scaling
- **Package**: `inertiaui/table` (community) — pre-built Inertia table components to compare against your hand-rolled pattern
- **Article**: Laravel docs on cursor pagination — relevant past ~1M rows
- **Video**: Laracasts — "Learn Inertia" CRUD chapters and the Reverb series
- **Reference**: Lessons 2–5 of this phase — every technique here composes from them
