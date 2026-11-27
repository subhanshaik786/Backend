# Phase 5 · Lesson 3 — Query Scopes & Soft Deletes

> **Phase 5 — Eloquent ORM** · Estimated time: **5 hours**

## Learning Objectives

- [ ] Write local and dynamic scopes that compose into readable, reusable query pipelines
- [ ] Implement global scopes (class-based and closure) and remove them surgically with `withoutGlobalScope`
- [ ] Explain how single-database multi-tenancy is built on global scopes — and where that isolation leaks
- [ ] Use soft deletes fluently: `withTrashed`, `onlyTrashed`, `restore`, `forceDelete`
- [ ] Solve the unique-index-vs-soft-delete conflict with production-proven patterns
- [ ] Implement cascading soft deletes and understand why the database cannot do it for you

## Why This Topic Exists

Two forces produce this lesson. First, **query duplication**: "active employees of this tenant, newest first" gets written forty times in forty controllers, and when the definition of "active" changes (say, probation now counts), you fix thirty-nine of them. Scopes name a business meaning once and let every query reuse it.

Second, **the delete key is a lie in enterprise software**. HR cannot actually erase an employee — payslips reference them, audits need them, courts subpoena them. ERP cannot erase an invoice — accounting is append-only by law in most jurisdictions. Soft deletes reconcile "the user pressed delete" with "the record must survive", at the cost of new problems: every query must now exclude the dead, unique indexes start colliding with ghosts, and related records need a story. This lesson covers both the convenience and the bill for it.

## Theory

### 1. Local Scopes

Modern Laravel 12 style uses the `#[Scope]` attribute on a protected method; the classic `scopeXxx` naming convention still works everywhere:

```php
use Illuminate\Database\Eloquent\Attributes\Scope;
use Illuminate\Database\Eloquent\Builder;

class Employee extends Model
{
    #[Scope]
    protected function active(Builder $query): void
    {
        $query->whereNull('terminated_on');
    }

    // Classic style — identical behavior, older codebases
    public function scopeRecentlyHired(Builder $query): Builder
    {
        return $query->where('hired_on', '>=', now()->subMonths(3));
    }
}

// Usage — scopes chain like any builder method:
$onboarding = Employee::active()->recentlyHired()->orderBy('hired_on')->get();
```

A scope is just a named query fragment. The naming test: if the method name reads like a line from the requirements doc (`overdue()`, `pendingApproval()`, `visibleTo($user)`), it is a good scope. If it reads like SQL (`whereStatusPending()`), you have gained nothing over the raw builder.

### 2. Dynamic Scopes

Scopes accept parameters after the builder:

```php
class LeaveRequest extends Model
{
    #[Scope]
    protected function status(Builder $query, LeaveStatus $status): void
    {
        $query->where('status', $status);
    }

    #[Scope]
    protected function overlapping(Builder $query, CarbonInterface $from, CarbonInterface $to): void
    {
        $query->where('starts_on', '<=', $to)
              ->where('ends_on', '>=', $from);
    }

    #[Scope]
    protected function forDepartment(Builder $query, Department $department): void
    {
        $query->whereHas('employee', fn (Builder $q) =>
            $q->where('department_id', $department->id)
        );
    }
}

// Conflict detection for a new request — reads like the business rule:
$conflicts = LeaveRequest::status(LeaveStatus::Approved)
    ->forDepartment($employee->department)
    ->overlapping($request->starts_on, $request->ends_on)
    ->exists();
```

### 3. Scope Composition

Scopes call other scopes; higher-level scopes encode whole policies:

```php
class Invoice extends Model
{
    #[Scope]
    protected function issued(Builder $query): void
    {
        $query->where('status', InvoiceStatus::Issued);
    }

    #[Scope]
    protected function overdue(Builder $query): void
    {
        // composition: an overdue invoice is an issued one past due
        $query->issued()->where('due_on', '<', today());
    }

    #[Scope]
    protected function chaseable(Builder $query): void
    {
        $query->overdue()
              ->where('reminders_sent', '<', 3)
              ->whereDoesntHave('disputes');
    }
}

// The dunning job is now one comprehensible line:
Invoice::chaseable()->each(fn ($invoice) => SendPaymentReminder::dispatch($invoice));
```

Also useful: conditional composition with `when()` keeps controllers free of if-chains:

```php
$employees = Employee::query()
    ->active()
    ->when($request->department_id, fn ($q, $id) => $q->where('department_id', $id))
    ->when($request->search, fn ($q, $term) => $q->whereAny(['first_name', 'last_name', 'email'], 'like', "%{$term}%"))
    ->paginate();
```

### 4. Global Scopes

A global scope applies to **every** query for the model — the tool for constraints that must never be forgotten. Class-based:

```php
use Illuminate\Database\Eloquent\Scope;

class TenantScope implements Scope
{
    public function apply(Builder $builder, Model $model): void
    {
        if ($tenantId = app(TenantContext::class)->currentId()) {
            $builder->where($model->qualifyColumn('tenant_id'), $tenantId);
        }
    }
}
```

Registering — attribute (Laravel 12), `booted()`, or closure form:

```php
use Illuminate\Database\Eloquent\Attributes\ScopedBy;

#[ScopedBy(TenantScope::class)]
class LeaveRequest extends Model
{
    // or, equivalently:
    protected static function booted(): void
    {
        static::addGlobalScope(new TenantScope);

        // closure global scope — fine for simple, single-model constraints
        static::addGlobalScope('not_archived', function (Builder $builder) {
            $builder->whereNull('archived_at');
        });
    }
}
```

Removing — surgically, per query:

```php
LeaveRequest::withoutGlobalScope(TenantScope::class)->count();     // cross-tenant admin report
LeaveRequest::withoutGlobalScope('not_archived')->get();           // by registered name
LeaveRequest::withoutGlobalScopes()->get();                        // all of them
LeaveRequest::withoutGlobalScopes([TenantScope::class])->get();    // a specific set
```

Two mechanics people miss:

- `qualifyColumn('tenant_id')` matters: an unqualified `where('tenant_id', ...)` becomes ambiguous the moment the query joins another tenant-scoped table.
- Global scopes apply to **selects, updates and deletes built through the model** (`LeaveRequest::where(...)->update(...)` is still tenant-constrained) — but **not** to `DB::table('leave_requests')` and not inside raw SQL. Every escape from Eloquent is an escape from the scope.

### 5. Global Scopes as the Multi-Tenancy Backbone

Single-database multi-tenancy is: a `tenant_id` column on every tenant-owned table + a global scope that injects `WHERE tenant_id = ?` into every model query + a creating hook that stamps the column:

```
Request ──► IdentifyTenant middleware ──► TenantContext::set($tenant)
                                              │
        ┌─────────────────────────────────────┤
        ▼                                     ▼
  TenantScope->apply()                 creating() hook
  every SELECT/UPDATE/DELETE           every INSERT gets
  gets WHERE tenant_id = ?             tenant_id stamped
```

```php
trait BelongsToTenant
{
    protected static function bootBelongsToTenant(): void
    {
        static::addGlobalScope(new TenantScope);

        static::creating(function (Model $model) {
            $model->tenant_id ??= app(TenantContext::class)->currentId()
                ?? throw new MissingTenantContextException($model::class);
        });
    }
}
```

Where the isolation leaks — the audit checklist:

1. **Raw queries and `DB::table()`** — no scope. Ban or wrap them for tenant tables.
2. **`withoutGlobalScope(TenantScope::class)`** — every call site is a potential cross-tenant read; grep for it in review, require a comment justifying each.
3. **Route model binding across tenants** — `findOrFail($id)` is scoped (good: 404 instead of another tenant's row), but only if the middleware set the context *before* binding resolves.
4. **Queue workers** — no HTTP middleware runs; jobs must carry the tenant id and re-establish `TenantContext` before touching models. Forgetting this either throws (good) or, with a nullable-context scope, silently queries **all tenants** (catastrophic). Prefer the throwing design.
5. **Relations to non-tenant models** and `belongsToMany` pivot tables need their own `tenant_id` discipline.

Packages (`stancl/tenancy`, `spatie/laravel-multitenancy`) industrialize this pattern; understanding the raw mechanics is what lets you audit them.

### 6. Soft Deletes

```php
class Employee extends Model
{
    use SoftDeletes;   // requires: $table->softDeletes(); in the migration
}
```

`SoftDeletes` is itself a global scope (`SoftDeletingScope`) plus overridden delete behavior: `delete()` sets `deleted_at = now()` instead of removing the row, and every query gains `WHERE deleted_at IS NULL`.

```php
$employee->delete();                    // soft delete
$employee->trashed();                   // true
$employee->restore();                   // deleted_at = null
$employee->forceDelete();               // real DELETE — fires forceDeleted event

Employee::withTrashed()->find($id);                  // include ghosts
Employee::onlyTrashed()->where('terminated_on', '<', $cutoff)->get();
Employee::withTrashed()->restore();                  // mass restore via query
$department->employees()->withTrashed()->get();      // relations too

// Route model binding including trashed (for a restore endpoint):
Route::patch('/employees/{employee}/restore', RestoreEmployeeController::class)
    ->withTrashed();
```

Choose soft deletes **per table, deliberately**. Business records with history value (employees, invoices, customers) — yes. High-volume append-only logs — no; use retention pruning. Pivot rows — usually no.

### 7. The Unique Index vs Soft Delete Problem

The trap: `employees.email` has a unique index. You soft-delete `priya@acme.com`, then rehire her. The INSERT collides with the ghost row — unique violation on a record "everyone deleted".

Options, with the trade-offs stated:

| Pattern | How | Trade-off |
|---|---|---|
| **NULL-friendly composite (PostgreSQL)** | Partial index: `CREATE UNIQUE INDEX ... ON employees (email) WHERE deleted_at IS NULL` | Clean and correct; PostgreSQL/SQL Server only |
| **`deleted_at` in the unique key (MySQL, broken)** | `unique(['email', 'deleted_at'])` | **Fails**: MySQL treats every NULL as distinct, so two *live* duplicates are allowed — worse than the problem |
| **Sentinel column** | `unique(['email', 'not_deleted'])` where `not_deleted` is a generated/maintained column: `1` when alive, `NULL`/`deleted_at`-derived value when trashed | Works on MySQL; needs a maintained column. A common variant stores `0` when alive and the epoch of deletion when trashed, in a `deleted_flag` bigint |
| **Mutate on delete** | `deleting` hook rewrites email to `priya@acme.com#deleted-1706...` | Simple, portable; original value must be preserved elsewhere if restore should resurrect it |

MySQL sentinel implementation sketch:

```php
Schema::table('employees', function (Blueprint $table) {
    // 0 = alive; on soft delete set to the row id (or epoch) → uniqueness restored
    $table->unsignedBigInteger('deleted_ref')->default(0);
    $table->unique(['email', 'deleted_ref']);
});

// In the model:
protected static function booted(): void
{
    static::softDeleted(fn (Employee $e) => $e->forceFill(['deleted_ref' => $e->id])->saveQuietly());
    static::restored(fn (Employee $e) => $e->forceFill(['deleted_ref' => 0])->saveQuietly());
}
```

Whatever you choose, also remember: `firstOrCreate`/`updateOrCreate` **do not see trashed rows** (the scope hides them), so they will attempt inserts that collide. Use `withTrashed()` in the lookup when the natural key can belong to a ghost.

### 8. Cascading Soft Deletes

`ON DELETE CASCADE` never fires — the parent row is not actually deleted. Children must be cascaded in application code:

```php
class Employee extends Model
{
    use SoftDeletes;

    protected static function booted(): void
    {
        static::deleted(function (Employee $employee) {
            // soft-delete owned children; runs in the same transaction if caller opened one
            $employee->leaveRequests()->delete();
            $employee->attendanceCorrections()->delete();
        });

        static::restored(function (Employee $employee) {
            // restore ONLY children trashed by the cascade window, not ones
            // deleted independently before it:
            $employee->leaveRequests()
                ->onlyTrashed()
                ->where('deleted_at', '>=', $employee->deleted_at)
                ->restore();
        });

        static::forceDeleted(function (Employee $employee) {
            $employee->leaveRequests()->forceDelete();
        });
    }
}
```

Realities to respect:

- Wrap delete + cascade in a transaction at the call site (or in the service) so a mid-cascade failure cannot leave half a family trashed.
- The restore-window trick above is an approximation; bulletproof restores record a `cascade_batch_id`. Decide how much fidelity the domain needs.
- The `deleted()` model event fires for both soft and force deletes; distinguish with `$employee->isForceDeleting()` when one handler covers both.
- Packages: `dyrynda/laravel-cascade-soft-deletes` implements the pattern declaratively.

## Real-World Use Cases

- **HRMS**: `Employee::active()`, `LeaveRequest::pendingApproval()->forManager($user)` power every dashboard; terminated employees are soft-deleted, payslips keep their FK, and the rehire flow restores with `withTrashed()->firstWhere('email', ...)`.
- **Multi-tenant SaaS**: `BelongsToTenant` trait on 40+ models; the only three `withoutGlobalScope(TenantScope::class)` call sites live in the internal admin panel and each carries a review-required comment.
- **ERP**: invoices are soft-delete-only (`forceDelete` blocked by policy); `Invoice::chaseable()` composes three scopes into the dunning job; voided invoices stay queryable for auditors via `withTrashed()`.
- **CRM**: `Lead::unassigned()->fresh(48)` feeds the round-robin assigner; deleting an `Account` cascades soft deletes to contacts and open deals but leaves closed-won history untouched by design.
- **Compliance offboarding**: GDPR erasure = `forceDelete()` path with its own approval workflow, while ordinary "remove from lists" is a soft delete.

## Best Practices

| Practice | Rationale |
|---|---|
| Name scopes after business language, not SQL | `overdue()` survives a schema change; `whereDueLtToday()` does not |
| Global scopes only for must-never-forget constraints | Tenancy, soft deletes, published-state; anything else surprises readers |
| `qualifyColumn()` inside every global scope | Joins break unqualified column references |
| Grep + justify every `withoutGlobalScope` call | Each one is a hole in the fence |
| Queue jobs re-establish tenant context explicitly; missing context throws | Silent all-tenant queries are the worst failure mode |
| Decide soft deletes per table; document why | Blanket `SoftDeletes` on everything bloats queries and indexes |
| Solve the unique-vs-trashed collision at schema design time | Retrofitting a sentinel column onto live data is painful |
| `withTrashed()` in `firstOrCreate`-style lookups on natural keys | Ghost rows still own their unique values |
| Cascade soft deletes in a transaction, mirror restore/forceDelete | Half-cascaded families are data corruption |
| Index `deleted_at` (or include it in composites) on big tables | Every query filters on it now |

## Common Mistakes

**Scope that duplicates the builder** ❌

```php
public function scopeWhereStatus(Builder $q, string $s): Builder
{
    return $q->where('status', $s);   // adds a name, hides nothing
}
```

✅

```php
#[Scope]
protected function awaitingFirstApproval(Builder $q): void
{
    $q->where('status', LeaveStatus::Pending)->whereNull('first_approved_by');
}
```

**Tenant scope with unqualified column** ❌

```php
public function apply(Builder $builder, Model $model): void
{
    $builder->where('tenant_id', $this->tenantId());  // ambiguous after any join
}
```

✅

```php
$builder->where($model->qualifyColumn('tenant_id'), $this->tenantId());
```

**Queue job querying without tenant context** ❌

```php
public function handle(): void
{
    // context is request-bound; worker has none → scope matches nothing or all
    Employee::active()->each(...);
}
```

✅

```php
public function __construct(public readonly string $tenantId) {}

public function handle(TenantContext $context): void
{
    $context->runAs($this->tenantId, fn () => Employee::active()->each(...));
}
```

**updateOrCreate blind to ghosts** ❌

```php
Employee::updateOrCreate(['email' => $row['email']], $attrs);
// unique violation when a trashed employee owns that email
```

✅

```php
$employee = Employee::withTrashed()->firstWhere('email', $row['email']);
$employee ? tap($employee)->restore()->update($attrs)
          : Employee::create([...$attrs, 'email' => $row['email']]);
```

**Expecting DB cascade on soft delete** ❌

```php
// Migration has cascadeOnDelete(); developer assumes children vanish:
$employee->delete();   // parent trashed; children UNTOUCHED (no real DELETE ran)
```

✅

```php
DB::transaction(function () use ($employee) {
    $employee->delete();   // deleted() hook soft-deletes children explicitly
});
```

## Performance Considerations

- **Soft deletes tax every query**: `deleted_at IS NULL` rides along on all of them. On large tables, composite indexes should account for it — e.g. `(tenant_id, deleted_at, status)` — or use a partial index (`WHERE deleted_at IS NULL`) on PostgreSQL, which also stays small.
- **Ghost accumulation**: trashed rows still occupy the table, its indexes and backups. Pair soft deletes with `Prunable` (previous lesson) to hard-purge past the retention horizon.
- **Global scopes run on every query build** — keep `apply()` trivial (a where clause). A scope that resolves services or hits cache per query multiplies overhead invisibly.
- **`whereHas` in scopes** compiles to correlated subqueries; on hot paths compare with a join or `whereIn` subquery via `EXPLAIN` before shipping.
- **Scope composition is free** — it manipulates one builder; there is no per-scope query cost, so compose aggressively for readability.
- **`onlyTrashed` admin screens** need the same index care as live queries — `deleted_at IS NOT NULL` with a range filter wants an index too.

## Security Considerations

- **Tenant scope is an access-control boundary**: treat `withoutGlobalScope(TenantScope::class)` like a `sudo` — code-review gate, comment requirement, and ideally a dedicated `Tenant::runAsLandlord()` API so the intent is explicit and loggable.
- **Scoped `findOrFail` = safe 404s**: with the scope active, guessing another tenant's IDs yields 404, not 403 — no existence oracle. Keep it that way by never binding models before tenant middleware runs.
- **Soft-deleted data is still data**: trashed employees remain subject to GDPR/PII obligations — encryption, access control, and eventual `forceDelete` per retention policy. "Deleted" in the UI is not "erased" to a regulator.
- **Restore is a privileged operation**: an attacker (or careless admin) restoring a terminated employee's account can resurrect access; gate `restore()`/`forceDelete()` behind their own policy abilities (`restore`, `forceDelete` in the generated policy stubs exist for this reason).
- **Trashed rows in exports**: reporting queries using `withTrashed()` can leak "deleted" records into CSVs shared outside the company. Default exports to scoped queries; make trashed inclusion an explicit, audited option.

## Hands-On Exercises

1. **Scope vocabulary**: For `Invoice`, implement `issued()`, `overdue()`, `chaseable()` (composed), and dynamic `forCustomer(Customer $c)` and `issuedBetween($from, $to)`. Rewrite three given raw-builder controller queries with them; assert identical SQL with `toRawSql()`.
2. **Closure vs class global scope**: Add a closure scope `not_archived` to `Document`, then promote it to a class-based `ArchiveScope` with a `withArchived()` local escape scope. Test that `withoutGlobalScope(ArchiveScope::class)` and `withArchived()` produce the same rows.
3. **Mini-tenancy**: Build `TenantContext` + `TenantScope` + `BelongsToTenant` (creating-hook stamping, throwing on missing context). Feature-test: two tenants, same request pattern, prove zero cross-tenant leakage on index/show/update/delete, and that a queue job without context throws rather than leaking.
4. **The rehire flow**: With a unique `employees.email` and the MySQL sentinel-column pattern, implement soft delete → rehire (restore) → hire a *different* person with the same email after force delete. All three paths must pass without unique violations.
5. **Cascading with restore window**: Implement `deleted`/`restored`/`forceDeleted` cascades from `Employee` to `LeaveRequest`. Test the tricky case: a leave request trashed *before* the employee was, which must stay trashed after the employee is restored.

## Mini Project

**"Tenant-Safe Archive & Restore" module for an HRMS.**

Requirements checklist:

- [ ] `BelongsToTenant` trait applied to `Employee`, `Department`, `LeaveRequest`; context set by middleware from the authenticated user
- [ ] Soft deletes on all three with `deleted_at` indexed
- [ ] Archive screen: `onlyTrashed()` paginated per tenant, with restore buttons gated by a `restore` policy ability
- [ ] Deleting an employee cascades (transactionally) to leave requests; restoring respects the restore window
- [ ] Rehire flow using `withTrashed()` lookup + sentinel unique pattern; covered by tests for both restore-rehire and fresh-hire-after-purge
- [ ] Landlord report `php artisan tenants:headcount` uses `withoutGlobalScope` exactly once, wrapped in a `runAsLandlord()` helper
- [ ] Static check (test greps `app/`) proving no other `withoutGlobalScope(TenantScope::class)` call sites exist
- [ ] `Prunable` purges trashed employees past 7 years, force-deleting cascaded children

## Enterprise Project Example

The composed reality — a tenant-scoped, soft-deleting `LeaveRequest` and the manager dashboard query it serves:

```php
#[ScopedBy(TenantScope::class)]
class LeaveRequest extends Model
{
    use SoftDeletes, BelongsToTenant;

    #[Scope]
    protected function pendingApproval(Builder $q): void
    {
        $q->where('status', LeaveStatus::Pending);
    }

    #[Scope]
    protected function forManager(Builder $q, Employee $manager): void
    {
        $q->whereHas('employee', fn (Builder $e) =>
            $e->where('department_id', $manager->managed_department_id));
    }

    #[Scope]
    protected function startingWithin(Builder $q, int $days): void
    {
        $q->whereBetween('starts_on', [today(), today()->addDays($days)]);
    }
}

// Controller — every invariant (tenant, not-deleted, business filters) is
// either automatic or named:
public function index(Request $request)
{
    return Inertia::render('Approvals/Index', [
        'urgent' => LeaveRequest::pendingApproval()
            ->forManager($request->user()->employee)
            ->startingWithin(7)
            ->with('employee:id,first_name,last_name,department_id')
            ->orderBy('starts_on')
            ->paginate(25),
    ]);
}
```

The generated SQL carries `tenant_id = ?` and `deleted_at IS NULL` without any controller author ever thinking about them — which is precisely the point, and precisely why the escape hatches (`withoutGlobalScope`, `withTrashed`) deserve ceremony.

## Interview Questions

1. **What distinguishes a local scope from a global scope?**
   Local scopes are opt-in named query fragments invoked explicitly per query; global scopes attach in the model's boot phase and constrain every query for that model automatically, removable only via `withoutGlobalScope(s)`.

2. **How is soft deleting implemented under the hood?**
   The `SoftDeletes` trait registers a `SoftDeletingScope` global scope adding `deleted_at IS NULL` to queries and overrides delete to an UPDATE setting `deleted_at`. `restore` nulls the column; `forceDelete` executes a real DELETE and fires `forceDeleted`.

3. **Why does single-database multi-tenancy rely on global scopes, and what are its leak vectors?**
   The scope injects `WHERE tenant_id = ?` into every model query so isolation is default, not per-developer discipline. Leaks: raw/`DB::table` queries, `withoutGlobalScope` call sites, queue jobs without re-established context, and model binding resolved before tenant middleware.

4. **Why doesn't `unique(['email', 'deleted_at'])` fix the soft-delete collision on MySQL?**
   MySQL considers NULLs distinct in unique indexes, so multiple *live* rows (all `deleted_at = NULL`) with the same email are permitted — the index stops enforcing the live-row uniqueness you actually need. Use a non-null sentinel column or a partial index on PostgreSQL.

5. **A `cascadeOnDelete` foreign key exists, yet soft-deleting the parent left children alive. Why?**
   Soft delete is an UPDATE, not a DELETE — the FK cascade never triggers. Cascading soft deletes must be implemented in application code (model events/observers), transactionally, with mirrored restore and forceDelete handling.

6. **When is `withoutGlobalScope` legitimate, and how do you govern it?**
   Cross-cutting admin/reporting (landlord dashboards, per-tenant billing aggregation) and infrastructure code. Govern by centralizing into an explicit helper (`runAsLandlord`), requiring justification comments, and testing that no ungoverned call sites exist.

7. **Why do `firstOrCreate`/`updateOrCreate` misbehave with soft deletes?**
   Their lookup query is scoped, so trashed rows are invisible; the subsequent insert collides with the ghost's unique values. Look up `withTrashed()` on natural keys and branch into restore-vs-create.

8. **What is the performance cost of adopting soft deletes on a large table?**
   Every query gains a `deleted_at IS NULL` predicate — composite indexes should incorporate it (or use partial indexes) — and trashed rows keep consuming storage, index space and backup size until pruned, so soft deletes should ship with a retention/pruning policy.

## Laravel Documentation References

- https://laravel.com/docs/12.x/eloquent#query-scopes — local, dynamic, and global scopes, `ScopedBy`, `withoutGlobalScope`
- https://laravel.com/docs/12.x/eloquent#soft-deleting — trashed queries, restore, forceDelete, pruning
- https://laravel.com/docs/12.x/routing#implicit-soft-deleted-models — `withTrashed()` route binding
- https://laravel.com/docs/12.x/queries#conditional-clauses — `when()` composition
- https://laravel.com/docs/12.x/migrations#indexes — the index side of the unique-vs-trashed problem

## Additional Resources

- Package: `stancl/tenancy` — study its scope + bootstrapper design even if you roll your own
- Package: `spatie/laravel-multitenancy` — the lighter-weight alternative, task-based context switching
- Package: `dyrynda/laravel-cascade-soft-deletes` — declarative cascading
- Article: PostgreSQL docs on partial indexes — the clean solution to unique-vs-trashed
- Book: *Multi-Tenant SaaS Architecture on AWS* (Tod Golding) — pool vs silo isolation models that map directly onto scope-vs-database tenancy
- Video: Laracon talks on multi-tenancy (search "Laracon tenancy") — real-world leak war stories
