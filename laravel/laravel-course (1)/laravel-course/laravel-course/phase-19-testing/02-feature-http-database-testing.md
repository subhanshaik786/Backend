# Phase 19 · Lesson 2 — Feature, HTTP & Database Testing

> **Phase 19 — Testing** · Estimated time: **5 hours**

## Learning Objectives

- [ ] Write feature tests that exercise routes end-to-end with `get/post/put/delete`
- [ ] Assert responses with `assertStatus`, `assertJson`, `assertRedirect`, and `assertInertia`
- [ ] Authenticate test requests with `actingAs` and `Sanctum::actingAs`
- [ ] Choose between `RefreshDatabase`, `DatabaseTransactions`, and `DatabaseMigrations`
- [ ] Decide when in-memory SQLite is acceptable and when tests need real MySQL
- [ ] Assert database state with `assertDatabaseHas/Missing/Count` and model assertions
- [ ] Test authorization (403 paths, policies) and validation (`assertInvalid`)
- [ ] Test file uploads with `Storage::fake()` and `UploadedFile::fake()`

## Why This Topic Exists

Unit tests prove your payroll math; they prove nothing about whether the route exists, the middleware stack runs, the policy denies the wrong tenant, the FormRequest rejects garbage, or the response actually contains the props your Vue page expects. In an Inertia monolith, the HTTP layer *is* the API contract with your frontend — and feature tests are the only automated check on that contract.

Enterprise failure modes live here: an HR user from Tenant A reading Tenant B's employees is not a math bug, it is a missing `403`. A feature test that asserts the 403 path is the cheapest tenant-isolation audit you will ever run — and it runs on every push.

## Theory

### 1. Anatomy of a Feature Test

Feature tests extend `Tests\TestCase`, which boots the full application. Requests go through the real kernel: middleware, route model binding, FormRequests, policies, controller, response.

```php
// tests/Feature/Leave/SubmitLeaveRequestTest.php
use App\Models\{Employee, LeaveRequest, User};

it('lets an employee submit a leave request', function () {
    $user = User::factory()->has(Employee::factory())->create();

    $response = $this->actingAs($user)->post('/leave-requests', [
        'type'       => 'annual',
        'starts_on'  => '2026-08-03',
        'ends_on'    => '2026-08-05',
        'reason'     => 'Family event',
    ]);

    $response->assertRedirect('/leave-requests');
    $this->assertDatabaseHas('leave_requests', [
        'employee_id' => $user->employee->id,
        'status'      => 'pending',
    ]);
});
```

HTTP verbs map to methods: `$this->get()`, `post()`, `put()`, `patch()`, `delete()`, plus `getJson()/postJson()` etc. which set JSON headers and make failures render as JSON errors instead of HTML redirects — always use the `*Json` variants for API routes.

### 2. Response Assertions

| Assertion | Verifies |
|---|---|
| `assertStatus(201)` / `assertOk()` / `assertCreated()` / `assertNoContent()` | Exact status code |
| `assertRedirect('/x')` / `assertRedirectToRoute('leave.index')` | 3xx + Location |
| `assertForbidden()` / `assertUnauthorized()` / `assertNotFound()` | 403 / 401 / 404 |
| `assertJson([...])` | Response contains JSON subset |
| `assertJsonPath('data.0.status', 'pending')` | Dot-notation value |
| `assertJsonCount(3, 'data')` | Array length |
| `assertExactJson([...])` | Whole payload, order-insensitive |
| `assertSessionHas('flash.success')` | Session state after redirect |
| `assertInvalid(['starts_on'])` / `assertValid(['type'])` | Validation errors present/absent |

Fluent JSON for larger payloads:

```php
use Illuminate\Testing\Fluent\AssertableJson;

$this->getJson('/api/leave-requests')
    ->assertOk()
    ->assertJson(fn (AssertableJson $json) => $json
        ->has('data', 2)
        ->has('data.0', fn ($item) => $item
            ->where('status', 'pending')
            ->whereType('id', 'integer')
            ->etc()));
```

### 3. Testing Inertia Pages with assertInertia

For Laravel + Inertia + Vue, the controller's contract is *component name + props*. Inertia ships test helpers for exactly this:

```php
use Inertia\Testing\AssertableInertia as Assert;

it('renders the leave index with pending requests first', function () {
    $user = User::factory()->has(Employee::factory())->create();
    LeaveRequest::factory()->for($user->employee)->pending()->count(2)->create();
    LeaveRequest::factory()->for($user->employee)->approved()->create();

    $this->actingAs($user)
        ->get('/leave-requests')
        ->assertInertia(fn (Assert $page) => $page
            ->component('Leave/Index')
            ->has('requests.data', 3)
            ->where('requests.data.0.status', 'pending')
            ->has('filters', fn (Assert $f) => $f
                ->where('status', null)
                ->etc()));
});
```

Key methods: `component()` (which Vue page), `has()` (prop existence/count), `where()` (prop value), `missing()` (prop absent — vital for asserting you did **not** leak `salary` to a non-admin), and `->etc()` to allow unlisted props. Without `->etc()`, the assertion is closed: unexpected props fail the test, which is a feature when auditing payload leakage.

### 4. Authentication in Tests

```php
// Session-based (Inertia monolith)
$this->actingAs($user)->get('/dashboard')->assertOk();

// Specific guard
$this->actingAs($admin, 'admin')->get('/admin')->assertOk();

// Sanctum token abilities (API routes)
use Laravel\Sanctum\Sanctum;

Sanctum::actingAs($user, abilities: ['leave:approve']);
$this->postJson("/api/leave-requests/{$leave->id}/approve")->assertOk();

// Assert the negative too
Sanctum::actingAs($user, abilities: ['leave:read']);
$this->postJson("/api/leave-requests/{$leave->id}/approve")->assertForbidden();
```

`actingAs` sets the authenticated user for the *next* request onward in that test. For guest paths, simply make the request without it and assert `assertRedirect('/login')` (web) or `assertUnauthorized()` (API).

### 5. Database Testing Traits — Trade-offs

| Trait | Mechanism | Speed | When |
|---|---|---|---|
| `RefreshDatabase` | Migrates once, then wraps each test in a transaction and rolls back | Fast after first boot | **Default choice.** Correct with SQLite `:memory:` and real MySQL |
| `DatabaseTransactions` | Transaction-per-test only; assumes schema already exists | Fastest | Long-lived dev DB whose schema you manage manually; risky drift |
| `DatabaseMigrations` | `migrate:fresh` before **every** test | Slowest | Tests that themselves commit/DDL and break transaction wrapping |
| `LazilyRefreshDatabase` | Like RefreshDatabase but only when a test actually touches the DB | Fastest overall | Mixed suites where many feature tests never hit the DB |

Gotchas:

- Transaction rollback means data never truly commits — code under test that opens its **own** `DB::transaction` still works (nested via savepoints), but `after commit` behaviors (`afterCommit` jobs, transactional events) will not fire unless you use `Bus::fake`/dispatch sync or test at a different layer.
- `RefreshDatabase` + `--parallel` gives each process its own database automatically.

### 6. In-Memory SQLite vs Real MySQL

| Dimension | SQLite `:memory:` | Real MySQL/MariaDB service |
|---|---|---|
| Speed | Fastest (no IO, no network) | Slower, still fine in CI |
| Fidelity | Diverges: loose types, no `FOR UPDATE` semantics, different JSON functions, silent `foreign_keys` differences | Exactly production behavior |
| Migrations | Some MySQL-specific DDL fails (`fullText`, spatial, `->change()` edge cases) | Everything works |
| CI setup | Zero | `services: mysql` block |

Enterprise guidance: run the fast inner loop on SQLite locally **only if** your migrations are portable; run CI on the same MySQL major version as production. Anything exercising row locking (`lockForUpdate` in payroll runs), fulltext search, or JSON columns must be tested on MySQL — SQLite green is meaningless there.

```xml
<!-- phpunit.xml default --> <env name="DB_CONNECTION" value="sqlite"/>
<!-- .env.testing in CI  --> DB_CONNECTION=mysql  DB_DATABASE=hrms_test
```

### 7. Database & Model Assertions

```php
$this->assertDatabaseHas('leave_requests', ['status' => 'pending', 'employee_id' => $id]);
$this->assertDatabaseMissing('leave_requests', ['status' => 'approved']);
$this->assertDatabaseCount('leave_requests', 3);
$this->assertSoftDeleted($leaveRequest);          // deleted_at set
$this->assertNotSoftDeleted($other);
$this->assertModelExists($employee);              // row for this model exists
$this->assertModelMissing($employee);             // hard-deleted

// Fresh-state comparisons beat raw table assertions when casts matter
expect($leave->fresh()->status)->toBe(LeaveStatus::Approved);
```

Prefer `assertDatabaseHas` for *persistence* facts and `->fresh()` + `expect` for *cast/enum/encrypted* attributes — encrypted columns will never match raw values in `assertDatabaseHas`.

### 8. Testing Authorization — the 403 Paths

Every policy deserves two kinds of coverage: cheap policy unit tests and at least one wired 403 feature test per route group.

```php
// Policy test — direct, fast
it('denies approving your own leave request', function () {
    $employee = Employee::factory()->create();
    $leave = LeaveRequest::factory()->for($employee)->create();

    expect((new LeaveRequestPolicy)->approve($employee->user, $leave))->toBeFalse();
});

// Wired 403 — proves middleware + policy registration
it('blocks cross-tenant access to leave requests', function () {
    [$tenantA, $tenantB] = Tenant::factory()->count(2)->create();
    $userA  = User::factory()->for($tenantA)->create();
    $leaveB = LeaveRequest::factory()->forTenant($tenantB)->create();

    $this->actingAs($userA)
        ->get("/leave-requests/{$leaveB->id}")
        ->assertNotFound();   // scoped binding: prefer 404 over 403 to avoid ID enumeration
});
```

Decide deliberately per resource whether cross-tenant access yields 403 (exists, not yours) or 404 (pretend it doesn't exist) — then pin that decision with tests.

### 9. Testing Validation Errors

```php
it('rejects a leave request ending before it starts', function () {
    $user = User::factory()->has(Employee::factory())->create();

    $this->actingAs($user)
        ->from('/leave-requests/create')
        ->post('/leave-requests', [
            'type' => 'annual', 'starts_on' => '2026-08-05', 'ends_on' => '2026-08-01',
        ])
        ->assertRedirect('/leave-requests/create')   // web: back with errors
        ->assertInvalid(['ends_on' => 'after']);      // message fragment match

    $this->assertDatabaseCount('leave_requests', 0);
});
```

`assertInvalid(['field'])` checks the error bag (session for web, `errors` key for JSON). `assertValid(['other_field'])` asserts a field passed — useful to prove a rule change didn't over-reject. For APIs, `postJson()` + `assertUnprocessable()` + `assertJsonValidationErrors(['ends_on'])`.

### 10. File Upload Tests

```php
use Illuminate\Http\UploadedFile;
use Illuminate\Support\Facades\Storage;

it('stores an expense receipt on the invoices disk', function () {
    Storage::fake('invoices');
    $user = User::factory()->has(Employee::factory())->create();

    $file = UploadedFile::fake()->create('receipt.pdf', 512, 'application/pdf');

    $this->actingAs($user)
        ->post('/expenses', ['amount' => 4200, 'receipt' => $file])
        ->assertRedirect();

    Storage::disk('invoices')->assertExists("receipts/{$file->hashName()}");
    Storage::disk('invoices')->assertCount('receipts', 1);
});

it('rejects oversized or non-pdf receipts', function () {
    Storage::fake('invoices');
    $user = User::factory()->has(Employee::factory())->create();

    $this->actingAs($user)
        ->post('/expenses', [
            'amount'  => 4200,
            'receipt' => UploadedFile::fake()->create('huge.pdf', 20_000), // KB
        ])
        ->assertInvalid(['receipt']);

    Storage::disk('invoices')->assertDirectoryEmpty('receipts');
});
```

`Storage::fake('disk')` swaps the disk for a temp directory wiped between tests — S3 code paths run unchanged. `UploadedFile::fake()->image('a.jpg', 640, 480)` fabricates real images for dimension rules; `->create(name, sizeKb, mime)` fabricates arbitrary files.

## Real-World Use Cases

| Scenario | Feature-test angle |
|---|---|
| **HRMS leave approval chain** | Tests per role: employee submits (302), manager approves (200), same-department peer forbidden (403), other tenant sees 404. |
| **ERP invoice API** | `postJson` contract tests with `assertJsonValidationErrors` pin the payload schema consumed by the mobile team; `assertExactJson` on the resource stops accidental field additions leaking cost prices. |
| **CRM Inertia dashboard** | `assertInertia` verifies the `Deals/Index` component gets paginated, filtered props — and `missing('deals.data.0.margin')` proves sales reps never receive margin data. |
| **SaaS onboarding** | Signup feature test asserts tenant row, owner user, default roles, and welcome mail all exist after one POST — the closest thing to an executable onboarding runbook. |

## Best Practices

- Test through routes, not controllers: `$this->post(route('leave-requests.store'))` survives refactors and exercises middleware.
- Every state-changing route gets at least: happy path, unauthenticated, unauthorized (wrong role/tenant), invalid payload.
- Use factory `state()`s (`->pending()`, `->approved()`) instead of hand-built arrays; keep test intent visible.
- Keep one behavioral assertion cluster per test; resist "and also check the sidebar" additions.
- Prefer `LazilyRefreshDatabase` in `Pest.php` for mixed suites; it is a drop-in superset of `RefreshDatabase`.
- Pin the 403-vs-404 decision for cross-tenant access in a shared, reusable test helper so every new resource inherits the audit.
- Assert Inertia props with closed assertions (no `->etc()`) on payloads containing sensitive fields.

## Common Mistakes

**❌ Asserting only status, not effect**

```php
$this->actingAs($user)->post('/leave-requests', $payload)->assertRedirect();
// Passed even when the controller silently failed to save
```

**✅ Assert the state change too**

```php
$this->actingAs($user)->post('/leave-requests', $payload)->assertRedirect();
$this->assertDatabaseHas('leave_requests', ['employee_id' => $user->employee->id]);
```

**❌ `get()` against JSON APIs**

```php
$this->get('/api/employees')->assertStatus(200);
// No Accept header: validation failures become 302 redirects, masking real behavior
```

**✅ JSON variants for API routes**

```php
$this->getJson('/api/employees')->assertOk();
$this->postJson('/api/employees', [])->assertUnprocessable();
```

**❌ Trusting SQLite for locking behavior**

```php
// Passes on :memory:, deadlocks or double-pays on MySQL in production
it('prevents concurrent payroll runs', function () { /* lockForUpdate logic */ });
```

**✅ Run lock/JSON/fulltext tests on the production engine**

```php
it('prevents concurrent payroll runs', function () { /* ... */ })
    ->skip(DB::connection()->getDriverName() !== 'mysql', 'requires MySQL semantics');
```

**❌ Sharing state between tests via a seeded "user #1"**

```php
$user = User::find(1); // depends on seeder order; breaks under --parallel
```

**✅ Each test creates exactly the world it needs**

```php
$user = User::factory()->create();
```

## Performance Considerations

- `RefreshDatabase` migrates once per process and rolls back per test — if your suite feels slow, look at factory over-creation before blaming the trait.
- Factories are the usual hotspot: `User::factory()->count(200)->create()` in a `beforeEach` runs for *every* test in the file. Create the minimum world; use `->count()` only when the count is the point.
- `Model::preventLazyLoading()` in the test environment turns hidden N+1s into failures — feature tests double as query-count audits.
- `--parallel` scales linearly until the database becomes the bottleneck; SQLite `:memory:` per process avoids that entirely for the local loop.
- Seed reference data (roles, leave types) via `protected string $seeder` — but keep it tiny; running a full demo seeder per test is a common 10x slowdown.
- Avoid `withoutMiddleware()` as a "speedup" — it changes what you are testing, not how fast.

## Security Considerations

- Feature tests are your **tenant-isolation regression suite**: for every resource, keep one cross-tenant 403/404 test. When someone "temporarily" removes a global scope, CI fails instead of a customer noticing.
- Use closed `assertInertia`/`assertExactJson` assertions on responses containing PII or salary data so any newly leaked field fails the build.
- Test mass-assignment boundaries: POST an extra `"role": "admin"` or `"tenant_id": 999` field and assert it was ignored (`assertDatabaseMissing`).
- Assert guest redirects for every protected route group — a single dataset-driven test over route names works well.
- Upload tests should include hostile inputs: wrong MIME with correct extension, oversize files, path-traversal filenames (`../../evil.php`) — assert rejection *and* that nothing was written outside the fake disk.
- Never disable CSRF middleware globally in `TestCase`; Laravel's test client already handles CSRF, so a passing suite still reflects real protection.

## Hands-On Exercises

1. **CRUD coverage grid.** For `POST /leave-requests`, write the four canonical tests: happy path (302 + row), guest (redirect to login), wrong tenant (404), invalid dates (`assertInvalid`). Repeat the grid for `DELETE`.
2. **Inertia prop audit.** Write a closed `assertInertia` test for `Employees/Show` proving an HR viewer receives `name`, `department`, `leave_balance` and does **not** receive `salary`; then a second test proving a payroll admin does.
3. **Trait shoot-out.** Time your `Feature/` suite under `RefreshDatabase` vs `LazilyRefreshDatabase` (`php artisan test --profile`). Explain the delta in a comment at the top of `Pest.php`.
4. **Sanctum abilities matrix.** Using a dataset of `[ability, route, expectedStatus]`, cover a token with `leave:read` vs `leave:approve` across three endpoints in one parameterized test.
5. **Upload gauntlet.** Build the expense-receipt upload with rules `mimes:pdf|max:5120`, then write tests for a valid PDF, an 8 MB PDF, and a `.php` file renamed to `.pdf` (assert MIME sniffing rejects it), asserting `Storage::disk('invoices')` state in each.

## Mini Project

Ship a fully-tested **Leave Request module** (routes, FormRequest, policy, Inertia pages):

- `GET /leave-requests` (Inertia index, filters), `POST`, `POST /{id}/approve`, `DELETE /{id}`.
- Policies: employees manage their own pending requests; managers approve direct reports only; nothing crosses tenants.
- Test deliverables: at least 14 feature tests covering the grid above, one closed `assertInertia` prop contract per page, a dataset-driven guest-redirect test across all routes, and `assertDatabaseCount` guards proving failed validation writes nothing. Suite must pass under `--parallel`.

## Enterprise Project Example

ERP billing slice — invoice submission with attachment, tenant-scoped:

```php
// tests/Feature/Billing/StoreInvoiceTest.php
it('creates a tenant-scoped invoice with attachment', function () {
    Storage::fake('invoices');
    $tenant  = Tenant::factory()->create();
    $manager = User::factory()->for($tenant)->billingManager()->create();

    $this->actingAs($manager)->post('/invoices', [
        'customer_id' => Customer::factory()->for($tenant)->create()->id,
        'lines'       => [['description' => 'Consulting', 'qty' => 10, 'unit_price_cents' => 15_000]],
        'document'    => UploadedFile::fake()->create('po.pdf', 300, 'application/pdf'),
    ])->assertRedirect('/invoices');

    $this->assertDatabaseHas('invoices', [
        'tenant_id' => $tenant->id, 'total_cents' => 150_000, 'status' => 'draft',
    ]);
    Storage::disk('invoices')->assertCount('documents', 1);
});

it('never exposes an invoice from another tenant', function () {
    $outsider = User::factory()->for(Tenant::factory())->billingManager()->create();
    $invoice  = Invoice::factory()->forTenant(Tenant::factory()->create())->create();

    $this->actingAs($outsider)->get("/invoices/{$invoice->id}")->assertNotFound();
});
```

The same pattern extends to `Employee` and `LeaveRequest` in the HRMS module: one factory-built world per test, tenant boundaries asserted explicitly, storage faked per disk.

## Interview Questions

1. **What does a feature test cover that a unit test cannot?**
   Routing, middleware order, auth guards, route model binding, FormRequest validation, policy registration, and the serialized response contract — the wiring between components, not the components themselves.

2. **`RefreshDatabase` vs `DatabaseMigrations` — mechanics and when each wins?**
   `RefreshDatabase` migrates once per process then wraps tests in rolled-back transactions — fast and the default. `DatabaseMigrations` runs fresh migrations per test — slow, but necessary when the code under test commits transactions or issues DDL that breaks transaction wrapping.

3. **Why can `afterCommit` jobs be invisible under `RefreshDatabase`?**
   The trait keeps the outermost transaction open and rolls it back, so a real commit never happens; `afterCommit` callbacks wait for a commit that never comes. Assert dispatch with `Bus::fake`, or test that path against committed state.

4. **When is green-on-SQLite dangerous?**
   Whenever behavior depends on engine semantics: `lockForUpdate`, isolation levels, JSON functions, fulltext, strict column types, cascade timing. CI must run the production engine for those paths.

5. **How do you test that an Inertia page does not leak a field?**
   `assertInertia` with a closed prop assertion (no `->etc()`) or an explicit `->missing('employee.salary')` — the test fails the moment a controller adds the field.

6. **`assertInvalid` vs `assertJsonValidationErrors`?**
   Same concept, different transports: `assertInvalid` reads the session error bag (web redirects) and JSON error payloads; `assertJsonValidationErrors` targets the `errors` object of a 422 JSON response explicitly.

7. **How does `Sanctum::actingAs` differ from `actingAs`?**
   `actingAs` authenticates via a guard (session). `Sanctum::actingAs` authenticates as a token-bearing client and lets you scope token *abilities*, so you can test ability-based 403s without minting real tokens.

8. **Why prefer route-based requests over calling controllers directly?**
   Instantiating a controller bypasses middleware, bindings, and validation — the exact layers where enterprise bugs (tenancy, authz) live. Route-based tests exercise the same path production traffic takes.

## Laravel Documentation References

- HTTP Tests — https://laravel.com/docs/12.x/http-tests
- Database Testing — https://laravel.com/docs/12.x/database-testing
- Eloquent Factories — https://laravel.com/docs/12.x/eloquent-factories
- Authorization — https://laravel.com/docs/12.x/authorization
- File Storage: Testing — https://laravel.com/docs/12.x/filesystem#testing
- Sanctum: Testing — https://laravel.com/docs/12.x/sanctum#testing

## Additional Resources

- Inertia.js testing docs — https://inertiajs.com/testing
- Pest Laravel plugin — https://pestphp.com/docs/plugins#laravel
- Paratest (parallel testing) — https://github.com/paratestphp/paratest
- "Testing Laravel" course by Spatie — https://testing-laravel.com
