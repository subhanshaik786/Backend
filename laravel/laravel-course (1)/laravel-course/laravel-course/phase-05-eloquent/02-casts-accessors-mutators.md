# Phase 5 · Lesson 2 — Casts, Accessors & Mutators

> **Phase 5 — Eloquent ORM** · Estimated time: **5 hours**

## Learning Objectives

- [ ] Apply every built-in cast type appropriately, including datetime formats and decimal precision
- [ ] Cast columns to PHP backed enums and understand what happens on invalid stored values
- [ ] Use encrypted casts for PII and understand their query limitations and key-rotation cost
- [ ] Choose between `AsCollection`, `AsArrayObject`, and plain `array` casts for JSON columns
- [ ] Write custom cast classes implementing `CastsAttributes`, including value-object casts
- [ ] Write accessors/mutators with the modern `Attribute` syntax and know how it differs from legacy `getXAttribute`
- [ ] Control computed attributes with `$appends` without wrecking serialization performance

## Why This Topic Exists

The database speaks in strings, integers, and NULLs. Your domain speaks in `Money`, `LeaveStatus`, `CarbonImmutable`, and "a JSON column that is really a settings object". Casting is the translation layer that lets the rest of your codebase stop doing `json_decode` and `(bool)` coercion at every call site.

Concretely: a payroll module that stores salary as an integer of cents but lets developers touch it as a raw int will eventually add cents to dollars somewhere and cut a wrong paycheck. A `status` column compared as a string (`'aproved'` — note the typo) fails silently; an enum cast makes the typo a compile-time-adjacent error. And a national ID stored in plaintext is a breach headline; an encrypted cast makes at-rest protection a one-line declaration.

Accessors and mutators exist for the narrower cases where the transformation is per-attribute logic rather than a reusable type: normalizing emails to lowercase on write, deriving `full_name` on read.

## Theory

### 1. Built-In Casts

Declared in the `casts()` method (Laravel 11+ style; the `$casts` property still works):

```php
class LeaveRequest extends Model
{
    protected function casts(): array
    {
        return [
            'starts_on'      => 'date',                 // Carbon at 00:00
            'decided_at'     => 'datetime',             // Carbon
            'created_at'     => 'immutable_datetime',   // CarbonImmutable
            'days_requested' => 'decimal:1',            // string "2.5" — precision-safe
            'is_half_day'    => 'boolean',
            'metadata'       => 'array',                // json_decode/encode round-trip
            'attachments'    => 'collection',           // Illuminate Collection
            'approver_ids'   => AsCollection::class,
        ];
    }
}
```

The full built-in menu and when each earns its place:

| Cast | PHP type you get | Notes |
|---|---|---|
| `integer` / `float` / `double` | int / float | Never for money — see decimal |
| `decimal:2` | **string** with fixed places | Precision-preserving; do math with bcmath/brick/money |
| `boolean` | bool | Normalizes `1`/`"1"` from the DB |
| `string` | string | Rarely needed explicitly |
| `array` / `json` | array | Round-trips JSON columns |
| `object` | stdClass | Prefer `array` or AsArrayObject |
| `collection` | `Illuminate\Support\Collection` | New instance on every access |
| `date` / `datetime` | `Carbon` | `date` zeroes the time |
| `immutable_date` / `immutable_datetime` | `CarbonImmutable` | Prevents accidental in-place mutation — prefer these |
| `datetime:Y-m-d` | Carbon, custom **serialization** format | Format applies to toArray/toJson |
| `timestamp` | int (unix) | Interop with external systems |
| `encrypted` (+`:array`,`:collection`,`:object`) | decrypted value | See §3 |
| `hashed` | one-way hash on set | Passwords |
| `AsStringable::class` | `Stringable` | Fluent string ops |

Why `immutable_datetime` matters in payroll code:

```php
// 'datetime' (mutable Carbon) — this MUTATES the model attribute:
$periodEnd = $payslip->period_start->addMonth();   // period_start changed too!

// 'immutable_datetime' — addMonth() returns a new instance; the model is safe.
```

Two supporting properties:

```php
protected $dateFormat = 'U';        // storage format for timestamps (legacy schemas)
protected function serializeDate(DateTimeInterface $date): string
{
    return $date->format('Y-m-d\TH:i:sP');   // app-wide JSON date format hook
}
```

### 2. Enum Casts

```php
enum LeaveStatus: string
{
    case Pending  = 'pending';
    case Approved = 'approved';
    case Rejected = 'rejected';
    case Cancelled = 'cancelled';

    public function isFinal(): bool
    {
        return $this !== self::Pending;
    }

    public function label(): string
    {
        return match ($this) {
            self::Pending  => 'Awaiting approval',
            self::Approved => 'Approved',
            self::Rejected => 'Rejected',
            self::Cancelled => 'Cancelled by employee',
        };
    }
}

class LeaveRequest extends Model
{
    protected function casts(): array
    {
        return ['status' => LeaveStatus::class];
    }
}
```

Usage — comparisons become type-safe and behavior lives on the type:

```php
if ($request->status === LeaveStatus::Pending) { ... }
$request->update(['status' => LeaveStatus::Approved]);
$request->status->label();

// Serialization: backed value ('approved') goes into JSON
// Validation side: Rule::enum(LeaveStatus::class)
```

Sharp edges:

- A stored value not in the enum (`'aprvd'` from a legacy import) throws `ValueError` **on attribute access**, not on query. Clean legacy data before adopting the cast, and add a DB check constraint to keep it clean.
- `AsEnumCollection::class` casts a JSON array column to a collection of enums — e.g. `notification_channels` as `Collection<Channel>`.
- Enums in queries: `where('status', LeaveStatus::Pending)` works — Laravel resolves the backed value.

### 3. Encrypted Casts

```php
class Employee extends Model
{
    protected function casts(): array
    {
        return [
            'ssn'                 => 'encrypted',
            'bank_account_number' => 'encrypted',
            'medical_notes'       => 'encrypted:array',
        ];
    }
}
```

Behavior and consequences:

- Values are encrypted with `APP_KEY` (AES-256-CBC via the `Crypt` facade) before `INSERT`, decrypted on access. The DB, backups, and replicas see ciphertext.
- **You cannot query the column.** `where('ssn', $x)` compares against ciphertext that differs every encryption (random IV). Equality lookups require a separate deterministic derivative — the standard pattern is a `ssn_hash` column storing `hash_hmac('sha256', $ssn, $key)`, indexed, written alongside.
- **Column sizing**: ciphertext + base64 + JSON envelope roughly triples size. Use `text`, not `string(255)`, for anything nontrivial.
- **Key rotation is a data migration.** Changing `APP_KEY` makes every encrypted value unreadable. Rotation = decrypt with old key, re-encrypt with new, in a chunked command, with both keys available (`APP_PREVIOUS_KEYS` supports graceful rotation for values Laravel decrypts).
- Encrypted casts protect **at rest**. In memory and in serialized output the value is plaintext — pair with `$hidden`.

### 4. AsCollection and AsArrayObject

The plain `array` cast has a famous trap — you cannot mutate an offset:

```php
// ❌ ErrorException: Indirect modification of overloaded property
$employee->preferences['theme'] = 'dark';

// Verbose workaround with 'array' cast:
$prefs = $employee->preferences;
$prefs['theme'] = 'dark';
$employee->preferences = $prefs;
```

`AsArrayObject` fixes it — the cast returns a cached `ArrayObject` you can mutate in place:

```php
protected function casts(): array
{
    return ['preferences' => AsArrayObject::class];
}

$employee->preferences['theme'] = 'dark';   // ✅ just works
$employee->save();
```

`AsCollection` gives you a `Collection` (and caches the instance, unlike the `collection` string cast which rebuilds per access). It can hydrate into a custom collection or map to value objects:

```php
'certifications' => AsCollection::of(Certification::class),   // collection of value objects
'tags'           => AsCollection::using(TagCollection::class),
```

Rule of thumb: `array` for read-mostly blobs, `AsArrayObject` for mutate-in-place settings, `AsCollection` when you want collection pipelines or typed items.

### 5. Custom Cast Classes — Value Objects

`CastsAttributes` is the interface; the payroll `Money` example is the canonical enterprise use. Store cents as `BIGINT` + a currency column; touch it in code only as a value object:

```php
final readonly class Money
{
    public function __construct(
        public int $amount,          // minor units (cents)
        public string $currency,     // ISO 4217
    ) {}

    public function add(Money $other): self
    {
        if ($other->currency !== $this->currency) {
            throw new CurrencyMismatchException($this->currency, $other->currency);
        }
        return new self($this->amount + $other->amount, $this->currency);
    }

    public function formatted(): string
    {
        return number_format($this->amount / 100, 2).' '.$this->currency;
    }
}
```

```php
use Illuminate\Contracts\Database\Eloquent\CastsAttributes;

class MoneyCast implements CastsAttributes
{
    public function __construct(private string $currencyColumn = 'currency') {}

    /** DB → PHP */
    public function get(Model $model, string $key, mixed $value, array $attributes): ?Money
    {
        if ($value === null) {
            return null;
        }
        return new Money((int) $value, $attributes[$this->currencyColumn] ?? 'USD');
    }

    /** PHP → DB. Returning an array writes multiple columns. */
    public function set(Model $model, string $key, mixed $value, array $attributes): array
    {
        if (! $value instanceof Money) {
            throw new InvalidArgumentException("$key must be a Money instance");
        }
        return [
            $key => $value->amount,
            $this->currencyColumn => $value->currency,
        ];
    }
}
```

```php
class Payslip extends Model
{
    protected function casts(): array
    {
        return [
            'net_amount'   => MoneyCast::class,             // uses 'currency' column
            'tax_amount'   => MoneyCast::class.':currency', // constructor arg syntax
        ];
    }
}

$payslip->net_amount = new Money(452_500, 'USD');
$payslip->net_amount->formatted();    // "4,525.00 USD"
```

Notes that separate a toy cast from a production one:

- `set()` returning an **array of columns** is how one logical value spans `amount` + `currency`.
- Make the value object `readonly`; Eloquent caches the object instance from `get()`, and mutating a cached object without reassigning would desync model state.
- `SerializesCastableAttributes` lets you control the JSON form; `CastsInboundAttributes` is for write-only casts (like `hashed`).
- Objects returned by casts must be reassigned to be marked dirty: `$payslip->net_amount = $payslip->net_amount->add($bonus);`

### 6. Modern Accessors & Mutators (`Attribute`)

One method, two closures, both optional:

```php
use Illuminate\Database\Eloquent\Casts\Attribute;

class Employee extends Model
{
    // Read-only derived attribute
    protected function fullName(): Attribute
    {
        return Attribute::get(
            fn () => trim("{$this->first_name} {$this->last_name}")
        );
    }

    // Normalize on write, plain on read
    protected function email(): Attribute
    {
        return Attribute::make(
            get: fn (string $value) => $value,
            set: fn (string $value) => mb_strtolower(trim($value)),
        );
    }

    // Accessor using other columns via $attributes
    protected function tenurePeriod(): Attribute
    {
        return Attribute::get(
            fn (mixed $value, array $attributes) =>
                CarbonImmutable::parse($attributes['hired_on'])->diffForHumans(null, true)
        );
    }

    // Expensive derived object? Memoize:
    protected function addressObject(): Attribute
    {
        return Attribute::get(
            fn () => AddressParser::parse($this->raw_address)
        )->shouldCache();
    }
}
```

A mutator's set closure can also return an array to write several columns (like custom casts).

**Legacy syntax** you will meet in older enterprise codebases:

```php
public function getFullNameAttribute(): string      // accessor
{
    return "{$this->first_name} {$this->last_name}";
}

public function setEmailAttribute(string $value): void   // mutator — note side-effect style
{
    $this->attributes['email'] = mb_strtolower($value);
}
```

Differences that matter: legacy mutators assign into `$this->attributes` imperatively (easy to typo the key); the modern form is declarative and both directions live in one method; only the modern form has `shouldCache()`/`withoutObjectCaching()`. Both coexist fine — migrate opportunistically, not wholesale.

Order of precedence per attribute access: accessor/`Attribute` method → cast → raw attribute.

### 7. Appends — Computed Attributes in Serialization

Accessors are not in `toArray()` output unless appended:

```php
class Employee extends Model
{
    protected $appends = ['full_name'];   // now serializes everywhere
}

// Or per-instance/collection — usually the better call:
$employee->append('tenure_period');
$employees->each->append('full_name');
```

Treat class-level `$appends` as a cost commitment: every serialization of every instance runs the accessor. A `full_name` string concat is free; an accessor that touches a relation (`$this->department->name`) will N+1 an entire index page from inside serialization, which is miserable to spot. Expensive computed fields belong in API Resources or explicit `append()` at the call sites that need them.

## Real-World Use Cases

- **Payroll (HRMS/ERP)**: `MoneyCast` on `payslips.net_amount`/`tax_amount` and `invoices.total_amount` — currency-mismatch bugs become exceptions, and rounding rules live in one class.
- **Leave workflow**: `LeaveStatus` enum cast; state-machine helpers (`isFinal()`, `canTransitionTo()`) hang off the enum instead of scattering string comparisons.
- **Compliance**: `encrypted` casts on `ssn`, bank details, medical notes, plus `ssn_hash` HMAC column for lookups — satisfies "PII encrypted at rest" audit line items without touching the DB layer.
- **SaaS tenant settings**: `settings` JSON column as `AsArrayObject` so feature-flag toggles mutate naturally (`$tenant->settings['invoicing']['auto_send'] = true`).
- **CRM**: `Lead::email` mutator lowercasing + trimming kills the duplicate-lead problem caused by `Sales@Acme.com` vs `sales@acme.com`.

## Best Practices

| Practice | Rationale |
|---|---|
| `immutable_datetime`/`immutable_date` by default | Eliminates aliasing bugs from shared mutable Carbon instances |
| Money as integer minor units + value-object cast | Float money is unacceptable; DECIMAL strings still invite ad-hoc float math |
| Enum casts for every finite-state column | Typos become errors; behavior colocates with the type |
| Back enum casts with a DB check constraint | Guards the invalid-stored-value `ValueError` |
| Encrypted cast + HMAC shadow column for searchable PII | At-rest protection without losing equality lookups |
| `AsArrayObject` for mutable JSON settings | Avoids the indirect-modification trap and stale copies |
| Keep accessors cheap; never touch relations inside one that is appended | Appended accessors run on every serialization |
| Reassign value objects after transformation | Cast object mutation without reassignment never persists |
| One casts() source of truth; avoid duplicating in `$casts` and `casts()` | Method wins; duplication confuses reviewers |

## Common Mistakes

**Float money** ❌

```php
protected function casts(): array
{
    return ['net_amount' => 'float'];   // 0.1 + 0.2 problems in paychecks
}
```

✅

```php
// bigint cents in the DB + value object in code
return ['net_amount' => MoneyCast::class];
```

**Mutable date aliasing** ❌

```php
// casts: 'period_start' => 'datetime'
$due = $invoice->period_start->addDays(30);   // silently mutated the attribute
```

✅

```php
// casts: 'period_start' => 'immutable_datetime'
$due = $invoice->period_start->addDays(30);   // new instance; model untouched
```

**Mutating an array cast in place** ❌

```php
$tenant->settings['locale'] = 'de';   // ErrorException with 'array' cast
```

✅

```php
// casts: 'settings' => AsArrayObject::class
$tenant->settings['locale'] = 'de';
$tenant->save();
```

**Querying an encrypted column** ❌

```php
Employee::where('ssn', $request->ssn)->first();   // never matches (random IV)
```

✅

```php
Employee::where('ssn_hash', hash_hmac('sha256', $request->ssn, config('app.hmac_key')))
    ->first();
```

**Relation access inside an appended accessor** ❌

```php
protected $appends = ['department_name'];

protected function departmentName(): Attribute
{
    return Attribute::get(fn () => $this->department->name);  // N+1 on every list
}
```

✅

```php
// Put it in the API Resource / Inertia prop with eager loading:
'department_name' => $this->whenLoaded('department', fn () => $this->department->name),
```

## Performance Considerations

- **Cast cost is per access, mostly trivial** — but `collection` (string cast) builds a new Collection every read, while `AsCollection`/`AsArrayObject` cache the instance. On hot loops the difference is measurable.
- **`shouldCache()`** on Attribute accessors memoizes expensive derivations (parsing, hashing) per instance lifetime.
- **Encryption overhead** is real but small per value (microseconds); the structural costs — unsearchable columns, tripled storage — dominate the decision, not CPU.
- **Appends multiply**: `$appends` with 3 accessors on a 500-row index response = 1 500 accessor invocations inside serialization. Profile with a real payload before adding class-level appends.
- **Enum casts are effectively free** (a `::from()` call) and often *save* time by replacing scattered string normalization.
- **Custom casts should not query.** A cast that lazy-loads a relation or hits cache turns every attribute read into I/O; casts must be pure transforms of `$value`/`$attributes`.

## Security Considerations

- **Encrypted casts inherit `APP_KEY`'s blast radius**: leak the key and every encrypted column decrypts. Store keys in a secrets manager, use `APP_PREVIOUS_KEYS` for rotation, and rehearse the re-encryption runbook before you need it.
- **`hashed` cast for passwords only** — it is one-way; never for values you must read back.
- **HMAC shadow columns**: use a dedicated HMAC key (not `APP_KEY`), and remember the hash column itself is a deterministic fingerprint — treat it as sensitive, exclude from serialization.
- **Enum casts as input validation**: `Rule::enum(LeaveStatus::class)` plus the cast means an invalid status can neither enter nor leave — a small state-machine integrity guarantee.
- **Accessors can leak**: an appended accessor that formats `ssn` for display re-exposes what `$hidden` hid, because appends serialize under a different key. Review `$appends` in the same pass as `$hidden`.
- **Value objects centralize invariants**: `Money` refusing cross-currency addition is a financial-integrity control, not a style preference.

## Hands-On Exercises

1. **Cast inventory**: Take an uncast `Invoice` model (dates as strings, totals as floats, metadata as raw JSON text) and fully cast it: immutable dates, `decimal:2`, `AsArrayObject` metadata, `InvoiceStatus` enum. Write tests asserting types on read and correct storage on write.
2. **Enum with behavior**: Implement `LeaveStatus` with `canTransitionTo(self $next): bool` encoding the workflow (pending→approved/rejected, approved→cancelled, terminal states immutable). Enforce it in a service method and test every transition matrix cell.
3. **Encrypted PII with lookup**: Add `encrypted` casts to `Employee::ssn` plus an indexed `ssn_hash` HMAC column maintained in a mutator. Prove: raw DB value is ciphertext, lookup by SSN works, JSON output contains neither.
4. **MoneyCast end-to-end**: Build the `Money` value object + `MoneyCast` (multi-column set). Add `Payslip::grossFor($period)` summing line items as `Money`. Test currency-mismatch throws and that a modified `Money` persists only after reassignment.
5. **Appends audit**: Given a model with three class-level appends (one touching a relation), measure queries on a 100-row index endpoint with `DB::listen`. Refactor to resource-level computed fields with eager loading; show the query count drop and document the before/after.

## Mini Project

**"Compensation Statement" — a fully-typed payroll slice.**

Requirements checklist:

- [ ] `payslips` table: `gross_amount`, `tax_amount`, `net_amount` as `bigInteger` cents + single `currency` char(3)
- [ ] `MoneyCast` applied to all three; arithmetic only via `Money` methods
- [ ] `PayslipStatus` enum cast (`draft`, `issued`, `paid`) with transition rules + DB check constraint
- [ ] `issued_at`/`paid_at` as `immutable_datetime`; app-wide ISO-8601 `serializeDate`
- [ ] `deductions` JSON column via `AsCollection::of(Deduction::class)` value objects
- [ ] `Employee::ssn` encrypted + HMAC lookup column, both excluded from serialization
- [ ] `full_name` modern accessor appended per-call in the statement endpoint only
- [ ] Feature test: statement JSON shows formatted money, enum backed values, no PII; unit tests cover Money arithmetic and status transitions

## Enterprise Project Example

An ERP `Invoice` model where casting carries the domain:

```php
class Invoice extends Model
{
    protected function casts(): array
    {
        return [
            'status'       => InvoiceStatus::class,
            'issued_on'    => 'immutable_date',
            'due_on'       => 'immutable_date',
            'paid_at'      => 'immutable_datetime',
            'subtotal'     => MoneyCast::class,
            'tax_total'    => MoneyCast::class,
            'grand_total'  => MoneyCast::class,
            'billing_meta' => AsArrayObject::class,
            'reminder_channels' => AsEnumCollection::of(NotificationChannel::class),
        ];
    }

    protected function isOverdue(): Attribute
    {
        return Attribute::get(fn () =>
            $this->status === InvoiceStatus::Issued
            && $this->due_on->isPast()
        );
    }

    public function applyPayment(Money $amount): void
    {
        // Money enforces same-currency arithmetic; enum enforces state legality
        if (! $this->status->canTransitionTo(InvoiceStatus::Paid)) {
            throw new InvalidInvoiceTransition($this->status, InvoiceStatus::Paid);
        }

        $this->forceFill([
            'grand_total' => $this->grand_total,   // unchanged; illustrative
            'status'      => InvoiceStatus::Paid,
            'paid_at'     => now()->toImmutable(),
        ])->save();
    }
}
```

Every business rule that used to be a scattered `if ($invoice->status === 'paid')` string check now lives on a type the IDE and static analysis can see. Finance sign-off on rounding happens once, in `Money`.

## Interview Questions

1. **Why cast money as a value object instead of `float` or even `decimal:2`?**
   Float cannot represent decimal fractions exactly. `decimal:2` returns a precision-safe *string*, but invites call sites to cast to float for math. A `Money` object stores integer minor units, forbids cross-currency operations, and centralizes rounding — the invariants travel with the value.

2. **What happens when an enum-cast column contains a value not in the enum?**
   Accessing the attribute throws a `ValueError` from `Enum::from()`. Queries still run. Defend by cleaning legacy data first and adding a check constraint.

3. **Why can't you `where()` on an `encrypted` cast column, and what is the standard workaround?**
   Each encryption uses a random IV, so identical plaintexts yield different ciphertexts — equality against the column is meaningless. Store a deterministic HMAC of the value in an indexed shadow column and query that.

4. **`array` cast vs `AsArrayObject` — when does the difference bite?**
   The `array` cast returns a plain array copy, so `$model->settings['x'] = 'y'` fails with "indirect modification". `AsArrayObject` returns a cached mutable object, allowing in-place edits that persist on save.

5. **How do modern `Attribute` accessors differ from `getXAttribute` methods?**
   One protected method returns an `Attribute` with `get`/`set` closures — declarative, both directions together, supports object caching via `shouldCache()`. Legacy style is two separate public methods with imperative writes into `$this->attributes`. Precedence and capability are otherwise similar; the modern form is preferred for new code.

6. **A `Money` object was modified via `$payslip->net_amount->add($bonus)` but nothing saved. Why?**
   Cast objects are cached and compared by the values written back on reassignment; calling a method that returns a *new* object without assigning it to the attribute never marks the model dirty. Reassign: `$payslip->net_amount = $payslip->net_amount->add($bonus)`.

7. **What is the risk of class-level `$appends`?**
   Every serialization of every instance runs the accessors — an accessor touching an unloaded relation causes hidden N+1s inside `toArray()`. Prefer per-call `append()` or resource-level fields.

8. **How does a custom cast write to multiple columns?**
   `set()` returns an associative array of column => value; Eloquent merges all of them into the attribute set — the mechanism behind `MoneyCast` writing `amount` and `currency` together.

## Laravel Documentation References

- https://laravel.com/docs/12.x/eloquent-mutators — casts, enum casting, encrypted casting, Attribute accessors/mutators, custom casts
- https://laravel.com/docs/12.x/eloquent-serialization — appends, date serialization
- https://laravel.com/docs/12.x/encryption — the machinery under `encrypted` casts, key rotation
- https://laravel.com/docs/12.x/validation#rule-enum — validating enum input

## Additional Resources

- Package: `brick/money` and `moneyphp/money` — production-grade money libraries when your needs outgrow a hand-rolled value object
- Article: Martin Fowler, "Money" pattern (*Patterns of Enterprise Application Architecture*)
- Book: *Domain-Driven Design* (Eric Evans) — value objects chapter; casts are Laravel's value-object seam
- Package: `spatie/laravel-model-states` — full state-machine layer when enum transitions get complex
- Article: PHP RFC on enums + backed enums — understand `from`/`tryFrom` semantics your casts rely on
- Video: Laracasts "Eloquent Mutators and Casting" module
