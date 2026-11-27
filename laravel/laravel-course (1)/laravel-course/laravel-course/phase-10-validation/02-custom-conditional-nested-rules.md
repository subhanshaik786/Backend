# Phase 10 · Lesson 2 — Custom, Conditional & Nested Array Rules

> **Phase 10 — Validation** · Estimated time: **5 hours**

## Learning Objectives

- [ ] Write custom rule objects implementing `ValidationRule` (including data-aware and DB-checking rules)
- [ ] Use closure rules for one-off checks and know when to promote them to classes
- [ ] Apply conditional rules with `Rule::when`, `sometimes()`, and the `required_if`/`exclude_if` families
- [ ] Add cross-field, whole-payload checks with `withValidator()` and `after()` hooks
- [ ] Validate nested arrays (`items.*.qty`), enforce `distinct`, and constrain array keys
- [ ] Build enterprise-grade validation for multi-row forms — invoice lines and a leave-overlap rule with a DB check

## Why This Topic Exists

The built-in rules cover fields in isolation: "this is a date," "this is an integer." Real enterprise forms are relational and conditional: an invoice line's discount can't exceed its line total; a termination date is required *only if* status is `terminated`; a leave request must not overlap an existing approved one — which no built-in rule can know without a query. Teams that don't learn Laravel's extension points smear these checks across controllers and services, where they run after partial writes, return inconsistent errors, and escape the 422 contract the front end relies on. Custom rules, conditional rules, and validator hooks keep *request-integrity* checks inside the validation boundary where they belong.

## Theory

### 1. Custom rule objects — the `ValidationRule` interface

```php
php artisan make:rule ValidIban
```

```php
use Closure;
use Illuminate\Contracts\Validation\ValidationRule;

class ValidIban implements ValidationRule
{
    public function validate(string $attribute, mixed $value, Closure $fail): void
    {
        $iban = strtoupper(preg_replace('/\s+/', '', (string) $value));

        if (! preg_match('/^[A-Z]{2}\d{2}[A-Z0-9]{11,30}$/', $iban) || ! $this->mod97($iban)) {
            $fail('The :attribute is not a valid IBAN.');
            // Or a translation key: $fail('validation.iban')->translate();
        }
    }

    private function mod97(string $iban): bool
    {
        $rearranged = substr($iban, 4).substr($iban, 0, 4);
        $numeric = '';
        foreach (str_split($rearranged) as $char) {
            $numeric .= is_numeric($char) ? $char : (string) (ord($char) - 55);
        }
        return (int) bcmod($numeric, '97') === 1;
    }
}
```

```php
'bank_iban' => ['required', 'string', new ValidIban],
```

A rule that needs the **whole payload** (cross-field logic) implements `DataAwareRule`; one that needs the validator itself implements `ValidatorAwareRule`:

```php
use Illuminate\Contracts\Validation\DataAwareRule;

class DiscountWithinLineTotal implements ValidationRule, DataAwareRule
{
    protected array $data = [];

    public function setData(array $data): static
    {
        $this->data = $data;
        return $this;
    }

    public function validate(string $attribute, mixed $value, Closure $fail): void
    {
        // $attribute is e.g. "lines.2.discount_cents" — walk to the sibling values
        $index = explode('.', $attribute)[1];
        $qty   = (int) data_get($this->data, "lines.{$index}.qty", 0);
        $price = (int) data_get($this->data, "lines.{$index}.unit_price_cents", 0);

        if ((int) $value > $qty * $price) {
            $fail('The discount on line :position exceeds the line total.');
        }
    }
}
```

Note `:position` — inside `.*` rules it renders the human index ("line 3"), far better than the raw key in messages.

**Closure rules** are the inline form — perfect for one-offs that don't merit a class:

```php
'parent_department_id' => ['nullable', 'integer',
    function (string $attribute, mixed $value, Closure $fail) use ($department) {
        if ((int) $value === $department->id) {
            $fail('A department cannot be its own parent.');
        }
    }],
```

Promotion heuristic: reused anywhere else, needs its own tests, or needs dependencies (DB, services) → make it a class (rule classes resolve via the container, so constructor-inject what you need).

### 2. Conditional rules

**`Rule::when` / `Rule::unless`** — build the rule list conditionally at definition time:

```php
public function rules(): array
{
    $isManager = $this->user()->hasRole('manager');

    return [
        'salary_cents' => Rule::when($isManager,
            ['required', 'integer', 'min:0'],       // managers may set salary
            ['prohibited']),                        // everyone else: field must be absent
        'notes' => Rule::when($this->input('type') === 'other',
            ['required', 'string', 'max:1000'],
            ['nullable', 'string', 'max:1000']),
    ];
}
```

**`required_if` family** — declarative dependencies between fields:

```php
'termination_reason' => ['required_if:status,terminated', 'nullable', 'string', 'max:500'],
'other_reason'       => ['required_unless:reason_code,standard', 'nullable', 'string'],
'end_date'           => ['required_with:start_date', 'nullable', 'date', 'after:start_date'],
'approver_id'        => ['required_without:auto_approve', 'nullable', 'integer'],
'badge_id'           => ['required_if_accepted:needs_building_access', 'nullable', 'string'],
```

**`exclude_if` family** — the underrated half. Excluded fields are *dropped from `validated()`*, so conditional UI sections can't smuggle stale values into your write:

```php
'remote_stipend_cents' => ['exclude_if:work_mode,onsite', 'required', 'integer', 'min:0'],
'office_desk_code'     => ['exclude_unless:work_mode,onsite', 'required', 'string'],
// work_mode = onsite → validated() simply contains no remote_stipend_cents
```

**`sometimes` (rule)** vs **`sometimes()` (validator method)** — two different tools:

```php
// The RULE: validate this field only if the key is present (PATCH semantics)
'phone' => ['sometimes', 'nullable', 'string', 'max:20'],

// The METHOD: attach rules dynamically based on the payload
$validator = Validator::make($data, $baseRules);

$validator->sometimes('bank_iban', ['required', new ValidIban], function ($input) {
    return $input->payment_method === 'bank_transfer';
});

// Per-item form on nested arrays — $item is the current array element
$validator->sometimes('lines.*.tax_code', 'required|string', function ($input, $item) {
    return $item->taxable === true;
});
```

### 3. Whole-payload hooks — `withValidator()` and `after()`

For checks that belong to the *request as a whole* (cross-field consistency, cheap DB sanity checks), Form Requests offer two hooks. Prefer `after()` — note it runs even when field rules failed, so guard expensive work by checking the error bag first:

```php
class SubmitTimesheetRequest extends FormRequest
{
    public function rules(): array
    {
        return [
            'week_start'      => ['required', 'date_format:Y-m-d'],
            'entries'         => ['required', 'array', 'min:1', 'max:7'],
            'entries.*.date'  => ['required', 'date_format:Y-m-d'],
            'entries.*.hours' => ['required', 'numeric', 'min:0.25', 'max:24'],
        ];
    }

    public function after(): array
    {
        return [
            function (Validator $validator) {
                if ($validator->errors()->isNotEmpty()) {
                    return;   // don't stack cross-field noise on field errors
                }

                $total = collect($this->input('entries'))->sum('hours');

                if ($total > 60) {
                    $validator->errors()->add('entries',
                        "Weekly total ({$total}h) exceeds the 60-hour limit.");
                }
            },
        ];
    }
}
```

`withValidator(Validator $validator)` is the older, more general hook (also where `$validator->sometimes()` calls go in a Form Request). `after()` returning an array of callables/invokable classes is cleaner for pure checks and composes well — invokable classes like `new EnsurePeriodIsOpen($this->tenant())` keep Form Requests thin.

### 4. Nested array validation

The `.*` wildcard applies rules to every element at that depth:

```php
public function rules(): array
{
    return [
        'lines'                     => ['required', 'array', 'min:1', 'max:200'],
        'lines.*.product_id'        => ['required', 'integer', 'distinct',
            Rule::exists('products', 'id')->where('tenant_id', $this->user()->tenant_id)],
        'lines.*.description'       => ['nullable', 'string', 'max:255'],
        'lines.*.qty'               => ['required', 'integer', 'min:1', 'max:100000'],
        'lines.*.unit_price_cents'  => ['required', 'integer', 'min:0'],
        'lines.*.discount_cents'    => ['sometimes', 'integer', 'min:0', new DiscountWithinLineTotal],
        'lines.*.tax_rate'          => ['required', 'numeric', 'between:0,50'],
    ];
}
```

**`distinct`** rejects duplicate values across the wildcard set — here, the same product twice. Variants: `distinct:strict` (type-sensitive), `distinct:ignore_case`.

**Array key constraints** — allow-list keys so clients can't attach arbitrary structure:

```php
'settings'            => ['required', 'array:notifications,locale,timezone'],  // ONLY these keys
'settings.locale'     => ['required', 'string', 'in:en,de,fr'],
'meta.*'              => ['string', 'max:100'],          // constrain every value
'shifts.*.day'        => ['required', Rule::in(['mon','tue','wed','thu','fri','sat','sun'])],
```

Deep nesting composes naturally (`departments.*.positions.*.grade`), and messages/attributes accept wildcards too:

```php
public function messages(): array
{
    return [
        'lines.*.qty.min' => 'Line :position: quantity must be at least 1.',
    ];
}
```

In Inertia/Vue, these errors arrive keyed by the concrete path (`lines.2.qty`) — index your error display per row: `form.errors[`lines.${i}.qty`]`.

### 5. The leave-overlap rule — a custom rule with a DB check

The signature enterprise case: a leave request must not overlap any approved/pending request for the same employee. Two ranges overlap iff `starts_at <= existing.ends_at AND ends_at >= existing.starts_at`.

```php
class NoOverlappingLeave implements ValidationRule, DataAwareRule
{
    protected array $data = [];

    public function __construct(
        private readonly int $employeeId,
        private readonly ?int $ignoreRequestId = null,   // for updates
    ) {}

    public function setData(array $data): static
    {
        $this->data = $data;
        return $this;
    }

    public function validate(string $attribute, mixed $value, Closure $fail): void
    {
        $starts = $this->data['starts_at'] ?? null;
        $ends   = $this->data['ends_at'] ?? null;

        if (! $starts || ! $ends) {
            return;   // let the date rules report missing/malformed dates
        }

        $conflict = LeaveRequest::query()
            ->where('employee_id', $this->employeeId)
            ->whereIn('status', ['pending', 'approved'])
            ->when($this->ignoreRequestId, fn ($q) => $q->whereKeyNot($this->ignoreRequestId))
            ->where('starts_at', '<=', $ends)
            ->where('ends_at', '>=', $starts)
            ->first(['id', 'starts_at', 'ends_at']);

        if ($conflict) {
            $fail(sprintf(
                'This request overlaps an existing %s leave (%s – %s).',
                $conflict->status ?? 'booked',
                $conflict->starts_at->toDateString(),
                $conflict->ends_at->toDateString(),
            ));
        }
    }
}
```

```php
// In StoreLeaveRequestRequest::rules()
'ends_at' => ['bail', 'required', 'date', 'after_or_equal:starts_at',
    new NoOverlappingLeave($this->employee()->id)],

// In UpdateLeaveRequestRequest — don't collide with yourself
'ends_at' => ['bail', 'required', 'date', 'after_or_equal:starts_at',
    new NoOverlappingLeave($this->route('leave_request')->employee_id,
                           $this->route('leave_request')->id)],
```

Design points: attach the rule to *one* field (usually the last date) so the error appears once; `bail` ensures the query never runs on malformed dates; the rule receives ids via constructor (trusted, from route binding) and reads sibling fields via `DataAwareRule`; and — as with `unique` — a race remains between validation and insert, so the service layer re-checks inside a transaction (or uses an exclusion constraint where the DB supports it) for hard correctness.

## Real-World Use Cases

- **HRMS leave management** — the `NoOverlappingLeave` rule above, plus `required_if:type,other` on reason and an `after()` check that requested days don't exceed remaining balance (cheap read; hard enforcement stays in the service).
- **ERP invoice entry** — 200-line invoices with per-line `distinct` products, tenant-scoped `exists`, a `DataAwareRule` bounding discounts, and an `after()` hook verifying header total equals the sum of lines.
- **CRM import mapping** — `array:` key allow-listing on a column-mapping payload so users can map only known CRM fields; `sometimes()` requires a date-format choice only when a date column is mapped.
- **Workforce scheduling** — `shifts.*` validation with per-item `sometimes()` (break times required only for shifts over 6h) and an `after()` hook rejecting double-booked employees within the submitted roster.
- **SaaS plan configuration** — `Rule::when($tenant->onEnterprisePlan(), [...], ['prohibited'])` gating fields like SSO settings to the right plans at the validation boundary.

## Best Practices

| Practice | Why |
|---|---|
| Closure rules for one-offs; classes once reused, tested, or DB-touching | Classes get container injection and unit tests |
| `bail` before every DB-touching custom rule | No queries on malformed input |
| Guard `after()` hooks with `errors()->isNotEmpty()` early-return | Cross-field noise on top of field errors confuses users |
| Use `:position` in wildcard messages | "Line 3" beats "lines.2.qty" for humans |
| Validate array containers AND elements AND keys (`array:` allow-list) | Unconstrained structure is smuggled input |
| Prefer `exclude_if`/`exclude_unless` for conditional UI sections | Keeps stale hidden-section values out of `validated()` |
| Pass trusted context (employee id, ignore id) via rule constructors | Never read authorization-relevant ids from the payload |
| Re-check race-prone rules (overlap, balance) in the service transaction | Validation is check-then-act; the DB write is the truth |
| Unit-test rule classes directly; feature-test the Form Request | Fast precise coverage plus contract coverage |

## Common Mistakes

**Business rule buried in a controller instead of the boundary**

```php
// ❌ runs after validation "passed", returns a flash instead of a 422 field error
public function store(StoreLeaveRequestRequest $request)
{
    if ($this->leaveService->hasOverlap(...)) {
        return back()->with('error', 'Overlapping leave.');
    }
}

// ✅ request-integrity check inside validation → consistent 422, field-attached
'ends_at' => [..., new NoOverlappingLeave($this->employee()->id)],
```

**Wildcard rules without container rules**

```php
// ❌ 'lines' missing/being a string slips past; huge arrays accepted
'lines.*.qty' => ['required', 'integer', 'min:1'],

// ✅ validate the array itself first
'lines'       => ['required', 'array', 'min:1', 'max:200'],
'lines.*.qty' => ['required', 'integer', 'min:1'],
```

**Forgetting the ignore-id in an overlap/uniqueness rule on update**

```php
// ❌ editing an approved leave request collides with itself
new NoOverlappingLeave($leave->employee_id)

// ✅ exclude the row being edited
new NoOverlappingLeave($leave->employee_id, $leave->id)
```

**DB query per element in a closure rule**

```php
// ❌ 200 lines → 200 exists queries inside validation
'lines.*.product_id' => [function ($attr, $value, $fail) {
    if (! Product::whereKey($value)->exists()) $fail('Unknown product.');
}],

// ✅ one query via after(): batch-check the whole set
public function after(): array
{
    return [function (Validator $v) {
        $ids = collect($this->input('lines.*.product_id'))->filter()->unique();
        $found = Product::whereIn('id', $ids)
            ->where('tenant_id', $this->user()->tenant_id)->pluck('id');
        foreach ($ids->diff($found) as $missing) {
            $v->errors()->add('lines', "Unknown product id {$missing}.");
        }
    }];
}
```

**`required_if` without `nullable` / type rules**

```php
// ❌ when status ≠ terminated, a sent-but-empty value still hits 'string' oddly,
//    and when it IS required nothing constrains length
'termination_reason' => ['required_if:status,terminated'],

// ✅ full rule set alongside the condition
'termination_reason' => ['required_if:status,terminated', 'nullable', 'string', 'max:500'],
```

## Performance Considerations

- **Batch, don't loop, DB checks on arrays**: per-element `exists` on a 200-line invoice = 200 queries (~300 ms); a single `whereIn` diff in `after()` = 1 query (~5 ms). This is the validation-layer N+1.
- **`bail` + rule order**: put cheap syntactic rules first, DB-touching custom rules last; on typical invalid submissions this avoids most query cost.
- **Wildcard expansion is O(elements × rules)**: 7 rules on `lines.*` over 10k lines is 70k rule evaluations — cap `max:` on arrays and push bulk imports to queued chunked validation instead of one giant request.
- **Overlap queries need the right index**: `(employee_id, status, starts_at, ends_at)` keeps `NoOverlappingLeave` at a few ms; without it, every submission scans that employee's full history — or worse, the table.
- **`after()` hooks run once per request** — the right place for whole-payload aggregates (sum of lines) instead of recomputing sums inside several per-field rules.
- Keep heavy normalization out of rules: `prepareForValidation()` runs once; a closure rule doing `preg_replace` on every element of a big array runs N times.

## Security Considerations

- **Allow-list array keys** (`array:key1,key2`) on any payload that feeds `fill()`/JSON columns — otherwise clients attach arbitrary keys that ride into storage and later render paths.
- **`prohibited`/`exclude_*` are security tools**: fields a role may not set (`salary_cents`, `approved_by`) should be `prohibited` for that role via `Rule::when`, not merely ignored — silent dropping hides probing; a 422 on a prohibited field is also an audit signal.
- **Constructor-inject trusted ids** (from route binding/auth), never read them from the payload inside rules — a `DataAwareRule` that trusts `$this->data['employee_id']` for authorization decisions is an IDOR.
- **Custom-rule error messages can leak**: the overlap rule above intentionally reveals booked dates to the *owner*; the same message shown to a colleague submitting on someone's behalf leaks their absence calendar. Tailor detail to the viewer's permissions.
- **ReDoS in custom regex rules**: rules like `ValidIban` must cap/normalize length before pattern matching; put `max:` rules ahead of regex-heavy custom rules in the array.
- **Race conditions**: every DB-checking rule (overlap, balance, quota) is check-then-act. The authoritative check belongs in the service inside a transaction with appropriate locking (`lockForUpdate` on the employee's leave rows) or a DB constraint; the rule provides UX, not integrity.

## Hands-On Exercises

1. **Rule object basics.** Build `ValidEmployeeCode` (format `EMP-####-XX`, checksum letter) as a rule class with unit tests covering valid, malformed, and wrong-checksum inputs; wire it into `StoreEmployeeRequest`.
2. **Conditional matrix.** Implement an employee "work mode" form: `onsite` requires `office_desk_code` and prohibits `remote_stipend_cents`; `remote` is the inverse; `hybrid` requires both plus `days_in_office` (1–4). Use `required_if`, `prohibited`, and `exclude_*`; feature-test all three modes and assert `validated()` contents per mode.
3. **`sometimes()` on nested items.** A payroll adjustment form posts `adjustments.*` rows; rows with `type = 'deduction'` additionally require `authorization_ref`. Implement with `withValidator()` + `$validator->sometimes('adjustments.*.authorization_ref', ...)` and test both row shapes in one payload.
4. **Batch DB validation.** Given a 150-line invoice payload, implement product existence + active-status checking as a single-query `after()` hook. Prove with `DB::enableQueryLog()` in the test that validation runs ≤ 3 queries total.
5. **The overlap rule, fully.** Implement `NoOverlappingLeave` (create + update variants), unit-test the boundary cases (adjacent ranges touching at endpoints, contained ranges, identical ranges, cancelled-status exclusion), and add the service-layer transactional re-check with a test simulating a double-submit race.

## Mini Project

**"Multi-Row Invoice Entry"** — the ERP form every enterprise dev eventually builds.

Requirements checklist:

- [ ] Inertia + Vue 3 form: invoice header (customer, dates, currency) + dynamic line rows (product, qty, unit price, discount, tax rate) with add/remove
- [ ] `StoreInvoiceRequest`: container rules (`min:1`, `max:200`), per-line rules, `distinct` products, tenant-scoped batch `exists` via `after()` (≤ 1 query for all lines)
- [ ] `DiscountWithinLineTotal` as a `DataAwareRule` with unit tests
- [ ] `after()` hook: header `total_cents` must equal computed sum of lines; discrepancy error attached to `total_cents`
- [ ] Wildcard `messages()` using `:position` ("Line 3: quantity must be at least 1")
- [ ] Vue renders per-row errors from dotted keys (`form.errors[`lines.${i}.qty`]`) and a summary banner for array-level errors
- [ ] Feature tests: valid 3-line invoice, duplicate product, cross-tenant product id, discount overflow, total mismatch, 201-line rejection
- [ ] Query budget test: full validation of a 200-line valid payload in ≤ 4 queries

## Enterprise Project Example

Leave request submission in a multi-tenant HRMS — every technique in one Form Request.

```php
// leave_requests: id, tenant_id, employee_id, approver_id, type, status,
//                 starts_at, ends_at, days, reason
//   index: (employee_id, status, starts_at, ends_at)

class StoreLeaveRequestRequest extends FormRequest
{
    public function authorize(): bool
    {
        return $this->user()->can('create', [LeaveRequest::class, $this->targetEmployee()]);
    }

    public function rules(): array
    {
        return [
            'employee_id' => ['bail', 'required', 'integer',
                Rule::exists('employees', 'id')
                    ->where('tenant_id', $this->user()->tenant_id)
                    ->where('status', 'active')],
            'type'      => ['required', Rule::enum(LeaveType::class)],
            'starts_at' => ['bail', 'required', 'date', 'after_or_equal:today'],
            'ends_at'   => ['bail', 'required', 'date', 'after_or_equal:starts_at',
                new NoOverlappingLeave($this->targetEmployee()->id)],
            'half_day'  => ['sometimes', 'boolean'],
            // Conditional: 'other' leave type must be explained; otherwise optional
            'reason'    => ['required_if:type,other', 'nullable', 'string', 'max:1000'],
            // Only HR may backdate — for everyone else the field is prohibited
            'override_start' => Rule::when(
                fn () => $this->user()->can('backdateLeave', LeaveRequest::class),
                ['sometimes', 'date', 'before:starts_at'],
                ['prohibited'],
            ),
        ];
    }

    public function after(): array
    {
        return [
            function (Validator $validator) {
                if ($validator->errors()->isNotEmpty()) {
                    return;
                }

                $days = BusinessDays::between(
                    $this->date('starts_at'), $this->date('ends_at'),
                    $this->targetEmployee()->tenant->holidayCalendar(),
                );

                $balance = $this->targetEmployee()
                    ->leaveBalanceFor(LeaveType::from($this->input('type')));

                if ($days > $balance) {
                    $validator->errors()->add('ends_at',
                        "Requested {$days} day(s) but only {$balance} remaining.");
                }
            },
        ];
    }

    private function targetEmployee(): Employee
    {
        return Employee::findOrFail($this->integer('employee_id'));
    }
}
```

The service re-checks overlap and balance inside `DB::transaction()` with `lockForUpdate()` before inserting — the Form Request delivers precise 422s; the transaction delivers correctness under concurrency.

## Interview Questions

1. **How do you write a custom validation rule in Laravel 12?** Implement `Illuminate\Contracts\Validation\ValidationRule` with `validate(string $attribute, mixed $value, Closure $fail)`; call `$fail()` with a message (or translation key) to reject. Add `DataAwareRule`/`ValidatorAwareRule` for payload/validator access; use closure rules for one-offs.
2. **When does a check belong in a rule vs the service layer?** Request-integrity checks (format, cross-field consistency, "does this referenced thing exist for this tenant") belong in validation for consistent 422s. Invariants that must hold under concurrency (balance, overlap, quota) get a UX check in validation *and* an authoritative transactional check in the service.
3. **`sometimes` rule vs `sometimes()` method?** The string rule skips a field's validation when the key is absent (PATCH-friendly). The validator method conditionally *adds* rules based on payload contents, including per-item on `items.*` via its `$item` argument.
4. **What do `exclude_if`/`exclude_unless` do that `required_if` doesn't?** They remove the field from the validated dataset entirely, so conditional-section leftovers never reach `validated()`/`create()`. `required_if` only governs presence requirements.
5. **How do you validate that invoice lines contain no duplicate products?** `'lines.*.product_id' => ['distinct']` — with `distinct:strict`/`ignore_case` variants; combined with container rules and a batch existence check in `after()`.
6. **How would you validate "leave dates must not overlap existing requests"?** Custom `DataAwareRule` reading both dates, querying `starts_at <= ? AND ends_at >= ?` for the employee's pending/approved requests (ignoring the current id on update), attached after `bail`ed date rules — plus a locked re-check in the transaction because validation can race.
7. **Why is a query inside a `lines.*` closure rule a problem, and the fix?** It executes once per element — a validation-layer N+1 (200 lines = 200 queries). Fix: collect the ids and run one `whereIn` comparison in an `after()` hook or a `ValidatorAware` rule.
8. **What is `:position` in wildcard validation messages?** A placeholder rendering the element's 1-based position ("Line 3") in `.*` rule messages — the difference between actionable errors and `lines.2.qty` leaking into the UI.

## Laravel Documentation References

- https://laravel.com/docs/12.x/validation#custom-validation-rules
- https://laravel.com/docs/12.x/validation#using-rule-objects
- https://laravel.com/docs/12.x/validation#using-closures
- https://laravel.com/docs/12.x/validation#conditionally-adding-rules
- https://laravel.com/docs/12.x/validation#validating-arrays
- https://laravel.com/docs/12.x/validation#validating-nested-array-input
- https://laravel.com/docs/12.x/validation#rule-distinct
- https://laravel.com/docs/12.x/validation#performing-additional-validation
- https://laravel.com/docs/12.x/validation#rule-exclude-if

## Additional Resources

- Article: "Validating nested arrays in Laravel" — laravel-news.com deep dives on wildcard patterns
- Package: `spatie/laravel-validation-rules` — a library of ready-made rule objects worth reading as examples
- Package: `spatie/laravel-data` — colocating DTO shape + validation for complex nested payloads
- Video: Laracasts "Advanced Validation" episodes — rule objects, hooks, array validation on screen
- PostgreSQL docs: exclusion constraints (`EXCLUDE USING gist`) — the database-level answer to overlap integrity
- OWASP Mass Assignment Cheat Sheet — why `prohibited` + `exclude_*` + `validated()` matter together
