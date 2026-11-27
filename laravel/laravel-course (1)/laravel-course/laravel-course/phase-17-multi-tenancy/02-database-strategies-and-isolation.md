# Phase 17 · Lesson 2 — Database Strategies & Data Isolation

> **Phase 17 — Multi-Tenancy** · Estimated time: **6 hours**

## Learning Objectives

- [ ] Implement shared-database tenancy correctly: scoping, composite indexes, unique-per-tenant constraints
- [ ] Implement database-per-tenant: dynamic connections, migration orchestration, per-tenant backup/restore
- [ ] Explain schema-per-tenant and where it fits between the two
- [ ] Use the full trade-off matrix (cost, isolation, noisy neighbors, compliance, migrations at 1,000 tenants) to justify a choice
- [ ] Evaluate `stancl/tenancy` and `spatie/laravel-multitenancy` against a hand-rolled approach
- [ ] Build cross-tenant reporting for the platform owner without weakening tenant isolation

## Why This Topic Exists

Lesson 1 answered "which tenant is this?" This lesson answers the more expensive question: **where does each tenant's data physically live?** The choice is close to irreversible — migrating 400 production tenants from shared-database to database-per-tenant is a months-long project — so it must be made deliberately, against explicit criteria: how strong must isolation be (contractually, legally)? how many tenants at what size? who pays for idle databases? what does a migration deploy look like at 1,000 tenants?

There is no universally right answer. There is a right answer *for a given product*, and this lesson gives you the matrix to find it — plus production-grade implementations of each strategy.

## Theory

### 1. Strategy A — shared database, `tenant_id` column

Every tenant-owned table carries `tenant_id`; the `BelongsToTenant` global scope (Lesson 1) filters every query. One database, one schema, one migration run.

**Migration pattern:**

```php
Schema::create('leave_requests', function (Blueprint $table) {
    $table->id();
    $table->foreignUlid('tenant_id')->constrained()->cascadeOnDelete();
    $table->foreignId('employee_id')->constrained();
    $table->string('type');
    $table->date('starts_at');
    $table->date('ends_at');
    $table->unsignedSmallInteger('days');
    $table->string('status')->index();
    $table->timestamps();

    // Composite indexes LEAD with tenant_id — every query filters on it first
    $table->index(['tenant_id', 'employee_id', 'starts_at']);
    $table->index(['tenant_id', 'status', 'created_at']);
});
```

**Why indexes lead with `tenant_id`:** every production query has `WHERE tenant_id = ?` prepended by the scope. An index on `(status, created_at)` alone forces the engine to scan matching rows across *all* tenants then filter; `(tenant_id, status, created_at)` jumps straight to the tenant's slice. Rule: audit `EXPLAIN` output for any index that doesn't lead with `tenant_id` on a tenant-owned table — it is usually dead weight or a performance bug.

**Unique-per-tenant constraints:** global uniqueness is wrong in shared tables — two tenants can both have `employee_code = "E-001"`:

```php
// ❌ blocks tenant B because tenant A used the code
$table->unique('employee_code');

// ✅ unique within a tenant
$table->unique(['tenant_id', 'employee_code']);
```

And validation must match:

```php
Rule::unique('employees', 'employee_code')
    ->where('tenant_id', app(TenantContext::class)->tenant()->id)
```

**Foreign-key hardening (optional but recommended):** cross-tenant references (a `leave_requests.employee_id` pointing at another tenant's employee) are prevented in code by scoped route binding (Lesson 3); defense in depth adds a composite FK `(tenant_id, employee_id) REFERENCES employees (tenant_id, id)` on engines that support it, making the invalid state unrepresentable.

### 2. Strategy B — database-per-tenant

Each tenant gets its own database; tenant tables have **no** `tenant_id` column. The app switches the default connection per request/job.

**Dynamic connections:**

```php
// app/Domains/Tenancy/DatabaseSwitcher.php
final class DatabaseSwitcher
{
    public function switchTo(Tenant $tenant): void
    {
        config([
            'database.connections.tenant' => [
                ...config('database.connections.pgsql'),
                'database' => "tenant_{$tenant->id}",
                // enterprise tier may override host: dedicated cluster
                'host'     => $tenant->db_host ?? config('database.connections.pgsql.host'),
            ],
        ]);

        DB::purge('tenant');                       // drop any previous PDO
        DB::reconnect('tenant');
        DB::setDefaultConnection('tenant');
    }

    public function switchToCentral(): void
    {
        DB::setDefaultConnection('pgsql');
        DB::purge('tenant');
    }
}
```

Tenant models simply omit tenancy code entirely; central models (Tenant, plans, billing) pin themselves:

```php
final class Tenant extends Model
{
    protected $connection = 'pgsql';   // always the central database
}
```

**Provisioning** now includes database creation:

```php
final class ProvisionTenantDatabaseAction
{
    public function execute(Tenant $tenant): void
    {
        DB::connection('pgsql')->statement(
            sprintf('CREATE DATABASE %s', 'tenant_'.$tenant->id)   // id is ULID: safe charset,
        );                                                          // never interpolate user input

        app(DatabaseSwitcher::class)->switchTo($tenant);

        Artisan::call('migrate', [
            '--database' => 'tenant',
            '--path'     => 'database/migrations/tenant',
            '--force'    => true,
        ]);

        Artisan::call('db:seed', [
            '--database' => 'tenant',
            '--class'    => TenantBaseSeeder::class,
            '--force'    => true,
        ]);
    }
}
```

**Migration orchestration** — the operational heart of this strategy:

```php
// php artisan tenants:migrate  — loops tenants, isolates failures
final class MigrateTenantsCommand extends Command
{
    protected $signature = 'tenants:migrate {--tenant=* : only these tenant ids}';

    public function handle(DatabaseSwitcher $switcher): int
    {
        $failed = [];

        Tenant::query()
            ->when($this->option('tenant'), fn ($q, $ids) => $q->whereIn('id', $ids))
            ->orderBy('id')
            ->each(function (Tenant $tenant) use ($switcher, &$failed) {
                try {
                    $switcher->switchTo($tenant);
                    Artisan::call('migrate', [
                        '--database' => 'tenant',
                        '--path'     => 'database/migrations/tenant',
                        '--force'    => true,
                    ]);
                    $this->info("migrated: {$tenant->slug}");
                } catch (Throwable $e) {
                    $failed[] = $tenant->slug;
                    report($e);                       // continue; don't strand the fleet
                } finally {
                    $switcher->switchToCentral();
                }
            });

        $this->table(['failed tenants'], array_map(fn ($s) => [$s], $failed));

        return $failed === [] ? self::SUCCESS : self::FAILURE;
    }
}
```

**Backup/restore per tenant** becomes trivially clean: `pg_dump tenant_01J...` per tenant on its own schedule; restoring one tenant to a point in time touches nobody else — the killer feature for enterprise contracts ("restore our data to yesterday 14:00" is a routine request in ERP sales).

### 3. Strategy C — schema-per-tenant

One database, one PostgreSQL schema per tenant (`tenant_acme.employees`); switch with `SET search_path`. MySQL has no true equivalent (its "schemas" are databases, collapsing into Strategy B).

```php
DB::statement('SET search_path TO tenant_'.$tenant->id.', public');
```

Middle ground: stronger separation than a column (no scope bugs; per-tenant dump via `pg_dump --schema`), cheaper than full databases (one server, one connection pool base). Costs: migration orchestration is still per-tenant (N schemas × M migrations), some tooling (backup tools, ORMs, pgbouncer modes) handles search_path poorly, and thousands of schemas × hundreds of tables strain `pg_catalog` and management tooling.

### 4. The trade-off matrix

| Criterion | Shared DB + tenant_id | Schema-per-tenant | DB-per-tenant |
|---|---|---|---|
| Infra cost at 1,000 small tenants | Lowest (one DB) | Low–medium | High (1,000 DBs or heavy consolidation) |
| Isolation strength | Logical only (code-enforced) | Strong-ish (namespace) | Strongest (physical; separable hosts) |
| Cross-tenant leak risk | Highest — one missed scope | Low — wrong search_path is loud | Lowest — data not co-located |
| Noisy neighbor (one tenant's heavy queries) | Direct impact; needs query governance | Shared buffer pool/IO still | Isolatable (move tenant to own host) |
| Compliance (data residency, "your data in your DB") | Hard to demonstrate | Arguable | Easy: point at the database |
| Migrations at 1,000 tenants | One `migrate`, seconds | 1,000 schema runs; drift management | 1,000 runs; drift + failure orchestration |
| Per-tenant backup/restore | Hard (row-level extraction) | Medium (`pg_dump --schema`) | Trivial (`pg_dump` per DB) |
| Onboarding a tenant | INSERT one row | CREATE SCHEMA + migrate | CREATE DATABASE + migrate (seconds–minutes) |
| Cross-tenant analytics (platform owner) | Trivial SQL | UNION over schemas | ETL/federation required |
| Tenant sizes it suits | Many small–medium tenants | Dozens–hundreds medium | Fewer, larger, regulated tenants |

**Practical guidance:** SaaS HRMS/CRM selling to SMBs → shared DB (thousands of small tenants, analytics matter, cost matters). ERP for regulated enterprises, 20–200 customers paying 5–6 figures → DB-per-tenant (contracts demand it; per-tenant restore is a feature). Hybrid is legitimate and common: shared DB for standard tiers, dedicated DB for the enterprise tier — the `DatabaseSwitcher` + `db_host` column above already supports it.

### 5. Packages vs hand-rolled

| | `stancl/tenancy` | `spatie/laravel-multitenancy` | Hand-rolled |
|---|---|---|---|
| Philosophy | Automatic: bootstrappers swap DB, cache, filesystem, queue behind the scenes | Explicit: you write "tasks" that run on tenant switch | You own every line |
| Multi-DB support | First-class | Supported | Yours to build (as above) |
| Single-DB support | Supported | First-class | Trait from Lesson 1 |
| Magic level | High — great until you debug it | Low–medium | None |
| Fit | Multi-DB SaaS wanting speed | Teams wanting control with guardrails | Strict requirements, hybrid models, learning |

Honest advice: for single-DB tenancy, hand-rolling (Lessons 1–3 of this phase) is ~300 lines and you understand all of them. For multi-DB with queues, storage, and cache all switching, `stancl/tenancy`'s bootstrapper coverage is hard to beat — read its source; it is a catalog of every service that carries tenant state. Choose the package when its model matches yours exactly; choose hand-rolled when you need a hybrid or must be able to explain isolation to an auditor line by line.

### 6. Cross-tenant reporting for the platform owner

The platform team needs "MRR by plan", "active employees across all tenants", "tenants nearing seat limits" — legitimate cross-tenant reads that must not weaken tenant isolation.

**Shared DB:** explicit scope bypass, confined to a dedicated, non-tenant-routed reporting namespace:

```php
// app/Platform/Reports/TenantUsageReport.php — platform admin guard only
final class TenantUsageReport
{
    public function activeEmployeeCounts(): Collection
    {
        return Employee::withoutGlobalScope(TenantScope::class)
            ->toBase()
            ->select('tenant_id', DB::raw('COUNT(*) AS employees'))
            ->whereNull('terminated_at')
            ->groupBy('tenant_id')
            ->get();
    }
}
```

**DB-per-tenant:** no single SQL statement spans tenants. Options, in increasing sophistication: (a) fan-out loop — iterate tenants, switch, aggregate in PHP (fine to ~100 tenants for nightly jobs); (b) **ETL to a warehouse** — nightly job exports per-tenant aggregates into a central `analytics` schema keyed by tenant_id, dashboards read only the warehouse (the standard answer at scale); (c) Postgres FDW/federation for ad-hoc engineering queries — never for product features.

Rules that keep reporting safe in every strategy: reporting code lives outside tenant-routed code paths, behind platform-admin authorization; it is read-only (separate DB credentials without write grants is cheap insurance); and aggregates that leave the platform team are anonymized to the tenant level.

## Real-World Use Cases

- **HRMS for SMBs (3,000 tenants, 10–200 employees each):** shared DB; composite indexes make per-tenant queries fast; platform analytics power the pricing team; enterprise tier (top 20 customers) upgraded to dedicated databases via `db_host` override.
- **ERP for manufacturers (40 tenants, GBs each):** DB-per-tenant; each customer's contract specifies backup windows and point-in-time restore; two tenants run on dedicated clusters in their own AWS accounts for data-residency clauses.
- **CRM acquired mid-flight:** legacy product was schema-per-tenant on Postgres; new features built on shared-DB conventions — the tenancy layer (context + switcher) hides the difference while schemas are consolidated tenant by tenant.
- **Payroll SaaS in the EU:** German tenants pinned to a Frankfurt database host, French tenants to Paris — DB-per-tenant with per-tenant `db_host` is the only strategy that expresses residency naturally.

## Best Practices

| Practice | Why |
|---|---|
| Decide the strategy against the matrix, in writing (ADR), before building | Near-irreversible choice; force the criteria into the open |
| Shared DB: every index on tenant-owned tables leads with `tenant_id` | The scope adds the predicate; indexes must serve it |
| Shared DB: unique constraints are `(tenant_id, col)`; validation rules mirror them | Global uniqueness is a cross-tenant bug |
| Multi-DB: separate `database/migrations/tenant` from central migrations | Central and tenant schemas evolve independently |
| Multi-DB: migration command isolates per-tenant failures and reports drift | One broken tenant must not strand 999 others |
| Track schema version per tenant; block requests to drifted tenants | Serving requests against a half-migrated schema corrupts data |
| Keep an escape hatch: `db_host`/connection override per tenant | Hybrid tiers and noisy-neighbor evacuation |
| Reporting reads via warehouse/read-only creds, never in tenant request paths | Isolation preserved; analytics can't write |

## Common Mistakes

**Mistake 1 — Indexes that ignore tenancy**

```php
// ❌ scans all tenants' rows for status, then filters by tenant
$table->index(['status', 'created_at']);
```

```php
// ✅ tenant-first composite; the scope's predicate is served by the index
$table->index(['tenant_id', 'status', 'created_at']);
```

**Mistake 2 — Forgetting to purge connections on switch**

```php
// ❌ config changed but the old PDO (previous tenant's DB!) is still cached
config(['database.connections.tenant.database' => $db]);
DB::setDefaultConnection('tenant');
```

```php
// ✅ purge + reconnect after any connection config change
config(['database.connections.tenant.database' => $db]);
DB::purge('tenant');
DB::reconnect('tenant');
DB::setDefaultConnection('tenant');
```

**Mistake 3 — Validation unique() without tenant scoping**

```php
// ❌ "email already taken" — by a user of ANOTHER tenant (also an information leak)
'email' => ['required', 'email', Rule::unique('users', 'email')],
```

```php
// ✅ uniqueness within the tenant, matching the composite DB constraint
'email' => ['required', 'email',
    Rule::unique('users', 'email')->where('tenant_id', $this->tenantId())],
```

**Mistake 4 — Running one shared migration path against tenant DBs**

```php
// ❌ central tables (tenants, plans) created inside every tenant database
Artisan::call('migrate', ['--database' => 'tenant', '--force' => true]);
```

```php
// ✅ tenant migrations live in their own path
Artisan::call('migrate', [
    '--database' => 'tenant',
    '--path'     => 'database/migrations/tenant',
    '--force'    => true,
]);
```

## Performance Considerations

- **Shared DB at scale:** table sizes are the *sum* of all tenants — partition large tables by `tenant_id` (Postgres declarative partitioning) when hot tables pass ~10⁸ rows; the scope's predicate enables partition pruning automatically.
- **Noisy neighbors (shared DB):** one tenant's 5M-row export can saturate IO for everyone. Mitigations: per-tenant rate limits (Lesson 3), queue-only heavy exports, statement timeouts, and an evacuation path (promote tenant to dedicated DB).
- **Connection churn (multi-DB):** `purge`+`reconnect` per request adds a TCP+auth handshake; use a pooler (pgbouncer) and keep worker processes tenant-sticky where possible (route queue jobs for the same tenant to the same worker batch).
- **Migration windows (multi-DB):** 1,000 tenants × 2s per migration = 33 minutes of serial work; parallelize with a queued job per tenant (bounded concurrency) and design migrations to be online-safe (no long table locks) because tenants are live while others migrate.
- **Schema-per-tenant:** thousands of schemas bloat catalog lookups and per-connection plan caches; benchmark past ~500 schemas before committing.

## Security Considerations

- Shared DB's isolation is only as strong as the scope discipline — Lesson 3's leak-testing suite is mandatory, not optional, for this strategy.
- Database names/identifiers built from tenant attributes must come from system-generated values (ULIDs), never customer-supplied strings — identifier interpolation is SQL injection's cousin.
- Multi-DB: use distinct DB credentials for central vs tenant connections; the tenant connection's user should have no grants on the central database (a compromised tenant context cannot read the tenants/billing tables).
- Backups inherit the strategy's weakness: a shared-DB dump contains *every* tenant — encrypt at rest, restrict access, and remember GDPR erasure must reach backup retention policies too (Lesson 3).
- Compliance answers differ by strategy; know yours before the auditor asks: "logical isolation, enforced by tested global scopes + composite constraints" vs "physical isolation, database per customer".

## Hands-On Exercises

1. **Index proof.** On a seeded shared DB (50 tenants × 20k leave requests), run the pending-approvals query with `(status, created_at)` vs `(tenant_id, status, created_at)` indexes and compare `EXPLAIN ANALYZE` output. Write down the row-scan difference.
2. **Constraint sweep.** Audit every unique index in your HRMS schema; convert global uniques on tenant-owned tables to `(tenant_id, ...)` composites, and fix the matching validation rules. Add a test that two tenants can share an `employee_code`.
3. **Dynamic connections.** Build `DatabaseSwitcher` + `ProvisionTenantDatabaseAction`; provision three tenants locally, each with its own SQLite/Postgres DB, and prove `Employee::count()` differs per switch.
4. **Fleet migration drill.** Implement `tenants:migrate`, then break tenant 2's DB deliberately (drop a table). Run the command: tenants 1 and 3 must migrate; the command must exit non-zero naming tenant 2; fix and re-run only tenant 2 with `--tenant`.
5. **Reporting pipeline.** Build the shared-DB `TenantUsageReport` plus a nightly command exporting per-tenant aggregates to a `platform_metrics` table; chart tenants-by-active-employees in a platform admin page guarded by a `platform-admin` gate.

## Mini Project

**Build: hybrid-ready data layer for the HRMS.**

Requirements checklist:

- [ ] Shared-DB baseline: `BelongsToTenant` models, tenant-first composite indexes, `(tenant_id, x)` uniques with matching validation
- [ ] `DatabaseSwitcher` with `purge`/`reconnect` semantics and central/tenant credential separation
- [ ] `tenants:provision-db {tenant}` and `tenants:migrate {--tenant=*}` commands with failure isolation
- [ ] Tenant migration path (`database/migrations/tenant`) separated from central
- [ ] One demo enterprise tenant running on a dedicated database while others share (hybrid proof)
- [ ] Nightly aggregate export + platform dashboard (read-only reporting path)
- [ ] ADR documenting the chosen default strategy against the trade-off matrix

## Enterprise Project Example

Invoice module in a hybrid HRMS/ERP platform:

```
                 central DB (pgsql)
                 ├─ tenants (id, slug, plan, db_host NULL for shared)
                 ├─ tenant_domains
                 └─ platform_metrics (nightly aggregates)

 shared DB tier                     enterprise tier
 ┌──────────────────────────┐      ┌─────────────────────┐
 │ invoices (tenant_id, …)  │      │ DB tenant_01J8...   │
 │   UNIQUE (tenant_id,     │      │  invoices (no       │
 │           invoice_number)│      │   tenant_id column) │
 │ invoice_lines (…)        │      │  invoice_lines      │
 └──────────────────────────┘      └─────────────────────┘
```

```php
// Sequential invoice numbers must be PER TENANT in both strategies:
final class NextInvoiceNumber
{
    public function for(Tenant $tenant): string
    {
        // shared DB: scoped row lock; multi-DB: same code, table is already tenant-local
        return DB::transaction(function () use ($tenant) {
            $seq = InvoiceSequence::query()
                ->lockForUpdate()
                ->firstOrCreate(['year' => now()->year], ['last_number' => 0]);

            $seq->increment('last_number');

            return sprintf('INV-%d-%06d', $seq->year, $seq->last_number);
        });
    }
}
```

The sequence table uses `BelongsToTenant` in shared mode and is naturally tenant-local in dedicated mode — the action code is identical, which is the payoff of hiding the strategy behind the tenancy layer.

## Interview Questions

1. **Walk through the three database strategies and their core trade.** Shared DB + tenant_id: cheapest, one migration, weakest isolation (code-enforced). Schema-per-tenant: namespace isolation, per-schema dumps, but per-tenant migration orchestration. DB-per-tenant: strongest isolation, trivial per-tenant backup/restore and residency, highest cost and operational surface.
2. **Why must composite indexes lead with tenant_id in shared databases?** Every query carries `WHERE tenant_id = ?` from the global scope; a tenant-first index confines scans to the tenant's slice. Trailing tenant_id (or omitting it) scans across tenants and throws away the selectivity the scope provides.
3. **How do you enforce unique invoice numbers per tenant?** Composite unique `(tenant_id, invoice_number)` in the schema, `Rule::unique()->where('tenant_id', ...)` in validation, and a locked per-tenant sequence row for generation — constraint, validation, and generator must all agree.
4. **What breaks if you switch connection config without `DB::purge()`?** Laravel caches the PDO per connection name; the old handle — pointing at the previous tenant's database — keeps serving queries. Purge + reconnect after every config change is non-negotiable.
5. **Describe migrating 1,000 tenant databases safely.** Separate tenant migration path; a fleet command (or parallel queued jobs with bounded concurrency) that switches per tenant, isolates and reports failures, tracks per-tenant schema version, and blocks traffic to drifted tenants; migrations written online-safe because the fleet migrates while live.
6. **When do packages beat hand-rolled tenancy?** Multi-DB tenancy touching queues, cache, storage, and sessions — stancl/tenancy's bootstrappers cover services you would forget. Hand-roll when single-DB (small, understandable) or when hybrid/compliance requirements demand line-by-line ownership.
7. **How does the platform owner report across tenants without weakening isolation?** Shared DB: explicit `withoutGlobalScope` confined to platform-admin, read-only code paths. Multi-DB: ETL per tenant into a central warehouse keyed by tenant_id; dashboards read the warehouse only. Never cross-tenant reads inside tenant-facing requests.
8. **A big customer demands "our data in our own database" mid-life. Options?** If the tenancy layer abstracts the strategy: provision a dedicated DB, export the tenant's rows (scope-filtered dump), import, set `db_host`/connection override, verify counts/checksums, cut over behind a maintenance window, then delete source rows. This hybrid path is why even shared-DB apps should keep per-tenant connection override capability.

## Laravel Documentation References

- https://laravel.com/docs/12.x/database#configuration — multiple connections
- https://laravel.com/docs/12.x/migrations — migration paths, `--database`, `--path`
- https://laravel.com/docs/12.x/eloquent#database-connections — `$connection` per model
- https://laravel.com/docs/12.x/validation#rule-unique — scoped unique rules
- https://laravel.com/docs/12.x/artisan#calling-commands-from-code — orchestration commands
- https://laravel.com/docs/12.x/eloquent#global-scopes — the scope this lesson's shared strategy relies on

## Additional Resources

- Package: `stancl/tenancy` — multi-database tenancy with automatic bootstrappers
- Package: `spatie/laravel-multitenancy` — switch-task-based tenancy
- Book: *Architecting Multi-Tenant SaaS* — Tod Golding (pool/silo/bridge models = this lesson's A/C/B)
- Article: AWS SaaS Lens — "tenant isolation" and "data partitioning" sections
- Article: Microsoft Azure architecture center — multitenant data approaches (excellent matrix validation)
- Postgres docs: declarative partitioning; `pg_dump` schema/database selective backup
