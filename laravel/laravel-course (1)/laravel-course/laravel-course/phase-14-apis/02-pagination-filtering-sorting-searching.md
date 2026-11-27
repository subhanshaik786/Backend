# Phase 14 · Lesson 2 — Pagination, Filtering, Sorting & Searching

> **Phase 14 — REST APIs** · Estimated time: **4.5 hours**

## Learning Objectives

- [ ] Choose correctly between `paginate`, `simplePaginate`, and `cursorPaginate`
- [ ] Return pagination `links`/`meta` through API Resources without manual assembly
- [ ] Implement whitelist-based query-parameter filtering that cannot be abused
- [ ] Evaluate and use `spatie/laravel-query-builder` for filter/sort/include conventions
- [ ] Build multi-column sorting behind a safe allowed-sorts whitelist
- [ ] Pick the right search strategy: LIKE, MySQL fulltext, or Laravel Scout
- [ ] Assemble one reusable index-endpoint pattern for every enterprise table

## Why This Topic Exists

Every enterprise screen is a table: employees, invoices, leave requests, deals. Users expect to page through it, filter by department, sort by hire date, and type into a search box — and they expect it to stay fast at 500,000 rows.

The naive implementation — `Employee::all()` shipped to the client, or query params interpolated straight into `orderBy` — either melts the server or opens SQL-adjacent injection holes (`?sort=password`). This lesson builds the one pattern you will reuse for every list endpoint: paginated, whitelist-filtered, whitelist-sorted, searchable, and bounded in query count.

## Theory

### 1. The three paginators — trade-offs

```php
Employee::paginate(25);        // SELECT COUNT(*) + SELECT ... LIMIT 25 OFFSET n
Employee::simplePaginate(25);  // SELECT ... LIMIT 26 OFFSET n   (no count)
Employee::cursorPaginate(25);  // SELECT ... WHERE (sort_col, id) > (?, ?) LIMIT 26
```

| | `paginate` | `simplePaginate` | `cursorPaginate` |
|---|---|---|---|
| Total count / last page | ✅ yes | ❌ no | ❌ no |
| Numbered page links | ✅ | ❌ (prev/next only) | ❌ (opaque cursor) |
| Cost on deep pages | ❌ OFFSET scans + COUNT | ❌ OFFSET scans | ✅ constant (index seek) |
| Rows shifting mid-scroll | duplicates/skips possible | same | ✅ stable |
| Jump to page N | ✅ | ❌ | ❌ |
| Requires unique orderable column | no | no | ✅ (append `id` tiebreaker) |
| Best for | Admin tables needing totals | "Load more" lists | Infinite scroll, exports, feeds, huge tables |

Rules of thumb:

- **Admin data grid with page numbers** → `paginate`. The COUNT is acceptable up to a few million rows if filters hit indexes.
- **Mobile infinite scroll / activity feeds** → `cursorPaginate`. OFFSET 200000 reads and discards 200k rows; a cursor seeks the index directly.
- **COUNT is the hidden cost**: on a 10M-row table with loose filters, `COUNT(*)` can dominate response time. Switch to `simplePaginate` or show "1–25 of many".

Cursor pagination requires a deterministic order — always add `id` as a tiebreaker:

```php
Employee::orderBy('hired_at', 'desc')->orderBy('id', 'desc')->cursorPaginate(25);
```

### 2. Pagination through API Resources

Pass the paginator (never `->get()`) to a resource collection and Laravel builds `links` + `meta`:

```php
public function index(Request $request): AnonymousResourceCollection
{
    $employees = Employee::query()
        ->with(['department'])
        ->paginate(perPage: min((int) $request->integer('per_page', 25), 100))
        ->withQueryString(); // keep filter/sort params in page links

    return EmployeeResource::collection($employees);
}
```

```json
{
  "data": [ ... ],
  "links": { "first": "...", "last": "...", "prev": null, "next": "...?page=2" },
  "meta":  { "current_page": 1, "per_page": 25, "total": 4312, "last_page": 173, ... }
}
```

Two production details:

- **Clamp `per_page`.** `?per_page=100000` is a self-service denial-of-service. Always `min(requested, 100)`.
- **`withQueryString()`** keeps `?filter[department]=` and `?sort=` in generated links; without it, page 2 silently drops all filters.

### 3. Whitelist-based filtering — hand-rolled

Never map query params to columns dynamically. Each filter is explicit code:

```php
<?php

namespace App\Http\Filters;

use Illuminate\Database\Eloquent\Builder;
use Illuminate\Http\Request;

class EmployeeFilter
{
    public function __construct(private Request $request) {}

    public function apply(Builder $query): Builder
    {
        $f = $this->request->input('filter', []);

        return $query
            ->when($f['department'] ?? null,
                fn (Builder $q, $code) => $q->whereRelation('department', 'code', $code))
            ->when($f['status'] ?? null,
                fn (Builder $q, $status) => $q->whereIn(
                    'status', array_intersect(explode(',', $status), ['active', 'on_leave', 'terminated'])
                ))
            ->when($f['hired_after'] ?? null,
                fn (Builder $q, $date) => $q->whereDate('hired_at', '>=', $date))
            ->when($f['manager_id'] ?? null,
                fn (Builder $q, $id) => $q->where('manager_id', (int) $id));
    }
}
```

Properties of this pattern: unknown filter keys are ignored (not errors, not columns); values are cast/validated per filter; enum values are intersected against an allowlist. The `filter[...]` array convention (JSON:API style) keeps filters namespaced away from `page`, `sort`, `search`.

### 4. spatie/laravel-query-builder

The package standardizes exactly this convention so you stop hand-rolling it:

```bash
composer require spatie/laravel-query-builder
```

```php
use Spatie\QueryBuilder\QueryBuilder;
use Spatie\QueryBuilder\AllowedFilter;
use Spatie\QueryBuilder\AllowedSort;

$employees = QueryBuilder::for(Employee::class)
    ->allowedFilters([
        AllowedFilter::exact('status'),
        AllowedFilter::exact('department', 'department_id'),
        AllowedFilter::partial('name', 'full_name'),
        AllowedFilter::scope('hired_after'),        // maps to scopeHiredAfter()
        AllowedFilter::callback('has_pending_leave',
            fn ($q, $v) => $v ? $q->whereHas('leaveRequests',
                fn ($q) => $q->where('status', 'pending')) : $q),
    ])
    ->allowedSorts(['full_name', 'hired_at', AllowedSort::field('department', 'department_id')])
    ->defaultSort('-hired_at')
    ->allowedIncludes(['department', 'manager'])
    ->with('department')      // always-on eager loads still work
    ->paginate(25)
    ->withQueryString();
```

- `GET /employees?filter[status]=active&sort=-hired_at&include=manager` now just works.
- Anything **not** whitelisted throws an `InvalidFilterQuery` (400-level) — fail closed.
- Use it when your API is mostly conventional tables; hand-roll when filters embed heavy domain logic (e.g., "employees eligible for gratuity") that deserves named scope/filter classes anyway. The two mix fine: `AllowedFilter::scope()` bridges to domain scopes.

### 5. Multi-column sorting with a whitelist

Convention: `?sort=-hired_at,full_name` — comma-separated, `-` prefix for descending.

```php
<?php

namespace App\Http\Filters;

use Illuminate\Database\Eloquent\Builder;

class SortApplier
{
    /** @param array<string, string> $allowed  param => column */
    public function apply(Builder $query, ?string $sortParam, array $allowed, string $default): Builder
    {
        $sorts = array_filter(explode(',', $sortParam ?? $default));

        foreach ($sorts as $sort) {
            $direction = str_starts_with($sort, '-') ? 'desc' : 'asc';
            $field     = ltrim($sort, '-');

            if (! array_key_exists($field, $allowed)) {
                abort(400, "Invalid sort field: {$field}");
            }

            $query->orderBy($allowed[$field], $direction);
        }

        return $query->orderBy('id', 'desc'); // deterministic tiebreaker
    }
}

// Usage
$query = app(SortApplier::class)->apply(
    $query,
    $request->query('sort'),
    allowed: ['name' => 'full_name', 'hired_at' => 'hired_at', 'department' => 'department_id'],
    default: '-hired_at',
);
```

The whitelist is a **map**, not a passthrough: the public param `name` maps to column `full_name`, so column names never become API contract, and un-mapped input can never reach `ORDER BY`. The trailing `id` tiebreaker makes pagination deterministic (and is mandatory for cursor pagination).

### 6. Searching: LIKE → fulltext → Scout

**LIKE-based** — fine for prefix search on modest tables:

```php
$query->when($request->query('search'), function (Builder $q, string $term) {
    $term = str_replace(['%', '_'], ['\%', '\_'], $term); // escape wildcards
    $q->where(fn (Builder $q) => $q
        ->where('full_name', 'like', "{$term}%")
        ->orWhere('employee_code', 'like', "{$term}%")
        ->orWhere('email', 'like', "{$term}%"));
});
```

`term%` can use an index; `%term%` cannot — a leading-wildcard LIKE on 1M rows is a full table scan.

**MySQL fulltext** — word-based search without new infrastructure:

```php
// migration
$table->fullText(['full_name', 'email']);

// query
$q->whereFullText(['full_name', 'email'], $term);
```

**Laravel Scout** — driver-based (Meilisearch/Typesense/Algolia/database) for typo tolerance, relevance ranking, faceting:

```php
use Laravel\Scout\Searchable;

class Employee extends Model
{
    use Searchable;

    public function toSearchableArray(): array
    {
        return [
            'id'         => (int) $this->id,
            'full_name'  => $this->full_name,
            'email'      => $this->email,
            'department' => $this->department?->name,
            'tenant_id'  => (int) $this->tenant_id, // filterable for tenancy
        ];
    }
}

// Search then hydrate as a normal paginator
$employees = Employee::search($term)
    ->where('tenant_id', $tenantId)
    ->paginate(25);
```

| Strategy | Setup cost | Quality | Scale | Use when |
|---|---|---|---|---|
| LIKE prefix | none | exact-prefix only | ~100k rows | codes, emails, small tables |
| Fulltext index | migration | word matching | millions | single-DB apps, no infra budget |
| Scout + Meilisearch | new service + sync | typo-tolerant, ranked, faceted | very large | global search bars, product/CRM search |

### 7. The reusable index-endpoint pattern

Target request:

```
GET /api/v1/employees?filter[department]=ENG&filter[status]=active&sort=-hired_at&search=priya&page=2&per_page=25
```

```php
<?php

namespace App\Http\Controllers\Api\V1;

use App\Http\Controllers\Controller;
use App\Http\Requests\Api\V1\ListEmployeesRequest;
use App\Http\Resources\V1\EmployeeResource;
use App\Models\Employee;
use Spatie\QueryBuilder\{QueryBuilder, AllowedFilter};

class EmployeeController extends Controller
{
    public function index(ListEmployeesRequest $request)
    {
        $this->authorize('viewAny', Employee::class);

        $employees = QueryBuilder::for(Employee::class)
            ->allowedFilters([
                AllowedFilter::exact('status'),
                AllowedFilter::callback('department',
                    fn ($q, $code) => $q->whereRelation('department', 'code', $code)),
                AllowedFilter::scope('hired_after'),
            ])
            ->allowedSorts(['full_name', 'hired_at', 'employee_code'])
            ->defaultSort('-hired_at')
            ->when($request->validated('search'),
                fn ($q, $term) => $q->search($term))          // scopeSearch on the model
            ->with('department')
            ->withCount('leaveRequests')
            ->paginate(min($request->integer('per_page', 25), 100))
            ->withQueryString();

        return EmployeeResource::collection($employees);
    }
}
```

Validate the query string like any other input:

```php
class ListEmployeesRequest extends FormRequest
{
    public function rules(): array
    {
        return [
            'filter'             => ['sometimes', 'array'],
            'filter.status'      => ['sometimes', 'in:active,on_leave,terminated'],
            'filter.department'  => ['sometimes', 'string', 'max:10'],
            'filter.hired_after' => ['sometimes', 'date'],
            'sort'               => ['sometimes', 'string', 'max:60'],
            'search'             => ['sometimes', 'string', 'min:2', 'max:100'],
            'per_page'           => ['sometimes', 'integer', 'between:1,100'],
            'page'               => ['sometimes', 'integer', 'min:1'],
        ];
    }
}
```

```
Request ──> FormRequest (validate query) ──> Policy (viewAny)
        ──> QueryBuilder (whitelisted filter/sort) ──> search scope
        ──> eager loads + counts ──> clamped paginate ──> Resource collection
```

Every list endpoint in the application — invoices, deals, leave requests — is this pipeline with different nouns. Extract nothing prematurely; after the third copy, fold the shared parts into an `IndexesResources` trait or base request class.

## Real-World Use Cases

- **HRMS employee directory**: `?filter[department]=ENG&filter[status]=active&sort=-hired_at` — filters hit the `(tenant_id, department_id, status)` composite index; 500k employees, 40ms.
- **ERP invoice ledger**: accountant pages by `?filter[status]=overdue&sort=-due_on`; totals shown from `meta.total`; export endpoint switches to `cursorPaginate` to stream 200k rows without OFFSET decay.
- **CRM pipeline search**: global search bar backed by Scout/Meilisearch across deals, contacts, companies with tenant-filtered indexes; per-entity tables use plain query-builder filters.
- **SaaS audit log viewer**: infinite scroll on `cursorPaginate` ordered by `(created_at, id)` — stable under constant inserts, which offset pagination would duplicate/skip.

## Best Practices

| Practice | Why |
|---|---|
| Whitelist filters and sorts; fail closed on unknowns | Prevents column probing and accidental contract |
| Clamp `per_page` (max 100) | Stops self-service DoS |
| `withQueryString()` on every paginator | Links preserve filters |
| Deterministic ordering (`id` tiebreaker) | No duplicate/missing rows across pages |
| Validate the query string with a FormRequest | `?page=abc` is a 422, not a 500 |
| Index what you filter/sort on (composite, tenant-first) | Filters are only fast if the planner can use them |
| Public sort/filter names decoupled from column names | Schema renames don't break the API |
| Cursor pagination for feeds/exports | Constant-time deep pagination |
| Debounce search client-side (~300ms) + `min:2` server-side | Cuts junk queries |

## Common Mistakes

**Passing user input straight into orderBy**

```php
// ❌ ?sort=password exposes ordering by any column; ?sort=(CASE...) invites worse
$query->orderBy($request->query('sort', 'id'));

// ✅ Whitelist map, fail closed
$allowed = ['name' => 'full_name', 'hired_at' => 'hired_at'];
abort_unless(isset($allowed[$field]), 400);
$query->orderBy($allowed[$field], $direction);
```

**Unclamped page size**

```php
// ❌ ?per_page=500000 loads the table into memory
$query->paginate($request->query('per_page', 25));

// ✅
$query->paginate(min($request->integer('per_page', 25), 100));
```

**Forgetting query string in links**

```php
// ❌ Page 2 link is /employees?page=2 — filters vanish
return EmployeeResource::collection($query->paginate(25));

// ✅
return EmployeeResource::collection($query->paginate(25)->withQueryString());
```

**Leading-wildcard LIKE on big tables**

```php
// ❌ %term% forces a full scan of 2M rows on every keystroke
$q->where('full_name', 'like', "%{$term}%");

// ✅ Prefix LIKE (index-friendly), fulltext, or Scout
$q->where('full_name', 'like', "{$term}%");
$q->whereFullText(['full_name', 'email'], $term);
```

**Cursor pagination without a tiebreaker**

```php
// ❌ Many employees share hired_at — cursor skips/repeats rows
Employee::orderBy('hired_at')->cursorPaginate(25);

// ✅
Employee::orderBy('hired_at')->orderBy('id')->cursorPaginate(25);
```

**Counting relations per row**

```php
// ❌ In the resource: one COUNT query per employee
'leave_requests_count' => $this->leaveRequests()->count(),

// ✅ One aggregated query in the controller
Employee::withCount('leaveRequests')->paginate(25);
'leave_requests_count' => $this->whenCounted('leaveRequests'),
```

## Performance Considerations

- **Composite indexes must match filter + sort shape.** For `?filter[status]=active&sort=-hired_at` on a tenant-scoped table: `index(['tenant_id', 'status', 'hired_at'])`. Verify with `EXPLAIN` — "Using filesort" on a big table means the sort isn't covered.
- **Deep OFFSET is O(offset).** Page 8000 × 25 rows reads 200k rows to return 25. Cap max page (`page <= 400`) on offset-paginated endpoints and push exports to cursor pagination.
- **COUNT(*) dominates on loose filters.** Consider `simplePaginate`, cached counts, or approximate totals for tables beyond a few million rows.
- **`whereHas` on large relations** can explode into correlated subqueries; prefer `whereRelation`/joins for single-column checks, and measure.
- **Scout offloads search** from your primary DB entirely — search traffic no longer competes with transactional queries.
- **Cache expensive filter option lists** (departments, leave types) — they change rarely but render on every table screen.

## Security Considerations

- **Whitelists are the injection defense.** Laravel parameterizes *values*, but column names in `orderBy`/`where` are interpolated into SQL — user input must never reach them. Both the hand-rolled map and spatie's allowlists enforce this.
- **Tenancy before everything**: the filter pipeline applies *within* the tenant scope. `?filter[manager_id]=` from tenant A must never match tenant B's rows — enforced by global scope, tested explicitly.
- **Scout tenancy**: always filter search by `tenant_id` in the engine (filterable attribute), not post-hoc in PHP — otherwise result counts leak cross-tenant existence.
- **Validate every query param** (FormRequest) so malformed input is a 422, not a stack trace.
- **Rate-limit search endpoints** — search is your most expensive read path and the first target of scrapers.
- **`allowedIncludes` is an authorization surface**: `?include=salaryRecords` must not bypass field-level policies. Only whitelist includes that are safe for every caller of the endpoint, or vary the whitelist by ability.

## Hands-On Exercises

1. **Paginator shootout.** Seed 1M rows into a `payslips` table. Time page 1 and page 30,000 with `paginate` vs `cursorPaginate` (use `DB::listen` or Telescope). Write up the numbers.
2. **Hand-rolled filter class.** Build `InvoiceFilter` supporting `filter[status]` (multi-value, enum-checked), `filter[customer_id]` (int), `filter[due_before]`/`filter[due_after]` (dates), `filter[min_total]` (minor units). Unit-test that unknown keys are ignored and invalid enums drop out.
3. **Safe sorting.** Implement `SortApplier` with `?sort=-due_on,total`; add a Pest test proving `?sort=password` returns 400 and never reaches SQL (assert via `DB::listen` capture).
4. **Fulltext upgrade.** Add a fulltext index over `contacts(full_name, email, company_name)`, swap a `%term%` LIKE for `whereFullText`, and benchmark both at 500k rows.
5. **Full index endpoint.** Combine spatie/laravel-query-builder + FormRequest validation + clamped pagination + `withQueryString` into `GET /api/v1/leave-requests`, with feature tests covering filter, sort, search, pagination links, and a 400 on an unlisted filter.

## Mini Project

**Employees list endpoint powering an Inertia data table.**

`GET /api/v1/employees?filter[department]=ENG&filter[status]=active&sort=-hired_at&search=priya&page=2`

Requirements:

- [ ] Filters: `department` (code), `status` (multi-value), `hired_after`, `has_pending_leave` — all whitelisted
- [ ] Sorts: `name`, `hired_at`, `employee_code`, multi-column, `-` prefix, default `-hired_at`, `id` tiebreaker
- [ ] Search: prefix LIKE across name/email/employee_code behind a `scopeSearch`
- [ ] `per_page` clamped 1–100; links preserve the full query string
- [ ] At most 5 queries per request at any page (test-asserted); composite index in place and verified with EXPLAIN
- [ ] FormRequest validates all query params; unlisted filter/sort returns 400
- [ ] Feature tests: each filter, combined filters, sort direction, pagination meta, tenant isolation

## Enterprise Project Example

**ERP: the invoice ledger endpoint.**

```php
Schema::create('invoices', function (Blueprint $table) {
    $table->ulid('id')->primary();
    $table->foreignId('tenant_id')->constrained();
    $table->foreignId('customer_id')->constrained();
    $table->string('number')->unique();
    $table->string('status'); // draft|sent|paid|overdue|void
    $table->bigInteger('total_amount'); // minor units
    $table->char('currency', 3);
    $table->date('issued_on');
    $table->date('due_on');
    $table->timestamps();
    $table->index(['tenant_id', 'status', 'due_on']);
    $table->fullText(['number']);
});
```

```php
$invoices = QueryBuilder::for(Invoice::class)
    ->allowedFilters([
        AllowedFilter::exact('status'),
        AllowedFilter::exact('customer', 'customer_id'),
        AllowedFilter::scope('due_before'),
        AllowedFilter::scope('due_after'),
        AllowedFilter::callback('overdue',
            fn ($q, $v) => $v ? $q->where('status', 'sent')->where('due_on', '<', today()) : $q),
    ])
    ->allowedSorts(['due_on', 'issued_on', 'total_amount', 'number'])
    ->defaultSort('-issued_on')
    ->with('customer')
    ->paginate(min(request()->integer('per_page', 25), 100))
    ->withQueryString();

return InvoiceResource::collection($invoices)
    ->additional(['meta' => [
        'overdue_total' => Invoice::query()->tenantScoped()
            ->where('status', 'sent')->where('due_on', '<', today())
            ->sum('total_amount'),
    ]]);
```

The accountant's screen gets filters, sorting, paging, and an aggregate ribbon ("INR 4.2L overdue") from one endpoint; the CSV export reuses the same filter pipeline with `cursorPaginate` + `lazy()` streaming so 200k rows never sit in memory.

## Interview Questions

1. **Why is deep OFFSET pagination slow, and what fixes it?**
   `LIMIT 25 OFFSET 200000` makes the engine read and discard 200k rows first. Cursor (keyset) pagination replaces OFFSET with an indexed `WHERE (sort, id) > (last_seen)` seek — constant cost at any depth.

2. **When is the COUNT query from `paginate` a problem?**
   On large tables with unselective filters, `COUNT(*)` can cost more than fetching the page. Mitigate with `simplePaginate`, cached/approximate counts, or cursor pagination when totals aren't required.

3. **How do you make user-controlled sorting safe?**
   Never interpolate the param. Map public names to columns via a whitelist and reject unknown fields — column identifiers can't be bound as query parameters, so allowlisting is the only defense.

4. **What does spatie/laravel-query-builder buy over hand-rolling?**
   A standard `filter[]/sort/include` convention, fail-closed whitelists, exact/partial/scope/callback filter types, and less bespoke glue — while still delegating domain logic to model scopes.

5. **Why must cursor pagination have a unique ordering?**
   The cursor encodes the last row's sort values; with ties the next query can't position deterministically, causing skipped or repeated rows. Append `id` as tiebreaker.

6. **LIKE vs fulltext vs Scout?**
   Prefix LIKE: free, index-friendly, exact prefixes only. Fulltext: word-level matching inside the DB, one migration. Scout + Meilisearch/Typesense: typo tolerance, ranking, facets, offloaded load — at the cost of an external index to run and keep in sync.

7. **Where does multi-tenancy fit in a filter pipeline?**
   Before it: a global scope (or scoped route bindings) constrains the base query; filters compose within it. Tests must prove a crafted filter can't widen the scope, and search engines must filter by tenant attribute server-side.

8. **How do you keep filters from breaking pagination links?**
   `->withQueryString()` on the paginator, so `links.next` carries `filter/sort/search` params forward.

## Laravel Documentation References

- [Pagination](https://laravel.com/docs/12.x/pagination)
- [Eloquent: API Resources — pagination](https://laravel.com/docs/12.x/eloquent-resources#pagination)
- [Queries: conditional clauses (`when`)](https://laravel.com/docs/12.x/queries#conditional-clauses)
- [Full-text where clauses](https://laravel.com/docs/12.x/queries#full-text-where-clauses)
- [Laravel Scout](https://laravel.com/docs/12.x/scout)
- [Migrations — index creation](https://laravel.com/docs/12.x/migrations#creating-indexes)

## Additional Resources

- spatie/laravel-query-builder — docs & source (read the `AllowedFilter` implementations)
- Use The Index, Luke (use-the-index-luke.com) — keyset pagination and index design
- Meilisearch & Typesense documentation — filterable/sortable attributes, tenant tokens
- *High Performance MySQL* — indexing chapters
- Aaron Francis, "Efficient Pagination Using Deferred Joins" (PlanetScale blog)
- Laracasts: "Blazing Fast Laravel" (query performance series)
