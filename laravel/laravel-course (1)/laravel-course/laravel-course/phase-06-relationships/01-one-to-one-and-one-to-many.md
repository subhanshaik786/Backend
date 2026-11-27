# Phase 6 · Lesson 1 — One-to-One and One-to-Many Relationships

> **Phase 6 — Eloquent Relationships** · Estimated time: **4 hours**

## Learning Objectives

- [ ] Define `hasOne` / `belongsTo` pairs and explain which side owns the foreign key
- [ ] Define `hasMany` relationships and their `belongsTo` inverse
- [ ] Override foreign key and local key conventions when schemas do not follow Laravel defaults
- [ ] Use `withDefault()` to eliminate null checks on optional relations
- [ ] Retrieve a single record from a `hasMany` set with `latestOfMany`, `oldestOfMany`, and `ofMany`
- [ ] Persist related models correctly with `save`, `create`, `associate`, and `dissociate`
- [ ] Model HRMS entities (Employee, EmployeeProfile, Department, Contract) with correct relationship direction

## Why This Topic Exists

Relational databases store data in separate tables connected by foreign keys. Without an ORM, every read across tables is a manual join and every write is a manual foreign-key assignment. That code is repetitive, error-prone, and scattered.

Eloquent relationships solve this by encoding the *shape* of your data graph once, on the model, so the rest of the application can traverse it as plain object properties: `$employee->profile->tax_id`, `$department->employees`. Get the direction wrong (foreign key on the wrong table, `hasOne` where you need `belongsTo`) and you get subtle bugs: queries that return null, orphaned rows, and N+1 storms. Enterprise systems live and die by these definitions — an HRMS has dozens of them, and they must be exact.

## Theory

### 1. One-to-One: `hasOne` and `belongsTo`

A one-to-one splits a logical entity across two tables. Classic HRMS case: the `employees` table holds operational data (name, department, hire date), while `employee_profiles` holds bulky or sensitive data (tax ID, bank details, emergency contact) that most queries never need.

**The rule that decides everything: the table holding the foreign key is the `belongsTo` side.** The parent (referenced) side is `hasOne`.

```
+---------------------+          +---------------------------+
|      employees      |          |    employee_profiles      |
+---------------------+          +---------------------------+
| id (PK)             |<-------- | id (PK)                   |
| department_id (FK)  |    1..1  | employee_id (FK, UNIQUE)  |
| first_name          |          | tax_id                    |
| last_name           |          | bank_account_iban         |
| hire_date           |          | emergency_contact_name    |
+---------------------+          | emergency_contact_phone   |
                                 +---------------------------+
Employee hasOne EmployeeProfile · EmployeeProfile belongsTo Employee
```

```php
// app/Models/Employee.php
class Employee extends Model
{
    public function profile(): HasOne
    {
        return $this->hasOne(EmployeeProfile::class);
    }
}

// app/Models/EmployeeProfile.php
class EmployeeProfile extends Model
{
    public function employee(): BelongsTo
    {
        return $this->belongsTo(Employee::class);
    }
}
```

The migration must enforce one-to-one at the database level with a unique constraint — Eloquent alone will not stop a second profile row:

```php
Schema::create('employee_profiles', function (Blueprint $table) {
    $table->id();
    $table->foreignId('employee_id')
          ->unique()                       // enforces 1:1 in the database
          ->constrained()
          ->cascadeOnDelete();
    $table->string('tax_id')->nullable();
    $table->string('bank_account_iban')->nullable();
    $table->string('emergency_contact_name')->nullable();
    $table->string('emergency_contact_phone')->nullable();
    $table->timestamps();
});
```

### 2. One-to-Many: `hasMany` and its inverse

A department has many employees; each employee belongs to exactly one department. Again: `employees` carries `department_id`, so `Employee` is the `belongsTo` side.

```
+---------------------+          +---------------------+
|     departments     |          |      employees      |
+---------------------+          +---------------------+
| id (PK)             |<-------- | id (PK)             |
| name                |   1..N   | department_id (FK)  |
| cost_center_code    |          | first_name          |
| manager_id (FK)     |          | last_name           |
+---------------------+          | salary              |
                                 +---------------------+
Department hasMany Employee · Employee belongsTo Department
```

```php
class Department extends Model
{
    public function employees(): HasMany
    {
        return $this->hasMany(Employee::class);
    }
}

class Employee extends Model
{
    public function department(): BelongsTo
    {
        return $this->belongsTo(Department::class);
    }
}
```

Relationships are also query builders. You can constrain them inline:

```php
// Active employees of a department, highest paid first
$department->employees()
    ->where('status', 'active')
    ->orderByDesc('salary')
    ->get();
```

Note the difference between `->employees` (dynamic property — runs the query once, caches the Collection on the model) and `->employees()` (returns the relation as a builder for further chaining).

### 3. Foreign key conventions and overrides

Laravel derives defaults from names:

| Relation | Default foreign key | Default local/owner key |
|---|---|---|
| `Employee::profile()` (`hasOne`) | `employee_id` on `employee_profiles` | `id` on `employees` |
| `Department::employees()` (`hasMany`) | `department_id` on `employees` | `id` on `departments` |
| `Employee::department()` (`belongsTo`) | `department_id` on `employees` | `id` on `departments` |

Legacy ERP schemas rarely follow these conventions. Override explicitly:

```php
// Legacy schema: employees table uses `dept_code` referencing departments.code
class Employee extends Model
{
    public function department(): BelongsTo
    {
        // belongsTo(related, foreignKey on THIS table, ownerKey on the RELATED table)
        return $this->belongsTo(Department::class, 'dept_code', 'code');
    }
}

class Department extends Model
{
    public function employees(): HasMany
    {
        // hasMany(related, foreignKey on the RELATED table, localKey on THIS table)
        return $this->hasMany(Employee::class, 'dept_code', 'code');
    }
}
```

Memorize the argument order asymmetry: for `hasOne`/`hasMany` the second argument is the FK *on the other table*; for `belongsTo` it is the FK *on this table*. Getting these swapped is the single most common relationship bug in legacy migrations.

### 4. Default models: `withDefault()`

Optional relations produce `null`, and `null` produces `->` errors in Blade/Vue props and reports. `withDefault()` returns an unsaved model instance instead:

```php
class Employee extends Model
{
    public function profile(): HasOne
    {
        return $this->hasOne(EmployeeProfile::class)->withDefault([
            'tax_id' => null,
            'emergency_contact_name' => 'Not provided',
        ]);
    }

    public function manager(): BelongsTo
    {
        // Closure form receives the default model and the parent
        return $this->belongsTo(Employee::class, 'manager_id')
            ->withDefault(function (Employee $manager, Employee $employee) {
                $manager->first_name = 'Unassigned';
                $manager->last_name = '';
            });
    }
}
```

Now `$employee->profile->emergency_contact_name` never throws, and templates need no `?->` chains. The default model is **not persisted** — it exists in memory only. Do not call `save()` on it expecting sensible behavior without setting the foreign key first.

### 5. One-of-many: `latestOfMany`, `oldestOfMany`, `ofMany`

An employee accumulates many contracts over their tenure, but the business usually cares about *the current one*. Instead of loading the whole `hasMany` and sorting in PHP, declare a `hasOne` carved out of the `hasMany`:

```
+---------------------+          +--------------------------+
|      employees      |          |        contracts         |
+---------------------+          +--------------------------+
| id (PK)             |<-------- | id (PK)                  |
| ...                 |   1..N   | employee_id (FK)         |
+---------------------+          | starts_at                |
                                 | ends_at                  |
                                 | base_salary              |
                                 | status                   |
                                 +--------------------------+
Employee hasMany Contract · Employee hasOne Contract (latestOfMany)
```

```php
class Employee extends Model
{
    public function contracts(): HasMany
    {
        return $this->hasMany(Contract::class);
    }

    // Most recently created contract (by id/created_at)
    public function latestContract(): HasOne
    {
        return $this->hasMany(Contract::class)->one()->latestOfMany();
    }

    // First contract ever — useful for tenure calculations
    public function firstContract(): HasOne
    {
        return $this->hasMany(Contract::class)->one()->oldestOfMany('starts_at');
    }

    // Latest active contract: custom aggregate + extra constraints
    public function currentContract(): HasOne
    {
        return $this->hasMany(Contract::class)
            ->one()
            ->ofMany(
                ['starts_at' => 'max'],
                fn (Builder $query) => $query->where('status', 'active')
                                             ->whereDate('starts_at', '<=', now()),
            );
    }
}
```

Under the hood Laravel builds a correlated aggregate subquery, so these are eager-loadable (`Employee::with('currentContract')`) without loading every contract for every employee — a major win on a 10,000-employee payroll run.

### 6. Saving related models

```php
// hasOne / hasMany side — Laravel sets the FK for you
$employee->profile()->save(new EmployeeProfile(['tax_id' => 'PAN-4471X']));
$employee->contracts()->create([
    'starts_at' => '2026-08-01',
    'base_salary' => 95_000,
    'status' => 'active',
]);

// Multiple children at once
$department->employees()->saveMany([$analyst, $engineer]);

// belongsTo side — associate() sets the FK on the child, then you save
$employee->department()->associate($engineeringDept);
$employee->save();

// Remove the association (FK becomes null — column must be nullable)
$employee->department()->dissociate();
$employee->save();
```

Rules of thumb:

- `create()` accepts an attribute array and respects `$fillable` (mass assignment protection applies).
- `save()` accepts a model instance; attributes set directly on it bypass `$fillable`.
- `associate()`/`dissociate()` only set the attribute in memory — **nothing hits the database until `save()`**.
- Refreshing: after `save()` on a relation, the parent's cached relation Collection is *not* automatically updated. Call `$employee->load('contracts')` if you need the fresh set in the same request.

## Real-World Use Cases

| Scenario | Relationship | Notes |
|---|---|---|
| HRMS: employee master vs. sensitive payroll profile | `Employee hasOne EmployeeProfile` | Splits PII from operational data; profile table can carry stricter access controls and encryption |
| HRMS: org structure | `Department hasMany Employee`, `Employee belongsTo Department` | Foundation for headcount reports and approval routing |
| HRMS: contract history with a "current contract" view | `Employee hasMany Contract` + `latestOfMany` | Payroll reads only the active contract; audit reads the full history |
| ERP: invoice header/lines | `Invoice hasMany InvoiceLine` | Lines are meaningless without the header — cascade delete |
| CRM: account owner | `Account belongsTo Employee (owner)` | `withDefault()` renders "Unassigned" in pipeline views |
| SaaS: tenant branding | `Tenant hasOne BrandingSetting` + `withDefault` | New tenants render platform defaults until they customize |

## Best Practices

| Practice | Why |
|---|---|
| Always define both sides of the relationship | Inverse traversal (`$profile->employee`) and eager loading from either direction |
| Add a `unique` index on the FK for every one-to-one | Eloquent cannot prevent duplicate children; the database can |
| Declare return types (`HasOne`, `BelongsTo`, `HasMany`) | Static analysis (PHPStan/Larastan) catches direction mistakes at CI time |
| Use `withDefault()` on every optional `belongsTo`/`hasOne` rendered in UI | Kills a whole class of null-pointer bugs in views |
| Prefer `latestOfMany`/`ofMany` over `->orderBy()->first()` in loops | Eager-loadable; avoids N+1 and PHP-side sorting |
| Use `foreignId()->constrained()` in migrations | Real FK constraints stop orphaned rows that Eloquent alone allows |
| Name relations after the domain, not the mechanism | `currentContract()` reads better than `activeLatestContractRow()` |
| Decide cascade behavior per relation explicitly | `cascadeOnDelete` for owned children (invoice lines), `restrictOnDelete` for references (department with employees) |

## Common Mistakes

**Wrong side holds the relationship type** ❌

```php
// FK department_id lives on employees, so this is backwards
class Department extends Model
{
    public function employees()
    {
        return $this->belongsTo(Employee::class); // ❌ returns garbage/null
    }
}
```

✅

```php
class Department extends Model
{
    public function employees(): HasMany
    {
        return $this->hasMany(Employee::class);
    }
}
```

**Forgetting `save()` after `associate()`** ❌

```php
$employee->department()->associate($dept); // ❌ only sets attribute in memory
// request ends — nothing persisted
```

✅

```php
$employee->department()->associate($dept);
$employee->save();
```

**N+1 via dynamic property in a loop** ❌

```php
foreach (Employee::all() as $employee) {
    echo $employee->department->name; // ❌ one query per employee
}
```

✅

```php
foreach (Employee::with('department')->get() as $employee) {
    echo $employee->department->name; // 2 queries total
}
```

**Filtering the cached collection thinking it queries** ❌

```php
// Loads ALL contracts into memory, then filters in PHP
$active = $employee->contracts->where('status', 'active'); // ❌ Collection::where
```

✅

```php
$active = $employee->contracts()->where('status', 'active')->get(); // SQL WHERE
```

**One-to-one without a unique constraint** ❌

```php
$table->foreignId('employee_id')->constrained(); // ❌ allows N profiles per employee
```

✅

```php
$table->foreignId('employee_id')->unique()->constrained()->cascadeOnDelete();
```

## Performance Considerations

- **Eager load or pay per row.** `Employee::with(['department', 'currentContract'])->paginate(50)` is 3 queries. The lazy equivalent is 101. Enable `Model::preventLazyLoading(!app()->isProduction())` in `AppServiceProvider` to surface violations in development.
- **`latestOfMany` uses an aggregate subquery.** On large child tables ensure a composite index like `(employee_id, starts_at)` so the `MAX()` per group is index-resolved.
- **Foreign keys need indexes.** `foreignId()->constrained()` indexes automatically on MySQL via the FK; if you drop the constraint (some legacy DBs), add `$table->index('department_id')` yourself or every relationship query scans.
- **Select only what you need on wide parents.** `Employee::with('department:id,name')->get(['id', 'first_name', 'department_id'])` — but you *must* include the FK/PK columns or the relation silently returns null.
- **`withDefault()` allocates a model per row.** Negligible normally; on a 100k-row export, skip defaults and handle null in the exporter.

## Security Considerations

- **Mass assignment:** `create()` on a relation honors `$fillable`. Never add `employee_id` or `department_id` to `$fillable` casually — a crafted request could reassign records across departments. Set ownership keys via the relationship (`$department->employees()->create(...)`), never from request input.
- **Authorization on traversal:** `$employee->profile` bypasses any controller-level scoping. In multi-tenant apps, global scopes on *both* models (tenant_id checks) are the safety net — a relationship defined without tenant awareness can leak across tenants if the FK is forged.
- **Sensitive one-to-one tables:** the whole point of `EmployeeProfile` is isolation. Add `$hidden`/`$casts` (e.g., `'bank_account_iban' => 'encrypted'`) and a dedicated policy (`EmployeeProfilePolicy`) instead of piggybacking on `EmployeePolicy`.
- **Dissociate vs delete:** `dissociate()` nulls a FK. Verify the business allows it — an `Invoice` dissociated from its `Customer` is an audit violation, not a feature. Use `restrictOnDelete` and non-nullable FKs where the link is mandatory.

## Hands-On Exercises

1. **Warm-up:** Create `Employee` and `EmployeeProfile` models with migrations. Enforce the one-to-one at the database level. Write both relationship methods with return types and prove via tinker that `Employee::first()->profile->employee->is(Employee::first())` is true.
2. **Legacy keys:** Given a legacy table `staff` with column `dept_code` referencing `departments.code` (a string), define `Department::staff()` and `Staff::department()` with fully explicit keys. Write a test asserting the generated SQL uses `dept_code` (hint: `->toSql()`).
3. **Defaults:** Add `manager()` to `Employee` (self-referencing `belongsTo` on `manager_id`) with a closure `withDefault()` producing "Unassigned". Render a Blade/Inertia table of 20 employees where a third have no manager — zero null checks allowed in the template.
4. **One of many:** Seed each employee with 3–6 contracts across different date ranges and statuses. Implement `currentContract()` using `ofMany` with an `active` + date constraint. Assert that `Employee::with('currentContract')->get()` executes exactly 2 queries using `DB::enableQueryLog()`.
5. **Write paths:** Build an `EmployeeOnboardingService::onboard(array $data): Employee` that in a single transaction creates the employee, its profile via `profile()->create()`, the initial contract via `contracts()->create()`, and associates the department via `associate()`. Cover with a feature test asserting all four rows and the FK values.

## Mini Project

**Department Directory API** — a JSON API for org-structure browsing.

Requirements checklist:

- [ ] Migrations: `departments`, `employees` (FK + index), `employee_profiles` (unique FK), `contracts`
- [ ] `GET /api/departments` — each department with `employees_count` (no employee rows loaded)
- [ ] `GET /api/departments/{department}` — employees with their `currentContract.base_salary` (eager loaded, 3 queries max — prove with a query-count test)
- [ ] `GET /api/employees/{employee}` — includes profile (with `withDefault` so unfinished onboarding never 500s) and full contract history sorted by `starts_at`
- [ ] `PATCH /api/employees/{employee}/department` — reassigns via `associate()`, validates target department exists and is active
- [ ] Feature tests: query-count assertions, one-to-one uniqueness violation returns a DB error (asserted), reassignment audit-logged
- [ ] `Model::preventLazyLoading()` enabled in non-production

## Enterprise Project Example

In a production HRMS, the leave module hangs off these exact relations:

```
+-------------+       +-------------------+       +----------------+
| departments |1----N |     employees     |1----N | leave_requests |
+-------------+       +-------------------+       +----------------+
| id          |       | id                |       | id             |
| name        |       | department_id (FK)|       | employee_id(FK)|
| manager_id  |       | manager_id (FK)   |       | approver_id(FK)|
+-------------+       +-------------------+       | starts_on      |
                          |1                      | ends_on        |
                          |                       | status         |
                          |1                      +----------------+
                      +-------------------+
                      | employee_profiles |
                      +-------------------+
                      | employee_id (UQ)  |
                      | tax_id            |
                      +-------------------+
```

```php
class LeaveRequest extends Model
{
    public function employee(): BelongsTo
    {
        return $this->belongsTo(Employee::class);
    }

    public function approver(): BelongsTo
    {
        return $this->belongsTo(Employee::class, 'approver_id')
            ->withDefault(['first_name' => 'Pending', 'last_name' => 'Assignment']);
    }
}

class Employee extends Model
{
    public function leaveRequests(): HasMany
    {
        return $this->hasMany(LeaveRequest::class);
    }

    public function pendingLeaveRequests(): HasMany
    {
        return $this->hasMany(LeaveRequest::class)->where('status', 'pending');
    }
}

// Manager dashboard: one page, three queries
$team = Employee::query()
    ->where('manager_id', $manager->id)
    ->with(['pendingLeaveRequests', 'currentContract'])
    ->get();
```

The approver `withDefault` means the approvals inbox never crashes when routing hasn't assigned an approver yet — a real failure mode when departments reorganize mid-cycle.

## Interview Questions

1. **Which model gets `belongsTo` and which gets `hasOne`?**
   The model whose table holds the foreign key gets `belongsTo`. The referenced (parent) model gets `hasOne`/`hasMany`.

2. **What is the difference between `$employee->contracts` and `$employee->contracts()`?**
   The property executes the query once and caches a Collection on the model. The method returns the relationship object as a query builder, so you can chain constraints and control execution.

3. **How do the key arguments differ between `hasMany` and `belongsTo`?**
   `hasMany(Related::class, $foreignKeyOnRelatedTable, $localKeyOnThisTable)` versus `belongsTo(Related::class, $foreignKeyOnThisTable, $ownerKeyOnRelatedTable)`. The FK argument refers to different tables in each.

4. **What problem does `withDefault()` solve and what is a caveat?**
   It returns an in-memory model instead of null for missing relations, removing null checks from views. Caveat: the default is never persisted and is allocated per access, so it can mask genuinely missing data in exports/reports.

5. **Why prefer `latestOfMany` over `$employee->contracts->sortByDesc('created_at')->first()`?**
   `latestOfMany` is a real `hasOne` backed by an aggregate subquery: it is eager-loadable, avoids loading all children, and pushes the work to an indexed database operation instead of PHP.

6. **Does `associate()` write to the database?**
   No. It sets the foreign key attribute on the child in memory; you must call `save()` to persist.

7. **How do you enforce one-to-one integrity, given Eloquent doesn't?**
   A unique index on the foreign key column in the migration. Eloquent's `hasOne` merely takes the first matching row; the constraint prevents a second row existing.

8. **What is the difference between `save()` and `create()` on a relation regarding mass assignment?**
   `create()` builds the model from an array and runs through `$fillable` guarding; `save()` takes an already-built model whose directly assigned attributes bypassed guarding.

## Laravel Documentation References

- https://laravel.com/docs/12.x/eloquent-relationships#one-to-one
- https://laravel.com/docs/12.x/eloquent-relationships#one-to-many
- https://laravel.com/docs/12.x/eloquent-relationships#one-to-many-inverse
- https://laravel.com/docs/12.x/eloquent-relationships#has-one-of-many
- https://laravel.com/docs/12.x/eloquent-relationships#default-models
- https://laravel.com/docs/12.x/eloquent-relationships#inserting-and-updating-related-models
- https://laravel.com/docs/12.x/migrations#foreign-key-constraints

## Additional Resources

- **Book:** *Laravel: Up & Running* (Matt Stauffer) — relationships chapter for convention internals
- **Course:** *Eloquent Performance Patterns* (Jonathan Reinink) — one-of-many subqueries and eager-loading strategy
- **Video:** Laracasts — *Eloquent Relationships* series (one-to-one/one-to-many episodes)
- **Package:** `larastan/larastan` — catches relationship return-type and direction errors statically
- **Package:** `beyondcode/laravel-query-detector` — flags N+1 in development
- **Article:** Laravel News — "preventLazyLoading and strict models in production apps"
