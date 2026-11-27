# Phase 15 · Lesson 1 — Inertia.js Architecture and Setup

> **Phase 15 — Inertia.js + Vue** · Estimated time: **4 hours**

## Learning Objectives

- [ ] Explain what Inertia.js is and why it is called the "modern monolith" approach
- [ ] Describe the full request lifecycle: first visit vs subsequent Inertia visits
- [ ] Install and configure Inertia on a fresh Laravel 12 + Vue 3 + Vite project
- [ ] Understand the role of the `HandleInertiaRequests` middleware and the root Blade template
- [ ] Render pages with `Inertia::render()` and pass typed props to Vue components
- [ ] Read and explain every field of the Inertia page object
- [ ] Compare Inertia against API+SPA, Livewire, and classic Blade for enterprise apps

## Why This Topic Exists

Enterprise teams building an HRMS or ERP face a painful choice. A classic Blade app gives you server-side auth, routing, and validation for free, but the UI feels dated and interactivity is bolted on with jQuery or scattered Alpine snippets. A full SPA (Vue + REST/GraphQL API) gives you a modern UI but forces you to build and maintain **two applications**: token-based auth, a versioned API, client-side routing, duplicated validation, duplicated authorization, and state synchronization between them.

Inertia removes that duplication. You keep **one** Laravel application — routes in `routes/web.php`, controllers, policies, form requests, sessions, CSRF — and your "views" become Vue components instead of Blade templates. There is no separate API to design, no client-side router to configure, no token juggling. For a 40-module ERP, that is hundreds of endpoints and DTOs you never have to write twice.

Inertia is not a framework. It is a small protocol (an HTTP header convention plus a JSON "page object") with three parts: a server adapter (Laravel), a client adapter (Vue), and a `<Link>`/router that turns navigation into XHR calls.

## Theory

### 1. The Modern Monolith Concept

Traditional stacks and where Inertia sits:

```
Classic Blade:   Browser ──full page load──> Laravel ──renders──> Blade HTML
API + SPA:       Browser ──JSON over REST──> Laravel API   (two apps, two routers)
                 Vue SPA owns routing, auth state, fetching
Inertia:         Browser ──Inertia protocol──> Laravel     (one app, one router)
                 Laravel owns routing/auth; Vue owns rendering only
```

Key mental model: **the controller returns a "page" instead of a view or JSON resource.** A page = a Vue component name + its props. The client swaps the component and updates history. Everything else — middleware, sessions, gates, form requests — is unchanged Laravel.

### 2. Request Flow: First Visit vs Inertia Visit

```
FIRST VISIT (standard browser request, no X-Inertia header)
┌─────────┐  GET /employees              ┌──────────────────────────────┐
│ Browser │ ───────────────────────────> │ Laravel route → controller    │
│         │                              │ Inertia::render('Employees/  │
│         │ <─────────────────────────── │ Index', [...props])          │
└─────────┘  200: full HTML document     └──────────────────────────────┘
             app.blade.php with
             <div id="app" data-page='{"component":"Employees/Index",
               "props":{...},"url":"/employees","version":"abc123"}'>
             Vue boots, reads data-page, mounts Employees/Index.vue

SUBSEQUENT VISIT (user clicks <Link href="/departments">)
┌─────────┐  GET /departments            ┌──────────────────────────────┐
│ Browser │  X-Inertia: true             │ Middleware detects header    │
│  (XHR)  │  X-Inertia-Version: abc123   │ Controller runs normally     │
│         │ ───────────────────────────> │                              │
│         │ <─────────────────────────── │ 200: JSON page object only   │
└─────────┘  {"component":"Departments/  └──────────────────────────────┘
              Index","props":{...},
              "url":"/departments","version":"abc123"}
             Client swaps component, pushes history state. No full reload.
```

Two special responses to know now (details in later lessons):

| Response | Trigger | Client behavior |
| --- | --- | --- |
| `409 Conflict` + `X-Inertia-Location` | Asset version mismatch | Full browser reload to get fresh JS/CSS |
| `302` redirect after POST/PUT/DELETE | Standard Laravel redirect | Client follows it as an Inertia GET |

### 3. Setup From Scratch on Laravel 12

**Server side.**

```bash
composer create-project laravel/laravel hrms
cd hrms
composer require inertiajs/inertia-laravel
php artisan inertia:middleware   # publishes app/Http/Middleware/HandleInertiaRequests.php
```

Register the middleware on the `web` group in `bootstrap/app.php` (Laravel 12 style — there is no `Kernel.php`):

```php
// bootstrap/app.php
use App\Http\Middleware\HandleInertiaRequests;

return Application::configure(basePath: dirname(__DIR__))
    ->withRouting(
        web: __DIR__.'/../routes/web.php',
        commands: __DIR__.'/../routes/console.php',
        health: '/up',
    )
    ->withMiddleware(function (Middleware $middleware) {
        $middleware->web(append: [
            HandleInertiaRequests::class,
        ]);
    })
    ->withExceptions(function (Exceptions $exceptions) {
        //
    })->create();
```

Create the root template — the only Blade file the app will ever render:

```blade
{{-- resources/views/app.blade.php --}}
<!DOCTYPE html>
<html lang="{{ str_replace('_', '-', app()->getLocale()) }}">
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    @routes {{-- if using Ziggy --}}
    @vite(['resources/js/app.js', "resources/js/Pages/{$page['component']}.vue"])
    @inertiaHead
</head>
<body class="font-sans antialiased">
    @inertia
</body>
</html>
```

`@inertia` renders the `<div id="app" data-page="...">` container. `@inertiaHead` renders SSR head elements and `<Head>` content.

**Client side.**

```bash
npm install @inertiajs/vue3 vue@latest @vitejs/plugin-vue
```

```js
// vite.config.js
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';
import vue from '@vitejs/plugin-vue';

export default defineConfig({
    plugins: [
        laravel({ input: ['resources/js/app.js'], refresh: true }),
        vue({
            template: {
                transformAssetUrls: { base: null, includeAbsolute: false },
            },
        }),
    ],
});
```

```js
// resources/js/app.js
import { createApp, h } from 'vue';
import { createInertiaApp } from '@inertiajs/vue3';
import { resolvePageComponent } from 'laravel-vite-plugin/inertia-helpers';

createInertiaApp({
    title: (title) => (title ? `${title} — Acme HRMS` : 'Acme HRMS'),
    resolve: (name) =>
        resolvePageComponent(
            `./Pages/${name}.vue`,
            import.meta.glob('./Pages/**/*.vue'),
        ),
    setup({ el, App, props, plugin }) {
        createApp({ render: () => h(App, props) })
            .use(plugin)
            .mount(el);
    },
    progress: { color: '#4f46e5' },
});
```

`import.meta.glob` makes Vite code-split every page into its own chunk — each page's JS loads on demand.

### 4. Rendering Pages and Passing Props

```php
// routes/web.php
use App\Http\Controllers\EmployeeController;

Route::middleware(['auth'])->group(function () {
    Route::get('/employees', [EmployeeController::class, 'index'])->name('employees.index');
});
```

```php
// app/Http/Controllers/EmployeeController.php
namespace App\Http\Controllers;

use App\Http\Resources\EmployeeResource;
use App\Models\Employee;
use Inertia\Inertia;
use Inertia\Response;

class EmployeeController extends Controller
{
    public function index(): Response
    {
        return Inertia::render('Employees/Index', [
            'employees' => EmployeeResource::collection(
                Employee::query()
                    ->with('department:id,name')
                    ->latest()
                    ->paginate(25)
            ),
            'departmentCount' => \App\Models\Department::count(),
        ]);
    }
}
```

`'Employees/Index'` maps to `resources/js/Pages/Employees/Index.vue`. Props are serialized to JSON exactly like an API response — Eloquent models, API Resources, paginators, and arrays all work.

```vue
<!-- resources/js/Pages/Employees/Index.vue -->
<script setup>
import { Head } from '@inertiajs/vue3';

const props = defineProps({
    employees: Object,       // paginator: { data: [...], links: [...], meta? }
    departmentCount: Number,
});
</script>

<template>
    <Head title="Employees" />
    <h1 class="text-2xl font-semibold">Employees ({{ departmentCount }} departments)</h1>
    <table class="mt-6 w-full">
        <thead>
            <tr><th>Name</th><th>Department</th><th>Hired</th></tr>
        </thead>
        <tbody>
            <tr v-for="employee in employees.data" :key="employee.id">
                <td>{{ employee.full_name }}</td>
                <td>{{ employee.department?.name ?? '—' }}</td>
                <td>{{ employee.hired_at }}</td>
            </tr>
        </tbody>
    </table>
</template>
```

### 5. Anatomy of the Page Object

Everything Inertia does revolves around this JSON structure:

```json
{
    "component": "Employees/Index",
    "props": {
        "employees": { "data": [], "links": [] },
        "departmentCount": 14,
        "auth": { "user": { "id": 7, "name": "Priya Nair" } },
        "flash": { "success": null }
    },
    "url": "/employees?page=2",
    "version": "9d4b3f2a"
}
```

| Field | Purpose |
| --- | --- |
| `component` | Which Vue page component to mount |
| `props` | All data for the page: controller props + shared props merged |
| `url` | Canonical URL, used for history state and active-link detection |
| `version` | Asset version hash; mismatch triggers a full reload (409 flow) |

Inertia v2 adds optional keys such as `deferredProps` (which props arrive after first render) and `mergeProps` (which props merge instead of replace) — covered in Lesson 2.

### 6. Comparison: Choosing a Stack for Enterprise Apps

| Criterion | Blade + Alpine | Livewire 3 | Inertia + Vue 3 | API + separate SPA |
| --- | --- | --- | --- | --- |
| Codebases to maintain | 1 | 1 | 1 | 2 |
| Client routing config | None | None | None (server routes) | Duplicated in SPA |
| Auth mechanism | Session | Session | Session (no tokens) | Tokens/Sanctum + refresh logic |
| Rich interactivity (drag-drop, complex tables) | Weak | Medium (server round-trips) | Strong | Strong |
| Team skills needed | PHP | PHP | PHP + Vue | PHP + Vue + API design |
| Mobile app reuse | No | No | No (add API later if needed) | Yes, API is reusable |
| Offline-first | No | No | Limited | Possible |
| Typical enterprise fit | Internal CRUD, reports | Admin panels, forms | HRMS/ERP/CRM back-office at scale | Public products, mobile-first |

Rule of thumb: if the browser app and the server app are always deployed together and used by the same users, Inertia wins. Build a separate API only when third parties or native mobile apps need it — and even then, Inertia and the API can coexist in one Laravel app.

## Real-World Use Cases

- **HRMS**: An employee self-service portal — leave requests, payslips, org chart. Session auth, policies, and file downloads all use standard Laravel while the UI is a snappy Vue app.
- **ERP**: A purchasing module with 30+ screens (suppliers, POs, GRNs, invoices). No API versioning overhead when screens change weekly during rollout.
- **CRM**: Sales pipeline board with drag-and-drop stages. Vue handles the interaction; a plain `PATCH` route persists the stage change — no REST resource design meetings.
- **Multi-tenant SaaS**: One deployment serves hundreds of tenants; tenant context is resolved by middleware and shared into every page as a prop (Lesson 2), so the client never fetches "who am I / which tenant" separately.

## Best Practices

| Practice | Why it matters |
| --- | --- |
| Return API Resources (or explicit arrays) as props, never raw models | Controls the payload shape and prevents leaking hidden columns |
| Keep page components in `Pages/` and everything reusable in `Components/` or `Layouts/` | Page names in `Inertia::render()` must map 1:1 to files; keep that namespace clean |
| Name pages after the domain, mirrored on both sides (`Employees/Index`, `Leave/Approvals`) | A grep for the string finds both the controller and the component |
| Use route names + Ziggy (or pass URLs as props) instead of hardcoding paths in Vue | Server stays the single source of truth for routing |
| Type props with `defineProps` in every page | Documents the controller contract; catches renames early |
| Add `Inertia\Response` return types to controller methods | Static analysis (PHPStan/Larastan) verifies you always return a page |
| One `Inertia::render()` per controller action; no conditional component names | Predictable mapping, testable with `assertInertia` |
| Test pages with `$response->assertInertia(fn (Assert $page) => $page->component('Employees/Index')->has('employees.data', 25))` | Prop contracts get regression coverage without a browser |

## Common Mistakes

**Passing whole Eloquent models as props.**

```php
// ❌ Serializes every column: salary, ssn, remember_token if visible, all loaded relations
return Inertia::render('Employees/Show', [
    'employee' => Employee::with('salaryRecords')->findOrFail($id),
]);

// ✅ Explicit contract via API Resource
return Inertia::render('Employees/Show', [
    'employee' => new EmployeeResource(
        Employee::with('department:id,name')->findOrFail($id)
    ),
]);
```

**Fetching data from `onMounted` with axios instead of props.**

```js
// ❌ Recreates the SPA problem Inertia exists to remove: loading spinners,
// auth headers, race conditions, duplicated endpoints
onMounted(async () => {
    employees.value = (await axios.get('/api/employees')).data;
});
```

```php
// ✅ The controller already ran — give the page everything it needs as props
return Inertia::render('Employees/Index', ['employees' => $employees]);
```

**Registering `HandleInertiaRequests` globally instead of on `web`.**

```php
// ❌ Applies Inertia (and shared-prop DB queries) to API and webhook routes
$middleware->append(HandleInertiaRequests::class);

// ✅ Web group only
$middleware->web(append: [HandleInertiaRequests::class]);
```

**Returning JSON from an Inertia form submit.**

```php
// ❌ The Inertia client expects a redirect after non-GET requests
public function store(StoreEmployeeRequest $request)
{
    $employee = Employee::create($request->validated());
    return response()->json($employee);  // client errors out
}

// ✅ Redirect; the client follows it as an Inertia visit
public function store(StoreEmployeeRequest $request): RedirectResponse
{
    Employee::create($request->validated());
    return to_route('employees.index')->with('success', 'Employee created.');
}
```

## Performance Considerations

- **Payload size is the metric that matters.** Every visit ships the full props JSON. A 2 MB employees list makes every navigation feel slow regardless of Vue rendering speed. Paginate on the server, select only needed columns (`Employee::select('id', 'first_name', 'last_name', 'department_id')`), and shape with Resources.
- **Code splitting is free with `import.meta.glob`** — each page becomes its own chunk. Verify with `npm run build` output; a single 3 MB `app.js` means the glob/resolve wiring is wrong.
- **Shared props run on every request** (Lesson 2). Anything expensive in `HandleInertiaRequests::share()` — permission queries, tenant settings — must be cached or lazily evaluated.
- **Eager-load relations** used by props (`with('department:id,name')`); an N+1 behind `Inertia::render` looks identical to any other Laravel N+1 in Debugbar/Telescope, so keep those tools installed in dev.
- **First visit is a normal server render of one small HTML shell** — TTFB is dominated by your controller query time, same as Blade. Subsequent visits skip layout re-parse, CSS re-evaluation, and full JS boot, which is where Inertia feels faster than classic monoliths.

## Security Considerations

- **Props are visible to the user.** Everything you pass ends up in `data-page` or an XHR body — assume the user reads it in DevTools. Never pass secrets, internal cost fields, other tenants' data, or "hidden but present" attributes.
- **CSRF works out of the box**: the axios instance Inertia uses sends `X-XSRF-TOKEN` from Laravel's `XSRF-TOKEN` cookie. Do not exclude web routes from `ValidateCsrfToken`.
- **Authorization stays server-side.** Hiding a button in Vue is UX, not security; the route/policy check is the enforcement point. (Pattern for sharing abilities to the client comes in Lesson 5.)
- **Session auth means same-origin.** No tokens in `localStorage`, so no token theft via XSS persistence — but XSS still matters: never `v-html` untrusted prop content.
- **The `version` hash is not a security control**; it only triggers asset refreshes. Do not embed sensitive values in it.

## Hands-On Exercises

1. **Protocol inspection (easy).** Install Inertia per this lesson, create two pages (`Dashboard`, `About`) and a `<Link>` between them. In DevTools' Network tab, capture (a) the first full-HTML visit and (b) the XHR visit. Write down every `X-Inertia*` request and response header you see and what each does.
2. **Prop contract (easy).** Build `Departments/Index` listing departments with employee counts (`withCount('employees')`) via a `DepartmentResource`. Type the props in Vue with `defineProps` and render a table.
3. **The 409 flow (medium).** With the dev server running, load a page, then change `resources/js/app.js` (or run a production rebuild) so the asset version changes, and click a `<Link>`. Observe the 409 + `X-Inertia-Location` response and the automatic full reload. Explain in comments where the version hash comes from.
4. **Feature tests (medium).** Write Pest/PHPUnit tests using `AssertableInertia`: assert the component name, that `employees.data` has exactly the paginated count, and that a hidden column (e.g. `salary`) is absent from props.
5. **Stack decision memo (hard).** Your company is rebuilding a 12-year-old ERP (400 screens, 9 PHP devs, 2 with Vue experience, future mobile app "someday"). Write a one-page ADR choosing between Inertia, Livewire, and API+SPA using the comparison table's criteria, including the migration path if the mobile app materializes.

## Mini Project

**Company Directory** — a two-page Inertia app.

Requirements:

- [ ] Fresh Laravel 12 app with Inertia + Vue 3 + Vite configured by hand (no starter kit)
- [ ] Models: `Department` (name, code) and `Employee` (first_name, last_name, email, job_title, hired_at, department_id) with factories and a seeder (10 departments, 200 employees)
- [ ] `GET /departments` → `Departments/Index`: table of departments with employee counts
- [ ] `GET /departments/{department}` → `Departments/Show`: department header + paginated employees table (25/page) using the paginator's `links`
- [ ] All data shaped through API Resources; no raw models in props
- [ ] `<Head>` titles on both pages; `<Link>` navigation between them
- [ ] Feature tests asserting component names and prop shapes for both pages
- [ ] `npm run build` produces per-page chunks (screenshot or paste the build output in the README)

## Enterprise Project Example

In a multi-tenant HRMS, the first screen managers open is the department dashboard. The Inertia version is one route, one controller, one page component — no `/api/v1/...` endpoints.

```php
// app/Http/Controllers/Hrms/DepartmentDashboardController.php
class DepartmentDashboardController extends Controller
{
    public function __invoke(Request $request, Department $department): Response
    {
        $this->authorize('view', $department);   // policy: manager or HR only

        return Inertia::render('Hrms/Departments/Dashboard', [
            'department' => DepartmentResource::make($department),
            'headcount' => $department->employees()->count(),
            'onLeaveToday' => LeaveRequestResource::collection(
                $department->leaveRequests()
                    ->with('employee:id,first_name,last_name')
                    ->whereDate('starts_at', '<=', today())
                    ->whereDate('ends_at', '>=', today())
                    ->where('status', LeaveStatus::Approved)
                    ->get()
            ),
            'pendingApprovals' => $department->leaveRequests()
                ->where('status', LeaveStatus::Pending)
                ->count(),
        ]);
    }
}
```

```
Route: GET /departments/{department}/dashboard  (web, auth, tenant middleware)
Page:  resources/js/Pages/Hrms/Departments/Dashboard.vue
Props: department, headcount, onLeaveToday[], pendingApprovals
```

The tenant middleware scopes every query (global scope on `tenant_id`), the policy runs before render, and the session identifies the user — three enterprise concerns solved with zero client-side code. The same screen as API+SPA would need 3 endpoints, an auth token flow, and duplicated route guards.

## Interview Questions

1. **What problem does Inertia solve compared to a traditional SPA + API?**
   It eliminates the second application: no separate API layer, no client router, no token auth, no duplicated validation/authorization. Controllers return page objects (component + props) instead of JSON resources, and Laravel remains the single source of truth for routing and auth.
2. **Walk through what happens when a user clicks an Inertia `<Link>`.**
   The client sends an XHR with `X-Inertia: true` and the current asset version. Laravel runs the route/middleware/controller normally; the Inertia middleware serializes the response as a JSON page object (component, props, url, version). The client swaps the page component, updates props, and pushes a history entry — no full page load.
3. **How does the first page load differ from subsequent visits?**
   The first request has no `X-Inertia` header, so Laravel returns the root Blade template with the page object encoded in `data-page` on the app div. Vue boots once and mounts that component. Subsequent visits are XHR-only and return just the JSON page object.
4. **What is the `version` field for, and what happens on mismatch?**
   It is a hash of the built assets (Vite manifest). If a client's version differs from the server's during a GET visit, the server responds `409 Conflict` with `X-Inertia-Location`, and the client performs a hard reload so users get the new JS/CSS after a deploy.
5. **Why must non-GET Inertia requests end in a redirect rather than a JSON body?**
   The protocol models browser semantics: POST/PUT/DELETE responses are expected to be 302 redirects, which the client follows as a GET visit to the next page (or back). Returning data directly would break history behavior and the error-bag flow.
6. **How does authentication differ between Inertia and a token-based SPA?**
   Inertia uses standard Laravel session cookies — `auth` middleware, guards, remember-me, CSRF all work unchanged. There are no bearer tokens to store, refresh, or leak; logout is session invalidation.
7. **Is Inertia rendering server-side or client-side?**
   Client-side by default: the server sends data, Vue renders DOM in the browser. Optional SSR (Lesson 5) pre-renders HTML in a Node process for first paint and SEO, then hydrates.
8. **When would you not choose Inertia?**
   When third parties or native mobile apps need the same backend (a real API earns its cost), when the frontend is deployed/scaled separately from the backend, when the team is PHP-only (Livewire fits better), or for mostly-static content sites where Blade is simpler.

## Laravel Documentation References

- https://laravel.com/docs/12.x/frontend — frontend options overview including Inertia
- https://laravel.com/docs/12.x/vite — Vite bundling, `@vite`, manifest and versioning
- https://laravel.com/docs/12.x/middleware — registering middleware in `bootstrap/app.php`
- https://laravel.com/docs/12.x/eloquent-resources — shaping props with API Resources
- https://inertiajs.com/how-it-works — the protocol and page object
- https://inertiajs.com/server-side-setup — Laravel adapter installation
- https://inertiajs.com/client-side-setup — `createInertiaApp` for Vue 3
- https://inertiajs.com/responses — `Inertia::render` and response details
- https://inertiajs.com/the-protocol — headers, version, partial reloads reference

## Additional Resources

- **Package**: `inertiajs/inertia-laravel` — the official server adapter
- **Package**: `tighten/ziggy` — use Laravel named routes (`route('employees.index')`) inside Vue
- **Package**: `laravel/breeze` — reference implementation of the Inertia + Vue stack (studied in Lesson 5)
- **Article**: "Server-side apps with client-side rendering" — Jonathan Reinink (Inertia creator) on the original motivation
- **Video**: Laracasts — "Learn Inertia" series (free) for a guided walkthrough of this stack
- **Book**: *Refactoring to Collections* habits apply directly to shaping lean prop payloads; pair with the official Laravel 12 docs above
- **Tool**: Laravel Debugbar / Telescope — watch queries triggered per Inertia visit during development
