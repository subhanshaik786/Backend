# Phase 5 · Lesson 5 — Keys, UUIDs & Model Identity

> **Phase 5 — Eloquent ORM** · Estimated time: **4 hours**

## Learning Objectives

- [ ] Configure custom, non-incrementing, and non-integer primary keys correctly (all three dials)
- [ ] Use `HasUuids` and `HasUlids` and explain what each changes about the model
- [ ] Argue the UUIDv4 vs ULID/UUIDv7 primary-key trade-off with storage-engine reasoning, not folklore
- [ ] Choose storage representations (CHAR vs BINARY vs native types) deliberately
- [ ] Explain why Eloquent has no composite-key support and apply the standard workarounds
- [ ] Control route model binding identity with `getRouteKeyName` and scoped bindings

## Why This Topic Exists

"What uniquely identifies this row?" sounds settled — an auto-incrementing integer — until enterprise requirements arrive. Sequential IDs in URLs leak business intelligence (`/invoices/10453` tells a competitor your invoice volume; iterating `/employees/1..N` is an enumeration attack waiting on one missing policy check). Multi-datacenter and offline-first systems need IDs generated *before* they reach the database. Merging two tenants' data — or importing an acquisition's HR records — collides identical auto-increment ranges.

So identity becomes a design decision with three separate concerns that beginners conflate: the **primary key** (what the storage engine clusters and joins on), the **public identifier** (what URLs and APIs expose), and the **natural/business key** (what the domain considers unique — employee code, invoice number). The best schemas often use all three on one table. This lesson gives you the machinery — and the performance reasoning that makes random UUIDs as clustered primary keys a measurable mistake on write-heavy tables.

## Theory

### 1. The Three Key Dials

Eloquent's assumptions: key column `id`, auto-incrementing, integer. Deviate from any and you must say so — half-configured custom keys are a classic source of "why does `find()` return the wrong row":

```php
class Country extends Model
{
    protected $primaryKey = 'iso_code';   // dial 1: column name
    public $incrementing = false;         // dial 2: DB does not generate it
    protected $keyType = 'string';        // dial 3: PHP type (int|string)
}
```

Why each dial matters:

- `$primaryKey` drives `find()`, `save()`'s WHERE clause, relation defaults (`hasMany` guesses `country_iso_code`? No — it guesses `country_id`; foreign keys derive from the model *name*, so custom-keyed relations usually need explicit key arguments).
- `$incrementing = false` stops Eloquent from reading `lastInsertId()` back into the model after INSERT — with it wrongly `true`, your string key gets overwritten with `0`/garbage in memory.
- `$keyType = 'string'` prevents integer-casting the key (a UUID cast to int becomes `0`, and `find($uuid)` silently matches nothing or the wrong row on lax drivers).

Related model helpers: `$model->getKey()`, `$model->getKeyName()`, `$model->getQualifiedKeyName()` — use these in generic code (traits, observers) instead of hardcoding `id`.

### 2. HasUuids and HasUlids

The traits handle all three dials plus generation:

```php
use Illuminate\Database\Eloquent\Concerns\HasUlids;
use Illuminate\Database\Eloquent\Concerns\HasUuids;

class Invoice extends Model
{
    use HasUlids;    // 26-char Crockford base32, lexicographically time-sortable
}

class ApiToken extends Model
{
    use HasUuids;    // Laravel ≥11.4: generates UUID v7 (time-ordered) by default;
                     // older releases generated random v4 — know which your app is on
}
```

What the traits actually do (via `bootHasUuids`/trait booting from the previous lesson): set `$incrementing = false` and `$keyType = 'string'` through overridden methods, and register a `creating` hook filling the key (and any columns listed in `uniqueIds()`) when empty.

```php
// Multiple generated columns — PK plus a public identifier:
class Employee extends Model
{
    use HasUlids;

    public function uniqueIds(): array
    {
        return ['id', 'public_id'];
    }
}

// Migrations:
$table->ulid('id')->primary();
$table->foreignUlid('employee_id')->constrained();   // FKs must match the type

// Custom generation (e.g., prefixed IDs à la Stripe):
public function newUniqueId(): string
{
    return 'inv_'.Str::ulid();
}
```

Because the ID exists **before** insert (`creating` hook), you can reference `$model->id` when building related records in the same transaction, dispatch it to logs, or hand it to a client optimistically — the property that makes client-generated identity and event sourcing workable.

### 3. UUIDv4 vs ULID/UUIDv7 as Primary Key — the Real Trade-off

InnoDB (and SQL Server with a clustered PK) stores the table **physically ordered by primary key**. That single fact decides this argument:

```
Auto-increment / ULID / UUIDv7 (time-ordered inserts):
  every new row appends to the rightmost leaf page
  ┌──────┬──────┬──────┬──────┐
  │ p1   │ p2   │ p3   │ p4 ← │  sequential writes, hot pages cached,
  └──────┴──────┴──────┴──────┘  pages fill ~100%

UUIDv4 (random inserts):
  every new row lands on a RANDOM page
  ┌──▼───┬───▼──┬──▼───┬───▼──┐  every insert may touch a cold page →
  │ p1   │ p2   │ p3   │ p4   │  buffer-pool churn, page splits,
  └──────┴──────┴──────┴──────┘  pages ~50-70% full (fragmentation)
```

Consequences of random-key clustering, measured on real systems: insert throughput degrades sharply once the index exceeds the buffer pool (every insert becomes a disk read + dirty page); the table and every secondary index (which store the PK per entry) bloat 2–4× vs integers; range scans ("last 1 000 invoices") lose all locality; replication and backups grow accordingly.

ULID and UUIDv7 fix the *ordering* problem while keeping decentralized generation: a millisecond timestamp prefix means inserts are approximately append-only again. Remaining costs vs `BIGINT`: 26–36 bytes vs 8 per key occurrence (PK + every FK + every secondary index entry), and slower key comparisons. Hence the pragmatic enterprise matrix:

| Table profile | Recommended identity |
|---|---|
| Internal, high-volume, never in URLs (attendance_logs, pivot tables) | `id()` BIGINT auto-increment |
| Exposed in URLs/APIs, moderate volume | BIGINT PK **+ indexed ULID `public_id`** for routing |
| Distributed/client-generated identity required, or merge-safe data | ULID/UUIDv7 as actual PK |
| Cross-system references, security tokens | UUID, never sequential |

The hybrid (row 2) is the workhorse: joins and clustering stay integer-cheap internally; the outside world sees only opaque, non-enumerable identifiers.

Never do the halfway version: keeping v4 UUIDs but "just for the API" while also making them the clustered PK — you pay v4's write penalty for an ordering benefit you threw away.

### 4. Storing UUIDs Efficiently

- **MySQL**: `$table->uuid()` is `CHAR(36)`. Compact alternative: `BINARY(16)` with `UUID_TO_BIN()/BIN_TO_UUID()` (MySQL 8's swap-flag variant reorders v1 timestamps; unnecessary for v7/ULID which are already ordered). The cost is tooling friction — every manual query needs conversion. Most teams accept `CHAR(26)` ULIDs as the compromise: ordered, readable, indexable, 10 bytes smaller than UUID text.
- **PostgreSQL**: a native 16-byte `uuid` type — use it (`$table->uuid()` maps to it); with UUIDv7 there is little reason for anything else.
- **Collation trap (MySQL)**: key columns as `utf8mb4` general text waste index bytes; keep UUID/ULID columns `ascii`/binary collation, or at least be consistent — joining a `CHAR(36) utf8mb4` FK to an `ascii` PK forfeits index use.
- **Case**: ULIDs are canonically uppercase, Laravel lowercases `Str::ulid()` string output contexts vary — normalize once (mutator) and enforce with a check constraint if externally supplied.

### 5. Composite Keys — Why Not, and Workarounds

Legacy and warehouse schemas love composite PKs (`(tenant_id, employee_code)`, `(order_id, line_no)`). **Eloquent does not support composite primary keys**, deliberately: `find()`, `getKey()`, route binding, relation matching, model serialization to queues, `associate()` — the entire identity plumbing assumes one scalar key. Bolting arrays onto `$primaryKey` breaks silently in exactly the places you test least (queued model serialization is the classic).

Workarounds, in order of preference:

```php
// 1. Surrogate key + composite UNIQUE — the default answer
Schema::create('leave_balances', function (Blueprint $table) {
    $table->id();                                            // Eloquent's key
    $table->foreignId('employee_id')->constrained();
    $table->foreignId('leave_type_id')->constrained();
    $table->year('year');
    $table->decimal('remaining_days', 4, 1);
    $table->unique(['employee_id', 'leave_type_id', 'year']); // the REAL identity
});
// Domain lookups go through the natural key; plumbing uses id:
LeaveBalance::where(['employee_id' => $e->id, 'leave_type_id' => $t->id, 'year' => 2026])->sole();
```

```php
// 2. Read-only mapping over a legacy composite-PK table you cannot alter:
class WarehouseOrderLine extends Model
{
    protected $connection = 'warehouse';
    protected $table = 'order_lines';       // PK (order_id, line_no)
    public $incrementing = false;
    public $timestamps = false;

    // Treat as query-only: no save()/find(); updates via query builder with
    // BOTH key columns in the WHERE — a base-class guard enforcing this is wise.
    public function scopeWhereKey2(Builder $q, int $orderId, int $lineNo): Builder
    {
        return $q->where('order_id', $orderId)->where('line_no', $lineNo);
    }
}
```

3. For pivot tables, Laravel's own answer *is* the composite unique + hidden surrogate (or no model at all — `BelongsToMany` addresses pivots without a model). 4. If a package must be used, `topclaudy/compoships` covers composite *relation* keys (not PKs) for legacy schemas — understand it papers over relations only.

The architectural take: composite keys encode identity into data the app must thread through every reference. Surrogate + unique constraint gives the same integrity with none of the plumbing loss — which is why even DBA-driven shops converge there for ORM-facing tables.

### 6. Route Keys — Public Identity

Route model binding resolves `{employee}` by primary key unless told otherwise:

```php
class Employee extends Model
{
    use HasUlids;

    public function uniqueIds(): array
    {
        return ['id', 'public_id'];
    }

    public function getRouteKeyName(): string
    {
        return 'public_id';               // URLs use the opaque identifier
    }
}

// Route: /employees/01J1ZK8Q2E9V7R3T5Y6B8N0M4C
Route::get('/employees/{employee}', [EmployeeController::class, 'show']);

// route() helpers automatically use the route key:
route('employees.show', $employee);   // no ->public_id needed
```

Alternatives and refinements:

```php
// Per-route override — PK internally, slug on the public site:
Route::get('/docs/{document:slug}', ...);

// Scoped child bindings — the URL itself enforces ownership:
Route::get('/departments/{department}/employees/{employee:public_id}', ...)
    ->scopeBindings();
// → Employee resolved via $department->employees()->where('public_id', ...) → 404 on mismatch

// HasUuids/HasUlids bonus: resolveRouteBinding validates format first, so
// /employees/not-a-ulid 404s cheaply without touching the database.
```

Whatever column routes bind on must be **unique and indexed** — binding runs a `firstOrFail` on it for every request. And remember the tenancy interaction from Lesson 3: binding queries pass through global scopes, so a tenant-scoped model 404s on other tenants' route keys — the behavior you want, provided tenant middleware runs before binding substitution.

## Real-World Use Cases

- **HRMS**: `employees` uses the hybrid — BIGINT `id` for FK-heavy internals (payslips, attendance, leave), ULID `public_id` for URLs and the mobile API; enumeration of `/employees/1..N` becomes impossible.
- **ERP**: `invoices` carry three identities: surrogate `id`, ULID `public_id` for the customer portal link, and the legally mandated gapless `invoice_number` (assigned from a locked counter — sequential by law, never used as a key).
- **Multi-tenant SaaS**: `tenants.id` is a ULID so landlord and tenant records merge/migrate across shards without collision; queue payloads and webhooks reference tenant ULIDs safely.
- **CRM with offline mobile**: field reps create contacts offline; the app generates UUIDv7s client-side, syncing later without ID reconciliation.
- **Acquisition data merge**: importing an acquired company's HR data into an auto-increment schema forces ID remapping of every FK; the ULID-keyed tables merge untouched — the day this pays for itself.

## Best Practices

| Practice | Rationale |
|---|---|
| Default to BIGINT PK + ULID `public_id` for exposed models | Integer join/cluster performance, opaque public identity |
| Time-ordered identifiers (ULID/UUIDv7) whenever a string key is the PK | Preserves append-only insert locality on clustered storage |
| Never expose auto-increment IDs in URLs, APIs, or webhooks | Enumeration + business-intelligence leakage |
| Set all three key dials together for custom keys | Half-configured keys corrupt in-memory state silently |
| FK column type must mirror the referenced PK exactly | `foreignUlid` ↔ `ulid`; mismatch breaks constraints and index use |
| Surrogate key + composite UNIQUE instead of composite PK | Full Eloquent compatibility, same integrity |
| Route-bind on indexed unique columns only | Binding is a per-request `firstOrFail` |
| `scopeBindings()` on nested tenant/owner routes | Ownership enforced by the resolver, not per-controller checks |
| Business numbers (invoice no.) are attributes, never keys | Legal formats change; keys must not |
| Use `getKey()/getKeyName()` in shared traits/observers | Generic code must not assume `id` |

## Common Mistakes

**Half-configured custom key** ❌

```php
class Country extends Model
{
    protected $primaryKey = 'iso_code';   // incrementing still true, keyType int:
}                                          // find('IN') casts to 0; saved model's
                                           // key overwritten by lastInsertId
```

✅

```php
class Country extends Model
{
    protected $primaryKey = 'iso_code';
    public $incrementing = false;
    protected $keyType = 'string';
}
```

**Random v4 UUIDs as clustered PK on a hot table** ❌

```php
Schema::create('attendance_logs', function (Blueprint $table) {
    $table->uuid('id')->primary();        // 50k inserts/hr scattered across the
    $table->foreignUuid('employee_id');   // clustered index; buffer-pool churn
});
```

✅

```php
Schema::create('attendance_logs', function (Blueprint $table) {
    $table->id();                                      // append-only clustering
    $table->foreignId('employee_id')->constrained();   // 8-byte FKs everywhere
});
// Nothing here is URL-exposed; no public_id needed.
```

**FK type mismatch** ❌

```php
$table->ulid('id')->primary();            // employees
// ...
$table->foreignId('employee_id');         // BIGINT pointing at CHAR(26): constraint fails
```

✅

```php
$table->foreignUlid('employee_id')->constrained();
```

**Sequential IDs in public URLs** ❌

```php
Route::get('/invoices/{invoice}', ...);   // /invoices/10453 → volume leaked,
                                          // enumeration one policy-bug away
```

✅

```php
// Invoice uses HasUlids for public_id + getRouteKeyName() => 'public_id'
Route::get('/invoices/{invoice}', ...);   // /invoices/inv_01J1ZK8Q2E...
```

**Faking a composite PK** ❌

```php
protected $primaryKey = ['employee_id', 'leave_type_id', 'year'];  // arrays are not
// supported: find(), route binding, queued model serialization all break
```

✅

```php
$table->id();
$table->unique(['employee_id', 'leave_type_id', 'year']);   // identity enforced;
// Eloquent plumbing intact
```

## Performance Considerations

- **Key width is multiplied, not added**: the PK is copied into every secondary index entry and every referencing FK. On a 100M-row table with four secondary indexes, UUID-vs-BIGINT is tens of GB — before replicas and backups.
- **Insert locality is the big lever**: time-ordered keys keep the working set (rightmost pages) in the buffer pool. Random keys make the working set the *entire index*; once it exceeds RAM, insert latency cliff-dives. This is the empirical basis of every "UUIDs slowed our writes" postmortem.
- **UUIDv7/ULID under high concurrency** have same-millisecond randomness — near-ordered is enough; page splits stay rare.
- **Joins compare keys constantly**: 8-byte integer comparisons beat 26/36-char string comparisons; on join-heavy reporting queries the difference is measurable, another point for integer-internal/ULID-external.
- **`BINARY(16)` storage** halves UUID text width at real ergonomic cost; ULID `CHAR(26)` with ascii collation is usually the better trade on MySQL. PostgreSQL native `uuid` makes the question moot.
- **Route binding on `public_id`** adds one indexed unique lookup per request — with the format pre-validation from `HasUuids`/`HasUlids`, garbage input never even reaches the database.

## Security Considerations

- **IDOR's cheapest mitigation is opacity**: sequential IDs let an attacker iterate the keyspace, converting any single missing authorization check into a full data dump. ULIDs/UUIDs make resource guessing computationally irrelevant — defense in depth *alongside* policies, never instead of them.
- **Business-metrics leakage**: sequential invoice/customer/employee IDs disclose volumes and growth to anyone who sees two IDs some time apart (the classic "German tank problem"). Opaque public IDs close it.
- **ULIDs/UUIDv7 embed a timestamp**: the creation instant is decodable from the ID. Usually harmless; occasionally not (anonymous reports, medical records where creation time is sensitive) — for those, random v4 in the public identifier is the right call despite its PK unsuitability (it isn't the PK in the hybrid pattern anyway).
- **Identifiers are not secrets**: an unguessable ID is not authentication. Signed URLs, tokens, and policies still gate access; treat any "security by ULID" argument in review as a bug.
- **Scoped bindings as an authorization layer**: `->scopeBindings()` makes `/departments/{d}/employees/{e}` structurally incapable of resolving another department's employee — resolver-level enforcement that cannot be forgotten in a controller.
- **Cross-tenant merges and backups**: globally unique keys mean restored/merged rows can never silently collide into another tenant's identity space — an integrity property with direct security value.

## Hands-On Exercises

1. **Dial drill**: Model a legacy `currencies` table (PK `code CHAR(3)`, no timestamps). Break it first — set only `$primaryKey` and watch `find('EUR')` and a `save()` misbehave — then fix all three dials and prove `find`, `update`, and a `hasMany('rates')` with explicit keys work.
2. **Hybrid identity refit**: Take an `invoices` table on auto-increment with IDs already in URLs. Migration-add a ULID `public_id` (backfilled in chunks), switch `getRouteKeyName()`, keep old integer URLs working via a fallback binding closure that 301-redirects. Zero downtime, tested.
3. **Benchmark the folklore**: Script inserts of 500k rows into three otherwise-identical tables keyed by BIGINT, UUIDv4 `CHAR(36)`, and ULID `CHAR(26)`. Chart rows/sec over time and final table+index sizes (`information_schema.tables`). Write five sentences of conclusions — your own numbers, not a blog's.
4. **Composite-key rescue**: Given a warehouse `order_lines` table with PK `(order_id, line_no)`, build the read-only mapped model with a `whereKey2` scope, plus an importer that copies rows into a surrogate-keyed local table with the composite UNIQUE. Assert idempotent re-import via `upsert` on the natural key.
5. **Scoped binding security test**: Routes `/departments/{department}/employees/{employee:public_id}` with `scopeBindings()`. Feature tests: correct pair 200s; valid employee ULID under the wrong department 404s; malformed ULID 404s without a query (assert with `expectsDatabaseQueryCount`).

## Mini Project

**"Public API Identity Layer" for an HRMS.**

Retrofit opaque identity onto `Employee`, `Department`, `LeaveRequest` and expose them safely.

Requirements checklist:

- [ ] All three models keep BIGINT internal PKs; gain unique indexed `public_id` ULIDs via a shared `HasPublicId` trait (`uniqueIds`, `getRouteKeyName`, prefixed `newUniqueId`: `emp_`, `dep_`, `lr_`)
- [ ] Backfill migration chunks through existing rows without model events
- [ ] All web + API routes bind on `public_id`; nested employee routes under departments use `scopeBindings()`
- [ ] No response body, log line, or queue payload contains an internal integer ID — enforced by a test scanning serialized output
- [ ] Invoice-style gapless `leave_request_number` per tenant from a locked counter table, displayed but never bound
- [ ] Enumeration test: 50 sequential integer guesses against the API all 404
- [ ] Benchmark note (from exercise 3 data) committed to `docs/identity-decisions.md` justifying the hybrid choice

## Enterprise Project Example

The identity portfolio of one table, as it ends up in a mature multi-tenant ERP:

```php
Schema::create('invoices', function (Blueprint $table) {
    $table->id();                                   // 1. surrogate PK: joins, FKs, clustering
    $table->ulid('public_id')->unique();            // 2. public identity: URLs, API, webhooks
    $table->foreignUlid('tenant_id')->constrained();
    $table->string('invoice_number', 30);           // 3. business identity: legal, gapless,
    $table->unique(['tenant_id', 'invoice_number']); //    unique per tenant — an attribute
    $table->decimal('grand_total', 14, 2);
    $table->timestamps();
});
```

```php
class Invoice extends Model
{
    use HasUlids, BelongsToTenant;

    public function uniqueIds(): array
    {
        return ['public_id'];                        // PK stays auto-increment
    }

    public function newUniqueId(): string
    {
        return 'inv_'.Str::ulid();
    }

    public function getRouteKeyName(): string
    {
        return 'public_id';
    }

    protected static function booted(): void
    {
        static::creating(function (self $invoice) {
            // gapless legal number, race-safe via locked counter row
            $invoice->invoice_number ??= InvoiceCounter::nextFor($invoice->tenant_id);
        });
    }
}
```

Each identity serves one master: the database engine gets the 8-byte clustered key it performs best with; the internet gets `inv_01J1ZK8Q2E…`, unguessable and merge-safe; the tax authority gets `2026-000481`, gapless and per-tenant. Nobody's requirement bends the others' — which is what "identity is a design decision" means in practice.

## Interview Questions

1. **What three model properties must change for a string natural key, and what breaks if you miss one?**
   `$primaryKey`, `$incrementing = false`, `$keyType = 'string'`. Missing `incrementing` lets Eloquent overwrite the key with `lastInsertId()` after insert; missing `keyType` integer-casts lookups (`find('IN')` → `0`), silently matching nothing.

2. **Why are random UUIDv4 primary keys slow on InnoDB, and why do ULID/UUIDv7 largely fix it?**
   InnoDB clusters rows by PK; random keys scatter inserts across the whole index, causing page splits, half-full pages, and buffer-pool misses once the index outgrows RAM. ULID/UUIDv7 prefix a timestamp, making inserts near-append-only and restoring locality — while keeping decentralized generation.

3. **Describe the hybrid identity pattern and why enterprises converge on it.**
   BIGINT auto-increment PK internally (cheap joins, compact FKs/indexes, ideal clustering) plus a unique indexed ULID/UUID `public_id` used for routing and APIs (opaque, non-enumerable, merge-safe). Each identity does what it is best at.

4. **Why doesn't Eloquent support composite primary keys?**
   The identity plumbing — `find`, `getKey`, route binding, relation matching, queued-model serialization — assumes one scalar key. Supporting arrays would complicate every layer for a case cleanly solved by a surrogate key plus a composite unique constraint, which is the recommended workaround.

5. **What does `HasUlids` actually change on a model?**
   Via trait booting: marks the key non-incrementing and string-typed, and registers a `creating` hook generating ULIDs for the key and any `uniqueIds()` columns — so the identifier exists before insert. It also adds route-binding format pre-validation.

6. **How do you keep an invoice number requirement (gapless, sequential) from conflicting with key design?**
   Make it a plain attribute with a per-tenant unique constraint, assigned from a locked counter row in the creating hook/transaction. Auto-increment cannot be gapless (rollbacks burn values), and legal formats change — so it must never be the key or the route key.

7. **What is `scopeBindings()` and what security property does it add?**
   Nested route bindings resolve children through the parent's relationship query (`$department->employees()...`), so a valid child identifier under the wrong parent 404s at the resolver — ownership enforcement that no controller can forget.

8. **A ULID exposes something a v4 UUID does not. What, and when does it matter?**
   Its creation timestamp (millisecond prefix) is decodable from the identifier. Irrelevant for most business records; significant for privacy-sensitive artifacts (anonymous submissions, medical events) where creation time itself is confidential — use random identifiers for those public IDs.

## Laravel Documentation References

- https://laravel.com/docs/12.x/eloquent#primary-keys — key name, incrementing, key type
- https://laravel.com/docs/12.x/eloquent#uuid-and-ulid-keys — `HasUuids`, `HasUlids`, `uniqueIds`, `newUniqueId`
- https://laravel.com/docs/12.x/routing#route-model-binding — `getRouteKeyName`, column bindings, `scopeBindings`, `withTrashed`
- https://laravel.com/docs/12.x/migrations#column-method-ulid — `ulid`, `uuid`, `foreignUlid`, `foreignUuid`
- https://laravel.com/docs/12.x/strings#method-str-ulid — `Str::ulid()`, `Str::uuid7()`

## Additional Resources

- Spec: ULID specification (github.com/ulid/spec) and RFC 9562 (UUIDv7) — read both once; they are short
- Article: Percona blog, "UUIDs are Popular, but Bad for Performance" — the measured InnoDB analysis behind §3
- Article: PlanetScale/Shopify engineering posts on ID generation at scale — hybrid patterns in the wild
- Book: *High Performance MySQL, 4th Ed.* — clustered index internals underpinning every claim in this lesson
- Package: `topclaudy/compoships` — composite relation keys for legacy schemas (know its limits)
- Reference: Stripe API object IDs (`in_`, `cus_` prefixes) — the prefixed-identifier convention worth copying
