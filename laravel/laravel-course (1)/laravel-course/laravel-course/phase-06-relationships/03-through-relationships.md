# Phase 6 · Lesson 3 — Through Relationships (hasManyThrough / hasOneThrough)

> **Phase 6 — Eloquent Relationships** · Estimated time: **3.5 hours**

## Learning Objectives

- [ ] Explain what problem `hasManyThrough` and `hasOneThrough` solve
- [ ] Wire the four key parameters correctly (two foreign keys, two local keys)
- [ ] Model `Country → Employees through Departments` and `Company → LeaveRequests through Employees`
- [ ] Use `hasOneThrough` for single-hop lookups (Employee → latest payslip's bank file, Contract → Department)
- [ ] Decide when a through-relation beats a manual join and when it does not
- [ ] Recognize the limitations: two hops max, read-only, no many-to-many segments (without packages)

## Why This Topic Exists

Data graphs are deeper than one hop. A company has employees only *through* its departments; a holding company has leave requests only *through* its employees. Without a dedicated tool you either write a join by hand every time (`employees INNER JOIN departments ON ...`) or worse, nest loops in PHP (`$country->departments->flatMap->employees` — one query per department).

`hasManyThrough` encodes the two-hop path once, on the model, and gives you back a normal relationship: eager-loadable, countable, constrainable. The distant rows behave as if they were direct children. For reporting-heavy enterprise modules (headcount by country, invoices by region, leave liability by company) this collapses entire report queries into a single declared relation.

## Theory

### 1. The shape: A → B → C

`hasManyThrough` reads: "A has many C, through B." Two conditions must hold:

1. B holds a foreign key to A (`B.a_id`)
2. C holds a foreign key to B (`C.b_id`)

HRMS example — countries, departments, employees:

```
+-------------+          +--------------------+          +---------------------+
|  countries  |          |    departments     |          |      employees      |
+-------------+          +--------------------+          +---------------------+
| id (PK) <---+----+     | id (PK) <----+     |          | id (PK)             |
| iso_code    |    +---- | country_id(FK)|    |     +--- | department_id (FK)  |
| name        |   1..N   | name          +----+----+ 1..N| first_name          |
+-------------+          | cost_center   |   (through)   | salary              |
                         +--------------------+          +---------------------+

Country --- hasManyThrough ---> Employee   (through Department)
   first key:  departments.country_id  ->  countries.id
   second key: employees.department_id ->  departments.id
```

```php
class Country extends Model
{
    public function departments(): HasMany
    {
        return $this->hasMany(Department::class);
    }

    // "A country has many employees through its departments"
    public function employees(): HasManyThrough
    {
        return $this->hasManyThrough(Employee::class, Department::class);
    }
}
```

The generated SQL is a single join:

```sql
select employees.*, departments.country_id as laravel_through_key
from employees
inner join departments on departments.id = employees.department_id
where departments.country_id = ?
```

### 2. Key wiring — the four optional parameters

Full signature:

```php
$this->hasManyThrough(
    Employee::class,      // final model (C)
    Department::class,    // intermediate model (B)
    'country_id',         // FK on the INTERMEDIATE table pointing at THIS model (B.a_id)
    'department_id',      // FK on the FINAL table pointing at the intermediate (C.b_id)
    'id',                 // local key on THIS model (A)
    'id',                 // local key on the INTERMEDIATE model (B)
);
```

Mnemonic: the parameters walk the path outward — first the hop into B, then the hop into C, then the two keys those hops point back to. Legacy example with non-standard keys:

```php
// Legacy: departments.country_iso -> countries.iso_code,
//         employees.dept_code    -> departments.code
public function employees(): HasManyThrough
{
    return $this->hasManyThrough(
        Employee::class,
        Department::class,
        'country_iso',   // departments.country_iso
        'dept_code',     // employees.dept_code
        'iso_code',      // countries.iso_code
        'code',          // departments.code
    );
}
```

Laravel 12 also offers the fluent, hard-to-misread form built from existing relations:

```php
public function employees(): HasManyThrough
{
    return $this->through('departments')->has('employees');
    // reads: through my departments() relation, their employees() relation
}
```

The fluent form reuses the key overrides already declared on `departments()` and `employees()` — define keys once, never repeat them.

### 3. Company → LeaveRequests through Employees

The relation that powers "total leave liability" dashboards:

```
+-----------+          +--------------------+          +--------------------+
| companies |          |     employees      |          |   leave_requests   |
+-----------+          +--------------------+          +--------------------+
| id (PK)   |<-------- | id (PK)            |<-------- | id (PK)            |
| name      |   1..N   | company_id (FK)    |   1..N   | employee_id (FK)   |
| ...       |          | department_id (FK) |          | starts_on          |
+-----------+          +--------------------+          | days               |
                                                       | status             |
                                                       +--------------------+
Company --- hasManyThrough ---> LeaveRequest (through Employee)
```

```php
class Company extends Model
{
    public function leaveRequests(): HasManyThrough
    {
        return $this->hasManyThrough(LeaveRequest::class, Employee::class);
    }

    public function pendingLeaveRequests(): HasManyThrough
    {
        return $this->leaveRequests()->where('leave_requests.status', 'pending');
    }
}

// Usage — all normal builder tooling works:
$company->leaveRequests()->whereYear('starts_on', 2026)->sum('days');
Company::withCount('pendingLeaveRequests')->get();
```

**Qualify column names** in constraints on through-relations (`leave_requests.status`). Both joined tables may have a `status` column and unqualified names produce ambiguous-column SQL errors — usually only in the one report that joins both, in production.

### 4. `hasOneThrough`

Same wiring, single result. Use when the far end is one row:

```
+-----------+        +--------------+        +---------------+
| contracts |        |  employees   |        |  departments  |
+-----------+        +--------------+        +---------------+
| id        | ---N..1| id           |---N..1 | id            |
| employee_id (FK)   | department_id (FK)    | name          |
+-----------+        +--------------+        +---------------+
Contract --- hasOneThrough ---> Department (through Employee)
```

Wait — that path runs *against* the FK direction (contract belongs to employee). `hasOneThrough` requires the FK chain to point *toward* A: B has `a_id`, C has `b_id`. A correct HRMS example:

```php
// Department -> its manager's user account
// employees.department_id -> departments.id (B holds FK to A)
// users.employee_id       -> employees.id   (C holds FK to B)
class Department extends Model
{
    public function managerAccount(): HasOneThrough
    {
        return $this->hasOneThrough(User::class, Employee::class)
            ->where('employees.is_manager', true);
    }
}
```

For paths that run through `belongsTo` hops (Contract → Employee → Department), a through-relation is the wrong tool — just chain: `$contract->employee->department`, eager loaded as `Contract::with('employee.department')`. This distinction — FK direction decides the tool — is the single most misunderstood point about through-relations.

### 5. When through-relations beat joins (and when they don't)

Through-relations win when:

- The path is used in more than one place — declare once, reuse everywhere.
- You need eager loading: `Country::with('employees')->get()` — impossible to express as a one-off join without hydration gymnastics.
- You need `withCount`/`withSum`-style aggregates per parent: `Country::withCount('employees')`.
- You want policy-friendly semantics: the result is a collection of real `Employee` models with casts, accessors, and relations intact.

Manual joins/query builder win when:

- You need columns from *all three* tables in one flat row (report exports) — through-relations select only the final model's columns (plus the through key).
- The path is longer than two hops (see limitations).
- You are aggregating huge datasets where model hydration is pure overhead — `DB::table(...)` with `groupBy` will be faster and lighter.

### 6. Limitations

| Limitation | Detail / workaround |
|---|---|
| Exactly two hops | A→B→C only. Deeper chains (Country → Department → Employee → LeaveRequest) need `staudenmeir/eloquent-has-many-deep` or nested eager loads |
| Read-only | No `create()`/`attach()` through the relation — Eloquent cannot know how to build the intermediate row. Write to the direct relations instead |
| No many-to-many segment | If any hop is a `belongsToMany`, native through-relations cannot traverse it (same package solves this) |
| Intermediate soft deletes ignored by default | The join happily includes rows whose intermediate is soft-deleted unless the intermediate model's `SoftDeletes` scope is applied — constrain explicitly: `->whereNull('departments.deleted_at')` if the intermediate uses soft deletes and you built the relation with raw keys |
| Distinct parents share rows | `hasManyThrough` can return the same C row once per matching B row if your schema allows it; use `->distinct()` where the path is not strictly hierarchical |

## Real-World Use Cases

| Scenario | Relation | Why through |
|---|---|---|
| HRMS: headcount by country | `Country hasManyThrough Employee via Department` | One `withCount('employees')` powers the whole geo dashboard |
| HRMS: company leave liability | `Company hasManyThrough LeaveRequest via Employee` | `->sum('days')` per company without touching employee rows |
| ERP: revenue by region | `Region hasManyThrough Invoice via Customer` | Regional finance rollups as a first-class relation |
| ERP: deliveries per supplier | `Supplier hasManyThrough Shipment via PurchaseOrder` | Supplier scorecards |
| CRM: activities per account owner team | `Team hasManyThrough Activity via Employee` | Team productivity metrics |
| SaaS: all audit events per tenant | `Tenant hasManyThrough AuditEvent via User` | Tenant-level compliance export in one relation |

## Best Practices

- Prefer the fluent `through('departments')->has('employees')` form when both hop relations already exist — key overrides live in one place.
- Always qualify column names in `where` clauses on through-relations; two tables are in play.
- Name the relation after the *result*, not the path: `Country::employees()`, not `Country::departmentEmployees()`.
- Pair every `hasManyThrough` with `withCount`/`withSum` variants in dashboards instead of loading rows to count them.
- Keep both underlying direct relations (`Country::departments()`, `Department::employees()`) defined — through-relations complement, not replace, them.
- If the intermediate model uses soft deletes, decide explicitly whether trashed intermediates should break the chain, and encode it in the relation.
- For chains deeper than two hops, reach for `staudenmeir/eloquent-has-many-deep` rather than stacking `flatMap` in PHP.

## Common Mistakes

**Collecting in PHP instead of declaring the relation** ❌

```php
// One query per department, all employees hydrated, memory blowup
$employees = $country->departments->flatMap->employees; // ❌
```

✅

```php
$employees = $country->employees()->get(); // single joined query
```

**Swapping the two foreign-key parameters** ❌

```php
return $this->hasManyThrough(
    Employee::class, Department::class,
    'department_id',  // ❌ this slot is the FK on departments, not employees
    'country_id',     // ❌ and vice versa
);
```

✅

```php
return $this->hasManyThrough(
    Employee::class, Department::class,
    'country_id',      // FK on the intermediate (departments.country_id)
    'department_id',   // FK on the final (employees.department_id)
);
```

**Unqualified column in a constraint** ❌

```php
$company->leaveRequests()->where('status', 'pending')->get();
// ❌ ambiguous if employees also has `status`
```

✅

```php
$company->leaveRequests()->where('leave_requests.status', 'pending')->get();
```

**Trying to write through the relation** ❌

```php
$country->employees()->create([...]); // ❌ which department would it belong to?
```

✅

```php
$department = $country->departments()->where('code', 'ENG-DE')->firstOrFail();
$department->employees()->create([...]);
```

**Using hasOneThrough against the FK direction** ❌

```php
// contracts belongsTo employees — FK points the wrong way for "through"
class Contract extends Model
{
    public function department(): HasOneThrough
    {
        return $this->hasOneThrough(Department::class, Employee::class); // ❌ wrong tool
    }
}
```

✅

```php
// Just chain belongsTo hops and eager load them
Contract::with('employee.department')->get();
$contract->employee->department;
```

## Performance Considerations

- **One join, not N queries** — the core win. `Country::with('employees')` runs a single joined query for all countries' employees; verify with the query log when refactoring from `flatMap` code.
- **Index the two FK columns** (`departments.country_id`, `employees.department_id`). The through join touches both; a missing index on either turns dashboards into table scans.
- **Aggregate in SQL.** `$company->leaveRequests()->sum('days')` ships one number over the wire; `$company->leaveRequests->sum('days')` hydrates every row first. On 50k leave requests that is the difference between 5 ms and 2 s.
- **`laravel_through_key` rides along** on every result row (used to match rows to parents during eager loads). Harmless, but remember it exists when selecting specific columns — keep the through key selectable or eager loading breaks.
- **Beware row multiplication.** If the "intermediate" is not strictly 1..N (denormalized schemas), the join can duplicate final rows; `distinct()` fixes correctness but can hide a schema problem worth fixing.

## Security Considerations

- **Through-relations can silently cross tenant boundaries.** `Company hasManyThrough LeaveRequest via Employee` joins two tables; if either lacks the tenant global scope (raw-key relations bypass scopes on the intermediate in some configurations), a forged company ID can expose another tenant's leave data. Always verify generated SQL includes tenant constraints on both tables in multi-tenant apps.
- **Authorization at the far end still applies.** Returning `Employee` models through `Country::employees()` does not exempt them from `EmployeePolicy`. Gate the *endpoint*, and filter columns with API Resources — geo rollups do not need salary fields.
- **Aggregate endpoints leak by inference.** A per-department `leave_days_sum` with one employee in the department discloses that individual's data. Suppress or bucket small-n aggregates in HR reporting.
- **Do not accept path keys from the client.** Endpoints like `/countries/{id}/employees` must resolve `{id}` through route-model binding with scoping (`->scopeBindings()` where applicable), not trust a raw query parameter into the relation.

## Hands-On Exercises

1. **Wire-up:** Create `Country`, `Department` (with `country_id`), and reuse `Employee`. Define `Country::employees()` both with explicit key parameters and with the fluent `through()->has()` form; assert both produce identical SQL via `->toSql()`.
2. **Legacy keys:** Model the legacy schema where `departments.country_iso` references `countries.iso_code` and `employees.dept_code` references `departments.code`. Get `Country::employees()` working and test it against seeded data.
3. **Liability report:** Implement `Company::leaveRequests()` and build a query returning each company with `pending_leave_days` (sum of `days` where status is pending) for the current year — no leave request models hydrated. Assert the query count is 1.
4. **hasOneThrough:** Implement `Department::managerAccount()` (Department → Employee(is_manager) → User) and render a department list showing each manager's email, eager loaded, with a query-count assertion.
5. **Limitation probe:** Attempt `Country → LeaveRequest` (three hops) natively; document why it fails. Then solve it two ways: (a) nested eager loading with PHP aggregation, (b) `staudenmeir/eloquent-has-many-deep`. Compare the SQL of both.

## Mini Project

**Geo Workforce Dashboard** — executive view over countries and companies.

Requirements checklist:

- [ ] Migrations/seeders: 4 countries, 10 departments, 200 employees, 800 leave requests
- [ ] `GET /api/countries` — name, `departments_count`, `employees_count` (through), average salary per country via `withAvg`
- [ ] `GET /api/countries/{country}/employees` — paginated through-relation with department name included (constrained select, qualified columns)
- [ ] `GET /api/companies/{company}/leave-summary` — total and pending leave days for a year parameter, computed in SQL
- [ ] All list endpoints proven ≤ 3 queries by tests
- [ ] One endpoint intentionally implemented with query-builder joins for a flat CSV export — with a code comment explaining why the through-relation was not used there
- [ ] README section (in-code docblock) explaining the FK chain with the ASCII diagram

## Enterprise Project Example

Regional finance rollup in an ERP — invoices reachable from a region only through customers:

```
+-----------+          +---------------+          +--------------+
|  regions  |          |   customers   |          |   invoices   |
+-----------+          +---------------+          +--------------+
| id (PK)   |<-------- | id (PK)       |<-------- | id (PK)      |
| name      |   1..N   | region_id(FK) |   1..N   | customer_id  |
| currency  |          | name          |          | total_cents  |
+-----------+          | tier          |          | status       |
                       +---------------+          | issued_on    |
                                                  +--------------+
Region --- hasManyThrough ---> Invoice (through Customer)
```

```php
class Region extends Model
{
    public function invoices(): HasManyThrough
    {
        return $this->hasManyThrough(Invoice::class, Customer::class);
    }

    public function overdueInvoices(): HasManyThrough
    {
        return $this->invoices()
            ->where('invoices.status', 'overdue');
    }
}

// Controller: quarterly revenue board, one query per aggregate
$regions = Region::query()
    ->withCount('customers')
    ->withSum(['invoices as revenue_cents' => fn ($q) =>
        $q->whereBetween('invoices.issued_on', [$quarterStart, $quarterEnd])
          ->where('invoices.status', 'paid'),
    ], 'total_cents')
    ->withCount('overdueInvoices')
    ->orderByDesc('revenue_cents')
    ->get();
```

The same pattern, with `Tenant → User → AuditEvent`, produces the tenant compliance export in a multi-tenant SaaS — one declared relation instead of a bespoke join in every report.

## Interview Questions

1. **What schema conditions must hold for `A hasManyThrough C, through B`?**
   B must hold a foreign key to A, and C must hold a foreign key to B. The FK chain points back toward A.

2. **What SQL does `hasManyThrough` generate?**
   A single `INNER JOIN` between the final and intermediate tables, filtered by the parent key on the intermediate — plus a selected `laravel_through_key` used to match rows to parents when eager loading.

3. **In `hasManyThrough(Employee::class, Department::class, $a, $b, $c, $d)`, what are the four keys?**
   `$a`: FK on the intermediate pointing at the parent (`departments.country_id`); `$b`: FK on the final pointing at the intermediate (`employees.department_id`); `$c`: parent local key; `$d`: intermediate local key.

4. **Why can't you `create()` through a `hasManyThrough`?**
   The relation is read-only because Eloquent cannot infer which intermediate row the new record should attach to. Writes go through the direct relations.

5. **When is `hasOneThrough` the wrong tool even though the path has two hops?**
   When the hops run through `belongsTo` (FKs pointing away from the start model), e.g., Contract → Employee → Department. There you chain the `belongsTo` relations and eager load `'employee.department'`.

6. **How do you traverse three or more hops, or a many-to-many segment?**
   Natively you can't; use nested eager loading with aggregation, or the `staudenmeir/eloquent-has-many-deep` package which generalizes through-chains of any length and relation type.

7. **Why qualify columns when constraining a through-relation?**
   Two tables participate in the query; shared column names (`status`, `created_at`) become ambiguous and throw SQL errors unless prefixed with the table name.

8. **Through-relation vs. manual join — give one decisive criterion for each.**
   Through-relation: you need eager loading or per-parent aggregates (`withCount`). Manual join: you need a flat row combining columns from all three tables, or hydration overhead is unacceptable at scale.

## Laravel Documentation References

- https://laravel.com/docs/12.x/eloquent-relationships#has-many-through
- https://laravel.com/docs/12.x/eloquent-relationships#has-one-through
- https://laravel.com/docs/12.x/eloquent-relationships#has-many-through-key-conventions
- https://laravel.com/docs/12.x/eloquent-relationships#aggregating-related-models
- https://laravel.com/docs/12.x/eloquent-relationships#eager-loading
- https://laravel.com/docs/12.x/queries#joins

## Additional Resources

- **Package:** `staudenmeir/eloquent-has-many-deep` — unlimited-depth through-relations, including many-to-many segments
- **Course:** *Eloquent Performance Patterns* (Jonathan Reinink) — through vs. join trade-offs with query plans
- **Video:** Laracasts — *Eloquent Relationships*: hasManyThrough episode
- **Article:** Jonathan Reinink — ordering and aggregating across distant relations with subqueries
- **Book:** *SQL Antipatterns* (Bill Karwin) — background on join fan-out and row multiplication pitfalls
