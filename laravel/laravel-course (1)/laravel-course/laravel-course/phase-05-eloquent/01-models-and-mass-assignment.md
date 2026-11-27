# Phase 5 · Lesson 1 — Model Anatomy & Mass Assignment

> **Phase 5 — Eloquent ORM** · Estimated time: **5 hours**

## Learning Objectives

- [ ] Understand every convention a model relies on — table name, keys, timestamps, connection — and when to override each
- [ ] Explain why mass assignment vulnerabilities happen and configure `$fillable`/`$guarded` correctly
- [ ] Use `forceFill`, `unguard`, and know their legitimate (rare) uses and their traps
- [ ] Control serialization with `$hidden`, `$visible`, `makeVisible`, and `makeHidden`
- [ ] Choose the right retrieval/persistence method: `find`, `firstOrCreate`, `updateOrCreate`, `upsert`, and friends
- [ ] Set up model pruning for data-retention policies

## Why This Topic Exists

Eloquent is an Active Record ORM: each model class maps to a table, each instance to a row. That mapping runs on conventions, and enterprises break conventions constantly — legacy table names, non-standard keys, multiple databases. You must know the dials.

Mass assignment exists because writing `$employee->first_name = $request->first_name;` for thirty columns is miserable, so Laravel lets you pass an array. The vulnerability exists because attackers can add fields to that array. In 2012 a researcher committed to the Rails repository by mass-assigning a public key — the same class of bug ships in Laravel apps today as `Employee::update($request->all())` quietly accepting `salary` or `is_admin` from a tampered form. This lesson makes the failure mechanism obvious so the defenses feel inevitable rather than ritual.

Finally, serialization control (`$hidden`) exists because models flow to JSON — through APIs and Inertia props — and an HR system that serializes `Employee` with `ssn` and `base_salary` into page props has leaked payroll data to the browser dev tools of every logged-in user.

## Theory

### 1. Model Anatomy and Conventions

A model with every commonly-overridden property, annotated:

```php
class Employee extends Model
{
    use HasFactory, SoftDeletes;

    // Convention: snake_case plural of class name → 'employees'.
    // Override for legacy tables only.
    protected $table = 'employees';

    // Convention: 'id', auto-incrementing int. (Details in Lesson 5.)
    protected $primaryKey = 'id';
    public $incrementing = true;
    protected $keyType = 'int';

    // Convention: created_at / updated_at managed automatically.
    public $timestamps = true;
    const CREATED_AT = 'created_at';   // rename for legacy schemas
    const UPDATED_AT = 'updated_at';

    // Convention: default connection. Override to pin the model elsewhere.
    protected $connection = 'mysql';

    // Default attribute values for a fresh (unsaved) instance
    protected $attributes = [
        'employment_type' => 'full_time',
        'annual_leave_days' => 20,
    ];

    // Eager-load these relations on every query (use sparingly)
    protected $with = [];

    // How many rows per page when paginate() is called without an argument
    protected $perPage = 25;
}
```

Convention pitfalls worth memorizing:

- `Person` → `people` (Laravel pluralizes properly), `AttendanceLog` → `attendance_logs`.
- A model in a subnamespace still maps by class basename: `App\Models\Hr\Employee` → `employees`.
- `$timestamps = false` for pure pivot-like or append-only tables (e.g., raw `attendance_punches` fed by a device) — but then `latest()` needs an explicit column.
- `$connection` interacts with transactions: `DB::transaction()` uses the **default** connection; a model on another connection is *not* covered by it. Use `DB::connection('other')->transaction(...)` for those.

### 2. Why Mass Assignment Vulnerabilities Happen

The mechanism, step by step:

```
1. Blade/Vue form has: first_name, last_name, email
2. Controller does:    Employee::create($request->all());
3. Attacker adds a field in dev tools: <input name="base_salary" value="999999">
4. $request->all() now contains base_salary
5. Without protection, Eloquent writes every key it is handed
   → attacker sets their own salary
```

The vulnerability is **trusting the shape of user input**. The form defines what you *expect*; the request contains whatever the client *sends*. Mass assignment protection is Eloquent's allowlist between the two.

```php
// The guard
protected $fillable = [
    'first_name', 'last_name', 'email', 'department_id', 'hired_on',
];
// base_salary intentionally absent — set it via explicit code paths only:
// $employee->base_salary = $approvedSalary; $employee->save();
```

`$guarded` is the inverse — a denylist:

```php
protected $guarded = ['id', 'base_salary', 'is_admin'];
// or the footgun:
protected $guarded = [];   // EVERYTHING mass assignable
```

**Fillable vs guarded — the enterprise ruling:** use `$fillable`. A denylist fails open: add a sensitive `bonus_percent` column next sprint and forget to add it to `$guarded`, and it is instantly mass-assignable. An allowlist fails closed: forget to add a new safe column and you get an obvious bug (`MassAssignmentException` in strict mode, or a silently missing value) instead of a silent vulnerability.

Even better: stop passing `$request->all()` entirely. `$request->validated()` from a Form Request contains only keys your validation rules named — a second, independent allowlist:

```php
public function store(StoreEmployeeRequest $request)
{
    $employee = Employee::create($request->validated());
}
```

Defense in depth is validation allowlist **and** `$fillable` — either alone can be undermined by a future refactor.

### 3. forceFill, Unguarding, and Strictness

```php
// forceFill: bypasses $fillable for THIS call. Legitimate inside trusted,
// non-user-input code paths — e.g., a payroll adjustment service:
$employee->forceFill([
    'base_salary' => $adjustment->newSalary,
    'salary_reviewed_at' => now(),
])->save();

// Model::unguard() — disables protection globally until reguard().
// Occasionally seen in seeders; dangerous anywhere else because it is
// process-global state:
Model::unguard();
// ... seeding ...
Model::reguard();
```

`forceFill` with user input is the same vulnerability with extra steps — `$employee->forceFill($request->all())` deletes every protection this lesson describes. Grep for `forceFill(` in code review.

Strict mode (put in `AppServiceProvider::boot`, non-production):

```php
Model::shouldBeStrict(! app()->isProduction());
// enables: preventLazyLoading, preventSilentlyDiscardingAttributes,
//          preventAccessingMissingAttributes
```

`preventSilentlyDiscardingAttributes` turns "I passed `hired_on` but it never saved because it wasn't fillable" from a two-hour debugging session into an immediate exception in development.

### 4. Hidden vs Visible — Serialization Control

`toArray()`/`toJson()` run whenever a model is returned from a route, passed as an Inertia prop, or queued in a payload. `$hidden` strips attributes at that boundary:

```php
class Employee extends Model
{
    protected $hidden = ['ssn', 'base_salary', 'bank_account_number', 'remember_token'];

    // Or, rarely, invert with an allowlist of what MAY serialize:
    // protected $visible = ['id', 'first_name', 'last_name', 'email'];
}
```

Per-instance escape hatches:

```php
// HR admin payroll screen legitimately needs salary:
return $employee->makeVisible('base_salary');

// Extra caution for a public endpoint:
return $employee->makeHidden(['email', 'hired_on']);
```

Two rules keep this honest in enterprise code:

1. `$hidden` is the **safety net**, not the API design. Public shapes belong in dedicated API Resources (or Inertia partial props) that explicitly list fields. Hidden protects you when someone bypasses the resource.
2. `makeVisible` calls are authorization-adjacent — they belong behind a policy check (`$this->authorize('viewCompensation', $employee)`), never sprinkled freely.

Note: `$hidden` affects serialization only. `$employee->ssn` still works in PHP; the attribute is still selected from the database. It is not access control inside your codebase.

### 5. Retrieving Models

```php
// Primary key lookups
$employee = Employee::find($id);                    // Model|null
$employee = Employee::findOrFail($id);              // throws ModelNotFoundException → 404
$employees = Employee::find([1, 2, 3]);             // Collection
$employee = Employee::findOr($id, fn () => abort(410));

// First-row lookups
$employee = Employee::where('email', $email)->first();       // Model|null
$employee = Employee::where('email', $email)->firstOrFail();
$employee = Employee::firstWhere('employee_code', 'EMP-0042');
$exists   = Employee::where('email', $email)->exists();      // bool, cheap

// Collections and aggregates
$all    = Employee::all();                       // dangerous on big tables — see Performance
$active = Employee::where('terminated_on', null)->get();
$count  = Employee::where('department_id', $dept->id)->count();
$total  = Payslip::where('run_id', $run->id)->sum('net_amount');

// Fresh state from the database
$employee->refresh();          // re-hydrates this instance (and loaded relations)
$fresh = $employee->fresh();   // returns a NEW instance, original untouched
```

`sole()` deserves special mention for invariants: it throws if zero **or more than one** row matches — perfect for "there must be exactly one active contract":

```php
$contract = $employee->contracts()->where('status', 'active')->sole();
```

### 6. Creating and Updating

```php
// create: mass assignment + save in one step
$employee = Employee::create($request->validated());

// new + property assignment: bypasses $fillable (explicit code, not user array)
$employee = new Employee();
$employee->first_name = 'Priya';
$employee->base_salary = 92_000;    // fine — not mass assignment
$employee->save();

// update on an instance (mass assignment rules apply)
$employee->update(['department_id' => $newDept->id]);

// fill without saving (validate/inspect before persisting)
$employee->fill($request->validated());
if ($employee->isDirty('email')) {
    $employee->email_verified_at = null;
}
$employee->save();
```

Dirty tracking — the basis of smart updates and observers:

```php
$employee->isDirty();               // any unsaved changes?
$employee->isDirty('email');        // this attribute changed (unsaved)?
$employee->getOriginal('email');    // value as loaded from DB
$employee->wasChanged('email');     // changed during the LAST save?
```

### 7. firstOrCreate, updateOrCreate, upsert

```php
// firstOrCreate: SELECT by first array; if missing, INSERT merging second array
$balance = LeaveBalance::firstOrCreate(
    ['employee_id' => $employee->id, 'leave_type_id' => $type->id, 'year' => 2026],
    ['remaining_days' => $type->days_per_year]
);

// firstOrNew: same, but does not save — mutate then save yourself
$draft = Invoice::firstOrNew(['tenant_id' => $tenant->id, 'status' => 'draft']);

// updateOrCreate: find-and-update, or create — the idempotent import workhorse
$employee = Employee::updateOrCreate(
    ['employee_code' => $row['code']],                   // identity
    ['first_name' => $row['first'], 'email' => $row['email']]  // new values
);

// upsert: BULK, single query, bypasses Eloquent (no events, no timestamps
// unless columns listed, no casts on the way in)
Employee::upsert(
    $rows,                              // array of column => value arrays
    uniqueBy: ['employee_code'],        // must be a UNIQUE index in the DB
    update: ['first_name', 'last_name', 'email', 'department_id']
);
```

Critical distinctions:

| Method | Queries | Fires events | Race-safe |
|---|---|---|---|
| `firstOrCreate` | 2 (SELECT + INSERT) | yes | no — two requests can both SELECT-miss, one INSERT fails on unique index (Laravel 12 retries the find on unique violation via `createOrFirst` internally) |
| `updateOrCreate` | 2 | yes | same caveat |
| `upsert` | 1 (`INSERT ... ON DUPLICATE KEY UPDATE`) | **no** | yes — the database arbitrates |

`upsert` correctness depends on a real unique index on the `uniqueBy` columns. Without it you get inserts, duplicates, and confusion — the ORM cannot check this for you.

### 8. Deleting

```php
$employee->delete();                       // instance delete (soft if SoftDeletes)
Employee::destroy(3);                      // by key
Employee::destroy([1, 2, 3]);              // fetches each model, fires events per row

// Mass delete via query — NO events, NO model hydration:
Employee::where('terminated_on', '<', now()->subYears(7))->delete();

// truncate: DROP+recreate semantics, resets auto-increment, no events, DDL-ish
AttendanceLog::truncate();
```

The events distinction is the one that bites: an observer that cascades cleanup on `deleted` will never run for the mass `where(...)->delete()` path. If observers carry business logic, mass deletes must either iterate models (`each->delete()`, slower) or replicate the logic explicitly.

### 9. Model Pruning

Retention policies ("keep webhook logs 90 days, activity logs 2 years") as a first-class citizen:

```php
use Illuminate\Database\Eloquent\Prunable;      // or MassPrunable

class WebhookLog extends Model
{
    use Prunable;

    public function prunable(): Builder
    {
        return static::where('created_at', '<', now()->subDays(90));
    }

    protected function pruning(): void
    {
        // last-chance cleanup per model, e.g. delete an associated stored payload
        Storage::delete($this->payload_path);
    }
}
```

Schedule it (`routes/console.php`):

```php
Schedule::command('model:prune')->daily();
```

`Prunable` retrieves and deletes model-by-model (events fire, `pruning()` runs). `MassPrunable` issues one mass delete — fast, but no events and no `pruning()` hook; use it for high-volume tables with no per-row cleanup. Verify what would be deleted with `php artisan model:prune --pretend`.

## Real-World Use Cases

- **HRMS**: `Employee.$hidden` covers `ssn` and `base_salary`; the payroll module's `CompensationResource` calls `makeVisible` behind a `viewCompensation` policy; `updateOrCreate` on `employee_code` powers the nightly sync from the badge-access system.
- **ERP**: supplier catalog import of 80k SKUs uses `upsert` keyed on `(tenant_id, sku)` — one query per 1 000-row chunk instead of 160k round-trips.
- **CRM**: `Lead::firstOrCreate(['email' => ...])` deduplicates inbound web-to-lead submissions; `sole()` enforces "exactly one primary contact per account".
- **SaaS**: `Tenant` model pinned to the landlord `$connection`; `WebhookLog` and `AuditLog` pruned on retention schedules that legal signed off on.
- **Security review finding, real-world shape**: `ProfileController@update` calling `$user->update($request->all())` while `User.$guarded = []` — privilege escalation via an injected `role_id` field. The fix is validated input + `$fillable`.

## Best Practices

| Practice | Rationale |
|---|---|
| `$fillable` allowlist on every model; never `$guarded = []` | Fails closed when the schema grows |
| Pass `$request->validated()`, never `$request->all()` | Validation is the first allowlist; fillable the second |
| Sensitive columns (salary, SSN, tokens) never in `$fillable` | Force explicit assignment through audited code paths |
| `$hidden` for secrets + API Resources for shape | Safety net plus intentional contract |
| `makeVisible` only behind a policy check | Serialization exposure is an authorization decision |
| `findOrFail`/`firstOrFail` in controllers | Converts missing rows to 404s instead of null-dereference 500s |
| `sole()` to assert uniqueness invariants | Fails loudly when data breaks the business rule |
| `upsert` for bulk sync; verify the unique index exists | Single-query idempotent imports |
| Remember mass `->delete()` skips events | Observer-driven cleanup silently skipped otherwise |
| `Model::shouldBeStrict()` outside production | Surfaces discarded attributes, lazy loads, missing attributes early |
| Prune high-volume logs with `Prunable`/`MassPrunable` | Retention enforced by code, not by a wiki page |

## Common Mistakes

**The classic privilege escalation** ❌

```php
class User extends Model
{
    protected $guarded = [];   // "it's easier in development"
}

// Controller
$user->update($request->all());   // attacker posts is_admin=1
```

✅

```php
class User extends Model
{
    protected $fillable = ['name', 'email'];
}

$user->update($request->validated());   // rules name only name/email
```

**forceFill as a convenience** ❌

```php
$employee->forceFill($request->all())->save();   // fillable now decorative
```

✅

```php
$employee->fill($request->validated())->save();
// forceFill reserved for trusted internal values:
$employee->forceFill(['base_salary' => $approved->amount])->save();
```

**Leaking payroll via serialization** ❌

```php
// No $hidden; salary rides along into Inertia props
return Inertia::render('Employees/Index', ['employees' => Employee::all()]);
```

✅

```php
class Employee extends Model
{
    protected $hidden = ['base_salary', 'ssn'];
}

return Inertia::render('Employees/Index', [
    'employees' => Employee::query()
        ->select(['id', 'first_name', 'last_name', 'department_id'])
        ->get(),
]);
```

**Expecting events from mass operations** ❌

```php
// Observer's deleted() cleans up files — but never fires here:
Document::where('tenant_id', $tenant->id)->delete();
```

✅

```php
Document::where('tenant_id', $tenant->id)
    ->cursor()
    ->each(fn (Document $doc) => $doc->delete());   // events fire per model
```

**upsert without the matching unique index** ❌

```php
// No unique index on employee_code → duplicate rows accumulate silently
Employee::upsert($rows, ['employee_code'], ['email']);
```

✅

```php
// Migration first:
$table->unique('employee_code');
// Then the upsert is genuinely idempotent.
```

## Performance Considerations

- **`Employee::all()` loads every row into memory.** Fine at 200 employees, fatal at 2M attendance logs. Reach for `select()` column lists, pagination, `chunkById`, `cursor()`, or `lazy()` as size grows.
- **`exists()` over `count() > 0` over `first() !== null`**: `exists()` issues `SELECT EXISTS(...)` and stops at the first match.
- **`upsert` vs looped `updateOrCreate`**: 10k rows = 1 query per chunk vs 20k queries. For imports, upsert wins by orders of magnitude; the trade is losing events/casts.
- **`$with` (always-eager) on a model is a tax on every query** including ones that never touch the relation — prefer explicit `with()` per call site.
- **Dirty checking makes `save()` cheap**: saving a clean model issues no UPDATE; `update()` with unchanged values likewise short-circuits. Timestamps only touch when something actually changed.
- **Pruning beats ad-hoc DELETE jobs**: `MassPrunable` chunks its deletes; a hand-rolled `DELETE FROM logs WHERE ...` over 50M rows in one statement can lock and bloat the redo log.

## Security Considerations

- **Mass assignment is an authorization bypass, not a data bug**: the attacker writes columns your UI never offered. Model it in threat reviews exactly like a missing policy check.
- **Two independent allowlists**: Form Request rules and `$fillable`. A refactor that weakens one leaves the other standing.
- **`$hidden` is not access control**: it guards serialization only. In-process code can still read `->ssn`; audit *code* access via dedicated services, and consider encrypted casts (next lesson) for at-rest protection.
- **Log serialization**: dumping a model into logs (`Log::info('saved', $employee->toArray())`) respects `$hidden` — one more reason to maintain it even when API Resources define your public shapes.
- **Queued payloads**: a model reference in a job serializes by key and re-fetches (safe), but passing `$employee->toArray()` into a job payload snapshots hidden-stripped data into the queue store — never bypass with `getAttributes()`, which ignores `$hidden`.
- **Pruning is compliance**: GDPR/data-retention commitments enforced by `model:prune` on a schedule are auditable; manual cleanup scripts are not.

## Hands-On Exercises

1. **Exploit then fix**: Build a profile update endpoint backed by a `User` with `$guarded = []`. Using a hand-crafted `curl` request, set your own `role` to `admin`. Then fix with `$fillable` + Form Request and show the same request now has no effect.
2. **Convention overrides**: Map a model `LegacyPayslip` onto an existing table `PAYROLL_HIST` with primary key `PS_ID`, no timestamps, on a second connection. Prove `find`, `create`, and `paginate` all work.
3. **Serialization audit**: Given an `Employee` with `ssn` and `base_salary`, write tests asserting: default JSON excludes both; a `CompensationController` response includes salary only for users passing a `viewCompensation` policy (use `makeVisible`).
4. **Idempotent import**: Write an artisan command importing a 1 000-row CSV of employees. First with `updateOrCreate` per row (measure queries with `DB::listen`), then with chunked `upsert` (measure again). Assert both are idempotent across two runs; compare query counts.
5. **Retention policy**: Add `Prunable` to an `ActivityLog` model (older than 365 days), with a `pruning()` hook deleting an attached file. Schedule it, run `model:prune --pretend`, then write a test that fakes time with `travel()` and asserts old rows and files are gone.

## Mini Project

**"Employee Directory Sync" — a hardened import pipeline.**

Build a command `hr:sync-directory {file}` that ingests the HR master CSV (code, names, email, department code, salary).

Requirements checklist:

- [ ] `Employee.$fillable` excludes `base_salary`; salary applied via `forceFill` in a dedicated `CompensationWriter` service only
- [ ] Departments resolved with `firstOrCreate` on `(tenant_id, code)`
- [ ] Employees synced with chunked `upsert` on unique `employee_code`; unique index verified in a migration
- [ ] Second run with identical file produces zero net changes (assert row counts and a checksum of emails)
- [ ] `Employee.$hidden` covers salary; a feature test proves `/api/employees` JSON never contains it
- [ ] Rows failing validation collected and reported, not silently skipped
- [ ] `Model::shouldBeStrict()` enabled in tests; the suite passes

## Enterprise Project Example

The `Employee` model as it typically stabilizes in a production HRMS after security review:

```php
class Employee extends Model
{
    use HasFactory, SoftDeletes, Prunable;

    protected $fillable = [
        'first_name', 'last_name', 'email', 'department_id',
        'employee_code', 'hired_on', 'employment_type',
        // deliberately absent: base_salary, ssn, is_admin, tenant_id
    ];

    protected $hidden = ['ssn', 'base_salary', 'bank_account_number'];

    protected $attributes = [
        'employment_type' => 'full_time',
    ];

    // tenant_id set by a creating-hook/global scope (Lesson 3), never by input.

    public function prunable(): Builder
    {
        // Retention: purge soft-deleted employees 7 years after termination
        return static::onlyTrashed()
            ->where('terminated_on', '<', now()->subYears(7));
    }
}
```

And the two write paths that keep salary auditable:

```php
class CompensationWriter
{
    public function adjust(Employee $employee, Money $newSalary, User $approvedBy): void
    {
        $this->authorizeAdjustment($approvedBy, $employee);

        $employee->forceFill(['base_salary' => $newSalary->amount()])->save();

        AuditLog::record('compensation.adjusted', $employee, [
            'approved_by' => $approvedBy->id,
        ]);
    }
}
```

Everything user-facing goes through `$request->validated()` + `$fillable`; everything sensitive goes through one grep-able service.

## Interview Questions

1. **Explain how a mass assignment attack works end to end.**
   The client adds unexpected fields to a request (dev tools or curl); the controller passes the whole input array to `create`/`update`/`fill`; without an allowlist Eloquent writes every key, letting attackers set columns like `is_admin` or `salary` the UI never exposed.

2. **Why is `$fillable` preferred over `$guarded` in enterprise code?**
   Allowlists fail closed: a new sensitive column is protected by default and a missed safe column is an obvious bug. Denylists fail open: a new sensitive column not added to `$guarded` is silently mass-assignable.

3. **When is `forceFill` legitimate?**
   In trusted internal code paths with programmatic (non-request) values — service classes performing audited writes like salary adjustments or token rotation. Never with request-derived arrays.

4. **Difference between `updateOrCreate` and `upsert`?**
   `updateOrCreate` works per-model: two queries, fires events, applies casts. `upsert` is a single bulk SQL statement (`ON DUPLICATE KEY UPDATE`), requires a real unique index, skips events and most model machinery. Use the first for single business operations, the second for bulk sync.

5. **Does `$hidden` protect data from being read?**
   No — it only strips attributes during serialization (`toArray`/`toJson`). The attribute is still queried and readable in PHP. It is serialization hygiene, not access control or encryption.

6. **What is the difference between `isDirty()` and `wasChanged()`?**
   `isDirty()` reports unsaved modifications since hydration; `wasChanged()` reports what the most recent `save()` actually persisted. Before save you ask `isDirty`; after save, `wasChanged`.

7. **Why did a mass `Model::where(...)->delete()` skip your observer?**
   Query-builder mass operations never hydrate models, so no model events fire. Iterate and delete per model when observers must run, or move the logic elsewhere (e.g., database-level cascade or scheduled reconciliation).

8. **What do `Prunable` and `MassPrunable` do, and how do they differ?**
   Both delete models matching a `prunable()` query on a schedule via `model:prune`. `Prunable` deletes model-by-model (events + `pruning()` hook, slower); `MassPrunable` issues mass deletes (fast, no events). Choose by whether per-row cleanup is needed.

## Laravel Documentation References

- https://laravel.com/docs/12.x/eloquent — conventions, retrieval, inserts/updates, upserts, pruning
- https://laravel.com/docs/12.x/eloquent#mass-assignment — fillable, guarded, unguarding
- https://laravel.com/docs/12.x/eloquent-serialization — hidden, visible, appends
- https://laravel.com/docs/12.x/validation#working-with-validated-input — `validated()` and `safe()`
- https://laravel.com/docs/12.x/eloquent#pruning-models — Prunable / MassPrunable

## Additional Resources

- Article: the 2012 GitHub/Rails mass assignment incident write-ups — the canonical case study for this vulnerability class
- Book: *Battle Ready Laravel* (Ash Allen) — auditing sections cover fillable/hidden review checklists
- Article: "Mass assignment vulnerabilities" in the OWASP Cheat Sheet Series
- Package: `spatie/laravel-data` — DTO layer that replaces raw request arrays entirely
- Video: Laracasts "Eloquent Performance Patterns" — retrieval-method costs measured with real datasets
- Tool: Larastan (`larastan/larastan`) — flags `$request->all()` into `create()` with the right ruleset
