# Phase 6 · Lesson 4 — Polymorphic Relationships

> **Phase 6 — Eloquent Relationships** · Estimated time: **5 hours**

## Learning Objectives

- [ ] Model `morphOne` and `morphMany` relations (Address, Comment, Attachment on multiple parents)
- [ ] Resolve parents dynamically with `morphTo`
- [ ] Build polymorphic many-to-many with `morphToMany` / `morphedByMany` (tagging)
- [ ] Lock type names with `Relation::enforceMorphMap()` and explain why it is non-negotiable in enterprise code
- [ ] Index morph column pairs correctly and understand why FK constraints are impossible
- [ ] Identify the situations where polymorphism is the wrong design and a concrete alternative

## Why This Topic Exists

Some child records attach to *many kinds* of parents. Addresses belong to employees and to companies. Comments appear on leave requests, invoices, and support tickets. Attachments hang off nearly everything. Without polymorphism you either create one child table per parent (`employee_addresses`, `company_addresses` — duplicated schema and code) or one nullable FK per parent on a shared table (`employee_id`, `company_id`, `invoice_id`, ... — a sparse mess that grows a column per feature).

Polymorphic relations solve this with a two-column pointer: `addressable_type` + `addressable_id` identify the parent as (class, key). One table, one model, any parent. The price is real — the database can no longer enforce referential integrity on that pointer — so this lesson is as much about *when to refuse* polymorphism as how to use it.

## Theory

### 1. `morphOne` / `morphMany` and `morphTo`

HRMS example: one `addresses` table serving employees and companies.

```
+---------------+     +---------------------------+     +---------------+
|   employees   |     |         addresses         |     |   companies   |
+---------------+     +---------------------------+     +---------------+
| id (PK)       |     | id (PK)                   |     | id (PK)       |
| first_name    |<----| addressable_id            |---->| legal_name    |
| ...           |  \  | addressable_type          |  /  | ...           |
+---------------+   \ | ('employee'|'company')    | /   +---------------+
                     \| line1, city, postal_code  |/
                      | country_code              |
                      | kind ('home'|'office')    |
                      +---------------------------+
Employee morphOne/morphMany Address (addressable)
Company  morphMany           Address (addressable)
Address  morphTo             addressable -> Employee | Company
```

Migration — `morphs()` creates both columns plus a composite index:

```php
Schema::create('addresses', function (Blueprint $table) {
    $table->id();
    $table->morphs('addressable'); // addressable_type + addressable_id + index
    $table->string('kind')->default('home');
    $table->string('line1');
    $table->string('city');
    $table->string('postal_code');
    $table->char('country_code', 2);
    $table->timestamps();
});
```

Models:

```php
class Address extends Model
{
    public function addressable(): MorphTo
    {
        return $this->morphTo();
    }
}

class Employee extends Model
{
    // Exactly one home address
    public function homeAddress(): MorphOne
    {
        return $this->morphOne(Address::class, 'addressable')
            ->where('kind', 'home');
    }

    public function addresses(): MorphMany
    {
        return $this->morphMany(Address::class, 'addressable');
    }
}

class Company extends Model
{
    public function addresses(): MorphMany
    {
        return $this->morphMany(Address::class, 'addressable');
    }
}
```

Usage mirrors normal relations, including writes:

```php
$employee->addresses()->create([
    'kind' => 'home', 'line1' => '14 Rosewood Lane',
    'city' => 'Leeds', 'postal_code' => 'LS1 4DY', 'country_code' => 'GB',
]);

$parent = $address->addressable; // Employee OR Company instance
```

`morphMany` also supports one-of-many: `$this->morphOne(Address::class, 'addressable')->latestOfMany()`.

### 2. `morphMany` for comments and attachments

The classic "on anything" child:

```php
class Comment extends Model
{
    public function commentable(): MorphTo
    {
        return $this->morphTo();
    }

    public function author(): BelongsTo
    {
        return $this->belongsTo(Employee::class, 'author_id');
    }
}

// On LeaveRequest, Invoice, SupportTicket alike:
public function comments(): MorphMany
{
    return $this->morphMany(Comment::class, 'commentable')->latest();
}
```

Prefer extracting a trait when many models share the relation:

```php
trait HasComments
{
    public function comments(): MorphMany
    {
        return $this->morphMany(Comment::class, 'commentable')->latest();
    }
}
```

### 3. `morphToMany` / `morphedByMany` — polymorphic many-to-many

Tags apply to projects, documents, and CRM deals — many tags per record, many records per tag. This needs a polymorphic *pivot*:

```
+----------+      +---------------------+      +-----------+ +-----------+
|   tags   |      |      taggables      |      | projects  | | documents |
+----------+      +---------------------+      +-----------+ +-----------+
| id (PK)  |<---- | tag_id (FK)         |      | id (PK)   | | id (PK)   |
| name     |      | taggable_id    -----+----> | name      | | title     |
| slug     |      | taggable_type       |      +-----------+ +-----------+
+----------+      | ('project'|         |
                  |  'document'|'deal') |
                  | UNIQUE(tag_id,      |
                  |  taggable_id,       |
                  |  taggable_type)     |
                  +---------------------+
Project/Document morphToMany Tag (taggable) · Tag morphedByMany Project, Document
```

```php
Schema::create('taggables', function (Blueprint $table) {
    $table->foreignId('tag_id')->constrained()->cascadeOnDelete();
    $table->morphs('taggable');
    $table->unique(['tag_id', 'taggable_id', 'taggable_type']);
});

class Project extends Model
{
    public function tags(): MorphToMany
    {
        return $this->morphToMany(Tag::class, 'taggable');
    }
}

class Tag extends Model
{
    public function projects(): MorphToMany
    {
        return $this->morphedByMany(Project::class, 'taggable');
    }

    public function documents(): MorphToMany
    {
        return $this->morphedByMany(Document::class, 'taggable');
    }
}
```

All pivot tooling from Lesson 2 works here: `attach`, `sync`, `withPivot`, `wherePivot`, custom pivots via `using(MorphPivot::class subclasses)`.

### 4. Morph maps — `enforceMorphMap` (non-negotiable in enterprise)

By default Laravel stores the **fully qualified class name** in `*_type`: `App\Models\Employee`. That means your database now depends on your PHP namespace layout. Rename or move the class — every existing row silently breaks.

Lock stable, domain-level names instead, in `AppServiceProvider::boot()`:

```php
use Illuminate\Database\Eloquent\Relations\Relation;

Relation::enforceMorphMap([
    'employee'      => \App\Models\Employee::class,
    'company'       => \App\Models\Company::class,
    'leave_request' => \App\Models\LeaveRequest::class,
    'invoice'       => \App\Models\Invoice::class,
    'project'       => \App\Models\Project::class,
    'document'      => \App\Models\Document::class,
]);
```

Why `enforceMorphMap` and not plain `morphMap`: the enforced variant **throws** when any unmapped model is used in a morph, instead of silently writing an FQCN. In a large team that turns "someone forgot to register the new model" from data corruption into a failing test on the first CI run.

Rules:

- Introduce the map **before** the first production write, or plan a data migration to rewrite existing `*_type` values.
- Treat map keys as a public contract — they appear in the database, queue payloads, and audit logs. Never rename a key without a migration.
- `$model->getMorphClass()` returns the mapped alias; use it when writing raw queries against morph columns.

### 5. Pitfalls: integrity and indexing

**No foreign key integrity.** `addressable_id` cannot reference two tables, so no FK constraint is possible. Consequences and mitigations:

| Risk | Mitigation |
|---|---|
| Orphaned children after parent delete | Delete children in the parent's `deleting` event or a domain service; scheduled orphan-sweep job as a backstop |
| Dangling type values after refactors | `enforceMorphMap` + a CI test asserting every mapped class exists |
| Bad data inserted by raw SQL/imports | Application-layer validation; periodic integrity audit query per morph type |

Orphan sweep example:

```php
// Addresses whose employee parent vanished
Address::query()
    ->where('addressable_type', 'employee')
    ->whereNotExists(fn ($q) => $q->select(DB::raw(1))
        ->from('employees')
        ->whereColumn('employees.id', 'addresses.addressable_id'))
    ->delete();
```

**Indexing.** `morphs()` creates a composite index `(addressable_type, addressable_id)` — correct, because every lookup filters on both columns and type-first supports per-type scans. If you frequently query "all addresses for a given parent regardless of kind" plus per-kind lookups, consider an additional index including `kind`. Use `uuidMorphs()`/`ulidMorphs()` when parents use UUID/ULID keys — the id column must match the parents' key type.

### 6. When NOT to use polymorphism

Refuse polymorphism when:

1. **There are exactly two (or few, stable) parent types and integrity matters.** Two nullable constrained FKs plus a CHECK constraint (exactly one non-null) keeps full referential integrity. Payment allocations against invoices vs. credit notes deserve real FKs, not morphs.
2. **You need to join or aggregate across the parent frequently.** Morph joins are conditional per type and defeat the query planner. Financial reporting across morph targets becomes `unionAll` gymnastics.
3. **The children have per-parent behavior or columns.** If `EmployeeAddress` needs payroll-country validation that `CompanyAddress` never has, they are different entities — separate tables beat a `kind` explosion.
4. **The relation is part of a compliance boundary.** Auditors ask "prove every allocation references a valid document." With morphs, you cannot answer with a constraint — only with jobs and hope.

Rule of thumb: polymorphism is for *uniform, cross-cutting* children (comments, attachments, tags, activity logs) where parents are numerous and the child's meaning does not vary by parent. It is not a substitute for designing real entity relationships.

## Real-World Use Cases

| Scenario | Relation | Notes |
|---|---|---|
| HRMS: addresses on employees and companies | `morphOne`/`morphMany` addressable | Uniform structure across parents |
| HRMS/ERP: comments on leave requests, invoices, tickets | `morphMany` commentable | Trait-based, identical everywhere |
| ERP: file attachments on POs, invoices, contracts | `morphMany` attachable | Pair with disk cleanup on delete |
| CRM: tags on deals, contacts, campaigns | `morphToMany` taggable | Cross-entity filtering UI |
| SaaS: activity/audit feed (`subject` + `causer`) | Two `morphTo` relations per log row | Exactly how `spatie/laravel-activitylog` works |
| SaaS: notifications | `morphMany` notifiable | Laravel's own `database` notifications channel is polymorphic |

## Best Practices

| Practice | Why |
|---|---|
| `enforceMorphMap` from day one, aliases in snake_case | Database survives refactors; violations throw in CI, not corrupt in prod |
| Use `morphs()`/`uuidMorphs()` helpers in migrations | Correct column pair + composite index, every time |
| Extract shared morph relations into traits (`HasComments`, `HasAttachments`) | One definition, consistent constraints |
| Delete or reassign children when parents are deleted (observer or service) | No FK cascade exists to do it for you |
| Schedule an orphan-integrity job per morph table | Catches drift from raw writes and missed observers |
| Unique index on polymorphic pivot triples | Prevents duplicate tag links, same as Lesson 2 |
| Keep morph children schema-uniform across parents | Divergence is the signal you need separate tables |
| Test every new morph parent against the map | An unmapped model must fail loudly before merge |

## Common Mistakes

**Shipping without a morph map** ❌

```php
// addresses.addressable_type now contains "App\Models\Employee"
$employee->addresses()->create([...]); // ❌ DB coupled to namespace
// Later: rename App\Models\Employee -> App\Domain\HR\Models\Employee — all rows orphaned
```

✅

```php
Relation::enforceMorphMap(['employee' => Employee::class, /* ... */]);
$employee->addresses()->create([...]); // stores "employee"
```

**Manual morph columns without the composite index** ❌

```php
$table->string('addressable_type');
$table->unsignedBigInteger('addressable_id'); // ❌ no index — full scans
```

✅

```php
$table->morphs('addressable'); // both columns + (type, id) index
```

**Filtering a morphTo by class name with a map active** ❌

```php
Comment::where('commentable_type', \App\Models\Invoice::class)->get(); // ❌ rows store 'invoice'
```

✅

```php
Comment::where('commentable_type', (new Invoice)->getMorphClass())->get();
// or: Comment::whereMorphedTo('commentable', Invoice::class)->get();
```

**Assuming cascade delete exists** ❌

```php
$employee->delete(); // ❌ addresses, comments, attachments now orphaned
```

✅

```php
// Employee model
protected static function booted(): void
{
    static::deleting(function (Employee $employee) {
        $employee->addresses()->delete();
        $employee->comments()->delete();
    });
}
// Note: bulk Employee::where(...)->delete() skips model events — handle in services.
```

**Polymorphism where two real FKs belong** ❌

```php
// Payment applies to an invoice OR a credit note — finance data!
$table->morphs('payable'); // ❌ no integrity on money movements
```

✅

```php
$table->foreignId('invoice_id')->nullable()->constrained();
$table->foreignId('credit_note_id')->nullable()->constrained();
// + CHECK ((invoice_id IS NULL) <> (credit_note_id IS NULL))
```

## Performance Considerations

- **Eager loading `morphTo` is specialized:** `Address::with('addressable')->get()` runs one query per distinct parent *type* present (grouped by type), not per row — efficient, but N distinct types = N+1 queries by design.
- **Constrain per type with `morphWith`:** `Comment::with(['commentable' => fn (MorphTo $m) => $m->morphWith([Invoice::class => ['customer']])])` — nested eager loads per parent type, avoiding lazy loads after resolution.
- **Type-first composite index** serves both `WHERE type = ? AND id = ?` lookups and per-type sweeps. Verify with `EXPLAIN` that morph queries hit it; a string `*_type` column comparison is cheap once indexed.
- **Counting across parents:** `withCount('comments')` works per parent model as usual. Cross-type totals ("comments per entity type this week") are better served by `groupBy('commentable_type')` aggregates than model hydration.
- **Morph type strings cost bytes per row.** With a morph map, 'employee' (8 bytes) vs 'App\Models\Employee' (19+) — on a 100M-row activity table the map also saves real storage and index size.
- **Avoid `whereHasMorph` with `*` on hot paths** — it expands to a query branch per known type; pass the explicit types you need.

## Security Considerations

- **Never trust client-supplied morph types.** An endpoint accepting `commentable_type` + `commentable_id` from the request lets an attacker attach comments to (or read comments from) arbitrary models — including internal ones. Whitelist allowed types server-side and resolve through the map: `Relation::getMorphedModel($alias)`.
- **Authorization must dispatch on the resolved parent.** A generic `CommentController@store` needs `$this->authorize('comment', $commentable)` where the policy varies by parent class — commenting rights on an Invoice differ from a LeaveRequest.
- **Tenant isolation across morph tables.** A shared `attachments` table spanning tenants must carry its own `tenant_id` (with a global scope) — you cannot rely on the parent's scope because the DB cannot join-enforce it.
- **`morphTo` resolution can lazy-load anything.** Serializing `$comment->commentable` into an API response may leak fields of unexpected parent models. Always map through type-specific API Resources.
- **Attachment downloads:** authorize against the parent (`attachable`), not the attachment row — knowing an attachment ID must not grant access to an invoice's PDF.

## Hands-On Exercises

1. **Addresses:** Build the `addresses` table with `morphs()`, `Address::addressable()`, and `addresses()`/`homeAddress()` on `Employee` and `Company`. Register `enforceMorphMap` and write a test asserting the stored type string is `employee`, not the FQCN.
2. **Enforcement proof:** Create a new model `Warehouse`, give it addresses, and run the test suite *without* adding it to the morph map. Observe the exception, then fix the map. Write the CI test that iterates the map and asserts every class exists.
3. **Comments trait:** Implement `HasComments` and apply it to `LeaveRequest` and `Invoice`. Build one polymorphic `CommentController@store` that resolves the parent from a whitelisted alias, authorizes via the parent's policy, and never accepts an FQCN from the client.
4. **Tagging:** Implement `Tag`, `taggables` (with the unique triple), `morphToMany` on `Project` and `Document`, and `morphedByMany` on `Tag`. Build a filter endpoint returning all entities carrying a tag slug, grouped by type.
5. **Orphan audit:** Write an artisan command `integrity:morphs` that, for each mapped type, counts children whose parent row is missing, and outputs a table. Schedule it daily; make it exit non-zero above a threshold so monitoring alerts.

## Mini Project

**Universal Attachments Module** — files on anything, enterprise-grade.

Requirements checklist:

- [ ] `attachments` table: `uuidMorphs('attachable')` (parents use ULIDs), `disk`, `path`, `original_name`, `size_bytes`, `uploaded_by`
- [ ] `HasAttachments` trait applied to `Invoice`, `LeaveRequest`, `Project`
- [ ] `enforceMorphMap` covering all three, with the CI map-integrity test
- [ ] Upload endpoint: whitelisted alias resolution, parent policy authorization, mime/size validation
- [ ] Download endpoint authorizes against the parent, streams via temporary signed URL
- [ ] Parent deletion removes attachment rows AND storage files (observer + queued cleanup job; bulk-delete path documented)
- [ ] Orphan sweep command with test coverage
- [ ] Feature tests: forged type alias rejected (422), cross-parent access denied (403)

## Enterprise Project Example

Activity feed in an HRMS — the highest-traffic polymorphic table in most enterprise apps. Every state change on any entity writes one row with two morphs: the subject (what changed) and the causer (who did it).

```
+--------------------------------------------+
|                activities                  |
+--------------------------------------------+
| id (PK)                                    |
| subject_type  ('leave_request'|'invoice'|  |
|                'employee'|...)             |
| subject_id                                 |
| causer_type   ('employee'|'system')        |
| causer_id                                  |
| event         ('approved'|'updated'|...)   |
| changes       (json)                       |
| tenant_id (FK, indexed)                    |
| created_at                                 |
| INDEX (subject_type, subject_id)           |
| INDEX (causer_type, causer_id)             |
+--------------------------------------------+
     subject morphTo -> LeaveRequest | Invoice | Employee ...
     causer  morphTo -> Employee | (system)
```

```php
class Activity extends Model
{
    public function subject(): MorphTo
    {
        return $this->morphTo();
    }

    public function causer(): MorphTo
    {
        return $this->morphTo();
    }
}

// Recording, from a LeaveRequestApprovalService:
Activity::create([
    'subject_type' => $leaveRequest->getMorphClass(),
    'subject_id'   => $leaveRequest->getKey(),
    'causer_type'  => $approver->getMorphClass(),
    'causer_id'    => $approver->getKey(),
    'event'        => 'approved',
    'changes'      => ['status' => ['pending', 'approved']],
    'tenant_id'    => $leaveRequest->tenant_id,
]);

// Rendering a leave request's timeline, parents eager-resolved per type:
$timeline = Activity::query()
    ->whereMorphedTo('subject', $leaveRequest)
    ->with(['causer'])
    ->latest()
    ->paginate(25);
```

Because `subject_type` stores map aliases, this table survives three years of model refactors — the exact reason `enforceMorphMap` is a phase-one decision, not an optimization.

## Interview Questions

1. **What two columns implement a polymorphic relation and what do they store?**
   `{name}_type` and `{name}_id`. The type stores the parent's class identifier (FQCN, or the alias when a morph map is registered); the id stores the parent's primary key.

2. **Why is `enforceMorphMap` preferred over `morphMap`?**
   Both translate aliases, but `enforceMorphMap` throws when an unmapped model participates in a morph — turning a forgotten registration into an immediate error instead of silently persisting an FQCN and corrupting type consistency.

3. **Why can't the database enforce integrity on morph columns, and what do you do about it?**
   A foreign key can reference only one table, while `*_id` points at different tables depending on `*_type`. Mitigate with delete observers/services, orphan-sweep jobs, and application-level validation.

4. **How does eager loading a `morphTo` work under the hood?**
   Eloquent groups loaded rows by their type column and runs one query per distinct parent type, then matches results back — so cost scales with the number of types present, not the number of rows.

5. **Difference between `morphToMany` and `morphedByMany`?**
   Two sides of a polymorphic many-to-many: the taggable model (Project) declares `morphToMany(Tag::class, 'taggable')`; the shared model (Tag) declares `morphedByMany(Project::class, 'taggable')` per parent type.

6. **When is polymorphism the wrong choice?**
   Few stable parent types where integrity matters (use nullable FKs + CHECK), heavy cross-parent joins/aggregation, children needing per-parent columns/behavior, or compliance boundaries requiring provable referential integrity.

7. **How do you query children of a specific parent type safely with a morph map active?**
   Use `whereMorphedTo('commentable', $model)` / `whereHasMorph`, or compare against `(new Invoice)->getMorphClass()` — never hardcode the FQCN, which no longer matches stored aliases.

8. **What does `morphs('addressable')` generate?**
   `addressable_type` (string), `addressable_id` (unsignedBigInteger), and a composite index on `(addressable_type, addressable_id)`; `uuidMorphs`/`ulidMorphs` are the UUID/ULID-keyed variants.

## Laravel Documentation References

- https://laravel.com/docs/12.x/eloquent-relationships#polymorphic-relationships
- https://laravel.com/docs/12.x/eloquent-relationships#one-to-one-polymorphic-relations
- https://laravel.com/docs/12.x/eloquent-relationships#one-to-many-polymorphic-relations
- https://laravel.com/docs/12.x/eloquent-relationships#many-to-many-polymorphic-relations
- https://laravel.com/docs/12.x/eloquent-relationships#custom-polymorphic-types
- https://laravel.com/docs/12.x/eloquent-relationships#querying-morph-to-relationships
- https://laravel.com/docs/12.x/migrations#column-method-morphs

## Additional Resources

- **Package:** `spatie/laravel-activitylog` — production reference for dual-morph (subject/causer) design
- **Package:** `spatie/laravel-tags` — battle-tested `morphToMany` tagging implementation
- **Package:** `spatie/laravel-medialibrary` — polymorphic attachments with conversions and disk cleanup
- **Article:** Laravel News — morph maps and safe model refactoring
- **Course:** *Eloquent Performance Patterns* (Jonathan Reinink) — polymorphic query costs and indexing
- **Book:** *SQL Antipatterns* (Bill Karwin) — the "Polymorphic Associations" chapter: the database-side case against morphs, worth knowing to argue both sides
