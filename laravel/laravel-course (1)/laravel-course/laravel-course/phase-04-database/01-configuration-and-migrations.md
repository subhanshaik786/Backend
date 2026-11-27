# Phase 4 · Lesson 1 — Database Configuration & Migrations

> **Phase 4 — Database** · Estimated time: **6 hours**

## Learning Objectives

- [ ] Configure single and multiple database connections and understand when enterprises need them
- [ ] Set up read/write splitting for high-traffic reporting workloads
- [ ] Write migrations using every relevant column type and modifier with intent, not habit
- [ ] Create foreign keys, single/composite/unique/fulltext indexes, and understand the SQL Laravel generates
- [ ] Apply check constraints, defaults, and unique constraints at the database layer
- [ ] Adopt an enterprise migration strategy: zero-downtime changes, squashing, and the "never edit a shipped migration" rule

## Why This Topic Exists

Every enterprise application eventually outgrows "one database, one connection, whatever schema we started with." An HRMS storing five years of attendance data, an ERP with a reporting replica, a SaaS product with a landlord database plus per-tenant databases — all of these depend on two things being right from day one:

1. **Connection configuration** that lets the app talk to more than one database, route heavy reads away from the primary, and switch credentials per environment without code changes.
2. **A schema change process** that a team of ten developers can run concurrently without corrupting each other's databases or taking production down during a deploy.

Migrations are version control for your schema. Without them, "what does the database look like?" becomes tribal knowledge, and every deploy that touches the schema becomes a hand-run SQL script someone forgets on one of the four production replicas. This lesson treats migrations as the deployment artifact they are in real companies.

## Theory

### 1. Connection Configuration

All connections live in `config/database.php`. The `default` key picks which connection Eloquent and the `DB` facade use when you do not specify one.

```php
// config/database.php
'default' => env('DB_CONNECTION', 'mysql'),

'connections' => [
    'mysql' => [
        'driver' => 'mysql',
        'host' => env('DB_HOST', '127.0.0.1'),
        'port' => env('DB_PORT', '3306'),
        'database' => env('DB_DATABASE', 'hrms'),
        'username' => env('DB_USERNAME', 'hrms_app'),
        'password' => env('DB_PASSWORD', ''),
        'charset' => 'utf8mb4',
        'collation' => 'utf8mb4_unicode_ci',
        'strict' => true,          // keep ON: rejects silently-truncated data
        'engine' => 'InnoDB',
    ],
],
```

Never hardcode credentials in the config file. The config file reads from `.env` locally and from real environment variables (or a secrets manager) in production. `php artisan config:cache` bakes the values in at deploy time — after caching, `env()` calls outside config files return `null`, which is why config files are the only place `env()` belongs.

### 2. Multiple Connections

Enterprises routinely run more than one database: a legacy payroll system on SQL Server, an analytics warehouse on PostgreSQL, a per-tenant MySQL database in SaaS.

```php
'connections' => [
    'mysql' => [ /* primary HRMS database */ ],

    'legacy_payroll' => [
        'driver' => 'sqlsrv',
        'host' => env('LEGACY_DB_HOST'),
        'database' => env('LEGACY_DB_DATABASE'),
        'username' => env('LEGACY_DB_USERNAME'),
        'password' => env('LEGACY_DB_PASSWORD'),
    ],

    'warehouse' => [
        'driver' => 'pgsql',
        'host' => env('WAREHOUSE_DB_HOST'),
        'database' => 'analytics',
        // ...
    ],
],
```

Using a non-default connection:

```php
// Query builder
$rows = DB::connection('legacy_payroll')
    ->table('salary_history')
    ->where('emp_no', $employee->legacy_id)
    ->get();

// Eloquent model bound permanently to a connection
class LegacySalaryRecord extends Model
{
    protected $connection = 'legacy_payroll';
    protected $table = 'salary_history';
}

// One-off override
$records = LegacySalaryRecord::on('warehouse')->count();

// Migrations against a specific connection
Schema::connection('warehouse')->create('daily_headcount_snapshots', function (Blueprint $table) {
    // ...
});
```

Run migrations for a specific connection/path:

```bash
php artisan migrate --database=warehouse --path=database/migrations/warehouse
```

Keep warehouse migrations in their own directory so `php artisan migrate` on the primary never accidentally runs them.

### 3. Read/Write Splitting

When your HR dashboard runs heavy aggregate queries while managers approve leave requests, you point reads at replicas and writes at the primary:

```php
'mysql' => [
    'driver' => 'mysql',
    'read' => [
        'host' => [
            env('DB_READ_HOST_1', '10.0.2.10'),
            env('DB_READ_HOST_2', '10.0.2.11'),
        ],
    ],
    'write' => [
        'host' => [env('DB_WRITE_HOST', '10.0.1.10')],
    ],
    'sticky' => true,
    'database' => env('DB_DATABASE'),
    'username' => env('DB_USERNAME'),
    'password' => env('DB_PASSWORD'),
    // shared options below apply to both
],
```

```
                 ┌─────────────────────┐
   writes ─────► │ Primary (10.0.1.10) │──┐ replication
                 └─────────────────────┘  │
                                          ▼
                 ┌────────────────────┐ ┌────────────────────┐
   reads  ─────► │ Replica 1          │ │ Replica 2          │
   (random pick) │ (10.0.2.10)        │ │ (10.0.2.11)        │
                 └────────────────────┘ └────────────────────┘
```

Key behaviors:

- Laravel picks a read host at random per request.
- `sticky => true` means: once this request performs a **write**, all subsequent reads in the same request go to the **write** connection. This avoids the classic bug where you `INSERT` a `LeaveRequest` and immediately `SELECT` it back from a replica that has not replicated it yet.
- Force a read from the primary explicitly: `DB::table('leave_requests')->useWritePdo()->find($id)`.

Sticky protects only within one request. Cross-request replication lag (user submits form, next page load reads a replica) must be handled with strategies like reading the just-written model from memory or routing "read your own writes" paths through the primary.

### 4. Migrations In Depth

A migration is a class with `up()` (apply) and `down()` (revert). Since Laravel 9 they are **anonymous classes**, which eliminates class-name collisions between two developers who both create `AddStatusToInvoicesTable`:

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('employees', function (Blueprint $table) {
            $table->id();                                     // BIGINT UNSIGNED AUTO_INCREMENT PK
            $table->ulid('public_id')->unique();              // external identifier
            $table->foreignId('department_id')->constrained()->restrictOnDelete();
            $table->string('employee_code', 20)->unique();
            $table->string('first_name', 100);
            $table->string('last_name', 100);
            $table->string('email')->unique();
            $table->date('hired_on');
            $table->date('terminated_on')->nullable();
            $table->enum('employment_type', ['full_time', 'part_time', 'contractor']);
            $table->unsignedInteger('annual_leave_days')->default(20);
            $table->decimal('base_salary', 12, 2);            // never float for money
            $table->json('emergency_contacts')->nullable();
            $table->text('notes')->nullable();
            $table->timestamps();                             // created_at, updated_at
            $table->softDeletes();                            // deleted_at
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('employees');
    }
};
```

**Column types you will actually use** (with the SQL they emit on MySQL):

| Blueprint method | MySQL type | Enterprise use |
|---|---|---|
| `id()` | `BIGINT UNSIGNED AUTO_INCREMENT` | Default PK |
| `ulid()` / `uuid()` | `CHAR(26)` / `CHAR(36)` | External IDs, event IDs |
| `string('x', 50)` | `VARCHAR(50)` | Names, codes — always set a length deliberately |
| `text()` / `mediumText()` / `longText()` | `TEXT` / `MEDIUMTEXT` / `LONGTEXT` | Notes, rendered HTML, payloads |
| `unsignedInteger()` / `unsignedBigInteger()` | `INT UNSIGNED` / `BIGINT UNSIGNED` | Counts, FK columns (manual) |
| `decimal('amount', 12, 2)` | `DECIMAL(12,2)` | **Money, always** |
| `boolean()` | `TINYINT(1)` | Flags |
| `date()` / `dateTime()` / `timestamp()` | `DATE` / `DATETIME` / `TIMESTAMP` | Business dates vs event instants |
| `timestampTz()` | `TIMESTAMP` (tz-aware on pgsql) | Multi-region SaaS |
| `json()` | `JSON` | Settings, denormalized snapshots |
| `enum('s', [...])` | `ENUM(...)` | Small fixed sets — see caveat below |
| `ipAddress()` / `macAddress()` | `VARCHAR(45)` | Audit logs |
| `morphs('subject')` | two columns + index | Polymorphic relations |

Caveat on `enum()`: adding a value later requires an `ALTER TABLE` that can lock large tables on older MySQL. Many teams prefer `string` + a PHP enum cast + a check constraint.

**Modifiers:**

```php
$table->string('middle_name')->nullable();
$table->decimal('bonus', 10, 2)->default(0);
$table->string('timezone')->default('UTC');
$table->unsignedInteger('sort_order')->default(0)->comment('Manual ordering in org chart UI');
$table->string('slug')->unique();
$table->timestamp('verified_at')->nullable()->useCurrent();   // DEFAULT CURRENT_TIMESTAMP
$table->timestamp('updated_at')->useCurrentOnUpdate();        // ON UPDATE CURRENT_TIMESTAMP
$table->bigInteger('votes')->unsigned();
$table->string('legacy_ref')->after('employee_code');          // MySQL only: column position
$table->string('email')->collation('utf8mb4_bin');             // case-sensitive compare
$table->decimal('total', 12, 2)->storedAs('quantity * unit_price'); // generated column
$table->boolean('is_active')->virtualAs('terminated_on IS NULL');
$table->string('tax_id')->invisible();                          // MySQL 8 invisible column
```

**Changing, renaming, dropping** — requires no extra package since Laravel 10 (native `ALTER` generation):

```php
Schema::table('employees', function (Blueprint $table) {
    $table->string('email', 320)->change();          // must restate the full definition
    $table->renameColumn('hired_on', 'hire_date');
    $table->dropColumn(['legacy_ref', 'notes']);
});
```

Critical detail of `change()`: you must repeat **every** modifier you want to keep. `$table->string('email', 320)->change()` on a column that was `nullable()` will make it `NOT NULL` unless you restate `->nullable()`.

Renaming a table: `Schema::rename('staff', 'employees');` — but first drop/re-add any foreign keys pointing at it by their explicit names, because constraint names embed the old table name.

### 5. Foreign Keys

```php
// Long form — full control
$table->unsignedBigInteger('department_id');
$table->foreign('department_id')
      ->references('id')->on('departments')
      ->cascadeOnUpdate()
      ->restrictOnDelete();

// Short form — what you should usually write
$table->foreignId('department_id')->constrained()->restrictOnDelete();

// Non-conventional names
$table->foreignId('manager_id')->nullable()
      ->constrained(table: 'employees')
      ->nullOnDelete();

// ULID/UUID foreign keys
$table->foreignUlid('tenant_id')->constrained();
```

Delete behavior matters in HR data:

| Method | SQL | When |
|---|---|---|
| `cascadeOnDelete()` | `ON DELETE CASCADE` | Pure child rows (invoice → invoice_lines) |
| `restrictOnDelete()` | `ON DELETE RESTRICT` | Protect referenced data (department with employees) |
| `nullOnDelete()` | `ON DELETE SET NULL` | Optional relations (employee → manager) |
| `noActionOnDelete()` | `ON DELETE NO ACTION` | DB default; like restrict on MySQL |

Dropping: `$table->dropForeign(['department_id']);` (array form derives the conventional constraint name `employees_department_id_foreign`).

### 6. Indexes

```php
$table->index('status');                                   // single-column
$table->index(['tenant_id', 'status']);                    // composite
$table->unique(['tenant_id', 'employee_code']);            // composite unique
$table->fullText(['title', 'body']);                       // MySQL/pgsql fulltext
$table->index('approved_at', 'lr_approved_at_idx');        // explicit name
$table->spatialIndex('location');                          // geometry columns
```

The SQL generated:

```sql
CREATE INDEX leave_requests_status_index ON leave_requests (status);
CREATE INDEX leave_requests_tenant_id_status_index ON leave_requests (tenant_id, status);
CREATE UNIQUE INDEX employees_tenant_id_employee_code_unique ON employees (tenant_id, employee_code);
CREATE FULLTEXT INDEX documents_title_body_fulltext ON documents (title, body);
```

**Composite index column order is a design decision.** An index on `(tenant_id, status)` serves:

- `WHERE tenant_id = ?`
- `WHERE tenant_id = ? AND status = ?`

but does **not** serve `WHERE status = ?` alone (leftmost-prefix rule). In a multi-tenant SaaS, `tenant_id` first is almost always right because every query filters by tenant.

Querying fulltext: `Document::whereFullText(['title', 'body'], 'termination policy')->get();`

Dropping: `$table->dropIndex(['tenant_id', 'status']);` or by name `$table->dropUnique('employees_email_unique');`.

### 7. Constraints

Database-level constraints are the last line of defense; validation rules can be bypassed by a console command, a queue job, or a teammate's raw query.

```php
// Unique — covered above; enforced by the engine, race-condition-proof
// unlike the validation `unique:` rule
$table->unique(['tenant_id', 'email']);

// Default — set at DB level so raw inserts behave
$table->string('status')->default('draft');

// Check constraints (Laravel has no fluent builder for these — use raw statements)
DB::statement('ALTER TABLE leave_requests ADD CONSTRAINT chk_positive_days CHECK (days_requested > 0)');
DB::statement('ALTER TABLE invoices ADD CONSTRAINT chk_total_non_negative CHECK (total_amount >= 0)');
DB::statement("ALTER TABLE employees ADD CONSTRAINT chk_termination_after_hire CHECK (terminated_on IS NULL OR terminated_on >= hired_on)");
```

Put the `DB::statement` calls inside the migration's `up()`, and mirror `DROP CONSTRAINT` in `down()`.

### 8. Enterprise Migration Strategy

**Rule 1 — Never edit a migration that has shipped.** Once a migration has run on any shared environment (staging, production, a teammate's machine via `migrate`), it is immutable history. Editing it means environments silently diverge: fresh installs get the new version; existing databases keep the old schema. Fix mistakes with a **new** migration.

**Rule 2 — Every schema change is additive-first (expand/contract) for zero downtime.** Renaming `employees.hired_on` to `hire_date` naively breaks the old code still running during a rolling deploy. The safe sequence:

```
Expand            Migrate data          Switch code          Contract
──────────        ───────────           ───────────          ─────────
1. Add            2. Backfill new       3. Deploy code       4. Later deploy:
   hire_date         column; dual-         reading/writing      drop hired_on
   (nullable)        write in code         only hire_date
```

Each step is its own deploy. The database is always compatible with both the previous and current application version.

**Rule 3 — Long-running DDL needs a plan.** `ALTER TABLE` on a 50M-row attendance table can lock writes for minutes on older MySQL. Options: MySQL 8 `ALGORITHM=INSTANT` operations, `pt-online-schema-change`, or `gh-ost`. Know which category your change falls into before it hits production.

**Rule 4 — Squash when history gets heavy.**

```bash
php artisan schema:dump          # writes database/schema/mysql-schema.sql
php artisan schema:dump --prune  # also deletes existing migration files
```

Fresh installs load the dump, then run only migrations created after it. Squash on a calm day, never mid-release, and remember the dump is connection-specific (a MySQL dump will not build a SQLite test database — configure tests accordingly or keep migrations SQLite-compatible).

**Rule 5 — `migrate --force` in deploys, and guard destructive commands.** Production deploy scripts run `php artisan migrate --force --no-interaction`. Laravel's `DB::prohibitDestructiveCommands()` (call it in `AppServiceProvider` when in production) blocks `migrate:fresh`, `migrate:reset`, `db:wipe` from ever running in production.

## Real-World Use Cases

- **HRMS**: primary MySQL for transactional data, read replicas for the attendance analytics dashboard, `legacy_payroll` SQL Server connection during a two-year migration off the old system.
- **ERP**: `invoices` table with composite unique `(tenant_id, invoice_number)` so each tenant gets its own invoice numbering; check constraint guaranteeing `total_amount >= 0` even against buggy import scripts.
- **Multi-tenant SaaS**: landlord database holding `tenants` and `domains`; per-tenant databases created programmatically, migrated with `--database=tenant --path=database/migrations/tenant`.
- **CRM**: fulltext index on `(subject, body)` of `interactions` powering the "search all customer touchpoints" feature without bolting on Elasticsearch prematurely.
- **Zero-downtime rename**: splitting `employees.name` into `first_name`/`last_name` across three deploys using expand/contract while 200 concurrent users keep working.

## Best Practices

| Practice | Why |
|---|---|
| One logical change per migration file | Reviewable diffs; partial-failure recovery is sane |
| Always write a working `down()` (or explicitly throw) | Rollbacks during failed deploys must be predictable |
| `DECIMAL` for money, never `FLOAT`/`DOUBLE` | Binary floats cannot represent 0.10 exactly; payroll drift is a lawsuit |
| Name composite indexes explicitly when long | MySQL's 64-char identifier limit truncates auto-names |
| `tenant_id` first in every composite index (multi-tenant) | Leftmost-prefix rule; every query filters by tenant |
| Constraints in the DB, validation in the app — both | Validation is UX; constraints are integrity |
| Keep migrations independent of models | `Employee::create()` inside a migration breaks when the model changes years later; use `DB::table()` |
| Run `migrate` in CI against the same engine as production | SQLite tolerates what MySQL rejects, and vice versa |
| `config:cache`-safe config: `env()` only in config files | After caching, stray `env()` calls return null in production |

## Common Mistakes

**Editing a shipped migration** ❌

```php
// Developer edits 2026_01_10_000000_create_invoices_table.php to add a column
$table->string('currency', 3);  // added after this ran in staging
```

✅

```php
// New file: 2026_02_02_000000_add_currency_to_invoices_table.php
Schema::table('invoices', function (Blueprint $table) {
    $table->string('currency', 3)->default('USD')->after('total_amount');
});
```

**Float for money** ❌

```php
$table->float('base_salary');
```

✅

```php
$table->decimal('base_salary', 12, 2);
```

**`change()` dropping modifiers silently** ❌

```php
// email was nullable; this makes it NOT NULL and fails on existing NULLs
$table->string('email', 320)->change();
```

✅

```php
$table->string('email', 320)->nullable()->change();
```

**Composite index in the wrong order** ❌

```php
$table->index(['status', 'tenant_id']);  // tenant-scoped queries can't use leftmost prefix
```

✅

```php
$table->index(['tenant_id', 'status']);
```

**Using models inside migrations** ❌

```php
public function up(): void
{
    Schema::table('employees', fn (Blueprint $t) => $t->string('slug')->nullable());
    Employee::all()->each(fn ($e) => $e->update(['slug' => Str::slug($e->name)]));
    // breaks when Employee gets a global scope, new casts, or is deleted
}
```

✅

```php
DB::table('employees')->orderBy('id')->chunkById(1000, function ($rows) {
    foreach ($rows as $row) {
        DB::table('employees')->where('id', $row->id)
            ->update(['slug' => Str::slug($row->first_name.' '.$row->last_name)]);
    }
});
```

## Performance Considerations

- **Index what you filter, join, and sort on — nothing more.** Every index slows every write and consumes buffer pool. An `attendance_logs` table receiving 50k inserts/hour with eight indexes will feel it.
- **Covering indexes**: if a hot query only selects `(id, status)` filtered by `tenant_id`, an index on `(tenant_id, status, id)` answers it without touching the row — watch for `Using index` in `EXPLAIN`.
- **Cardinality matters**: indexing a `boolean is_active` column alone is nearly useless; combined into a composite with a selective column it can be valuable.
- **Backfills in chunks**: `chunkById(1000)` with a small sleep between chunks keeps replication lag down during a migration data-fix on a large table.
- **DDL locking**: know your engine. MySQL 8 makes many `ADD COLUMN` operations instant; changing a column type still copies the table. Schedule those, or use gh-ost.
- **Read/write splitting shifts load, not latency**: replicas lag. Design read-your-own-write paths through the primary (`sticky`, `useWritePdo`).

## Security Considerations

- **Least-privilege DB users**: the app user needs `SELECT/INSERT/UPDATE/DELETE`; the deploy/migration user needs DDL. In regulated environments (HR/payroll data) these are separate credentials, and the app user cannot `DROP TABLE`.
- **Secrets never in the repo**: `.env` is gitignored; production uses environment variables or a secrets manager (AWS Secrets Manager, Vault). Rotate on personnel changes.
- **Encrypted connections**: set the `options` array with `PDO::MYSQL_ATTR_SSL_CA` for MySQL over TLS between app servers and the database — mandatory when the database is in another VPC or a managed service.
- **`DB::statement` with interpolated values is SQL injection**: migrations rarely take user input, but seeding/backfill scripts sometimes read CSVs — always use bindings.
- **`prohibitDestructiveCommands()`** in production prevents a mistyped `migrate:fresh` from wiping payroll history.
- **Strict mode on**: `'strict' => true` prevents silent truncation of a 300-char note into a `VARCHAR(255)` — silent data loss is an audit failure in HR systems.

## Hands-On Exercises

1. **Connections warm-up**: Add a second `sqlite` connection named `audit` to `config/database.php`. Create a migration under `database/migrations/audit` for an `audit_events` table and run it with `--database=audit --path=...`. Verify with `php artisan db:show --database=audit`.
2. **Full schema build**: Write migrations for `departments`, `employees`, and `leave_requests` with proper foreign keys (`restrictOnDelete` on department, `cascadeOnDelete` on leave requests), a composite unique on `(department_id, employee_code)`, and timestamps everywhere. Run, rollback, re-run cleanly.
3. **Expand/contract drill**: The `employees` table has a `full_name` column in use by running code. Produce the three migrations (add columns nullable + backfill, then a later one making them `NOT NULL`, then a final one dropping `full_name`) and write one paragraph describing which app deploy happens between each.
4. **Index forensics**: Seed 100k rows into `leave_requests`. Run `EXPLAIN` on `WHERE tenant_id = ? AND status = 'pending' ORDER BY created_at DESC` before and after adding `(tenant_id, status, created_at)`. Record rows-examined for both.
5. **Constraint hardening**: Add check constraints to `invoices` (`total_amount >= 0`, `due_date >= issued_date`) via raw statements with correct `down()` methods, then write a failing `DB::table('invoices')->insert()` proving the database rejects bad data even without validation.

## Mini Project

**Build the schema layer for "Leavr", a leave-management module.**

Requirements checklist:

- [ ] Connections: default `mysql` + `reporting` read-only connection defined (may point at the same server locally)
- [ ] Tables: `tenants`, `departments`, `employees`, `leave_types`, `leave_requests`, `leave_balances`
- [ ] Every tenant-scoped table has `tenant_id` FK first in its composite indexes
- [ ] `leave_requests`: FKs to employee/leave_type with correct delete behavior, `status` string with default `'pending'`, check constraint `days_requested > 0`
- [ ] `leave_balances`: composite unique `(employee_id, leave_type_id, year)`
- [ ] `employees.email` unique **per tenant**, not globally
- [ ] All migrations rollback cleanly: `migrate:fresh` then `migrate:rollback --step=6` then `migrate` succeeds
- [ ] `schema:dump` produced and a new migration added on top of it still runs on a fresh database

## Enterprise Project Example

How this looks inside a production HRMS module:

```php
// database/migrations/2026_03_01_000000_create_leave_requests_table.php
return new class extends Migration
{
    public function up(): void
    {
        Schema::create('leave_requests', function (Blueprint $table) {
            $table->id();
            $table->foreignUlid('tenant_id')->constrained()->cascadeOnDelete();
            $table->foreignId('employee_id')->constrained()->cascadeOnDelete();
            $table->foreignId('leave_type_id')->constrained()->restrictOnDelete();
            $table->foreignId('approved_by')->nullable()
                  ->constrained(table: 'employees')->nullOnDelete();
            $table->date('starts_on');
            $table->date('ends_on');
            $table->decimal('days_requested', 4, 1);   // supports half-days
            $table->string('status', 20)->default('pending');
            $table->text('reason')->nullable();
            $table->timestamp('decided_at')->nullable();
            $table->timestamps();

            $table->index(['tenant_id', 'employee_id', 'status']);
            $table->index(['tenant_id', 'status', 'starts_on']);
        });

        DB::statement('ALTER TABLE leave_requests ADD CONSTRAINT chk_lr_days CHECK (days_requested > 0)');
        DB::statement('ALTER TABLE leave_requests ADD CONSTRAINT chk_lr_range CHECK (ends_on >= starts_on)');
    }

    public function down(): void
    {
        Schema::dropIfExists('leave_requests');
    }
};
```

Notes an architect would attach to this in review: `tenant_id` is a ULID because tenants are exposed in URLs; `approved_by` is nullable and `nullOnDelete` because an approver leaving the company must not delete leave history; the two composite indexes cover the two dashboard queries ("my requests" and "pending approvals this month"); both business-rule constraints are duplicated as Form Request validation for good error messages, but the database enforces them for every code path.

## Interview Questions

1. **Why should you never edit a migration that has already run in shared environments?**
   Because migrations are recorded in the `migrations` table by filename; edited files never re-run on existing databases, so fresh and existing environments diverge silently. Fix forward with a new migration.

2. **What does `sticky => true` do in a read/write split configuration?**
   After the first write in a request, all subsequent reads in that same request use the write connection, preventing read-after-write inconsistency caused by replication lag. It offers no protection across requests.

3. **When would you choose `restrictOnDelete` over `cascadeOnDelete`?**
   When the child rows represent independent business records (employees in a department) rather than owned data (lines of an invoice). Restrict forces the application to make an explicit decision instead of silently mass-deleting.

4. **Explain the leftmost-prefix rule for composite indexes.**
   An index on `(a, b, c)` can serve queries filtering on `a`, on `a,b`, or on `a,b,c` — but not on `b` or `c` alone, because the B-tree is sorted by `a` first. Column order should match query patterns, most-filtered column first.

5. **What is migration squashing and what is its main gotcha?**
   `schema:dump` writes the current schema to a SQL file; fresh installs load it and run only newer migrations. The dump is database-driver-specific — a MySQL dump cannot bootstrap a SQLite test database.

6. **How do you achieve a zero-downtime column rename?**
   Expand/contract: add the new column, dual-write from application code, backfill old rows, switch reads to the new column, and only in a later release drop the old column. Every intermediate schema state works with both adjacent code versions.

7. **Why do check constraints belong in the database when Laravel already has validation?**
   Validation only guards HTTP request paths. Queue jobs, artisan commands, raw queries, and future services bypass it. The constraint makes the invariant unconditional.

8. **What happens to `env()` calls after `config:cache`, and why does it matter?**
   All config values are serialized to a cached file and `.env` is not loaded; `env()` outside config files returns `null`. Any code reading `env()` directly works locally and breaks in production.

## Laravel Documentation References

- https://laravel.com/docs/12.x/database — configuration, read/write connections, sticky
- https://laravel.com/docs/12.x/migrations — tables, columns, modifiers, indexes, foreign keys, squashing
- https://laravel.com/docs/12.x/queries — query builder used in backfills
- https://laravel.com/docs/12.x/configuration — environment configuration and config caching

## Additional Resources

- Book: *High Performance MySQL, 4th Edition* (Silvia Botros, Jeremy Tinley) — indexing and online DDL chapters
- Book: *SQL Antipatterns, Volume 1* (Bill Karwin) — schema design failures worth memorizing
- Article: "Zero downtime Laravel deployments" — search the Laravel News archive for expand/contract write-ups
- Tool: `gh-ost` (GitHub) and `pt-online-schema-change` (Percona) for online schema changes on large MySQL tables
- Package: `doctrine/dbal` history — understand why Laravel 10+ no longer needs it for column changes
- Video: Laracasts series "Understanding Database Indexing" for `EXPLAIN`-driven index design
