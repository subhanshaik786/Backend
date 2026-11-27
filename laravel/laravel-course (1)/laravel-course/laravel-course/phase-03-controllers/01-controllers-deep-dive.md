# Phase 3 · Lesson 1 — Controllers Deep Dive

> **Phase 3 — Controllers** · Estimated time: **4 hours**

## Learning Objectives

- [ ] Build resource controllers and single-action (invokable) controllers appropriately
- [ ] Use constructor and method dependency injection correctly
- [ ] Keep controllers thin by delegating to services and action classes
- [ ] Return every major response type: views, JSON, redirects, downloads, streams, no-content
- [ ] Preview how Inertia responses replace Blade views in a Laravel + Vue 3 stack
- [ ] Recognize fat-controller symptoms during code review

## Why This Topic Exists

The controller is the seam between HTTP and your domain. Every framework disaster story starts the same way: business logic accumulates in controllers until a 900-line `EmployeeController` handles payroll math, PDF generation, and email formatting — untestable without HTTP, unreusable from the queue or CLI, unreviewable by humans.

Laravel does not force a structure on you, which is precisely why teams need a doctrine. This lesson establishes the course's doctrine: **controllers translate HTTP to domain calls and domain results to HTTP responses — nothing else.** The payoff is that the same `ApproveLeaveRequest` action runs identically from a controller, an artisan command, a queued job, and a test.

## Theory

### 1. The Controller's Job Description

```
        HTTP world                                Domain world
┌─────────────────────────┐              ┌──────────────────────────┐
│ Request (input, auth,   │   translate  │ Services / Actions       │
│ headers, files)         │ ───────────► │ Models / Events          │
│                         │              │                          │
│ Response (view, JSON,   │ ◄─────────── │ Return values /          │
│ redirect, stream, 204)  │   translate  │ Exceptions               │
└─────────────────────────┘              └──────────────────────────┘
                     The controller is ONLY this boundary
```

A controller method should read like a table of contents: authorize, validate, delegate, respond.

### 2. Resource Controllers

```bash
php artisan make:controller EmployeeController --resource --model=Employee
```

```php
namespace App\Http\Controllers;

use App\Actions\Employees\CreateEmployee;
use App\Http\Requests\StoreEmployeeRequest;
use App\Models\Employee;
use Illuminate\Http\RedirectResponse;
use Inertia\Inertia;
use Inertia\Response;

final class EmployeeController extends Controller
{
    public function index(): Response
    {
        return Inertia::render('Employees/Index', [
            'employees' => Employee::query()
                ->with('department:id,name')
                ->orderBy('last_name')
                ->paginate(25),
        ]);
    }

    public function show(Employee $employee): Response
    {
        $employee->load(['department', 'manager:id,first_name,last_name']);

        return Inertia::render('Employees/Show', ['employee' => $employee]);
    }

    public function store(StoreEmployeeRequest $request, CreateEmployee $action): RedirectResponse
    {
        $employee = $action->handle($request->validated());

        return redirect()
            ->route('employees.show', $employee)
            ->with('success', "Employee {$employee->full_name} created.");
    }

    // create/edit/update/destroy follow the same shape
}
```

The seven method names (`index`, `create`, `store`, `show`, `edit`, `update`, `destroy`) are a *vocabulary*, not a limit — but when you feel the urge to add an eighth public method, reach for the next tool instead.

### 3. Single-Action (Invokable) Controllers

When an endpoint represents one operation — not a resource — a class with one `__invoke` method states that intent:

```bash
php artisan make:controller Payroll/RunPayrollController --invokable
```

```php
namespace App\Http\Controllers\Payroll;

use App\Actions\Payroll\StartPayrollRun;
use App\Http\Requests\RunPayrollRequest;
use Illuminate\Http\RedirectResponse;

final class RunPayrollController extends Controller
{
    public function __invoke(RunPayrollRequest $request, StartPayrollRun $action): RedirectResponse
    {
        $run = $action->handle(
            period: $request->validated('period'),
            initiatedBy: $request->user(),
        );

        return redirect()->route('payroll.runs.show', $run);
    }
}
```

```php
// Route registration: no method array — just the class
Route::post('/payroll/runs', Payroll\RunPayrollController::class)->name('payroll.runs.store');
```

Use invokables for: workflow verbs (`ApproveLeaveRequestController`, `PublishInvoiceController`), dashboards, webhooks, exports. Adam Wathan's "Cruddy by Design" argument applies: `LeaveRequestApprovalController@store` (approvals as a nested resource) is often even better than a verb controller — pick one convention per team and enforce it.

### 4. Dependency Injection: Constructor vs Method

The container resolves type-hinted dependencies in both places. The distinction is *scope*:

```php
final class InvoiceController extends Controller
{
    // Constructor injection: needed by MOST methods — collaborators of the class
    public function __construct(
        private readonly InvoiceNumberGenerator $numbers,
        private readonly TaxCalculator $tax,
    ) {}

    // Method injection: needed by THIS method — Request, bound models, one-off actions
    public function store(StoreInvoiceRequest $request, CreateInvoice $action): RedirectResponse
    {
        $invoice = $action->handle(
            data: $request->validated(),
            number: $this->numbers->next(),
        );

        return redirect()->route('invoices.show', $invoice);
    }
}
```

Rules that keep DI honest:

- **Never inject `Request` in the constructor.** Under Octane/queue contexts the controller may outlive a single request; method injection always hands you the current one.
- Route parameters and bound models mix freely with services in the signature — Laravel matches models by name/type and resolves the rest from the container.
- Three or more constructor dependencies is a smell: the controller is doing too many jobs — split it.

### 5. Keeping Controllers Thin: Services and Actions

Two delegation styles dominate enterprise Laravel:

**Action classes** — one class, one operation, one `handle()`:

```php
namespace App\Actions\Leave;

use App\Events\LeaveRequestApproved;
use App\Exceptions\InsufficientLeaveBalance;
use App\Models\Employee;
use App\Models\LeaveRequest;
use Illuminate\Support\Facades\DB;

final class ApproveLeaveRequest
{
    public function handle(LeaveRequest $request, Employee $approver): LeaveRequest
    {
        return DB::transaction(function () use ($request, $approver) {
            $balance = $request->employee->leaveBalanceFor($request->type);

            throw_if($balance->remaining < $request->days(), InsufficientLeaveBalance::class);

            $request->update([
                'status'      => LeaveStatus::Approved,
                'approved_by' => $approver->id,
                'approved_at' => now(),
            ]);

            $balance->decrement('remaining', $request->days());

            LeaveRequestApproved::dispatch($request);

            return $request->refresh();
        });
    }
}
```

**Service classes** — a cohesive family of operations (`PayrollService::calculateGross/Net/Deductions`). Use services when operations share state and helpers; use actions when operations are independent. Either way the controller shrinks to:

```php
public function store(LeaveRequest $leaveRequest, ApproveLeaveRequest $action): RedirectResponse
{
    $this->authorize('approve', $leaveRequest);

    $action->handle($leaveRequest, $request->user()->employee);

    return back()->with('success', 'Leave request approved.');
}
```

Now the same action runs from an artisan command, a queued bulk-approval job, and a Pest test with zero HTTP involved. **Domain exceptions** (like `InsufficientLeaveBalance`) can render themselves into HTTP responses via the exception handler, keeping even error translation out of controllers.

### 6. Response Types

```php
// 1. Blade view
return view('reports.attendance', ['rows' => $rows]);

// 2. JSON — implicit (arrays/models/collections auto-serialize) or explicit
return response()->json(['data' => $summary], 201);

// 3. Redirects
return redirect()->route('invoices.show', $invoice);      // named route
return back()->with('error', 'Period already locked.');   // return whence you came
return redirect()->intended('/dashboard');                 // post-login

// 4. File download (file must exist on local disk)
return response()->download($path, 'payslip-2026-07.pdf');

// 5. Storage-disk download (S3 etc.)
return Storage::disk('payslips')->download($payslip->path);

// 6. Inline display (render PDF in browser instead of downloading)
return response()->file($path);

// 7. Streamed download — constant memory for huge exports
return response()->streamDownload(function () {
    $out = fopen('php://output', 'w');
    fputcsv($out, ['Code', 'Name', 'Department', 'Status']);
    Employee::query()->with('department')->lazy()->each(
        fn ($e) => fputcsv($out, [$e->employee_code, $e->full_name, $e->department->name, $e->status])
    );
    fclose($out);
}, 'employees.csv', ['Content-Type' => 'text/csv']);

// 8. No content — successful mutation with nothing to say (typical for APIs)
return response()->noContent();          // 204
```

`streamDownload` with `lazy()` is the enterprise workhorse: a 500,000-row employee export runs in constant memory instead of building a giant string.

### 7. Inertia Responses (Preview)

In this course's stack, `Inertia::render()` replaces `view()`. It returns full HTML on first load and JSON page objects on subsequent visits — the controller does not care which:

```php
public function index(Request $request): \Inertia\Response
{
    return Inertia::render('Employees/Index', [
        'employees' => Employee::query()
            ->when($request->string('search')->toString(),
                fn ($q, $s) => $q->whereAny(['first_name', 'last_name', 'employee_code'], 'like', "%{$s}%"))
            ->paginate(25)
            ->withQueryString(),
        'filters' => $request->only('search'),
        // Closure = lazy prop: evaluated only when the Vue page requests a partial reload
        'departments' => fn () => Department::orderBy('name')->get(['id', 'name']),
    ]);
}
```

Everything in this lesson — thin controllers, actions, redirects with flash messages — applies unchanged; only the render call differs. Phase 8 covers Inertia in depth.

## Real-World Use Cases

| Scenario | Technique |
|---|---|
| HRMS employee CRUD screens | Resource controller + Inertia responses |
| "Run payroll" button — one business verb | Invokable `RunPayrollController` delegating to an action |
| Monthly 500k-row attendance export | `streamDownload` + `lazy()` cursor |
| Payslip PDFs stored on S3 | `Storage::disk('payslips')->download(...)` with a policy check first |
| Mobile app marking notifications read | `response()->noContent()` — 204, nothing to render |
| Same approval logic in UI, API, and nightly auto-approval job | `ApproveLeaveRequest` action reused across all three entry points |

## Best Practices

| Practice | Rationale |
|---|---|
| One controller = one resource or one operation | Predictable file layout; small diffs |
| Authorize → validate → delegate → respond, in that order | Fail fast and cheap; consistent reading order |
| No Eloquent business mutations inside controllers | Logic must be reusable from jobs/commands/tests |
| Constructor DI for class-wide collaborators, method DI for per-request needs | Correct object lifetimes, Octane-safe |
| Type-hint return types (`RedirectResponse`, `JsonResponse`, `Response`) | Static analysis catches wrong returns before production |
| Flash messages via `->with()` on redirects, not session facades | One idiom; Inertia shares it via middleware |
| Domain exceptions render themselves in the exception handler | Controllers stay free of try/catch noise |
| `final` controllers, no controller inheritance for reuse | Reuse belongs in actions/services, not base classes |

## Common Mistakes

**Business logic living in the controller:**

```php
// ❌ Untestable without HTTP; unusable from the queue
public function store(Request $request)
{
    $invoice = Invoice::create($request->all());
    foreach ($request->lines as $line) {
        $invoice->lines()->create([...]);
        $invoice->total += $line['qty'] * $line['unit_price'];
    }
    $invoice->tax = $invoice->total * 0.18;
    $invoice->save();
    Mail::to($invoice->customer)->send(new InvoiceCreated($invoice));
}

// ✅ Controller narrates; the action owns the transaction and math
public function store(StoreInvoiceRequest $request, CreateInvoice $action): RedirectResponse
{
    $invoice = $action->handle($request->validated());
    return redirect()->route('invoices.show', $invoice);
}
```

**Injecting the request into the constructor:**

```php
// ❌ Stale request under Octane; hides which methods need input
public function __construct(private Request $request) {}

// ✅ Method injection — always the current request
public function update(UpdateEmployeeRequest $request, Employee $employee) { ... }
```

**Loading a full file into memory for download:**

```php
// ❌ 800MB export = 800MB of PHP memory
return response()->make(file_get_contents($path), 200, $headers);

// ✅ Stream from disk
return response()->download($path, 'attendance-2026-07.csv');
```

**Returning inconsistent types from one method:**

```php
// ❌ Sometimes a view, sometimes JSON — clients and tests both suffer
public function show(Employee $employee)
{
    if (request()->wantsJson()) return $employee;
    return view('employees.show', compact('employee'));
}

// ✅ Separate controllers per interface (web vs API), each with one return type
```

**Grabbing dependencies from the container manually:**

```php
// ❌ Hidden dependency, harder to fake in tests
$tax = app(TaxCalculator::class)->for($invoice);

// ✅ Declare it — constructor or method injection
public function __construct(private readonly TaxCalculator $tax) {}
```

## Performance Considerations

- **Paginate every collection response.** An unbounded `Employee::all()` works in staging and dies at the 40,000-employee customer. `paginate()`/`cursorPaginate()` are the default, not the optimization.
- **Select and eager-load deliberately** (`with('department:id,name')`) — controllers decide the data shape sent to Inertia; over-fetching bloats both SQL time and page-object JSON.
- **Stream large exports** (`streamDownload` + `lazy()`), and consider queueing exports that exceed a few seconds — return 202 + notification instead of a hanging request.
- **`noContent()` beats echoing resources** after mutations that clients ignore — less serialization, less bandwidth.
- **Inertia lazy props** (`fn () => ...`) defer expensive queries until a partial reload actually asks for them — dashboard widgets should be lazy by default.
- **Constructor work runs even for denied requests.** Keep constructors assignment-only; heavy setup belongs in the action after authorization passes.

## Security Considerations

- **Authorize before delegating** — `$this->authorize()` (or `can:` middleware from Phase 2) must precede the action call; actions should be able to trust their caller.
- **Never pass `$request->all()` into creates/updates.** Mass-assignment protection is your last line, not your first; pass `$request->validated()` (next lesson) always.
- **Downloads need authorization too.** `response()->download($payslip->path)` without a policy check is a document-leak incident; verify ownership/role first.
- **Validate user-supplied paths never reach filesystem calls.** Download by model id (whose path column you control), not by `?file=` parameter.
- **Do not leak internals in JSON.** Returning a raw model exposes every column (salary, notes); shape output with API Resources or explicit arrays.
- **Redirect with `intended()` carefully** — validate external redirect targets; open redirects are a phishing primitive.

## Hands-On Exercises

1. **Scaffold and wire.** Generate a `DepartmentController --resource --model=Department`, register it, implement `index`/`show` with pagination and eager loading, and confirm response types with return-type declarations.
2. **Invokable extraction.** An existing `LeaveRequestController` has grown `approve()` and `reject()` methods. Extract both into invokable controllers + action classes, update the routes, and delete the old methods.
3. **Streamed export.** Build `ExportEmployeesController` (invokable) that streams a CSV of all employees using `lazy()`. Verify memory stays flat with `memory_get_peak_usage()` logged before/after on a 100k-row seeded table.
4. **Action reuse proof.** Write `DeactivateEmployee` action; call it from (a) a controller, (b) an artisan command `employees:deactivate {code}`, (c) a Pest test. No logic duplication allowed.
5. **Response-type tour.** One playground controller demonstrating: 201 JSON, 204 no-content, `back()` with flash, S3 download, inline PDF via `response()->file()`. Write a feature test asserting each status code and key header.

## Mini Project

**"Invoice module skeleton" for the ERP:** controllers only — actions may contain simplified logic.

Requirements checklist:

- [ ] `InvoiceController` resource (`only`: index, create, store, show) returning Inertia responses
- [ ] `PublishInvoiceController` and `VoidInvoiceController` as invokables delegating to actions
- [ ] `DownloadInvoicePdfController` returning a policy-guarded `Storage` download
- [ ] `ExportInvoicesController` streaming CSV with `lazy()`
- [ ] Every method: authorize → validate → delegate → respond, max ~10 lines
- [ ] Constructor DI only for `InvoiceNumberGenerator`; everything else method-injected
- [ ] Feature tests covering 200/201/204/302/403 paths

## Enterprise Project Example

The HRMS leave-approval slice, end to end:

```
routes/modules/leave.php
    POST /leave-requests/{leaveRequest}/approve → Leave\ApproveLeaveRequestController

app/Http/Controllers/Leave/ApproveLeaveRequestController.php   (HTTP boundary, ~12 lines)
app/Actions/Leave/ApproveLeaveRequest.php                       (domain logic, transactional)
app/Console/Commands/AutoApproveExpiredRequests.php             (same action, nightly)
app/Jobs/BulkApproveLeaveRequests.php                           (same action, queued batch)
```

```php
// app/Http/Controllers/Leave/ApproveLeaveRequestController.php
final class ApproveLeaveRequestController extends Controller
{
    public function __invoke(
        Request $request,
        LeaveRequest $leaveRequest,
        ApproveLeaveRequest $action,
    ): RedirectResponse {
        $this->authorize('approve', $leaveRequest);

        $action->handle($leaveRequest, $request->user()->employee);

        return back()->with('success', 'Request approved.');
    }
}
```

```php
// app/Console/Commands/AutoApproveExpiredRequests.php — same domain logic, zero HTTP
public function handle(ApproveLeaveRequest $action): int
{
    LeaveRequest::query()
        ->where('status', LeaveStatus::Pending)
        ->where('created_at', '<', now()->subDays(7))
        ->with('employee')
        ->each(fn ($r) => $action->handle($r, Employee::systemUser()));

    return self::SUCCESS;
}
```

When the mobile API was added six months later, `Api\ApproveLeaveRequestController` was 10 new lines returning `response()->noContent()` — the action, events, and balance math were already battle-tested.

## Interview Questions

1. **What belongs in a controller, and what does not?**
   HTTP translation only: authorization trigger, validation trigger, delegation to domain code, response construction. Business rules, queries with domain meaning, transactions, and side effects belong in actions/services/models.

2. **When do you choose an invokable controller over a resource controller?**
   When the endpoint is a single operation rather than a resource lifecycle — workflow verbs (approve, publish, run), webhooks, exports, dashboards. One class, one `__invoke`, intent visible in the filename.

3. **Constructor vs method injection — how do you decide?**
   Constructor for collaborators used across most methods (class-level dependencies); method for per-request objects (FormRequest, bound models) and single-use services. Never the current Request in a constructor — long-lived workers would capture a stale instance.

4. **How do you return a large CSV without exhausting memory?**
   `response()->streamDownload()` writing to `php://output`, iterating with `lazy()`/`cursor()` so rows are hydrated in chunks; memory stays constant regardless of row count.

5. **What does `response()->noContent()` return and when is it right?**
   204 with an empty body — successful mutations where the client needs no payload (delete, mark-read, toggle). Cheaper than serializing a resource nobody reads.

6. **How does an Inertia response differ from a Blade view response?**
   `Inertia::render()` returns full HTML (with the page object embedded) on first load, and a JSON page object for subsequent Inertia visits. The controller code is identical in both cases; the client-side adapter swaps Vue components.

7. **Why are action classes preferred over controller inheritance for code reuse?**
   Inheritance couples reuse to the HTTP layer and creates hidden behavior; actions are plain classes callable from controllers, jobs, commands, and tests, individually unit-testable and composable.

8. **A teammate's `update()` method is 150 lines. Walk through your refactor.**
   Extract validation into a FormRequest; extract the mutation + side effects into an action owning a DB transaction; move response shaping to an API Resource/Inertia props; controller ends at ~10 lines: authorize, validated(), action, respond. Add tests at the action level first.

## Laravel Documentation References

- [Controllers](https://laravel.com/docs/12.x/controllers)
- [Controllers — Single Action Controllers](https://laravel.com/docs/12.x/controllers#single-action-controllers)
- [Controllers — Dependency Injection](https://laravel.com/docs/12.x/controllers#dependency-injection-and-controllers)
- [Responses](https://laravel.com/docs/12.x/responses)
- [Responses — File Downloads](https://laravel.com/docs/12.x/responses#file-downloads)
- [Responses — Streamed Responses](https://laravel.com/docs/12.x/responses#streamed-responses)
- [Container](https://laravel.com/docs/12.x/container)
- [Inertia (official site)](https://inertiajs.com/responses)

## Additional Resources

- **Talk:** "Cruddy by Design" — Adam Wathan, Laracon US 2017 (the canonical thin-controller argument)
- **Article:** "Actions vs Services" — freek.dev and Laravel Beyond CRUD series (Spatie)
- **Book:** *Laravel Beyond CRUD* (Spatie) — application-layer structure for large apps
- **Package:** [lorisleiva/laravel-actions](https://github.com/lorisleiva/laravel-actions) — actions runnable as controllers, jobs, and commands
- **Video:** Laracasts — "Controller Refactoring" and "Slim Controllers" episodes
