# Phase 15 · Lesson 4 — Navigation, Links, Layouts, and Client State

> **Phase 15 — Inertia.js + Vue** · Estimated time: **4.5 hours**

## Learning Objectives

- [ ] Use `<Link>` with `href`, `method`, `as`, `data`, and `headers` correctly
- [ ] Trigger programmatic visits with `router.visit/get/post/reload` and their options
- [ ] Build active-link detection for sidebars and tabs
- [ ] Apply `preserveScroll` / `preserveState` deliberately, and define scroll regions
- [ ] Persist local state across history navigation with `useRemember`
- [ ] Implement persistent layouts (including nested Admin → Settings layouts) and explain why default slot-wrapping loses state
- [ ] Manage titles/meta with `<Head>`, customize the progress bar, and prefetch links (Inertia v2)

## Why This Topic Exists

Enterprise users live inside your app for eight hours a day. They middle-click links, hammer the back button, expect the sidebar not to flicker, and expect the filters they set on the invoices list to still be there when they come back from an invoice. In a Blade app you get some of this for free (real page loads); in a naive SPA you lose all of it unless you hand-roll router guards, keep-alive caches, and scroll restoration.

Inertia gives you browser-grade navigation semantics over XHR — but only if you use its primitives correctly. The two most misunderstood are **persistent layouts** (without them, every navigation unmounts your sidebar and scroll position) and **remember state** (without it, the back button returns users to a reset filter form). This lesson is about making an Inertia app feel like a desktop application.

## Theory

### 1. The Link Component

`<Link>` renders an anchor that intercepts clicks and performs an Inertia visit (new tab / middle-click / ctrl-click still work natively because it is a real `<a>`).

```vue
<script setup>
import { Link } from '@inertiajs/vue3';
</script>

<template>
    <!-- Standard navigation -->
    <Link :href="route('employees.index')">Employees</Link>

    <!-- With query data: renders href="/employees?department=eng" -->
    <Link :href="route('employees.index')" :data="{ department: 'eng' }">Engineering</Link>

    <!-- Non-GET action: logout as a POST -->
    <Link :href="route('logout')" method="post" as="button" class="text-red-600">
        Sign out
    </Link>

    <!-- Custom headers (rare; e.g. feature tracing) -->
    <Link :href="route('reports.index')" :headers="{ 'X-Feature': 'reports-v2' }">Reports</Link>

    <!-- Preserve scroll for in-page actions like pagination -->
    <Link :href="employees.next_page_url" preserve-scroll>Next page</Link>
</template>
```

Rules that matter in production:

| Attribute | Rule |
| --- | --- |
| `method="post/put/delete"` | **Always** pair with `as="button"` — a GET-looking `<a>` that deletes on click breaks middle-click/prefetch and is announced wrongly to screen readers |
| `data` | For GET becomes the query string; for other methods becomes the body |
| `replace` | Replaces the current history entry — use for redirect-like UX (e.g. tab defaults) |
| `preserve-scroll` / `preserve-state` | Same semantics as router options below |

### 2. Programmatic Visits

```js
import { router } from '@inertiajs/vue3';

// The general form
router.visit(url, {
    method: 'get',
    data: {},
    replace: false,
    preserveState: false,
    preserveScroll: false,
    only: [],
    except: [],
    headers: {},
    onBefore: (visit) => {},     // return false to cancel
    onStart: () => {},
    onSuccess: (page) => {},
    onError: (errors) => {},
    onFinish: () => {},
});

// Shorthands
router.get(route('employees.index'), { search: 'nair' }, { preserveState: true });
router.post(route('employees.store'), payload);
router.delete(route('employees.destroy', id), { onBefore: () => confirm('Delete?') });
router.reload({ only: ['employees'] });   // same URL, partial
```

When to use which:

```
User clicks something that looks like a link/button → <Link>
Navigation caused by logic (watcher, timer, socket event, wizard step) → router.*
Same-page data refresh → router.reload({ only })
```

### 3. Active Link Patterns

The current URL lives in `page.url` (path + query). Centralize matching in a small component:

```vue
<!-- resources/js/Components/NavLink.vue -->
<script setup>
import { Link, usePage } from '@inertiajs/vue3';
import { computed } from 'vue';

const props = defineProps({
    href: { type: String, required: true },
    match: { type: String, default: 'prefix' },   // 'exact' | 'prefix'
});

const page = usePage();

const isActive = computed(() => {
    const current = page.url.split('?')[0];
    const target = new URL(props.href, window.location.origin).pathname;
    return props.match === 'exact' ? current === target : current.startsWith(target);
});
</script>

<template>
    <Link :href="href"
        :class="isActive
            ? 'bg-indigo-50 font-medium text-indigo-700'
            : 'text-gray-600 hover:bg-gray-50'"
        :aria-current="isActive ? 'page' : undefined">
        <slot />
    </Link>
</template>
```

Prefix matching keeps "Employees" highlighted on `/employees/42/edit`; exact matching is for tab bars. `aria-current` makes the state accessible.

### 4. preserveScroll, preserveState, and Scroll Regions

Defaults: every visit resets scroll to top and remounts the page component (fresh state). Override per visit:

```js
// Filter change: keep component state (inputs, open rows), keep scroll
router.get(route('invoices.index'), { status: 'overdue' },
    { preserveState: true, preserveScroll: true, replace: true });
```

`replace: true` on filter changes prevents 15 history entries for one filtering session.

For layouts with their own scrollable panes (fixed sidebar + scrolling content), mark scroll regions so Inertia saves/restores **their** scroll positions on back/forward:

```html
<div class="flex h-screen">
    <aside class="w-64 overflow-y-auto" scroll-region><!-- nav --></aside>
    <main class="flex-1 overflow-y-auto" scroll-region><!-- page --></main>
</div>
```

### 5. Remember: State That Survives the Back Button

History navigation restores props, but plain `ref()` state dies with the component. `useRemember` snapshots state into the history entry:

```vue
<script setup>
import { useRemember } from '@inertiajs/vue3';

// Key it uniquely per page to avoid collisions across components
const filters = useRemember(
    { search: '', status: 'all', departmentId: null },
    'employees-index-filters',
);
</script>
```

Flow:

```
/employees (filters set: status=overdue) ──click row──► /employees/42
                                                        │ back button
◄───────────────────────────────────────────────────────┘
history state restored → useRemember rehydrates { status: 'overdue' }
props restored from history → table shows the overdue page instantly
```

`useForm` has remember built in (keyed automatically); pass a key as the first argument — `useForm('edit-employee-42', data)` — when several forms of the same shape can exist in history.

### 6. Persistent Layouts

The naive approach — wrapping every page's template in `<AdminLayout>` — **destroys and recreates the layout on every navigation**: the sidebar re-mounts, its scroll position resets, any layout-held state (collapsed sections, notification popovers, playing audio) dies.

Persistent layouts attach the layout to the page **outside** the swap:

```vue
<!-- resources/js/Pages/Employees/Index.vue -->
<script setup>
import AdminLayout from '@/Layouts/AdminLayout.vue';

defineOptions({ layout: AdminLayout });

defineProps({ employees: Object });
</script>

<template>
    <!-- page content only; no layout wrapper here -->
</template>
```

```
Default (slot-wrapped)                 Persistent (defineOptions)
──────────────────────                 ──────────────────────────
navigate: unmount Page+Layout          navigate: unmount Page only
          mount  Page+Layout                     Layout instance survives
sidebar scroll: LOST                   sidebar scroll: KEPT
layout state:   LOST                   layout state:   KEPT
```

Nested layouts (Admin shell → Settings sub-nav) compose as an array, outermost first:

```vue
<script setup>
import AdminLayout from '@/Layouts/AdminLayout.vue';
import SettingsLayout from '@/Layouts/SettingsLayout.vue';

defineOptions({ layout: [AdminLayout, SettingsLayout] });
</script>
```

A default layout for every page can be assigned centrally in `createInertiaApp`'s `resolve`:

```js
resolve: (name) => {
    const page = resolvePageComponent(`./Pages/${name}.vue`, import.meta.glob('./Pages/**/*.vue'));
    page.then((module) => {
        module.default.layout ??= name.startsWith('Auth/') ? GuestLayout : AdminLayout;
    });
    return page;
},
```

### 7. Head, Title, and Meta

```vue
<script setup>
import { Head } from '@inertiajs/vue3';
defineProps({ employee: Object });
</script>

<template>
    <Head>
        <title>{{ employee.full_name }}</title>   <!-- runs through createInertiaApp's title() -->
        <meta name="description" :content="'Profile for ' + employee.full_name" head-key="description" />
    </Head>
</template>
```

`head-key` deduplicates tags when both a layout and a page define the same meta — the page's wins. The `title: (t) => ...` callback in `createInertiaApp` appends the app suffix in one place.

### 8. Progress Indicator and Prefetching (Inertia v2)

```js
createInertiaApp({
    progress: {
        delay: 250,        // don't flash the bar for sub-250ms visits
        color: '#4f46e5',
        includeCSS: true,
        showSpinner: false,
    },
    // ...
});
```

Prefetching removes the last perceived latency — the page object is fetched before the click:

```vue
<!-- Fetch on hover (default trigger), cache 30s -->
<Link :href="route('employees.index')" prefetch cache-for="30s">Employees</Link>

<!-- Fetch on mount for the 2-3 links everyone clicks next -->
<Link :href="route('dashboard')" prefetch="mount">Dashboard</Link>

<!-- Hover + click for expensive pages: hover warms it, click uses it -->
<Link :href="route('reports.annual')" :prefetch="['hover', 'click']" cache-for="1m">Annual report</Link>
```

Prefetch caches are invalidated automatically on any non-GET request (a mutation may have changed the data). Use sparingly on data-heavy admin screens: every prefetch is a real controller execution on your server.

## Real-World Use Cases

- **HRMS**: sidebar with 12 modules as a persistent `AdminLayout` — module switch never re-renders navigation; leave-approvals badge count lives in layout state and survives navigation.
- **ERP**: invoices list with 6 filters using `preserveState + replace` on filter changes and `useRemember`, so drilling into an invoice and returning keeps filters, page, and scroll.
- **CRM**: pipeline board → contact page → back: `scroll-region` on the board's horizontal lane container restores the exact lane scroll offset.
- **SaaS settings area**: `AdminLayout → SettingsLayout` nested layouts give a stable secondary nav (Profile / Billing / Team / API keys) with `exact` active matching per tab.
- **Kiosk/attendance screens**: `router.visit` in a `setInterval` with `preserveState` refreshes a check-in dashboard without disturbing the operator's selection.

## Best Practices

| Practice | Why |
| --- | --- |
| Persistent layouts via `defineOptions` on every page | Sidebar/topbar state and scroll survive navigation |
| Central `NavLink` component with `aria-current` | One place for active logic and accessibility |
| `as="button"` on every non-GET `<Link>` | Correct semantics; prevents prefetch/middle-click disasters |
| `replace: true` for filter/sort visits | Back button steps between pages, not between keystrokes |
| Key `useRemember` per screen (`invoices-index-filters`) | Avoids state bleeding between components |
| Store filters in the URL (query params) first, `useRemember` second | Shareable/bookmarkable links; remember covers non-URL state |
| Reserve `prefetch` for cheap, high-traffic pages | Each prefetch executes the controller for real |
| Set `progress.delay` ≥ 250 ms | No bar flicker on fast partial reloads |
| One `<Head>` per page + `head-key` for overridable meta | Deterministic titles across layout/page |

## Common Mistakes

**Delete link without button semantics.**

```vue
<!-- ❌ A crawler-visible, middle-clickable anchor that deletes on GET-looking click -->
<Link :href="route('employees.destroy', id)" method="delete">Delete</Link>

<!-- ✅ Button element, confirmation, scroll preserved -->
<Link :href="route('employees.destroy', id)" method="delete" as="button"
    preserve-scroll @click.capture="(e) => confirm('Delete this employee?') || e.stopPropagation()">
    Delete
</Link>
```

(For real apps use a confirmation modal — Lesson 6 — rather than `confirm()`.)

**Wrapping pages in layouts via template slots.**

```vue
<!-- ❌ Layout remounts every navigation; sidebar flickers, its state resets -->
<template>
    <AdminLayout>
        <h1>Employees</h1>
    </AdminLayout>
</template>

<!-- ✅ Persistent layout -->
<script setup>
defineOptions({ layout: AdminLayout });
</script>
<template>
    <h1>Employees</h1>
</template>
```

**Using `window.location` or `<a>` for internal navigation.**

```js
// ❌ Full page reload: Vue reboots, layout state gone, 10x slower
window.location.href = '/employees';

// ✅
router.visit(route('employees.index'));
```

**`preserveState: true` on navigation to a different page's URL with the same component.**

```js
// ❌ Employees/Show for id 42 → id 43 with preserveState keeps id-42 local state
// (open accordions, tab selection) on top of id-43 props — subtle data mixups
router.get(route('employees.show', nextId), {}, { preserveState: true });

// ✅ Let the component remount between records
router.get(route('employees.show', nextId));
```

## Performance Considerations

- **Persistent layouts are a performance feature**: the heaviest DOM (nav trees, command palettes) renders once per session, not per navigation.
- **Prefetch trades server CPU for perceived latency.** `cache-for` bounds staleness; start with hover-prefetch on the 3 most-clicked nav items and measure controller load before widening.
- **`replace` + `preserveState` on filters** avoids both history bloat and component re-mount cost on every keystroke-driven visit.
- **Scroll restoration is O(1)** but only for elements marked `scroll-region`; without it, long tables force users to re-scroll — a UX cost that reads as "slow app" in feedback.
- **`useRemember` serializes into history state** — keep remembered objects small (filter primitives, not row arrays); browsers cap history state size (~640 KB in Chromium, less elsewhere).
- **Progress bar `delay`** prevents paint work for fast visits; pair with deferred props so the bar reflects only the blocking part of the load.

## Security Considerations

- **Non-GET links rely on CSRF protection** — they submit via XHR with the `X-XSRF-TOKEN` header. Never route state-changing actions through GET links to "simplify" things; that reintroduces CSRF-via-link and crawler-triggered mutations.
- **Prefetched pages execute controllers with the user's session** — authorization runs normally, but audit logs will show "views" the user never consciously opened. Exclude sensitive screens (payroll, audit exports) from prefetching if view-logging matters for compliance.
- **`useRemember` data persists in browser history state** — it survives logout in the back-forward cache. Don't remember sensitive values (SSNs typed into a search field); clear remembered state on logout by using `router.flushAll()` (v2) or a full-page redirect on logout (Breeze's default).
- **Active-link matching must not become an authorization signal** — menus should be filtered by shared permission props (Lesson 5), not merely styled inactive.
- **Validate `Link` `data` server-side like any input** — query params from links are user input; never trust `?department=` into a raw query.

## Hands-On Exercises

1. **Link semantics (easy).** Build a sidebar with `NavLink` (prefix matching) and a tab bar (exact matching). Verify middle-click opens new tabs and `aria-current` appears on the active item.
2. **Logout done right (easy).** Implement logout as `<Link method="post" as="button">`. Inspect the request: confirm the CSRF header, the 302, and the full-page feel despite XHR.
3. **Filter state survival (medium).** Invoices index with status + date filters as query params (`preserveState`, `replace`), plus `useRemember` for a "dense rows" UI toggle. Test: filter → open invoice → back → everything restored, and the URL is shareable.
4. **Nested persistent layouts (medium).** Build `AdminLayout` (sidebar with a collapsible section) and `SettingsLayout` (secondary nav), assign `[AdminLayout, SettingsLayout]` to four settings pages. Prove the collapsible section's state survives moving between all four.
5. **Prefetch audit (hard).** Add `prefetch` with `cache-for` to your nav; use Telescope to count controller executions during a 5-minute browsing session with and without prefetch. Write a short recommendation: which links earn prefetch at your measured hit rate?

## Mini Project

**Admin Shell** — the navigation skeleton every later module plugs into.

Requirements:

- [ ] `AdminLayout.vue`: fixed sidebar (scroll-region), topbar with user menu, main content scroll-region, slot for page content
- [ ] Sidebar sections (Dashboard, Employees, Departments, Leave, Settings) via `NavLink` with prefix matching and `aria-current`
- [ ] `SettingsLayout.vue` nested under AdminLayout for 3 settings pages (exact-match tabs)
- [ ] Default layout assignment in `createInertiaApp.resolve` (Auth pages get `GuestLayout`)
- [ ] Collapsible sidebar state persisted with `useRemember` (survives back/forward) and localStorage (survives reload)
- [ ] `<Head>` titles on every page through the global title template
- [ ] Progress bar: brand color, 250 ms delay, no spinner
- [ ] `prefetch` on Dashboard and Employees links with `cache-for="30s"`
- [ ] Demo page pair proving layout persistence: a counter in the topbar that does not reset when navigating between pages

## Enterprise Project Example

An ERP's invoices module leans on every primitive in this lesson. The index controller reflects filters back so URL state is the single source of truth:

```php
class InvoiceController extends Controller
{
    public function index(Request $request): Response
    {
        return Inertia::render('Invoices/Index', [
            'filters' => $request->only('status', 'customer_id', 'from', 'to', 'sort'),
            'invoices' => fn () => InvoiceIndexResource::collection(
                Invoice::query()
                    ->with('customer:id,name')
                    ->when($request->status, fn ($q, $s) => $q->where('status', $s))
                    ->when($request->from, fn ($q, $d) => $q->whereDate('issued_at', '>=', $d))
                    ->when($request->to, fn ($q, $d) => $q->whereDate('issued_at', '<=', $d))
                    ->orderBy(...match ($request->sort) {
                        'due' => ['due_at', 'asc'],
                        'amount' => ['total_cents', 'desc'],
                        default => ['issued_at', 'desc'],
                    })
                    ->paginate(30)->withQueryString()
            ),
        ]);
    }
}
```

```js
// Invoices/Index.vue — debounced filter → URL, state and scroll preserved
watch(filters, debounce((value) => {
    router.get(route('invoices.index'), pickBy(value), {
        preserveState: true,
        preserveScroll: true,
        replace: true,
        only: ['invoices', 'filters'],
    });
}, 300), { deep: true });
```

Layout stack: `AdminLayout` (module sidebar, persistent) hosts the page; row click navigates to `Invoices/Show`; back restores filters (URL), scroll (scroll-region), and the "compact rows" toggle (`useRemember`). Accountants page through hundreds of invoices daily — this loop is the difference between the ERP feeling native or webby.

## Interview Questions

1. **Why is `<Link>` a real anchor element under the hood?**
   Progressive behavior: middle-click, ctrl/cmd-click, right-click-open-in-tab, and accessibility semantics all work natively; Inertia only intercepts plain left-clicks to turn them into XHR visits.
2. **What breaks if you put a layout inside each page's template instead of `defineOptions({ layout })`?**
   The layout is part of the page component tree, so every navigation unmounts and remounts it — losing sidebar scroll, open/collapsed state, popovers, and re-running layout `onMounted` logic. Persistent layouts keep one layout instance across page swaps.
3. **`preserveState` vs `preserveScroll` — what exactly does each preserve?**
   `preserveState` keeps the current page component instance (its local reactive state) when the incoming page uses the same component; `preserveScroll` keeps window and scroll-region positions instead of resetting to top. They are independent flags.
4. **How does `useRemember` differ from storing state in Pinia or localStorage?**
   It snapshots state into the browser history entry, so each history position restores its own snapshot on back/forward — filters from two different visits don't overwrite each other. Pinia is app-global (one value), localStorage is device-global and survives sessions; neither is per-history-entry.
5. **When do you use `replace: true`?**
   When the visit is a refinement of the current view rather than a new location: filter/sort/search changes, wizard auto-redirects, default-tab normalization. It prevents polluting history with intermediate states.
6. **What is a scroll region and when do you need one?**
   An element marked `scroll-region` whose scroll offset Inertia records in history and restores on back/forward. Needed whenever scrolling happens inside overflow containers (fixed-sidebar admin shells) instead of the document body, which is the default target.
7. **How does link prefetching work in Inertia v2 and what are its costs?**
   On a trigger (hover by default, or mount/click), the client fetches the page object early and caches it for `cache-for`; a subsequent click renders instantly. Cost: real controller executions (server CPU, audit-log noise) and potential staleness bounded by the cache window; caches are flushed on non-GET requests.
8. **How would you build "unsaved changes" protection on navigation?**
   Listen to `router.on('before', ...)` and return `false` (after a `confirm()` or custom modal) when a form's `isDirty` is true; also handle the browser-level `beforeunload` event for full-page departures. Remove listeners on component unmount.

## Laravel Documentation References

- https://laravel.com/docs/12.x/routing — named routes powering `route()` in links
- https://laravel.com/docs/12.x/pagination — `withQueryString` for filter-aware pagination
- https://inertiajs.com/links — `<Link>` attributes and semantics
- https://inertiajs.com/manual-visits — `router.visit` and options
- https://inertiajs.com/pages — persistent layouts, default layouts
- https://inertiajs.com/scroll-management — preserve scroll, scroll regions
- https://inertiajs.com/remembering-state — `useRemember` and form remember keys
- https://inertiajs.com/title-and-meta — `<Head>`, `head-key`, title callback
- https://inertiajs.com/prefetching — v2 prefetch triggers and caching
- https://inertiajs.com/progress-indicators — progress customization

## Additional Resources

- **Package**: `tighten/ziggy` — named routes in Vue, the backbone of every `href` in this lesson
- **Package**: `vueuse/core` — `useLocalStorage`, `watchDebounced`, `onKeyStroke` for shell UX
- **Package**: `lodash-es` — `debounce`/`pickBy` used in filter watchers
- **Article**: Inertia v2 announcement — prefetching, polling, and history-related changes
- **Video**: Laracasts — "Inertia layouts and persistent state" episodes
- **Reference**: WAI-ARIA `aria-current` documentation — accessible active-link semantics
