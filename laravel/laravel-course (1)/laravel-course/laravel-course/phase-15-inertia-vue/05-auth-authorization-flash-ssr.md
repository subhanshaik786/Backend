# Phase 15 · Lesson 5 — Auth, Authorization, Flash Messages, Errors, and SSR

> **Phase 15 — Inertia.js + Vue** · Estimated time: **5 hours**

## Learning Objectives

- [ ] Walk through the complete Breeze (Inertia stack) auth flow: register, login, logout, password reset
- [ ] Enforce authorization server-side while sharing per-model abilities into props for policy-driven UI
- [ ] Build a flash message pipeline: session flash → shared props → toast composable
- [ ] Replace Laravel's error pages with Inertia Error pages for 403/404/419/503
- [ ] Explain asset versioning and how deploys trigger automatic client reloads
- [ ] Enable and evaluate SSR: the Node render server, what changes in code, and when it pays off
- [ ] Confirm per-page code splitting and control what ships in the initial bundle

## Why This Topic Exists

Auth and authorization are where the "one app" promise of Inertia matters most. A token-SPA team maintains login endpoints, token refresh, an auth store, route guards, and permission syncing. With Inertia, Laravel's session guard, middleware, and policies simply keep working — the open question is only: **how does the client know what it's allowed to show?** The answer is a deliberate pattern: policies decide on the server, and their verdicts are shipped as props (`can` maps) so the UI never guesses.

The rest of this lesson covers the operational edges every production app hits: flashing success/error feedback across redirects, rendering branded error pages instead of Blade stack traces, forcing clients onto new assets after a deploy, and deciding whether the complexity of SSR is worth it for an app that lives behind a login screen.

## Theory

### 1. The Breeze Inertia Stack as a Reference

```bash
laravel new hrms
composer require laravel/breeze --dev
php artisan breeze:install vue        # Inertia + Vue 3 + Tailwind (+ optional SSR/TypeScript)
npm install && npm run dev
php artisan migrate
```

What Breeze wires up — read this code once, it is the canonical Inertia auth implementation:

| Piece | Location | Role |
| --- | --- | --- |
| Route definitions | `routes/auth.php` | login/register/reset/verify, guest vs auth middleware |
| Controllers | `app/Http/Controllers/Auth/*` | `AuthenticatedSessionController` etc. — thin, session-based |
| Login rate limiting | `LoginRequest::ensureIsNotRateLimited()` | 5 attempts, lockout with `throttle` translation |
| Session fixation defense | `$request->session()->regenerate()` on login | New session ID post-auth |
| Pages | `resources/js/Pages/Auth/*` | `Login.vue`, `Register.vue` — plain `useForm` |
| Layouts | `GuestLayout` / `AuthenticatedLayout` | Split shells for public vs private screens |
| Shared user | `HandleInertiaRequests::share()` | `auth.user` for the topbar |

The login flow is just Lesson 3's form cycle applied to credentials:

```
Login.vue useForm.post('/login')
  ├─ fail: 302 back + errors in session → form.errors.email = "These credentials…"
  └─ ok:   session regenerated, 302 → /dashboard → page object with auth.user set
Logout: <Link method="post" as="button" href="/logout"> → session invalidated → 302 /
```

```vue
<!-- Essence of Pages/Auth/Login.vue -->
<script setup>
import { useForm } from '@inertiajs/vue3';

const form = useForm({ email: '', password: '', remember: false });

const submit = () =>
    form.post(route('login'), { onFinish: () => form.reset('password') });
</script>
```

### 2. Server Enforcement + Client Hints: the `can` Pattern

The iron rule:

```
Policies/middleware AUTHORIZE (server, mandatory)
Props merely INFORM the UI what to render (client, cosmetic)
```

Server-side enforcement is unchanged Laravel:

```php
Route::middleware(['auth', 'verified'])->group(function () {
    Route::resource('employees', EmployeeController::class);
});

class EmployeeController extends Controller
{
    public function edit(Employee $employee): Response
    {
        Gate::authorize('update', $employee);   // 403 if not allowed
        // ...
    }
}
```

Sharing verdicts — two levels. Global abilities in middleware:

```php
// HandleInertiaRequests::share()
'auth' => [
    'user' => fn () => $request->user()?->only('id', 'name', 'email'),
    'can' => fn () => $request->user() ? [
        'employees' => [
            'viewAny' => $request->user()->can('viewAny', Employee::class),
            'create' => $request->user()->can('create', Employee::class),
        ],
        'reports' => [
            'viewPayroll' => $request->user()->can('payroll.view'),
        ],
    ] : [],
],
```

Per-record abilities in the resource, evaluated by the same policies:

```php
class EmployeeResource extends JsonResource
{
    public function toArray(Request $request): array
    {
        return [
            'id' => $this->id,
            'full_name' => $this->full_name,
            'job_title' => $this->job_title,
            'can' => [
                'update' => $request->user()->can('update', $this->resource),
                'delete' => $request->user()->can('delete', $this->resource),
                'viewSalary' => $request->user()->can('viewSalary', $this->resource),
            ],
        ];
    }
}
```

```vue
<template>
    <Link v-if="$page.props.auth.can.employees.create" :href="route('employees.create')">
        New employee
    </Link>

    <tr v-for="employee in employees.data" :key="employee.id">
        <td>{{ employee.full_name }}</td>
        <td class="space-x-2">
            <Link v-if="employee.can.update" :href="route('employees.edit', employee.id)">Edit</Link>
            <DangerButton v-if="employee.can.delete" @click="confirmDelete(employee)">Delete</DangerButton>
        </td>
    </tr>
</template>
```

One policy class drives both the 403 and the hidden button — no drift between what users see and what they may do.

### 3. Flash Messages: Session → Props → Toasts

```
Controller: to_route('employees.index')->with('success', 'Employee created.')
     │ session flash
     ▼
HandleInertiaRequests: 'flash' => ['success' => fn () => session('success'), ...]
     │ page object props.flash
     ▼
useToasts() composable watches props.flash → pushes into a toast stack
     ▼
<ToastHost /> in AdminLayout renders/expires them
```

```js
// resources/js/Composables/useToasts.js
import { usePage } from '@inertiajs/vue3';
import { ref, watch } from 'vue';

const toasts = ref([]);
let nextId = 1;

export function useToasts() {
    const push = (type, message, timeout = 4000) => {
        const id = nextId++;
        toasts.value.push({ id, type, message });
        setTimeout(() => dismiss(id), timeout);
    };
    const dismiss = (id) => (toasts.value = toasts.value.filter((t) => t.id !== id));
    return { toasts, push, dismiss };
}

// Call once in AdminLayout setup: bridge server flash → toasts
export function useFlashToasts() {
    const page = usePage();
    const { push } = useToasts();
    watch(
        () => page.props.flash,
        (flash) => {
            if (flash?.success) push('success', flash.success);
            if (flash?.error) push('error', flash.error);
        },
        { deep: true, immediate: true },
    );
}
```

Because flash data lives in the session, it survives the POST→302→GET cycle exactly once — the same semantics as Blade. The watcher fires on every page object that carries a non-null flash.

### 4. Custom Error Pages: 403 / 404 / 419 / 503

By default, exceptions render Blade error views — jarring inside an Inertia app. Render an Inertia page instead:

```php
// bootstrap/app.php
->withExceptions(function (Exceptions $exceptions) {
    $exceptions->respond(function (Response $response, Throwable $e, Request $request) {
        $status = $response->getStatusCode();

        if (! app()->environment(['local', 'testing'])
            && in_array($status, [403, 404, 500, 503])) {
            return Inertia::render('Error', ['status' => $status])
                ->toResponse($request)
                ->setStatusCode($status);
        }

        if ($status === 419) {   // CSRF/session expiry: retry the page, tell the user
            return back()->with('error', 'Your session expired. Please try again.');
        }

        return $response;
    });
})
```

```vue
<!-- resources/js/Pages/Error.vue -->
<script setup>
import { computed } from 'vue';
import { Link } from '@inertiajs/vue3';

const props = defineProps({ status: Number });

const title = computed(() => ({
    403: 'Forbidden', 404: 'Page Not Found',
    500: 'Server Error', 503: 'Under Maintenance',
}[props.status]));

const description = computed(() => ({
    403: 'You do not have permission to view this page.',
    404: 'The page you are looking for could not be found.',
    500: 'Something went wrong on our servers.',
    503: 'We are down for scheduled maintenance. Back shortly.',
}[props.status]));
</script>

<template>
    <div class="grid min-h-screen place-items-center">
        <div class="text-center">
            <p class="text-6xl font-bold text-gray-300">{{ status }}</p>
            <h1 class="mt-4 text-2xl font-semibold">{{ title }}</h1>
            <p class="mt-2 text-gray-500">{{ description }}</p>
            <Link href="/" class="mt-6 inline-block text-indigo-600">Back to dashboard</Link>
        </div>
    </div>
</template>
```

The 419 branch matters: CSRF/session expiry during an Inertia XHR would otherwise show a dead modal of Laravel's error HTML. Redirecting back with a flash turns it into a friendly "try again".

### 5. Asset Versioning: Deploys Without Stale Clients

```
Deploy at 14:00 → new Vite manifest → version hash changes "9d4b" → "e71c"
User who loaded the app at 13:50 clicks a Link:
  GET /invoices  X-Inertia-Version: 9d4b
  Server: version mismatch → 409 Conflict + X-Inertia-Location: /invoices
  Client: window.location = /invoices  (full reload, new assets, fresh page object)
```

The Laravel adapter versions automatically from the Vite manifest hash — you normally configure nothing. Custom inputs (e.g. a tenant theme file) can be folded in by overriding `version()` in `HandleInertiaRequests`. Consequences:

- Users pick up new JS/CSS on their **next navigation** after a deploy — no "please refresh" banners.
- The reload only happens on GET visits; an in-flight form POST is not lost mid-typing.
- Keep old build assets available briefly after deploys (atomic deploys / CDN) so the last pre-deploy responses can still load their chunks.

### 6. SSR: How It Works and When It Pays

Without SSR the first visit returns an empty `<div id="app">` until the JS boots. SSR pre-renders real HTML in a **Node process** running your compiled Vue app:

```
Browser ── GET / ──► Laravel ── page object (internal HTTP :13714) ──► Node SSR server
                          ◄──── rendered HTML + head tags ────────────┘
        ◄─ full HTML (visible content immediately)
Browser: Vue hydrates the HTML → app becomes interactive
Subsequent visits: normal client-side Inertia (SSR is first-visit only)
```

```js
// resources/js/ssr.js
import { createInertiaApp } from '@inertiajs/vue3';
import createServer from '@inertiajs/vue3/server';
import { renderToString } from '@vue/server-renderer';
import { createSSRApp, h } from 'vue';
import { resolvePageComponent } from 'laravel-vite-plugin/inertia-helpers';

createServer((page) =>
    createInertiaApp({
        page,
        render: renderToString,
        resolve: (name) =>
            resolvePageComponent(`./Pages/${name}.vue`, import.meta.glob('./Pages/**/*.vue')),
        setup: ({ App, props, plugin }) =>
            createSSRApp({ render: () => h(App, props) }).use(plugin),
    }),
);
```

```bash
# vite.config.js: laravel({ input: 'resources/js/app.js', ssr: 'resources/js/ssr.js' })
npm run build            # builds client + SSR bundles
php artisan inertia:start-ssr    # run under supervisor in production
```

Code changes SSR forces on you: no `window`/`document`/`localStorage` access during setup/render (guard with `onMounted` or `import.meta.env.SSR`), and browser-only libraries must load lazily.

**When SSR is worth it for enterprise apps** — usually only partially:

| Scenario | SSR? |
| --- | --- |
| Internal HRMS/ERP behind login | ❌ No SEO need; users load once per day; skip the ops cost |
| SaaS marketing site + app in one Laravel | ✅ SSR the public pages (or pre-render them); app pages skip it |
| Customer-facing portals (careers page, public invoices) | ✅ SEO + link previews matter |
| Strict first-paint SLAs on slow devices | ✅ Measure first; SSR halves first contentful paint |

### 7. Code Splitting per Page

`import.meta.glob('./Pages/**/*.vue')` (Lesson 1) makes every page a lazy chunk. Verify and tune:

```bash
npm run build
# ✅ healthy: dist assets show Login-a1b2.js (8 kB), Employees-Index-c3d4.js (21 kB), ...
# ❌ smell: one app-9f8e.js at 2.4 MB → eager imports are pulling pages into the main bundle
```

Rules: never statically import a page component from another page (extract shared pieces into `Components/`); keep heavy vendor libs (charts, editors) inside the pages that use them, or `defineAsyncComponent` them so only those chunks pay the cost.

## Real-World Use Cases

- **HRMS**: HR admins see edit/delete on every employee row; managers only on their reports (policy checks the manager's department); the payroll tab renders only with `can.viewSalary` — all one `EmployeePolicy`.
- **ERP**: month-end closing sets the app to maintenance; the custom 503 page shows the finance team a "closing in progress" message with an ETA prop.
- **CRM**: after a rep imports 2,000 leads, `->with('success', "Imported 1,987 leads, 13 skipped")` surfaces as a toast; the skipped count links to an errors report.
- **Multi-tenant SaaS**: the marketing site + careers pages run SSR for SEO while `/app/*` pages skip it; Pro-plan tenants see feature buttons that Starter tenants get as upgrade prompts, driven by shared `tenant.plan` + `can` props.

## Best Practices

| Practice | Why |
| --- | --- |
| Authorize in middleware/policies on every mutation route | Props are cosmetic; the server is the boundary |
| Ship `can` maps beside the data they govern (row-level in resources) | Component reads `employee.can.update` — no permission-name strings in Vue |
| Name abilities after policies, not UI ("update", not "showEditButton") | Survives redesigns; matches `Gate::authorize` calls |
| Only flash user-actionable messages; log the rest | Toast fatigue is real in back-office apps |
| Keep `Error.vue` dependency-free (no layout, no heavy imports) | It must render even when app state is broken |
| Handle 419 by redirecting back with a flash | Session expiry becomes "try again", not an error screen |
| Test policies AND prop exposure (`assertInertia` on `can` values) | UI/permission drift is caught in CI |
| Run SSR only where it pays; supervise `inertia:start-ssr` | An unmonitored render server is a silent single point of failure |

## Common Mistakes

**Client-only "authorization".**

```vue
<!-- ❌ Route is unprotected; hiding the button is theater -->
<DangerButton v-if="user.role === 'admin'" @click="destroy(employee)">Delete</DangerButton>
```

```php
// ✅ Policy on the route/controller; button visibility from the same policy via props
public function destroy(Employee $employee): RedirectResponse
{
    Gate::authorize('delete', $employee);
    $employee->delete();
    return back()->with('success', 'Employee removed.');
}
```

**Sharing raw permission lists and role names instead of verdicts.**

```php
// ❌ Client re-implements policy logic; leaks your role taxonomy
'auth.roles' => $user->roles, 'auth.permissions' => $user->getAllPermissions(),

// ✅ Ship booleans the UI can consume directly
'auth.can.employees.create' => $user->can('create', Employee::class),
```

**Flash toast fires once, then never again for the same message.**

```js
// ❌ watch on a string: "Saved." === "Saved." → no change → no toast on second save
watch(() => page.props.flash.success, (msg) => msg && push('success', msg));

// ✅ Watch the flash object (new object per page response), or add a nonce server-side:
watch(() => page.props.flash, (f) => f?.success && push('success', f.success), { deep: true });
// ->with('success', ['message' => 'Saved.', 'id' => Str::uuid()])
```

**SSR build touching browser globals.**

```js
// ❌ Crashes the Node render: window is not defined
const theme = localStorage.getItem('theme') ?? 'light';

// ✅ Defer to the browser lifecycle
const theme = ref('light');
onMounted(() => (theme.value = localStorage.getItem('theme') ?? 'light'));
```

## Performance Considerations

- **Per-row `can` maps run policies N times per page.** Policies must be in-memory checks (role flags, ids) — a policy that queries per call turns a 25-row table into 75 queries. Preload what policies need (`$user->loadMissing('roles')` once in middleware).
- **Global `can` maps in shared props**: keep to a handful of screen-gating abilities; cache alongside permissions (Lesson 2).
- **SSR doubles render cost** (Node renders, browser hydrates). Budget the Node server like an app server: CPU, monitoring, and restarts on deploy (`php artisan inertia:stop-ssr` in the deploy script).
- **Error pages should be tiny chunks** — a user hitting a 404 on a cold cache should not download your charting library.
- **Asset versioning causes full reloads after deploys** — deploy heavy-admin apps in low-traffic windows, or the whole floor's next click re-downloads the bundle simultaneously.

## Security Considerations

- **Never trust `can` props on the way back in.** They inform rendering only; every request re-authorizes server-side. Assume users flip every boolean in DevTools.
- **Breeze's essentials are non-negotiable if you hand-roll auth**: rate-limited login, `session()->regenerate()` on login (fixation defense), `invalidate()` + `regenerateToken()` on logout, hashed passwords via the `password` cast.
- **The shared `auth.user` object is your PII exposure surface** — whitelist fields; an HRMS must not ship `salary` or `date_of_birth` to every page's JSON.
- **403 vs 404**: for resources whose existence is sensitive across tenants, return 404 (tenant-scoped `ModelNotFoundException` does this naturally) rather than 403, which confirms existence.
- **Error pages must not leak internals** — no exception messages or stack fragments as props in production; only the status code.
- **SSR server hygiene**: it is an internal HTTP service (default port 13714) — bind to localhost/private network only, never expose it publicly.

## Hands-On Exercises

1. **Breeze dissection (easy).** Install Breeze (Vue stack) and trace a failed + successful login in the Network tab. Map each request to the form-cycle diagram from Lesson 3; note where the session is regenerated.
2. **Policy-driven rows (medium).** Write `EmployeePolicy` (admins: everything; managers: update own department only; employees: view self). Ship row-level `can` via `EmployeeResource`; assert in a feature test that a manager's payload has `can.update = false` for other departments' rows.
3. **Toast pipeline (medium).** Implement `useToasts` + `useFlashToasts` + `ToastHost` in `AdminLayout` with success/error variants and manual dismiss. Reproduce the "same message twice" bug, then fix it with the nonce pattern.
4. **Error suite (medium).** Build `Error.vue` and the exception hook for 403/404/500/503 plus the 419 redirect-back. Test each: policy failure, bad URL, forced exception, `php artisan down`, and an expired CSRF token (delete the session cookie, then submit a form).
5. **SSR decision (hard).** Enable SSR. Measure first contentful paint with and without it (throttled "Fast 3G") on the login page and an authenticated dashboard. Write a recommendation: which routes justify SSR, and what supervisor/deploy changes it requires.

## Mini Project

**Secure HR Portal Shell**

Requirements:

- [ ] Breeze Inertia auth installed; self-registration disabled (HR creates accounts), password reset enabled
- [ ] Roles: `hr_admin`, `manager`, `employee` (enum column or spatie/laravel-permission)
- [ ] `EmployeePolicy` + `LeaveRequestPolicy` with the manager-scope rule
- [ ] Shared props: whitelisted `auth.user`, global `auth.can` map, `flash`
- [ ] Employees index with row-level `can` driving Edit/Delete visibility; server 403s verified by tests
- [ ] Toast system rendering flash from create/update/delete flows
- [ ] Custom `Error.vue` wired for 403/404/500/503 + 419 redirect-back
- [ ] `npm run build` output in README showing per-page chunks; login chunk < 15 kB
- [ ] Feature tests: guest redirected; employee 403 on edit; manager 200 own dept / 403 other dept; flash present after update

## Enterprise Project Example

Leave approval in a multi-tenant HRMS — authorization at three layers plus flash and errors:

```php
Route::middleware(['auth', 'verified', 'tenant'])->group(function () {
    Route::post('/leave-requests/{leaveRequest}/approve',
        [LeaveApprovalController::class, 'store'])->name('leave.approve');
});

class LeaveApprovalController extends Controller
{
    public function store(Request $request, LeaveRequest $leaveRequest): RedirectResponse
    {
        // Layer 1: route middleware (auth + tenant-scoped route binding)
        // Layer 2: policy — manager of the employee's department, no self-approval
        Gate::authorize('approve', $leaveRequest);

        try {
            // Layer 3: domain guard — balance check inside the service
            app(LeaveApprovalService::class)->approve($leaveRequest, $request->user());
        } catch (InsufficientLeaveBalance $e) {
            return back()->with('error',
                "Cannot approve: {$e->employeeName} has only {$e->daysLeft} days remaining.");
        }

        return back()->with('success', 'Leave request approved.');
    }
}
```

```php
// LeaveRequestResource — the Approve button appears only when the policy allows it
'can' => [
    'approve' => $request->user()->can('approve', $this->resource),
],
```

A manager sees Approve only on their team's pending rows; clicking it flashes success or a balance error as a toast; an employee crafting the POST by hand gets a 403 rendered by `Error.vue`. Policy, UI, and feedback all trace to one `LeaveRequestPolicy::approve()`.

## Interview Questions

1. **How does Inertia authentication differ from a token-based SPA?**
   It doesn't add anything: standard Laravel session cookies, guards, and middleware. No tokens issued, stored, or refreshed; logout is session invalidation; CSRF protects mutations. The client learns about the user via shared props.
2. **Describe the policy-driven UI pattern.**
   Policies remain server-side enforcement (middleware/`Gate::authorize`). Their verdicts are exported as boolean `can` maps — global in shared props for screen gating, per-record in API Resources for row actions. Vue renders from the booleans and never re-implements rules.
3. **Why must you never rely on props for authorization?**
   Props are client-visible, client-mutable state. Anyone can flip booleans in DevTools or replay requests with curl; only server-side checks on each request constitute a security boundary.
4. **How do flash messages survive the redirect after a form submit?**
   The controller flashes to the session; the redirect's follow-up GET runs `HandleInertiaRequests`, which reads the flash into shared props; a client watcher converts new flash props into toasts. Session flash semantics guarantee exactly-once display.
5. **What does a 419 mean in an Inertia app and how do you handle it?**
   CSRF token/session expiry on a mutation. Default rendering is jarring inside an XHR flow, so map it to a redirect back with an "expired, please retry" flash — the user lands on the same page with a fresh token.
6. **Explain asset versioning end-to-end.**
   The adapter hashes the Vite manifest into the page object's `version`. Clients echo it via `X-Inertia-Version`; after a deploy the hashes differ, the server answers a GET visit with 409 + `X-Inertia-Location`, and the client hard-reloads that URL, fetching fresh assets.
7. **What changes in your code when you enable SSR?**
   Add an `ssr.js` entry using `createSSRApp` + `renderToString`, build it via the Vite SSR input, and run the Node render server. Setup-time code must be browser-API-free (guard `window`/`localStorage` behind `onMounted` or `import.meta.env.SSR`); browser-only libraries load lazily.
8. **Would you enable SSR for an internal ERP? Defend your answer.**
   Usually no: no SEO requirement, users authenticate and keep the tab open all day, and SSR adds a Node service to deploy, supervise, and debug. Enable it selectively for public-facing pages (marketing, careers, shared documents) where first paint and link previews matter.

## Laravel Documentation References

- https://laravel.com/docs/12.x/starter-kits — Breeze installation and stacks
- https://laravel.com/docs/12.x/authentication — guards, session auth, logout hygiene
- https://laravel.com/docs/12.x/authorization — policies, gates, `Gate::authorize`
- https://laravel.com/docs/12.x/session — flash data semantics
- https://laravel.com/docs/12.x/errors — customizing exception rendering
- https://laravel.com/docs/12.x/vite — manifest hashing behind asset versioning
- https://inertiajs.com/authentication — the "nothing special" auth model
- https://inertiajs.com/authorization — sharing abilities as props
- https://inertiajs.com/error-handling — the Inertia error page pattern
- https://inertiajs.com/asset-versioning — version negotiation and 409s
- https://inertiajs.com/server-side-rendering — SSR setup and deployment

## Additional Resources

- **Package**: `laravel/breeze` — the reference implementation to read end-to-end
- **Package**: `spatie/laravel-permission` — roles/permissions backing the `can` maps
- **Package**: `sentry/sentry-laravel` — error tracking spanning PHP and the Vue side
- **Article**: Laravel News — customizing exception rendering with Inertia error pages
- **Video**: Laracasts — Breeze source-dive and policy-driven UI episodes
- **Reference**: OWASP Session Management Cheat Sheet — validates the regenerate/invalidate choices
