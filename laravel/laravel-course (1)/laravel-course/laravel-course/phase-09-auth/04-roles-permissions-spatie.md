# Phase 9 · Lesson 4 — Roles & Permissions with spatie/laravel-permission

> **Phase 9 — Authentication & Authorization** · Estimated time: **5 hours**

## Learning Objectives

- [ ] Explain RBAC: roles as named bundles of permissions, and why code checks permissions, not roles
- [ ] Design a permission naming convention (`leave.approve`, `invoice.void`) that scales
- [ ] Install and configure spatie/laravel-permission; use `HasRoles` on the User model
- [ ] Assign, sync, and check roles and permissions; protect routes with the package middleware
- [ ] Implement super-admin correctly via `Gate::before`
- [ ] Explain the package's permission cache, when it resets, and multi-server implications
- [ ] Build team/tenant-scoped roles with `team_id`
- [ ] Design and seed a full HRMS permission matrix and sync abilities to Vue

## Why This Topic Exists

Gates and policies answer "may this user do this?" — but they need facts to decide with. Hard-coding those facts (`$user->is_admin`, `role === 'manager'`) works until the org chart meets reality: HR wants a "Payroll Officer who can view salaries but not edit employees," a tenant admin wants to build custom roles, and compliance wants a report of exactly who can approve invoices. Now permissions must be *data*, not code.

RBAC (role-based access control) stores that data: permissions are atomic capabilities, roles are named bundles of them, users get roles. spatie/laravel-permission is the de-facto standard implementation — battle-tested tables, caching, middleware, and it plugs straight into Laravel's `can()` so your policies from the previous lesson keep working unchanged. This lesson is how you wire it without the classic traps: role-checking in code, stale caches on multi-server fleets, and cross-tenant permission bleed.

## Theory

### 1. RBAC Concepts: Roles vs Direct Permissions

```
Permission (atomic capability)      Role (bundle)             User
─────────────────────────────       ────────────────          ──────────────
leave.view.any        ┐
leave.approve         ├──────────►  manager  ─────────────►   Priya (Manager)
employee.view.team    ┘
salary.view.any       ┐
salary.update         ├──────────►  payroll-officer ──────►   Arjun
invoice.export        ┘
```

Rules that keep RBAC sane:

1. **Code checks permissions; humans get roles.** `$user->can('leave.approve')` — never `hasRole('manager')` in business logic. Roles are re-bundled by admins; permission names are the stable API.
2. **Direct permissions are the exception**, for one-off grants ("temporarily let this auditor export invoices"). Overuse turns your ACL into a per-user snowflake farm.
3. **Permissions are verbs on resources**, named consistently:

| Convention | Example | Notes |
|---|---|---|
| `resource.action` | `leave.approve`, `invoice.void` | Recommended: sortable, groupable |
| `resource.action.scope` | `employee.view.team` vs `employee.view.any` | Encodes breadth when policies need it |
| Free-form verbs | `approve leave requests` | Readable, but breaks tooling/grouping |

Keep names lowercase, dot-separated, and enumerate them in one PHP enum or config file so typos become impossible:

```php
enum PermissionName: string
{
    case LeaveApprove   = 'leave.approve';
    case LeaveViewAny   = 'leave.view.any';
    case SalaryViewAny  = 'salary.view.any';
    case InvoiceVoid    = 'invoice.void';
    case EmployeeManage = 'employee.manage';
}
```

### 2. Installation and Setup

```bash
composer require spatie/laravel-permission
php artisan vendor:publish --provider="Spatie\Permission\PermissionServiceProvider"
php artisan migrate
```

Five tables: `permissions`, `roles`, `model_has_permissions`, `model_has_roles`, `role_has_permissions`. Then:

```php
use Spatie\Permission\Traits\HasRoles;

class User extends Authenticatable
{
    use HasApiTokens, HasRoles, Notifiable;
}
```

Key config (`config/permission.php`):

```php
'cache' => [
    'expiration_time' => \DateInterval::createFromDateString('24 hours'),
    'key' => 'spatie.permission.cache',
    'store' => 'default',        // point at redis in multi-server setups
],
'teams' => false,                // flip to true for tenant-scoped roles (§6)
```

### 3. Assigning and Checking

```php
use Spatie\Permission\Models\Permission;
use Spatie\Permission\Models\Role;

// Create
$approve = Permission::create(['name' => 'leave.approve']);
$manager = Role::create(['name' => 'manager']);

// Bundle
$manager->givePermissionTo('leave.approve', 'leave.view.any', 'employee.view.team');
$manager->syncPermissions(['leave.approve', 'leave.view.any']);   // replaces the set

// Assign to users
$user->assignRole('manager');
$user->syncRoles(['manager', 'first-aid-officer']);
$user->removeRole('manager');

// Direct (exceptional) permission
$auditor->givePermissionTo('invoice.export');
$auditor->revokePermissionTo('invoice.export');
```

Checking — the package registers every permission with Laravel's Gate, so `can()` just works:

```php
$user->can('leave.approve');                  // ✅ preferred: standard Laravel API
$user->hasPermissionTo('leave.approve');      // package API (throws if permission missing)
$user->hasAnyPermission(['leave.approve', 'leave.view.any']);
$user->hasRole('manager');                    // for UI/admin screens, not business logic
$user->getAllPermissions();                   // via roles + direct, deduplicated
```

Route protection with package middleware (aliases `role`, `permission`, `role_or_permission` are auto-registered in v6):

```php
Route::middleware(['auth', 'permission:leave.approve'])
    ->post('/leave-requests/{leaveRequest}/approve', ApproveLeaveController::class);

Route::middleware(['auth', 'role:hr-admin|payroll-officer'])   // OR semantics
    ->prefix('payroll')->group(...);
```

### 4. Super-Admin via Gate::before

Do **not** attach every permission to a super-admin role — you'd have to re-sync it whenever permissions change. Bypass checks instead:

```php
// AppServiceProvider::boot
Gate::before(function (User $user, string $ability) {
    return $user->hasRole('super-admin') ? true : null;   // null = fall through
});
```

`hasRole` here reads the cached role relation — no query storm. With this in place, super-admin passes every `can()`, every policy, and every package middleware check automatically.

### 5. How the Permission Cache Works

The package caches **all permissions and their role pivots** (not per-user assignments) in your cache store for 24h by default. Every `can()` resolves against that cached map plus the user's (Eloquent-loaded) roles.

```
┌────────────┐   first check    ┌─────────────────────────────┐
│  can(...)  │ ───────────────► │ cache: permissions + pivots │──miss──► DB (2 queries)
└────────────┘                  └─────────────────────────────┘            │
      ▲                                     │ hit                          ▼
      └────────── in-memory map ◄───────────┴──────────────────── cache put (24h)
```

The cache resets automatically when you create/update/delete roles or permissions **through the package's Eloquent models**. It does *not* reset when you:

- modify the tables with raw queries / `DB::table()` / mass SQL in seeders,
- change data directly in the database console,
- deploy code that alters permissions on another server while this one holds the old cache.

Manual reset:

```bash
php artisan permission:cache-reset
```

```php
app()->make(\Spatie\Permission\PermissionRegistrar::class)->forgetCachedPermissions();
```

**Multi-server considerations**: with the default `file`/`array` cache, each web node holds its own copy — a permission change on node A leaves node B stale for up to 24h. Point the package's `cache.store` at a shared Redis so one reset invalidates the fleet, and run `permission:cache-reset` as a deploy step whenever seeders touch permissions.

### 6. Teams: Role per Tenant

For multi-tenant SaaS ("Meera is admin of Tenant A, viewer in Tenant B"), enable teams:

```php
// config/permission.php
'teams' => true,
'team_foreign_key' => 'team_id',   // maps to your tenant id
```

The pivot tables gain a `team_id` column. You then tell the package which tenant is active — typically in middleware right after tenant resolution:

```php
class SetPermissionTeam
{
    public function handle(Request $request, Closure $next)
    {
        if ($tenant = $request->user()?->currentTenant) {
            app(\Spatie\Permission\PermissionRegistrar::class)
                ->setPermissionsTeamId($tenant->id);
        }

        return $next($request);
    }
}
```

```php
// Assign per-tenant (with the team id set as above)
$user->assignRole('tenant-admin');          // recorded for the ACTIVE team only
$user->hasRole('tenant-admin');             // true only within that team context
```

Global roles (e.g. platform staff) use a `null` team id. Gotcha: queue jobs and artisan commands don't run your middleware — set the team id explicitly before any role logic there.

### 7. Designing an HRMS Permission Matrix

Design the matrix on paper before writing a seeder. Rows are permissions, columns are roles:

| Permission | Admin | HR | Manager | Employee |
|---|---|---|---|---|
| `employee.view.any` | ✅ | ✅ | — | — |
| `employee.view.team` | ✅ | ✅ | ✅ | — |
| `employee.manage` | ✅ | ✅ | — | — |
| `leave.view.any` | ✅ | ✅ | — | — |
| `leave.view.team` | ✅ | ✅ | ✅ | — |
| `leave.apply` | ✅ | ✅ | ✅ | ✅ |
| `leave.approve` | ✅ | ✅ | ✅ | — |
| `salary.view.any` | ✅ | ✅ | — | — |
| `salary.update` | ✅ | — | — | — |
| `invoice.view.any` | ✅ | — | — | — |
| `invoice.void` | ✅ | — | — | — |
| `report.export` | ✅ | ✅ | ✅ | — |

Note `leave.approve` for Manager grants the *capability*; the `LeaveRequestPolicy` still narrows it to *their own subordinates, never self* — permissions say "may ever", policies say "may this one".

Seeding strategy — idempotent, matrix-driven, cache-aware:

```php
class RolesAndPermissionsSeeder extends Seeder
{
    private const MATRIX = [
        'admin'    => ['*'],   // expanded below; super-admin itself uses Gate::before
        'hr'       => ['employee.view.any', 'employee.view.team', 'employee.manage',
                       'leave.view.any', 'leave.view.team', 'leave.apply',
                       'leave.approve', 'salary.view.any', 'report.export'],
        'manager'  => ['employee.view.team', 'leave.view.team', 'leave.apply',
                       'leave.approve', 'report.export'],
        'employee' => ['leave.apply'],
    ];

    public function run(): void
    {
        app(\Spatie\Permission\PermissionRegistrar::class)->forgetCachedPermissions();

        $all = collect(self::MATRIX)->flatten()->reject(fn ($p) => $p === '*')
            ->merge(['salary.update', 'invoice.view.any', 'invoice.void'])
            ->unique();

        $all->each(fn (string $name) =>
            Permission::findOrCreate($name, 'web'));

        foreach (self::MATRIX as $role => $permissions) {
            Role::findOrCreate($role, 'web')->syncPermissions(
                $permissions === ['*'] ? $all->all() : $permissions
            );
        }

        app(\Spatie\Permission\PermissionRegistrar::class)->forgetCachedPermissions();
    }
}
```

`findOrCreate` + `syncPermissions` makes reruns safe: new permissions appear, removed ones detach, nothing duplicates. Run it on every deploy.

### 8. Syncing Permissions to the Vue Frontend

Ship the user's effective permission names once per page via Inertia's shared props:

```php
// app/Http/Middleware/HandleInertiaRequests.php
public function share(Request $request): array
{
    return [
        ...parent::share($request),
        'auth' => [
            'user' => $request->user()?->only('id', 'name', 'email'),
            'permissions' => $request->user()
                ?->getAllPermissions()->pluck('name')->values() ?? [],
            'roles' => $request->user()?->getRoleNames() ?? [],   // for display only
        ],
    ];
}
```

```ts
// resources/js/composables/usePermissions.ts
import { usePage } from '@inertiajs/vue3';

export function usePermissions() {
    const { auth } = usePage().props as { auth: { permissions: string[] } };

    const can = (permission: string) => auth.permissions.includes(permission);
    const canAny = (...names: string[]) => names.some(can);

    return { can, canAny };
}
```

```vue
<script setup lang="ts">
const { can } = usePermissions();
</script>

<template>
  <NavLink v-if="can('salary.view.any')" href="/payroll">Payroll</NavLink>
  <Button v-if="can('leave.approve')" @click="openApprovalModal">Approve</Button>
</template>
```

Same rule as the previous lesson: props drive UX; every endpoint still enforces middleware/policies. For record-specific rules (self-approval bans), keep using per-row `can` maps computed from policies — flat permission lists can't express them.

## Real-World Use Cases

- **HRMS org roles**: Admin/HR/Manager/Employee matrix above; managers approve team leave, payroll officers see salaries, all enforced through one seeded matrix.
- **Multi-tenant SaaS**: teams mode gives each tenant its own role instances; Tenant A's custom "Branch Auditor" role never leaks into Tenant B.
- **ERP segregation of duties**: `invoice.create` and `invoice.approve` deliberately never co-exist in one role — the matrix is the SoD compliance artifact auditors ask for.
- **Temporary elevation**: an external auditor gets direct `report.export` + `invoice.view.any` permissions with a calendar reminder to revoke — no throwaway role needed.
- **Admin role builder UI**: because roles are rows, a tenant admin screen can create roles and toggle permissions with checkboxes — impossible with hard-coded role checks.

## Best Practices

| Practice | Why |
|---|---|
| Check permissions in code, roles only in admin/display UIs | Roles are rebundled by admins; permission names are the stable contract |
| Centralize permission names in an enum/config | Typos in `can('leave.aprove')` fail silently as denials |
| Seed idempotently (`findOrCreate` + `syncPermissions`) on deploy | Environments never drift from the matrix |
| Super-admin via `Gate::before`, not a role with all permissions | No re-sync needed when permissions grow |
| Shared Redis cache store + `permission:cache-reset` on deploy | Multi-server fleets stay consistent |
| Never edit permission tables with raw SQL | Bypasses the package's cache invalidation |
| Keep the matrix in version control (seeder or config) | Access control becomes code-reviewable |
| Pair broad permissions with policy narrowing | `leave.approve` + policy "own subordinates only" |
| Guard names must match (`web` vs `api`) | Mismatched guards are the #1 "permission exists but denies" bug |
| Audit role changes (activity log on assign/revoke) | Compliance wants who granted what, when |

## Common Mistakes

**Role checks in business logic**

```php
// ❌ Breaks the moment HR wants a custom role with approval rights
if ($user->hasRole('manager') || $user->hasRole('hr')) {
    $leaveRequest->approve();
}
```

```php
// ✅ Capability check; roles stay rebundleable
if ($user->can('leave.approve')) { ... }
```

**Seeding with raw SQL, leaving the cache stale**

```php
// ❌ Package cache never learns about these rows
DB::table('permissions')->insert([['name' => 'leave.approve', 'guard_name' => 'web']]);
```

```php
// ✅ Package models (auto-invalidates) + explicit reset for safety
Permission::findOrCreate('leave.approve', 'web');
app(\Spatie\Permission\PermissionRegistrar::class)->forgetCachedPermissions();
```

**Super-admin as an all-permissions role**

```php
// ❌ Forgotten re-sync = super-admin silently missing new permissions
Role::findByName('super-admin')->syncPermissions(Permission::all());
```

```php
// ✅ Bypass, never enumerate
Gate::before(fn (User $u) => $u->hasRole('super-admin') ? true : null);
```

**Guard mismatch**

```php
// ❌ Permission created for 'web', checked under 'api' guard → GuardDoesNotMatch / denial
Permission::create(['name' => 'invoice.export']);          // guard_name = web
$user->hasPermissionTo('invoice.export', 'api');
```

```php
// ✅ Create per guard you actually check against, consistently
Permission::findOrCreate('invoice.export', 'web');
Permission::findOrCreate('invoice.export', 'api');   // only if an api guard truly checks it
```

**Forgetting the team context outside HTTP**

```php
// ❌ Queue job: no middleware ran, team id is null — assignments hit the wrong scope
$user->assignRole('tenant-admin');
```

```php
// ✅ Set the tenant explicitly in jobs/commands
app(\Spatie\Permission\PermissionRegistrar::class)->setPermissionsTeamId($tenant->id);
$user->assignRole('tenant-admin');
```

## Performance Considerations

- **The package cache eliminates per-check queries** for the permission↔role map; the remaining cost is loading each user's `roles`/`permissions` relations — eager-load them (`$users->load('roles')`) on admin lists to avoid N+1.
- **`getAllPermissions()` on every Inertia share is collection work** over cached data, but on permission-heavy systems (500+ permissions) consider caching the plucked names per user with a version key, invalidated on role change.
- **Huge `model_has_roles` tables** (millions of users) want composite indexes intact (the migration ships them) — verify they survive any custom table renames.
- **Teams mode adds `team_id` to every lookup** — negligible per query, but remember each tenant's roles are distinct rows: 10k tenants × 6 roles = 60k role rows; keep the cache store in Redis.
- **Avoid `Permission::all()` checks in loops** — resolve the user's permission name set once, test membership in memory (exactly what the Vue prop pattern does).

## Security Considerations

- **Permissions are data — protect their admin UI ferociously**: the role-editor screen is privilege-escalation-as-a-service if its own endpoints don't require something like `role.manage`.
- **Audit assign/revoke**: log actor, target, role/permission, timestamp (spatie/laravel-activitylog pairs well). Compliance frameworks require this trail.
- **Escalation via self-assignment**: never let a user edit their own roles; enforce in the role-management policy (`$actor->id !== $target->id`).
- **Tenant bleed**: in teams mode, every admin endpoint must verify the actor administers the *active* team; forgetting `setPermissionsTeamId` can read as "no roles" (fail-closed) or write to the wrong tenant (fail-open) — test both paths.
- **Stale cache is a security bug in both directions**: a revoked `salary.view.any` that lingers on node B for 24h is unauthorized access. Shared cache store + deploy-time reset is a security control, not an optimization.
- **Don't expose role internals to the frontend beyond names** — the permission list a user already has is not secret to them, but other users' assignments are.

## Hands-On Exercises

1. **Setup + matrix seed**: Install the package, write the enum of permission names and the `RolesAndPermissionsSeeder` from this lesson, and prove idempotency by running it twice and diffing the tables.
2. **Middleware + policy pairing**: Protect `POST /leave-requests/{lr}/approve` with `permission:leave.approve` *and* keep the `LeaveRequestPolicy::approve` self-approval ban. Write feature tests showing both layers firing.
3. **Cache forensics**: With two terminals, change a role's permissions via Tinker in one while a queue worker checks `can()` in the other. Observe staleness, then fix it with a shared Redis store + `permission:cache-reset`. Document timings.
4. **Teams mode**: Enable teams, build the `SetPermissionTeam` middleware, and write a test where the same user is `tenant-admin` in tenant 1 and `viewer` in tenant 2, asserting checks flip with the active team id.
5. **Role builder UI**: Build an Inertia admin page listing roles as columns and permissions (grouped by resource prefix) as rows of checkboxes, saving via `syncPermissions`. Guard it behind a `role.manage` permission and a policy forbidding self-edit.

## Mini Project

**Build "AccessMatrix" — RBAC for a four-role HRMS.**

Requirements checklist:

- [ ] Permission enum + idempotent seeder implementing the Admin/HR/Manager/Employee matrix
- [ ] `super-admin` bypass via `Gate::before`; seeded super-admin user
- [ ] Route groups protected with `permission:` middleware; domain rules in policies
- [ ] Permission cache on Redis; `permission:cache-reset` wired into the deploy script/composer script
- [ ] Inertia share of permission names + `usePermissions()` composable; nav and buttons driven by `can()`
- [ ] Role management screen (list users, syncRoles) restricted to `role.manage`, self-edit blocked
- [ ] Activity log entries on every assign/revoke
- [ ] Tests: matrix grid test (4 roles × 6 permissions), guard-mismatch regression test, cache-reset test

## Enterprise Project Example

A multi-tenant HRMS where each tenant customizes roles, on top of platform-level staff roles:

```php
// tenants: id, name, slug
// users: id, email, ... (belongs to many tenants via tenant_user)
// roles: id, name, guard_name, team_id (nullable: null = platform-level)

// Platform bootstrap (team_id = null): 'platform-support' with 'tenant.impersonate'
// Tenant bootstrap — runs when a tenant is provisioned:
class ProvisionTenantRoles
{
    public function __invoke(Tenant $tenant): void
    {
        $registrar = app(\Spatie\Permission\PermissionRegistrar::class);
        $registrar->setPermissionsTeamId($tenant->id);

        foreach (config('rbac.tenant_matrix') as $role => $permissions) {
            Role::findOrCreate($role, 'web')->syncPermissions($permissions);
        }

        $registrar->forgetCachedPermissions();
    }
}

// Middleware order matters:
// 1. auth  2. ResolveTenant (from subdomain)  3. SetPermissionTeam  4. permission:...
Route::middleware(['auth', 'tenant', 'team.permissions'])
    ->group(function () {
        Route::middleware('permission:employee.manage')
            ->resource('employees', EmployeeController::class);
    });
```

The tenant onboarding wizard then lets the tenant's owner rename or clone roles ("Branch Manager" from "manager") without any platform deploy — the matrix in `config/rbac.php` is only the starting template.

## Interview Questions

1. **Why check permissions rather than roles in code?**
   Permission names are the stable contract between code and ACL data; roles are admin-editable bundles. Role checks hard-code org structure and break when roles are renamed, split, or customized per tenant.

2. **How does spatie/laravel-permission integrate with `can()` and policies?**
   It registers a `Gate::before`-style resolver that answers abilities matching permission names. Policies still win for model abilities; permission checks and policy checks compose — middleware for capability, policy for record-level rules.

3. **What exactly does the package cache, and when does it reset?**
   The permissions table plus permission↔role pivots (not user assignments — those load via Eloquent relations). It resets on changes made through the package models, or manually via `permission:cache-reset` — not on raw SQL changes.

4. **What breaks on a multi-server fleet with file cache?**
   Each node caches independently; a permission change resets only the node that made it, leaving others stale up to `expiration_time`. Fix: shared cache store (Redis) + reset on deploy.

5. **How do teams work and what's the classic teams bug?**
   Pivot tables gain `team_id`; checks are scoped to the registrar's active team id, set per-request in middleware. The classic bug: queue jobs and artisan commands bypass middleware, so the team id is unset — set it explicitly there.

6. **Roles-with-all-permissions vs `Gate::before` for super-admin?**
   `Gate::before` returning `true` bypasses all checks with zero maintenance; an all-permission role silently loses newly added permissions until re-synced. Always the former.

7. **How would you design permission names for an ERP?**
   `resource.action[.scope]`, lowercase dot-separated (`invoice.void`, `employee.view.team`), enumerated in one enum/config, grouped by prefix in UIs, seeded idempotently — with segregation-of-duties pairs documented in the matrix.

8. **What is a guard mismatch in this package?**
   Every permission/role row has a `guard_name`; checks resolve against the user's guard. A `web` permission checked under `api` throws or denies. Keep one guard, or create rows per guard deliberately.

## Laravel Documentation References

- https://laravel.com/docs/12.x/authorization
- https://laravel.com/docs/12.x/authorization#intercepting-gate-checks
- https://laravel.com/docs/12.x/seeding
- https://laravel.com/docs/12.x/cache
- https://laravel.com/docs/12.x/middleware

## Additional Resources

- spatie/laravel-permission docs — https://spatie.be/docs/laravel-permission (read "Cache" and "Teams permissions" end to end)
- spatie/laravel-activitylog — audit trail for role/permission changes
- *Laravel Beyond CRUD* — where RBAC sits in a domain-oriented codebase
- OWASP Access Control Cheat Sheet — RBAC vs ABAC, least privilege, SoD
- Article: Spatie's "handling authorization with Inertia" posts — permission props patterns
- Alternative for comparison: `laratrust` (teams-first) — know why you'd still pick spatie
