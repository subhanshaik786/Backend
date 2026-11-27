# Phase 9 · Lesson 3 — Gates & Policies

> **Phase 9 — Authentication & Authorization** · Estimated time: **4 hours**

## Learning Objectives

- [ ] Distinguish authentication ("who are you") from authorization ("what may you do")
- [ ] Define and check Gates, including `before` hooks for super-admins
- [ ] Generate, register, and rely on auto-discovery for Policies
- [ ] Implement all standard policy methods: viewAny, view, create, update, delete, restore, forceDelete
- [ ] Authorize in controllers (`authorize`, `authorizeResource`) and Form Requests
- [ ] Pass extra arguments to policies and return rich `Response` objects with messages
- [ ] Share abilities to Vue components as Inertia props — and know why the server check still rules
- [ ] Use policy filters (`before`) without accidentally bypassing denials

## Why This Topic Exists

Authentication tells you the request comes from Priya. It says nothing about whether Priya may approve this leave request, see that employee's salary, or void an invoice. Sprinkling `if ($user->role === 'manager')` through controllers answers that question — badly. The rules drift apart, duplicate, and rot; the day legal asks "who can delete an invoice, and prove it," you're grepping controllers.

Laravel's authorization layer centralizes every "may X do Y to Z?" decision. Gates handle app-wide, non-model actions ("access the admin panel"); Policies bind rules to a model class ("update this LeaveRequest"). One definition, checked identically from routes, controllers, form requests, Blade, and — via shared props — your Vue frontend. Authorization becomes a reviewable, testable artifact instead of folklore.

## Theory

### 1. Gates: App-Level Abilities

Gates are closures keyed by ability name, defined in a service provider's `boot`:

```php
// app/Providers/AppServiceProvider.php
use App\Models\User;
use Illuminate\Support\Facades\Gate;

public function boot(): void
{
    Gate::define('access-admin-panel', fn (User $user) => $user->is_admin);

    Gate::define('close-fiscal-period', function (User $user) {
        return $user->hasRole('finance-controller') && ! $user->onProbation();
    });

    // Gate with a model argument (possible, but a Policy is usually better)
    Gate::define('view-department-report', function (User $user, Department $department) {
        return $user->employee?->department_id === $department->id
            || $user->hasRole('hr');
    });
}
```

Checking:

```php
Gate::allows('access-admin-panel');                 // bool, current user
Gate::denies('close-fiscal-period');                // bool
Gate::authorize('close-fiscal-period');             // throws AuthorizationException (403)
Gate::forUser($otherUser)->allows('access-admin-panel');
$request->user()->can('view-department-report', $department);
$request->user()->cannot('close-fiscal-period');
```

### 2. Gate::before — the Super-Admin Hook

`before` runs ahead of every gate and policy check:

```php
Gate::before(function (User $user, string $ability) {
    if ($user->hasRole('super-admin')) {
        return true;    // short-circuit ALLOW for everything
    }

    return null;        // CRITICAL: null means "fall through", not "deny"
});
```

Returning `false` here would deny everything for everyone else — always return `null` to defer. There is also `Gate::after`, which runs post-decision and can only be used to grant when nothing else decided, or for audit logging.

```
check: $user->can('update', $leaveRequest)
        │
        ▼
Gate::before ── returns true ──► ALLOWED (policy never runs)
        │ null
        ▼
Policy::before ── true/false ──► ALLOWED / DENIED
        │ null
        ▼
Policy::update() ── bool/Response ──► final decision
        │ (no policy/method?)
        ▼
Gate closure, else DENY by default
```

### 3. Policies: Model-Bound Rules

```bash
php artisan make:policy LeaveRequestPolicy --model=LeaveRequest
```

Laravel 12 auto-discovers `App\Policies\LeaveRequestPolicy` for `App\Models\LeaveRequest` by convention (Policies directory alongside/below the models namespace). Register explicitly only when the convention doesn't fit:

```php
// AppServiceProvider::boot — explicit mapping (custom locations, package models)
Gate::policy(Invoice::class, \App\Domains\Billing\Policies\InvoicePolicy::class);
```

A production-shaped policy:

```php
namespace App\Policies;

use App\Models\LeaveRequest;
use App\Models\User;
use Illuminate\Auth\Access\Response;

class LeaveRequestPolicy
{
    /** Runs before every method in THIS policy. */
    public function before(User $user, string $ability): ?bool
    {
        return $user->hasRole('hr-admin') ? true : null;   // null = fall through
    }

    public function viewAny(User $user): bool
    {
        return true;   // everyone sees a (scoped) list; the query scopes rows
    }

    public function view(User $user, LeaveRequest $leaveRequest): bool
    {
        return $leaveRequest->employee->user_id === $user->id
            || $user->id === $leaveRequest->employee->manager?->user_id;
    }

    public function create(User $user): bool
    {
        return $user->employee !== null;   // service accounts can't apply for leave
    }

    public function update(User $user, LeaveRequest $leaveRequest): Response
    {
        if ($leaveRequest->status !== 'pending') {
            return Response::deny('Only pending requests can be edited.');
        }

        return $leaveRequest->employee->user_id === $user->id
            ? Response::allow()
            : Response::deny('You may only edit your own leave requests.');
    }

    public function delete(User $user, LeaveRequest $leaveRequest): bool
    {
        return $leaveRequest->employee->user_id === $user->id
            && $leaveRequest->status === 'pending';
    }

    public function restore(User $user, LeaveRequest $leaveRequest): bool
    {
        return false;   // only hr-admin via before()
    }

    public function forceDelete(User $user, LeaveRequest $leaveRequest): bool
    {
        return false;   // nobody: retention policy forbids hard deletes
    }

    /** Custom ability beyond the standard seven. */
    public function approve(User $user, LeaveRequest $leaveRequest): Response
    {
        if ($leaveRequest->employee->user_id === $user->id) {
            return Response::deny('You cannot approve your own leave.');
        }

        return $user->id === $leaveRequest->employee->manager?->user_id
            ? Response::allow()
            : Response::deny('Only the direct manager may approve.');
    }
}
```

`viewAny`/`create` receive no model (none exists yet); the other methods receive the instance. Methods are just conventions — add domain verbs like `approve`, `submit`, `void` freely.

### 4. Authorizing in Controllers and Form Requests

```php
use Illuminate\Foundation\Auth\Access\AuthorizesRequests;

class LeaveRequestController extends Controller
{
    use AuthorizesRequests;

    public function index(Request $request)
    {
        $this->authorize('viewAny', LeaveRequest::class);   // class for model-less checks

        return Inertia::render('Leave/Index', [
            'requests' => LeaveRequest::visibleTo($request->user())->paginate(20),
        ]);
    }

    public function update(UpdateLeaveRequest $request, LeaveRequest $leaveRequest)
    {
        $this->authorize('update', $leaveRequest);          // instance for model checks

        $leaveRequest->update($request->validated());

        return back()->with('success', 'Leave request updated.');
    }
}
```

`authorize` throws `AuthorizationException` → 403 (with the policy's `Response::deny` message). Alternatives: route middleware `->can('update', 'leaveRequest')` (works with route model binding), or `authorizeResource(LeaveRequest::class)` in the constructor to map all seven resource actions automatically.

Form Requests can own the check, keeping controllers clean:

```php
class ApproveLeaveRequest extends FormRequest
{
    public function authorize(): bool
    {
        // Route model binding makes the model available on the request
        return $this->user()->can('approve', $this->route('leaveRequest'));
    }

    public function rules(): array
    {
        return ['comment' => ['nullable', 'string', 'max:500']];
    }
}
```

A failed `authorize()` returns 403 before validation runs.

### 5. Extra Arguments

Policy methods can take additional parameters beyond the model — pass them as an array:

```php
public function transfer(User $user, Employee $employee, Department $target): Response
{
    if ($target->tenant_id !== $employee->tenant_id) {
        return Response::deny('Cross-tenant transfers are not allowed.');
    }

    return $user->can('manage', $target)
        ? Response::allow()
        : Response::deny('You do not manage the target department.');
}
```

```php
$this->authorize('transfer', [$employee, $targetDepartment]);
// or: $user->can('transfer', [$employee, $targetDepartment])
```

### 6. Authorization Responses with Messages

```php
$response = Gate::inspect('approve', $leaveRequest);

if ($response->allowed()) {
    // proceed
} else {
    return back()->withErrors(['authorization' => $response->message()]);
}
```

`Response::deny('...')` messages surface in the 403 page/JSON; `Response::denyWithStatus(404)` (or `denyAsNotFound()`) hides the resource's very existence — useful when even a 403 would leak that an invoice ID is valid.

### 7. Blade and Inertia: Frontend Checks

Blade (for the occasional server-rendered page):

```blade
@can('approve', $leaveRequest)
    <x-button>Approve</x-button>
@elsecan('update', $leaveRequest)
    <x-button variant="secondary">Edit</x-button>
@endcan
```

For Inertia + Vue, the server computes abilities and ships them as props. Never re-implement rules in JS:

```php
// Option A: per-resource abilities on the API resource / transform
'requests' => LeaveRequest::visibleTo($user)->paginate(20)
    ->through(fn ($lr) => [
        'id' => $lr->id,
        'status' => $lr->status,
        'starts_on' => $lr->starts_on->toDateString(),
        'can' => [
            'update'  => $user->can('update', $lr),
            'delete'  => $user->can('delete', $lr),
            'approve' => $user->can('approve', $lr),
        ],
    ]),
```

```php
// Option B: page-level abilities via Inertia::share (HandleInertiaRequests)
public function share(Request $request): array
{
    return [
        ...parent::share($request),
        'auth' => [
            'user' => $request->user()?->only('id', 'name', 'email'),
            'can' => [
                'accessAdminPanel' => $request->user()?->can('access-admin-panel') ?? false,
                'createEmployees'  => $request->user()?->can('create', Employee::class) ?? false,
            ],
        ],
    ];
}
```

```vue
<script setup lang="ts">
defineProps<{ request: { id: number; status: string; can: Record<string, boolean> } }>();
</script>

<template>
  <Button v-if="request.can.approve" @click="approve">Approve</Button>
</template>
```

The Vue check is **UX only** — it hides buttons. The controller/policy check is the security boundary; a crafted request that skips the UI must still hit `authorize()`.

## Real-World Use Cases

- **Leave approvals**: `approve` policy method enforcing "direct manager only, never self", with `Response::deny` messages surfaced in the Vue approval modal.
- **Payroll visibility**: `view` on `Payslip` restricted to the owner and payroll officers; `denyAsNotFound()` so probing IDs returns 404, not 403.
- **ERP invoice lifecycle**: custom abilities `submit`, `void`, `post` on `InvoicePolicy`, each also validating state ("posted invoices cannot be voided by non-controllers").
- **Multi-tenant SaaS**: every policy's first line compares `$user->tenant_id` to the model's `tenant_id` — authorization doubles as tenant isolation's second line of defense.
- **Admin console**: `Gate::define('access-admin-panel')` + route middleware `can:access-admin-panel` wrapping the whole route group.

## Best Practices

| Practice | Why |
|---|---|
| Policies for model verbs, Gates for app-level abilities | Predictable place for every rule |
| Return `null` (never `false`) from `before` hooks to defer | `false` hard-denies and bypasses later logic |
| Keep super-admin logic in `Gate::before`, in one place | Grepping "who bypasses checks" has one answer |
| Encode state rules in policies (`status === 'pending'`) | "May" and "may now" both belong in one reviewable spot |
| Use `Response::deny('reason')` for user-facing denials | 403s become actionable instead of mysterious |
| Authorize in controller or Form Request — pick one per action, not both | Duplicate checks drift; missing checks hide behind "the other place has it" |
| Ship abilities to Vue as computed props | One source of truth; the frontend never guesses |
| Test policies directly as plain classes | Fast unit tests: `(new LeaveRequestPolicy)->approve($manager, $lr)` |
| Combine with query scopes for lists | `viewAny` + `visibleTo($user)` scope: authorize the page, scope the rows |

## Common Mistakes

**Role checks scattered in controllers**

```php
// ❌ Unreviewable, duplicated, drifts
if ($user->role === 'manager' || $user->role === 'hr') {
    $leaveRequest->update([...]);
}
```

```php
// ✅ One named rule, checked everywhere the same way
$this->authorize('update', $leaveRequest);
```

**Returning false from before hooks**

```php
// ❌ Denies EVERY ability for non-admins — nothing else ever runs
Gate::before(fn (User $user) => $user->hasRole('super-admin'));
```

```php
// ✅ Explicit null fall-through
Gate::before(fn (User $user) => $user->hasRole('super-admin') ? true : null);
```

**Authorizing the class when you have an instance**

```php
// ❌ Checks create-level rule; ignores ownership and state of THIS record
$this->authorize('update', LeaveRequest::class);
```

```php
// ✅ The instance reaches the policy method
$this->authorize('update', $leaveRequest);
```

**Trusting frontend ability props as the boundary**

```vue
<!-- ❌ Only the button is hidden; the endpoint is wide open -->
<Button v-if="can.approve" @click="approve" />
```

```php
// ✅ The endpoint enforces it regardless of UI state
public function approve(ApproveLeaveRequest $request, LeaveRequest $leaveRequest) { ... }
// ApproveLeaveRequest::authorize() -> $this->user()->can('approve', $leaveRequest)
```

**Forgetting guests**

```php
// ❌ Policy never runs for unauthenticated users; check silently denies —
// but a nullable type quietly ALLOWS guests if you didn't mean it
public function view(?User $user, Payslip $payslip): bool
{
    return true;   // guests included!
}
```

```php
// ✅ Non-nullable by default; opt into guests deliberately
public function view(User $user, Payslip $payslip): bool { ... }
```

## Performance Considerations

- **Policy checks are in-process method calls** — nanoseconds. The cost hides in what you do inside them: lazy-loading `$leaveRequest->employee->manager` per row in a 50-row list is an N+1. Eager-load the relations your policies touch (`with('employee.manager')`).
- **Per-row `can` props multiply that cost** — computing three abilities for 50 rows runs the policy 150 times. Fine if policies read loaded attributes; deadly if each hits the database.
- **Cache expensive facts, not decisions**: memoize `$user->managedDepartmentIds()` for the request rather than caching authorization booleans that can go stale.
- **`Gate::before` runs on every check** — keep it to a property/relation already in memory (e.g. an eager-loaded roles collection, next lesson).

## Security Considerations

- **Default deny**: no policy method, no gate → `can()` returns false. Never "fix" a missing-method 403 by adding a `return true` you can't justify.
- **Authorize every route, including index/show**: list endpoints leak aggregates; pair `viewAny` with query scoping so users only ever receive their rows.
- **State belongs in the policy**: "may edit" and "may edit while pending" must live together, or a stale UI submits edits to approved records.
- **Mind `authorizeResource` gaps**: it covers the seven resource actions only — custom actions (`approve`, `export`) need their own `authorize` calls.
- **`denyAsNotFound()` for existence-sensitive resources**: payslips, salaries, disciplinary records — a 403 confirms the ID exists; a 404 doesn't.
- **Never authorize on client-supplied role/permission fields** — derive everything from the authenticated user server-side.

## Hands-On Exercises

1. **Gate warm-up**: Define `access-admin-panel` and `close-fiscal-period` gates, protect a route group with `can:` middleware, and write two unit tests using `Gate::forUser`.
2. **Full policy**: Generate `InvoicePolicy` with all seven standard methods plus `void` and `post`. Encode state rules (draft/posted/voided) and ownership. Unit-test it as a plain class — no HTTP.
3. **Form Request authorization**: Move the `approve` check into `ApproveLeaveRequest::authorize()` and prove via feature test that a manager approving their own leave gets a 403 with the policy's message.
4. **Inertia abilities**: Add per-row `can` maps to a paginated leave list and page-level abilities via `HandleInertiaRequests::share`. In Vue, render Approve/Edit/Delete buttons from props only.
5. **Super-admin bypass audit**: Implement `Gate::before` for super-admins, then write a test matrix (super-admin, hr-admin, manager, employee) × (view, update, approve, forceDelete) asserting the full expected grid.

## Mini Project

**Build "ApprovalGuard" — the authorization layer for a leave management module.**

Requirements checklist:

- [ ] `LeaveRequestPolicy` with the seven standard methods + `approve` + `reject`
- [ ] Rules: employees CRUD their own pending requests; direct managers approve/reject subordinates only; never self-approval; hr-admin full access via policy `before`; super-admin via `Gate::before`
- [ ] `Response::deny` messages for every denial path
- [ ] Controllers use Form Request authorization for approve/reject, `authorize()` elsewhere
- [ ] Index scoped with a `visibleTo($user)` query scope matching `view` logic
- [ ] Inertia props expose `can.update/delete/approve/reject` per row
- [ ] Vue page renders action buttons purely from props
- [ ] Policy unit tests (pure class) + feature tests (HTTP 403 paths + denial messages)

## Enterprise Project Example

An HRMS approval chain: `Employee` belongs to `Department`; `Department` has a manager (`Employee`). Policies read the chain, queries scope by it:

```php
// employees: id, user_id, department_id, manager_id
// leave_requests: id, employee_id, status, starts_on, ends_on, reason

class LeaveRequest extends Model
{
    public function scopeVisibleTo(Builder $query, User $user): Builder
    {
        if ($user->hasRole('hr-admin')) {
            return $query;
        }

        return $query->whereHas('employee', function (Builder $q) use ($user) {
            $q->where('user_id', $user->id)                       // own requests
              ->orWhereHas('manager', fn (Builder $m) =>
                  $m->where('user_id', $user->id));               // direct reports
        });
    }
}
```

The policy answers "may Priya approve request #88?"; the scope answers "which requests appear in Priya's inbox?". Keeping both in the model layer means the Vue inbox, the API, and the nightly reminder job all agree on visibility.

## Interview Questions

1. **Gate vs Policy — when each?**
   Gates: app-level abilities not tied to a model instance (admin panel access, feature flags). Policies: per-model-class rules for verbs on instances. Both are checked through the same `can` API.

2. **What does returning `null` from `Gate::before` mean, vs `false`?**
   `null` defers to the next layer (policy/gate); `false` immediately denies and stops evaluation. Super-admin hooks must return `true` or `null`, never `false`.

3. **Order of evaluation for `$user->can('update', $model)`?**
   `Gate::before` → policy's `before` → the policy method → (if no policy applies) a matching gate → default deny. `Gate::after` can observe/override the outcome.

4. **How do policies get discovered in Laravel 12?**
   By convention: `App\Models\Invoice` → `App\Policies\InvoicePolicy` (Policies namespace relative to the models namespace). Non-conventional locations register via `Gate::policy()`.

5. **How do you pass extra context to a policy method?**
   Array syntax: `$user->can('transfer', [$employee, $targetDepartment])` — the model first, extras after, matching the method signature.

6. **How do you return a custom message or status from a denial?**
   Return `Response::deny('message')` from the policy, or `denyWithStatus(404)` / `denyAsNotFound()` to mask existence. Retrieve without throwing via `Gate::inspect`.

7. **How does authorization reach a Vue/Inertia frontend safely?**
   The server computes booleans (`$user->can(...)`) and shares them as props — page-level via `HandleInertiaRequests::share`, row-level in transformed collections. The frontend uses them for UX only; every endpoint still calls `authorize()`.

8. **Why prefer Form Request `authorize()` for domain actions?**
   The 403 fires before validation, the check lives beside the action's input contract, and controllers stay thin — especially clean for verbs like approve/void where the request class *is* the action's definition.

## Laravel Documentation References

- https://laravel.com/docs/12.x/authorization
- https://laravel.com/docs/12.x/validation#form-request-validation
- https://laravel.com/docs/12.x/eloquent-resources
- https://laravel.com/docs/12.x/blade#authorization-directives
- https://inertiajs.com/authorization (Inertia's official pattern for shared abilities)

## Additional Resources

- *Laravel Beyond CRUD* (Spatie / Brent Roose) — actions + policies in domain-driven Laravel
- Spatie's inertia + authorization blog posts — sharing `can` maps idiomatically
- Laracasts: "Laravel Authorization" — gates/policies source walkthrough
- OWASP Authorization Cheat Sheet — default-deny, centralization, object-level checks
- Next lesson: spatie/laravel-permission — role/permission storage that plugs into these same gates
