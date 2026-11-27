# Phase 6 · Lesson 2 — Many-to-Many Relationships and Pivot Tables

> **Phase 6 — Eloquent Relationships** · Estimated time: **5 hours**

## Learning Objectives

- [ ] Model `belongsToMany` relationships with correctly named pivot tables
- [ ] Expose pivot columns with `withPivot` and `withTimestamps`
- [ ] Choose correctly between `attach`, `detach`, `sync`, `syncWithoutDetaching`, and `toggle`
- [ ] Filter related records by pivot values with `wherePivot` and friends
- [ ] Build custom pivot models extending `Pivot`, with casts and model events
- [ ] Alias pivot data with `as()` for readable domain code
- [ ] Model an HRMS project-assignment matrix (Employee ↔ Project with allocation data)

## Why This Topic Exists

Some relationships are not hierarchical. An employee works on several projects; every project staffs several employees. Neither table can hold the other's foreign key without duplicating rows, so relational design demands a third table — the pivot — holding a pair of foreign keys per link.

The moment you have a pivot, the *link itself* becomes data: when was the employee assigned, at what allocation percentage, in what role? Enterprise systems constantly hang business meaning on the association rather than on either endpoint. Eloquent's `belongsToMany` plus pivot features (`withPivot`, custom pivot models, `wherePivot`) turn that third table from a plumbing detail into a first-class part of the domain. Teams that skip this end up with either duplicated columns on both sides or a "junction model" managed by hand with raw queries.

## Theory

### 1. The pivot table and naming conventions

By convention the pivot table name is the two related model names in **singular, snake_case, alphabetical order**: `Employee` + `Project` → `employee_project`. Column names are `employee_id` and `project_id`.

```
+---------------+       +------------------------+       +---------------+
|   employees   |       |    employee_project    |       |   projects    |
+---------------+       +------------------------+       +---------------+
| id (PK)       |<----- | employee_id (FK)       |       | id (PK)       |
| first_name    |  N..1 | project_id  (FK) ----->|  1..N | code          |
| last_name     |       | role                   |       | name          |
| ...           |       | allocation_percent     |       | budget        |
+---------------+       | assigned_at            |       | status        |
                        | created_at/updated_at  |       +---------------+
                        | PK (employee_id,       |
                        |     project_id)        |
                        +------------------------+
Employee belongsToMany Project (pivot: employee_project)
```

Migration — note the composite primary key preventing duplicate links:

```php
Schema::create('employee_project', function (Blueprint $table) {
    $table->foreignId('employee_id')->constrained()->cascadeOnDelete();
    $table->foreignId('project_id')->constrained()->cascadeOnDelete();
    $table->string('role')->default('contributor');
    $table->unsignedTinyInteger('allocation_percent')->default(100);
    $table->timestamp('assigned_at')->nullable();
    $table->timestamps();

    $table->primary(['employee_id', 'project_id']);
    $table->index('project_id'); // reverse-direction lookups
});
```

If the business allows the *same pair twice* (e.g., an employee re-joining a project in a new role), use `$table->id()` plus a scoped unique index instead of the composite PK.

### 2. Defining `belongsToMany` on both sides

```php
class Employee extends Model
{
    public function projects(): BelongsToMany
    {
        return $this->belongsToMany(Project::class)
            ->withPivot(['role', 'allocation_percent', 'assigned_at'])
            ->withTimestamps();
    }
}

class Project extends Model
{
    public function employees(): BelongsToMany
    {
        return $this->belongsToMany(Employee::class)
            ->withPivot(['role', 'allocation_percent', 'assigned_at'])
            ->withTimestamps();
    }
}
```

Non-conventional table or keys? Every part is overridable:

```php
// Legacy: junction table `proj_staff` with `staff_no` and `proj_code`
return $this->belongsToMany(
    Project::class,
    'proj_staff',    // pivot table
    'staff_no',      // FK for THIS model on the pivot
    'proj_code',     // FK for the RELATED model on the pivot
    'employee_no',   // parent key on this model's table
    'code',          // related key on the related table
);
```

Key facts:

- `withPivot` is mandatory for any extra column you want to read — undeclared pivot columns are simply absent from `$model->pivot`.
- `withTimestamps()` requires the pivot table to actually have `created_at`/`updated_at`, and makes `attach`/`sync` maintain them.
- Access pattern: `$project->employees->first()->pivot->allocation_percent`.

### 3. Attaching, detaching, syncing, toggling

```php
// attach — insert pivot rows (with pivot attributes)
$employee->projects()->attach($project->id, [
    'role' => 'tech_lead',
    'allocation_percent' => 60,
    'assigned_at' => now(),
]);

// attach many with per-row attributes
$employee->projects()->attach([
    $erpRollout->id  => ['role' => 'tech_lead', 'allocation_percent' => 60],
    $crmMigration->id => ['role' => 'reviewer', 'allocation_percent' => 20],
]);

// detach — remove specific links, or all
$employee->projects()->detach($project->id);
$employee->projects()->detach(); // removes ALL of this employee's assignments

// sync — make the pivot match EXACTLY this set (detaches everything else)
$employee->projects()->sync([
    $erpRollout->id   => ['allocation_percent' => 80],
    $dataWarehouse->id => ['allocation_percent' => 20],
]);

// syncWithoutDetaching — upsert links, never remove existing ones
$employee->projects()->syncWithoutDetaching([
    $auditPrep->id => ['role' => 'advisor', 'allocation_percent' => 10],
]);

// toggle — attach if missing, detach if present (favorite/watch semantics)
$employee->projects()->toggle([$innovationLab->id]);
```

Decision table:

| Operation | Adds | Removes | Updates existing pivot attrs | Typical UI |
|---|---|---|---|---|
| `attach` | yes (duplicates possible!) | no | no | "Add member" button |
| `detach` | no | listed (or all) | — | "Remove member" |
| `sync` | yes | everything not listed | yes | Checkbox list / multi-select save |
| `syncWithoutDetaching` | yes | no | yes | Bulk import, incremental grant |
| `toggle` | if absent | if present | no | Star/watch toggle |

`sync` returns `['attached' => [...], 'detached' => [...], 'updated' => [...]]` — log this in enterprise apps; it is a ready-made audit payload.

**Warning:** `attach` does not check for existing rows. Without a composite PK/unique index you will get duplicate assignments from double-clicked submit buttons. The constraint plus `syncWithoutDetaching` is the safe pairing.

### 4. Filtering by pivot columns

```php
// Employees on this project at >= 50% allocation
$project->employees()
    ->wherePivot('allocation_percent', '>=', 50)
    ->get();

// Tech leads only
$project->employees()->wherePivot('role', 'tech_lead')->get();

// Multiple values
$project->employees()->wherePivotIn('role', ['tech_lead', 'architect'])->get();

// Null / not null / between
$project->employees()->wherePivotNull('assigned_at')->get();
$project->employees()->wherePivotBetween('allocation_percent', [25, 75])->get();

// Order by pivot column
$project->employees()->orderByPivot('allocation_percent', 'desc')->get();
```

`wherePivot` constrains the *pivot* table; a plain `where('status', 'active')` on the same chain constrains the *related* table. You can combine both freely — Eloquent qualifies the columns correctly.

### 5. Custom pivot models — `ProjectAssignment`

When the pivot carries real behavior (casts, events, its own relations), promote it to a model extending `Pivot`:

```php
use Illuminate\Database\Eloquent\Relations\Pivot;

class ProjectAssignment extends Pivot
{
    protected $table = 'employee_project';

    protected function casts(): array
    {
        return [
            'assigned_at' => 'datetime',
            'allocation_percent' => 'integer',
            'role' => AssignmentRole::class,   // enum cast on a pivot
        ];
    }

    protected static function booted(): void
    {
        static::created(function (ProjectAssignment $assignment) {
            // Notify the PM, write to the audit trail, etc.
            AssignmentAudit::record('assigned', $assignment);
        });

        static::deleted(function (ProjectAssignment $assignment) {
            AssignmentAudit::record('unassigned', $assignment);
        });
    }
}
```

Wire it in with `using()`:

```php
class Employee extends Model
{
    public function projects(): BelongsToMany
    {
        return $this->belongsToMany(Project::class)
            ->using(ProjectAssignment::class)
            ->withPivot(['role', 'allocation_percent', 'assigned_at'])
            ->withTimestamps();
    }
}
```

**Critical caveat:** pivot model events (`created`, `deleted`) fire only when the pivot row travels through the pivot model. `attach()`/`detach()`/`sync()` use bulk queries and **do not fire pivot model events** in most paths. If the audit trail must be bulletproof, either query and delete pivot models individually (`ProjectAssignment::where(...)->get()->each->delete()`) or write the audit in the service layer around the `sync` result — do not trust pivot events for compliance-grade logging.

If your pivot table has its own auto-incrementing `id`, set `public $incrementing = true;` on the pivot model.

### 6. Aliasing the pivot with `as()`

`->pivot` is meaningless to domain readers. Alias it:

```php
public function projects(): BelongsToMany
{
    return $this->belongsToMany(Project::class)
        ->using(ProjectAssignment::class)
        ->as('assignment')
        ->withPivot(['role', 'allocation_percent', 'assigned_at'])
        ->withTimestamps();
}
```

```php
foreach ($employee->projects as $project) {
    echo "{$project->name}: {$project->assignment->allocation_percent}% as {$project->assignment->role->value}";
}
```

The alias also changes the JSON key when serializing to Inertia/API responses — `"assignment": {...}` instead of `"pivot": {...}` — which keeps your Vue props self-documenting.

## Real-World Use Cases

| Scenario | Relationship | Pivot data |
|---|---|---|
| HRMS: project staffing matrix | `Employee ↔ Project` | role, allocation_percent, assigned_at |
| HRMS: training compliance | `Employee ↔ TrainingCourse` | completed_at, score, certificate_url |
| HRMS: skill inventory | `Employee ↔ Skill` | proficiency_level, verified_by |
| ERP: supplier catalog | `Supplier ↔ Product` | unit_price, lead_time_days, min_order_qty |
| CRM: deal team | `Employee ↔ Deal` | commission_split_percent |
| SaaS: workspace membership | `User ↔ Tenant` | role, invited_by, joined_at — the backbone of multi-tenant authorization |
| SaaS: feature entitlements | `Tenant ↔ Feature` | enabled_at, limit_value |

## Best Practices

| Practice | Why |
|---|---|
| Composite PK or unique index on `(fk1, fk2)` | Prevents duplicate links from `attach` races and double submits |
| Follow the alphabetical singular naming convention unless legacy forces otherwise | Zero-config relations; every Laravel dev can find the table |
| Declare every readable pivot column in `withPivot` | Undeclared columns silently disappear — a classic "why is it null" bug |
| Use `sync` only when the input represents the complete set | Partial input + `sync` silently detaches everything else |
| Promote to a custom Pivot model once the pivot has casts, events, or 3+ columns | Keeps behavior on the association where it belongs |
| Alias with `as()` in domain-heavy code | `$project->assignment->role` reads like the business talks |
| Audit `sync()` return values in enterprise flows | attached/detached/updated arrays are a free change log |
| Index the second FK column separately | The composite PK only accelerates lookups starting with its first column |

## Common Mistakes

**Reading pivot columns without declaring them** ❌

```php
return $this->belongsToMany(Project::class); // ❌ no withPivot
// later:
$project->pivot->allocation_percent; // null — column never selected
```

✅

```php
return $this->belongsToMany(Project::class)
    ->withPivot(['role', 'allocation_percent']);
```

**Using `sync` with partial input** ❌

```php
// UI sends only the one project the user just added
$employee->projects()->sync([$newProject->id]); // ❌ silently detaches all others
```

✅

```php
$employee->projects()->syncWithoutDetaching([$newProject->id]);
```

**`attach` in a loop creating duplicates** ❌

```php
foreach ($request->project_ids as $id) {
    $employee->projects()->attach($id); // ❌ re-runs create duplicates, N queries
}
```

✅

```php
$employee->projects()->syncWithoutDetaching($request->validated('project_ids'));
```

**Trusting pivot model events under `sync`** ❌

```php
// ProjectAssignment::deleted event writes the audit row…
$employee->projects()->sync([]); // ❌ bulk delete — event may never fire
```

✅

```php
$changes = $employee->projects()->sync([]);
AssignmentAudit::recordBulk('unassigned', $employee, $changes['detached']);
```

**Wrong FK order in a manual `belongsToMany`** ❌

```php
// On Employee — arguments reversed
return $this->belongsToMany(Project::class, 'employee_project',
    'project_id', 'employee_id'); // ❌ relatedPivotKey and foreignPivotKey swapped
```

✅

```php
return $this->belongsToMany(Project::class, 'employee_project',
    'employee_id',   // FK of the declaring model (Employee)
    'project_id');   // FK of the related model (Project)
```

## Performance Considerations

- **Eager load as usual:** `Project::with('employees')->get()` is 2 queries regardless of pivot columns. Pivot data rides along in the same query via extra selected columns.
- **Do not load the relation to count it.** `Project::withCount('employees')` beats `$project->employees->count()` by orders of magnitude on big rosters.
- **`sync` with large sets:** Laravel diffs current vs. desired IDs in PHP and issues targeted insert/update/delete statements. For 10k+ links (bulk imports), bypass Eloquent and use `DB::table('employee_project')->upsert(...)` in chunks.
- **Index both directions.** Composite PK `(employee_id, project_id)` serves employee→projects; the extra `index('project_id')` serves project→employees. Missing the second index makes one direction a full scan.
- **Pivot casts have per-row cost.** An enum cast on 50k pivot rows in a report loop is measurable; select aggregates in SQL instead of hydrating models for pure statistics.
- **`wherePivotIn` with huge ID lists** builds giant `IN` clauses; chunk the IDs or join against a temp table for five-figure lists.

## Security Considerations

- **Validate IDs before `sync`/`attach`.** Attaching arbitrary request IDs lets a user link themselves to any project. Validate with tenant-scoped rules: `Rule::exists('projects', 'id')->where('tenant_id', $tenant->id)`.
- **Pivot rows are authorization data in SaaS.** `tenant_user.role` decides what a user may do; treat writes to that pivot as privileged operations behind policies (`can('manageMembers', $tenant)`), never as a side effect of a generic profile update.
- **Mass assignment on pivot attributes.** `attach($id, $request->all())` lets a client set `role => 'admin'`. Whitelist pivot attributes explicitly from validated input.
- **Detach on offboarding.** When an employee leaves, `detach()` alone destroys the historical record. Compliance-driven domains should soft-delete or archive pivot rows (custom pivot model with `SoftDeletes`) rather than hard-detaching.
- **Cascade deletes on pivots are correct** (`cascadeOnDelete` on both FKs) — an assignment without either endpoint is meaningless — but pair them with pre-delete archiving if history matters.

## Hands-On Exercises

1. **Foundations:** Create `Project`, the `employee_project` pivot migration with composite PK and pivot columns (`role`, `allocation_percent`, `assigned_at`), and `belongsToMany` on both models with `withPivot` + `withTimestamps`. Verify pivot data round-trips in tinker.
2. **Sync semantics:** Write three tests demonstrating the difference between `sync`, `syncWithoutDetaching`, and `toggle` on the same starting data. Assert on the arrays each method returns.
3. **Pivot filtering:** Build a query returning, for a given project, only employees with `allocation_percent >= 50` AND employee `status = 'active'`, ordered by pivot allocation descending. Inspect the SQL and identify which WHERE clauses target which table.
4. **Custom pivot:** Promote the pivot to `ProjectAssignment` with an `AssignmentRole` enum cast and a `created` event that writes an `assignment_audits` row. Prove the event fires when creating via the pivot model, and document (in a test) whether it fires via `attach`.
5. **Capacity guard:** Implement `AssignmentService::assign(Employee $e, Project $p, int $percent)` that rejects the assignment if the employee's summed `allocation_percent` across active projects would exceed 100. Make it race-safe (lock or unique-constraint strategy) and test the overallocation path.

## Mini Project

**Project Staffing Board** — Inertia + Vue screen for a PMO.

Requirements checklist:

- [ ] Board lists projects with member count and total allocated percent (`withCount` / `withSum` on the pivot via a dedicated relation)
- [ ] Project detail: members with role badge and allocation, sourced through `as('assignment')` so Vue props read `assignment.role`
- [ ] Add-member modal: multi-select of unassigned employees; saves with `syncWithoutDetaching` and per-row pivot attrs
- [ ] Inline allocation editor: `updateExistingPivot($employeeId, ['allocation_percent' => $value])`
- [ ] Remove member with confirmation; audit row written from the service layer using the operation's return value
- [ ] Duplicate-assignment attempts blocked by the composite PK and surfaced as a validation error, not a 500
- [ ] Feature tests covering every mutation path and a query-count test for the board page

## Enterprise Project Example

Multi-tenant SaaS membership is the highest-stakes many-to-many you will ship — the pivot IS the authorization model:

```
+-----------+       +----------------------+       +-----------+
|   users   |       |     tenant_user      |       |  tenants  |
+-----------+       +----------------------+       +-----------+
| id (PK)   |<----- | user_id (FK)         |       | id (PK)   |
| name      |  N..1 | tenant_id (FK) ----->|  1..N | name      |
| email     |       | role                 |       | plan      |
+-----------+       | invited_by (FK users)|       +-----------+
                    | joined_at            |
                    | PK (user_id,         |
                    |     tenant_id)       |
                    +----------------------+
User belongsToMany Tenant (pivot: tenant_user, custom pivot Membership)
```

```php
class Membership extends Pivot
{
    protected $table = 'tenant_user';

    protected function casts(): array
    {
        return ['role' => TenantRole::class, 'joined_at' => 'datetime'];
    }
}

class User extends Authenticatable
{
    public function tenants(): BelongsToMany
    {
        return $this->belongsToMany(Tenant::class)
            ->using(Membership::class)
            ->as('membership')
            ->withPivot(['role', 'invited_by', 'joined_at'])
            ->withTimestamps();
    }

    public function isAdminOf(Tenant $tenant): bool
    {
        return $this->tenants()
            ->wherePivot('role', TenantRole::Admin)
            ->whereKey($tenant->id)
            ->exists();
    }
}

// Inviting a member — pivot attrs from the service, never the request
$tenant->users()->attach($invitee->id, [
    'role' => TenantRole::Member,
    'invited_by' => $inviter->id,
    'joined_at' => now(),
]);
```

Every authorization check in the app ultimately reads `membership.role` off this pivot; the composite PK guarantees a user cannot hold two conflicting roles in one tenant.

## Interview Questions

1. **How does Laravel derive the default pivot table name?**
   The two related model names in singular snake_case, joined in alphabetical order: `Employee` + `Project` → `employee_project`.

2. **Why do extra pivot columns come back null even though they exist in the table?**
   They were not declared in `withPivot`, so Eloquent never selects them. Only declared columns (plus the keys) are hydrated onto the pivot object.

3. **`sync` vs `syncWithoutDetaching` — when is each correct?**
   `sync` when the input is the complete desired set (checkbox list save) — it detaches anything absent. `syncWithoutDetaching` when the input is incremental (add/import) — it upserts without removing.

4. **What does `sync` return and why is it useful?**
   An array with `attached`, `detached`, and `updated` ID lists — effectively a diff, ideal for audit logging and cache invalidation.

5. **When should you create a custom pivot model?**
   When the association itself has behavior: attribute casts (enums, datetimes), model events, its own relationships, or soft deletes. Wire it with `using()`.

6. **Why might a `deleted` event on a custom pivot model never fire?**
   `detach`/`sync` issue bulk delete queries that bypass model instantiation, so pivot model events are skipped. Compliance logging must hook the service layer or delete pivot models individually.

7. **What does `as('assignment')` change?**
   The accessor name (`$model->assignment` instead of `$model->pivot`) and the serialized JSON key — improving readability of code and API payloads.

8. **How do you prevent duplicate pivot rows at the database level, and why isn't `attach` enough?**
   A composite primary key or unique index on `(fk1, fk2)`. `attach` performs a blind insert with no existence check, so concurrent or repeated calls create duplicates without the constraint.

## Laravel Documentation References

- https://laravel.com/docs/12.x/eloquent-relationships#many-to-many
- https://laravel.com/docs/12.x/eloquent-relationships#retrieving-intermediate-table-columns
- https://laravel.com/docs/12.x/eloquent-relationships#filtering-queries-via-intermediate-table-columns
- https://laravel.com/docs/12.x/eloquent-relationships#defining-custom-intermediate-table-models
- https://laravel.com/docs/12.x/eloquent-relationships#updating-many-to-many-relationships
- https://laravel.com/docs/12.x/eloquent-relationships#syncing-associations
- https://laravel.com/docs/12.x/migrations#creating-indexes

## Additional Resources

- **Course:** *Eloquent Performance Patterns* (Jonathan Reinink) — pivot aggregation and many-to-many query strategy
- **Video:** Laracasts — *Eloquent Relationships*: many-to-many and pivot episodes
- **Article:** Laravel News — custom pivot models and when bulk operations skip events
- **Package:** `spatie/laravel-permission` — production-grade study of role/permission many-to-many design
- **Package:** `staudenmeir/eloquent-eager-limit` — limiting eager-loaded many-to-many sets per parent
- **Book:** *Battle Ready Laravel* (Ash Allen) — auditing and hardening relationship write paths
