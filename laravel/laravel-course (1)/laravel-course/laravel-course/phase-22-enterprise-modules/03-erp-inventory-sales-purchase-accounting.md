# Phase 22 · Module 3 — ERP Core: Inventory, Sales, Purchase & Accounting

> **Phase 22 — Enterprise Project Modules** · Estimated time: **12 hours**

## Module Overview

The ERP core is four interlocking modules around one idea: **business documents flow into each other and ultimately into the general ledger**.

- **Inventory** — products, warehouses, and stock tracked as an **append-only stock movement ledger** (never a mutable `quantity` column), with a valuation overview (FIFO vs weighted average).
- **Sales** — the document chain `quotation → sales order → delivery note → invoice`, each stage referencing its parent, quantities reconciled at every step.
- **Purchase** — the mirror chain `purchase requisition → purchase order → goods receipt note (GRN) → vendor bill`.
- **Accounting fundamentals** — a chart of accounts, **double-entry journal entries generated automatically from business documents** (invoice posted → debit receivables, credit revenue; GRN → debit inventory, credit GRN clearing), ledgers, and the trial balance query.

**Actors**

| Actor | Capabilities |
|---|---|
| Sales Rep | Quotations, sales orders (within discount limits) |
| Warehouse Operator | Deliveries, GRNs, stock transfers |
| Purchase Officer | Requisitions, POs |
| Accountant | Invoices, bills, manual journals, period close |
| Finance Controller | Approve journals, close periods, chart of accounts |

**Key business rules**

- Stock on hand is **derived**: `SUM(quantity)` over `stock_movements` for a product+warehouse. Movements are never updated or deleted; mistakes are reversed with counter-movements.
- A delivery cannot ship more than the ordered quantity minus already-delivered quantity (per line).
- Posting an invoice/bill/GRN creates a **balanced** journal entry (total debits = total credits) atomically with the document status change; a document is either fully posted or not at all.
- Journal entries in a **closed accounting period** cannot be created, modified, or reversed-into; corrections go into the open period.
- Negative stock is disallowed by default (configurable per warehouse for teams that accept back-dated corrections).

## Database Design

### Inventory

#### `products`

| Column | Type | Notes |
|---|---|---|
| id | bigint PK | |
| company_id | bigint FK | |
| sku | varchar(60) | `unique(company_id, sku)` |
| name | varchar(190) | |
| type | enum('stocked','service') | services skip inventory |
| uom | varchar(20) | unit of measure |
| purchase_price / selling_price | decimal(14,4) | list prices; documents snapshot their own |
| tax_rate | decimal(5,2) | |
| reorder_level | decimal(14,3) | |
| is_active | boolean | |

#### `warehouses`

| Column | Type | Notes |
|---|---|---|
| id | bigint PK | |
| company_id | bigint FK | |
| name / code | varchar | `unique(company_id, code)` |
| allow_negative_stock | boolean default false | |

#### `stock_movements` (append-only ledger — the heart of inventory)

| Column | Type | Notes |
|---|---|---|
| id | bigint PK | |
| company_id | bigint FK | |
| product_id | bigint FK | composite index |
| warehouse_id | bigint FK | composite index |
| quantity | decimal(14,3) | signed: + in, − out |
| unit_cost | decimal(14,4) | cost at movement time (valuation input) |
| movement_type | varchar(30) | `grn` `delivery` `transfer_in` `transfer_out` `adjustment` `opening` |
| reference_type / reference_id | varchar / bigint | polymorphic → GRN, DeliveryNote, StockAdjustment |
| moved_at | timestamp | business timestamp |
| created_by | bigint FK users | |
| created_at | timestamp | append-only, no updated_at |

Indexes: **`(product_id, warehouse_id, moved_at)`**, `(reference_type, reference_id)`, `(company_id, moved_at)`.

#### `stock_balances` (rollup cache — rebuildable)

| Column | Type | Notes |
|---|---|---|
| product_id + warehouse_id | composite PK | |
| quantity_on_hand | decimal(14,3) | maintained transactionally with each movement |
| avg_cost | decimal(14,4) | weighted-average valuation |
| updated_at | timestamp | |

This table is a *cache of the ledger*, updated in the same transaction as each movement insert, and fully rebuildable from `stock_movements` — the ledger remains the source of truth.

### Sales & Purchase document chains

| Table | Key columns |
|---|---|
| `quotations` | id, company_id, customer_id FK, number `unique(company_id, number)`, status (`draft`/`sent`/`accepted`/`expired`), valid_until, totals (subtotal, tax_total, grand_total decimal(14,2)) |
| `quotation_lines` | id, quotation_id, product_id, description, quantity, unit_price, discount_pct, tax_rate, line_total |
| `sales_orders` | id, company_id, customer_id, quotation_id FK nullable, number, status (`draft`/`confirmed`/`partially_delivered`/`delivered`/`invoiced`/`cancelled`), order_date, totals |
| `sales_order_lines` | id, sales_order_id, product_id, quantity, delivered_qty decimal(14,3) default 0, invoiced_qty default 0, unit_price, tax_rate, line_total |
| `delivery_notes` | id, company_id, sales_order_id FK, warehouse_id, number, status (`draft`/`posted`), posted_at |
| `delivery_note_lines` | id, delivery_note_id, sales_order_line_id FK, product_id, quantity |
| `invoices` | id, company_id, customer_id, sales_order_id nullable, number, status (`draft`/`posted`/`paid`/`void`), invoice_date, due_date, totals, journal_entry_id FK nullable |
| `invoice_lines` | id, invoice_id, product_id nullable, description, quantity, unit_price, tax_rate, line_total |
| `purchase_requisitions` | id, company_id, requested_by FK employees, department_id, status (`draft`/`submitted`/`approved`/`rejected`/`ordered`), needed_by date |
| `purchase_orders` | id, company_id, supplier_id FK, requisition_id nullable, number, status (`draft`/`sent`/`partially_received`/`received`/`billed`/`cancelled`), totals |
| `purchase_order_lines` | id, purchase_order_id, product_id, quantity, received_qty default 0, billed_qty default 0, unit_price, tax_rate |
| `goods_receipt_notes` | id, company_id, purchase_order_id FK, warehouse_id, number, status (`draft`/`posted`), posted_at, journal_entry_id nullable |
| `grn_lines` | id, grn_id, purchase_order_line_id FK, product_id, quantity, unit_cost |
| `bills` | id, company_id, supplier_id, purchase_order_id nullable, number, status (`draft`/`posted`/`paid`/`void`), bill_date, due_date, totals, journal_entry_id nullable |
| `customers` / `suppliers` | id, company_id, name, tax_number, billing/shipping address columns, receivable/payable account overrides nullable |

### Accounting

#### `accounts` (chart of accounts)

| Column | Type | Notes |
|---|---|---|
| id | bigint PK | |
| company_id | bigint FK | |
| code | varchar(20) | `unique(company_id, code)`, e.g. `1200` |
| name | varchar(160) | "Accounts Receivable" |
| type | enum('asset','liability','equity','income','expense') | |
| parent_id | bigint FK accounts nullable | grouping tree |
| is_postable | boolean | groups are not postable |
| system_tag | varchar(40) nullable | `receivables` `payables` `inventory` `sales_revenue` `grn_clearing` `tax_output` `tax_input` — lets code find accounts without hardcoding codes |

#### `journal_entries` / `journal_lines`

| Column | Type | Notes |
|---|---|---|
| journal_entries.id | bigint PK | |
| company_id | bigint FK | |
| number | varchar(30) | `unique(company_id, number)` |
| entry_date | date | index `(company_id, entry_date)` |
| memo | varchar(255) | |
| source_type / source_id | polymorphic nullable | Invoice, Bill, GRN, or null for manual |
| status | enum('draft','posted','reversed') | auto-generated entries are born `posted` |
| reversed_by_id | bigint FK journal_entries nullable | |
| posted_by | bigint FK users | |
| journal_lines.id | bigint PK | |
| journal_entry_id | bigint FK | index |
| account_id | bigint FK accounts | index `(account_id, journal_entry_id)` |
| debit | decimal(14,2) default 0 | exactly one of debit/credit is non-zero |
| credit | decimal(14,2) default 0 | |
| party_type / party_id | polymorphic nullable | customer/supplier subledger dimension |

#### `accounting_periods`

| Column | Type | Notes |
|---|---|---|
| id, company_id, starts_on, ends_on | | `unique(company_id, starts_on)` |
| status | enum('open','closed') | |
| closed_by / closed_at | nullable | |

### ASCII ERD

```
products ─┬─< stock_movements >─ warehouses        accounts ──< journal_lines
          └─< stock_balances (cache)                              │
                                                   journal_entries┘▲ (source: polymorphic)
customers ──< quotations ──< sales_orders ──< delivery_notes ──────┤
                                   │        (posts movements)      │
                                   └──< invoices ──────────────────┤ (posts JE)
suppliers ──< purchase_requisitions ──< purchase_orders ──< grn ───┤ (posts movements + JE)
                                              └──< bills ──────────┘ (posts JE)
```

## Model Relationships

```php
class Product extends Model
{
    public function movements(): HasMany { return $this->hasMany(StockMovement::class); }
    public function balances(): HasMany { return $this->hasMany(StockBalance::class); }

    public function onHand(?int $warehouseId = null): string
    {
        return $this->balances()
            ->when($warehouseId, fn ($q) => $q->where('warehouse_id', $warehouseId))
            ->sum('quantity_on_hand');
    }
}

class SalesOrder extends Model
{
    protected $casts = ['status' => SalesOrderStatus::class, 'order_date' => 'date'];

    public function customer(): BelongsTo { return $this->belongsTo(Customer::class); }
    public function quotation(): BelongsTo { return $this->belongsTo(Quotation::class); }
    public function lines(): HasMany { return $this->hasMany(SalesOrderLine::class); }
    public function deliveries(): HasMany { return $this->hasMany(DeliveryNote::class); }
    public function invoices(): HasMany { return $this->hasMany(Invoice::class); }
}

class JournalEntry extends Model
{
    protected $casts = ['entry_date' => 'date', 'status' => JournalStatus::class];

    public function lines(): HasMany { return $this->hasMany(JournalLine::class); }
    public function source(): MorphTo { return $this->morphTo(); }

    protected static function booted(): void
    {
        static::updating(function (self $entry) {
            if ($entry->getOriginal('status') === 'posted') {
                throw new DomainException('Posted journal entries are immutable; reverse instead.');
            }
        });
    }
}

class StockMovement extends Model
{
    public const UPDATED_AT = null; // append-only

    public function product(): BelongsTo { return $this->belongsTo(Product::class); }
    public function warehouse(): BelongsTo { return $this->belongsTo(Warehouse::class); }
    public function reference(): MorphTo { return $this->morphTo(); }
}
```

## Controller & Service Flow

```php
// routes/erp.php (excerpt)
Route::middleware(['auth'])->prefix('erp')->name('erp.')->group(function () {
    Route::resource('products', ProductController::class);
    Route::resource('quotations', QuotationController::class);
    Route::post('quotations/{quotation}/convert', ConvertQuotationController::class)->name('quotations.convert');
    Route::resource('sales-orders', SalesOrderController::class)->only(['index', 'show', 'update']);
    Route::post('sales-orders/{salesOrder}/deliveries', StoreDeliveryController::class)->name('deliveries.store');
    Route::post('deliveries/{delivery}/post', PostDeliveryController::class)->name('deliveries.post');
    Route::post('invoices/{invoice}/post', PostInvoiceController::class)->name('invoices.post');
    Route::post('grns/{grn}/post', PostGrnController::class)->name('grns.post');
    Route::get('accounting/trial-balance', TrialBalanceController::class)->name('accounting.trial-balance');
});
```

The one service everything funnels through — stock moves only via `StockLedger`:

```php
// app/Services/Erp/StockLedger.php
class StockLedger
{
    /** Must be called inside a DB transaction. */
    public function move(StockMovementData $data): StockMovement
    {
        // Serialize per product+warehouse via the balance row.
        $balance = StockBalance::query()
            ->where(['product_id' => $data->productId, 'warehouse_id' => $data->warehouseId])
            ->lockForUpdate()
            ->firstOr(fn () => StockBalance::create([
                'product_id' => $data->productId, 'warehouse_id' => $data->warehouseId,
                'quantity_on_hand' => 0, 'avg_cost' => 0,
            ]));

        $newQty = bcadd($balance->quantity_on_hand, $data->quantity, 3);

        if (bccomp($newQty, '0', 3) < 0 && ! $data->warehouse->allow_negative_stock) {
            throw new InsufficientStockException($data->productId, $data->warehouseId);
        }

        if (bccomp($data->quantity, '0', 3) > 0) { // inbound: re-average cost
            $newValue = bcadd(
                bcmul($balance->quantity_on_hand, $balance->avg_cost, 4),
                bcmul($data->quantity, $data->unitCost, 4), 4);
            $balance->avg_cost = bccomp($newQty, '0', 3) > 0 ? bcdiv($newValue, $newQty, 4) : 0;
        }

        $balance->quantity_on_hand = $newQty;
        $balance->save();

        return StockMovement::create([
            'company_id' => $data->companyId,
            'product_id' => $data->productId,
            'warehouse_id' => $data->warehouseId,
            'quantity' => $data->quantity,
            'unit_cost' => $data->quantity > 0 ? $data->unitCost : $balance->avg_cost,
            'movement_type' => $data->type,
            'reference_type' => $data->referenceType,
            'reference_id' => $data->referenceId,
            'moved_at' => $data->movedAt ?? now(),
            'created_by' => $data->actorId,
        ]);
    }
}
```

Posting a delivery ties over-delivery guards, stock movements, and order status together:

```php
// app/Actions/Erp/PostDelivery.php
public function execute(DeliveryNote $delivery, User $actor): DeliveryNote
{
    return DB::transaction(function () use ($delivery, $actor) {
        $delivery = DeliveryNote::whereKey($delivery->id)->lockForUpdate()
            ->with('lines.orderLine', 'salesOrder')->firstOrFail();
        abort_unless($delivery->status === 'draft', 422, 'Already posted.');

        foreach ($delivery->lines as $line) {
            $orderLine = SalesOrderLine::whereKey($line->sales_order_line_id)
                ->lockForUpdate()->first();

            $remaining = bcsub($orderLine->quantity, $orderLine->delivered_qty, 3);
            if (bccomp($line->quantity, $remaining, 3) > 0) {
                throw ValidationException::withMessages([
                    "lines.{$line->id}" => "Cannot deliver {$line->quantity}; only {$remaining} remaining.",
                ]);
            }

            app(StockLedger::class)->move(new StockMovementData(
                companyId: $delivery->company_id,
                productId: $line->product_id,
                warehouseId: $delivery->warehouse_id,
                quantity: '-' . $line->quantity,
                unitCost: '0', // outbound cost resolved from avg_cost in ledger
                type: 'delivery',
                referenceType: DeliveryNote::class,
                referenceId: $delivery->id,
                actorId: $actor->id,
            ));

            $orderLine->increment('delivered_qty', $line->quantity);
        }

        $delivery->update(['status' => 'posted', 'posted_at' => now()]);
        $delivery->salesOrder->refreshDeliveryStatus(); // confirmed → partially_delivered → delivered

        return $delivery;
    });
}
```

Journal generation is centralized in a `JournalPoster` used by every document type:

```php
// app/Services/Accounting/JournalPoster.php
class JournalPoster
{
    public function post(Model $source, Carbon $date, string $memo, array $lines, User $actor): JournalEntry
    {
        $debits = collect($lines)->sum('debit');
        $credits = collect($lines)->sum('credit');
        if (bccomp((string) $debits, (string) $credits, 2) !== 0) {
            throw new UnbalancedJournalException($debits, $credits);
        }

        if (AccountingPeriod::closedOn($source->company_id, $date)) {
            throw new PeriodClosedException($date);
        }

        $entry = JournalEntry::create([
            'company_id' => $source->company_id,
            'number' => app(DocumentNumberer::class)->next($source->company_id, 'JE'),
            'entry_date' => $date,
            'memo' => $memo,
            'source_type' => $source->getMorphClass(),
            'source_id' => $source->getKey(),
            'status' => 'posted',
            'posted_by' => $actor->id,
        ]);
        $entry->lines()->createMany($lines);

        return $entry;
    }
}

// app/Actions/Erp/PostInvoice.php (inside DB::transaction with lockForUpdate on the invoice)
$entry = $this->poster->post($invoice, $invoice->invoice_date, "Invoice {$invoice->number}", [
    ['account_id' => Account::tagged($invoice->company_id, 'receivables')->id,
     'debit' => $invoice->grand_total, 'credit' => 0,
     'party_type' => Customer::class, 'party_id' => $invoice->customer_id],
    ['account_id' => Account::tagged($invoice->company_id, 'sales_revenue')->id,
     'debit' => 0, 'credit' => $invoice->subtotal],
    ['account_id' => Account::tagged($invoice->company_id, 'tax_output')->id,
     'debit' => 0, 'credit' => $invoice->tax_total],
], $actor);

$invoice->update(['status' => 'posted', 'journal_entry_id' => $entry->id]);
```

The trial balance is one grouped query:

```sql
SELECT a.code, a.name, a.type,
       SUM(jl.debit)  AS total_debit,
       SUM(jl.credit) AS total_credit,
       SUM(jl.debit) - SUM(jl.credit) AS balance
FROM journal_lines jl
JOIN journal_entries je ON je.id = jl.journal_entry_id
JOIN accounts a        ON a.id = jl.account_id
WHERE je.company_id = ? AND je.status = 'posted'
  AND je.entry_date BETWEEN ? AND ?
GROUP BY a.id, a.code, a.name, a.type
ORDER BY a.code;
```

Assert in a scheduled health check that `SUM(debit) = SUM(credit)` over all posted lines — if that invariant ever breaks you have a code path bypassing `JournalPoster`.

## Authorization

| Ability | Sales Rep | Warehouse Op | Purchase Officer | Accountant | Controller |
|---|---|---|---|---|---|
| quotations / sales orders | Y | | | view | view |
| discount > threshold | needs approval | | | | approve |
| post deliveries / GRNs | | Y | | | |
| stock adjustments | | request | | | approve |
| create/post invoices & bills | | | | Y | Y |
| manual journal entries | | | | draft | post |
| close accounting period | | | | | Y |
| chart of accounts | | | | view | Y |

```php
class JournalEntryPolicy
{
    public function post(User $user, JournalEntry $entry): bool
    {
        // Manual journals: drafter cannot be the poster (maker–checker).
        return $user->can('accounting.journal.post')
            && $entry->status === JournalStatus::Draft
            && $entry->created_by !== $user->id;
    }
}
```

Discount authority is data-driven, not role-hardcoded: a `discount_limit_pct` on the sales role/profile; orders exceeding it enter the approval flow from Module 5 rather than being rejected outright.

## Validation

```php
// app/Http/Requests/Erp/StoreDeliveryRequest.php
public function rules(): array
{
    $order = $this->route('salesOrder');

    return [
        'warehouse_id' => ['required', Rule::exists('warehouses', 'id')
            ->where('company_id', $order->company_id)],
        'lines' => ['required', 'array', 'min:1'],
        'lines.*.sales_order_line_id' => ['required', 'distinct',
            Rule::exists('sales_order_lines', 'id')->where('sales_order_id', $order->id)],
        'lines.*.quantity' => ['required', 'decimal:0,3', 'gt:0'],
    ];
}
```

Tricky points:

- **Line ownership** — `exists` scoped to *this* order stops a forged `sales_order_line_id` from another order (classic IDOR-by-child-id).
- **Remaining-quantity check is not here.** Like leave overlap in Module 1, it is race-sensitive and lives in `PostDelivery` under row locks. The Form Request may duplicate it as a *courtesy* pre-check for better UX, but the transaction is the enforcement point.
- Monetary/quantity fields use `decimal:0,3` (Laravel's decimal rule), never `numeric` alone — `1e10` passes `numeric`.
- Manual journal validation: lines array min 2, each line exactly one of debit/credit > 0, and an `after()` hook asserting the sums balance — mirroring the service-level guard so users see errors as field messages first.

## API Design

| Method | Endpoint | Purpose |
|---|---|---|
| GET | /erp/products?search=&low_stock=1 | Catalog with on-hand from `stock_balances` |
| GET | /erp/products/{id}/movements | Paginated ledger for a product |
| POST | /erp/quotations/{id}/convert | Quotation → sales order |
| POST | /erp/sales-orders/{id}/deliveries | Draft delivery |
| POST | /erp/deliveries/{id}/post | Post: stock out + status |
| POST | /erp/invoices/{id}/post | Post: journal entry + status |
| POST | /erp/grns/{id}/post | Post: stock in + journal entry |
| GET | /erp/accounting/ledger?account_id=&from=&to= | Account ledger with running balance |
| GET | /erp/accounting/trial-balance?from=&to= | Trial balance |

Resource notes: document resources embed a `chain` block (`quotation_id`, `deliveries: [...]`, `invoices: [...]`) so the UI can render the document trail; line resources expose `remaining_qty` computed server-side (`quantity - delivered_qty`) so the delivery form never derives it client-side; ledger endpoints compute the running balance with a window function (`SUM(debit-credit) OVER (ORDER BY entry_date, id)`), not in JavaScript.

## Vue + Inertia Integration

Pages: `Erp/Products/Index.vue`, `Erp/SalesOrders/Show.vue` (document chain hub), `Erp/Deliveries/Create.vue`, `Erp/Accounting/TrialBalance.vue`.

Props for the delivery creation page:

```php
return Inertia::render('Erp/Deliveries/Create', [
    'order' => SalesOrderResource::make($order->load('lines.product', 'customer')),
    'warehouses' => Warehouse::where('company_id', $order->company_id)
        ->get(['id', 'name'])
        ->map(fn ($w) => $w + [
            'stock' => StockBalance::where('warehouse_id', $w->id)
                ->whereIn('product_id', $order->lines->pluck('product_id'))
                ->pluck('quantity_on_hand', 'product_id'),
        ]),
]);
```

```vue
<!-- resources/js/Pages/Erp/Deliveries/Create.vue -->
<script setup>
import { useForm } from '@inertiajs/vue3'
import { computed } from 'vue'

const props = defineProps({ order: Object, warehouses: Array })

const form = useForm({
  warehouse_id: props.warehouses[0]?.id ?? null,
  lines: props.order.data.lines
    .filter(l => l.remaining_qty > 0)
    .map(l => ({ sales_order_line_id: l.id, product: l.product, remaining: l.remaining_qty, quantity: l.remaining_qty })),
})

const warehouseStock = computed(() =>
  props.warehouses.find(w => w.id === form.warehouse_id)?.stock ?? {}
)

function available(line) {
  return warehouseStock.value[line.product.id] ?? 0
}

function submit() {
  form.transform(d => ({
    warehouse_id: d.warehouse_id,
    lines: d.lines.filter(l => l.quantity > 0)
      .map(({ sales_order_line_id, quantity }) => ({ sales_order_line_id, quantity })),
  })).post(route('erp.deliveries.store', props.order.data.id))
}
</script>

<template>
  <form class="max-w-3xl space-y-4" @submit.prevent="submit">
    <select v-model="form.warehouse_id" class="rounded border-gray-300">
      <option v-for="w in warehouses" :key="w.id" :value="w.id">{{ w.name }}</option>
    </select>

    <table class="w-full text-sm">
      <thead><tr class="text-left text-gray-500">
        <th class="py-2">Product</th><th>Remaining</th><th>In stock</th><th class="w-32">Deliver</th>
      </tr></thead>
      <tbody>
        <tr v-for="(line, i) in form.lines" :key="line.sales_order_line_id" class="border-t">
          <td class="py-2">{{ line.product.name }}</td>
          <td>{{ line.remaining }}</td>
          <td :class="{ 'text-red-600': available(line) < line.quantity }">{{ available(line) }}</td>
          <td>
            <input v-model.number="line.quantity" type="number" min="0" :max="line.remaining"
                   step="0.001" class="w-28 rounded border-gray-300" />
            <p v-if="form.errors[`lines.${i}.quantity`]" class="text-xs text-red-600">
              {{ form.errors[`lines.${i}.quantity`] }}
            </p>
          </td>
        </tr>
      </tbody>
    </table>

    <button :disabled="form.processing" class="rounded bg-indigo-600 px-4 py-2 text-white">
      Create delivery
    </button>
  </form>
</template>
```

Note `form.transform` — the UI keeps display fields (product, remaining) on each line but strips them before POST so the request matches the Form Request contract exactly.

## Performance Considerations

- **Volumes**: stock_movements and journal_lines are the two ledgers that grow forever (10^6–10^8 rows). Everything else is document-scale.
- On-hand quantities always come from `stock_balances` (PK lookup), never `SUM(stock_movements)` at request time; the SUM is reserved for the rebuild command and reconciliation checks.
- The per-balance-row `lockForUpdate` in `StockLedger` serializes movements per product+warehouse — hot SKUs contend, but correctness beats throughput here; batch imports should sort by (product, warehouse) to minimize deadlocks.
- Account ledger pages must be keyset-paginated (`entry_date, id > cursor`), not `OFFSET` — offset 500k on journal_lines is a table-scan tax.
- Trial balance over large ranges: pre-compute monthly per-account aggregates into an `account_period_totals` rollup during period close; trial balance then reads closed months from the rollup + open month live.
- Eager load document chains (`with('lines.product', 'deliveries.lines', 'invoices')`) — the order Show page is the classic N+1 minefield.
- Document numbering (`DocumentNumberer`) uses a per-company counters row with `lockForUpdate`, not `MAX(number)+1` — the latter both races and table-scans.

## Security Considerations

- **Cross-company scoping on every FK** (warehouse, customer, product, account ids in requests) — the ERP is where tenant bleed does the most damage. A global `BelongsToCompany` scope + scoped `exists` rules, tested explicitly.
- Posted documents and journals are immutable; corrections are reversals. ORM guards plus permission-gated `void`/`reverse` endpoints that create counter-entries, never `DELETE`.
- Price manipulation: unit prices on order/invoice lines are server-resolved from the price list or the parent document — client-sent prices are accepted only from roles holding `erp.override-price`, and overrides are logged.
- Period close is a hard financial control: closing requires `Controller` role, and *nothing* (including admin tooling) may post into a closed period.
- Stock adjustments are the fraud vector in inventory: require reason codes, a second-person approval above a value threshold (Module 5 approvals), and alert on adjustment volume anomalies.

## Testing Strategy

```php
it('maintains stock balance equal to the movement ledger sum', function () {
    $ctx = seedProductInWarehouse();

    moveStock($ctx, '+10', cost: '100');
    moveStock($ctx, '-3');
    moveStock($ctx, '+5', cost: '120');

    $balance = StockBalance::where($ctx->keys())->first();
    expect($balance->quantity_on_hand)->toBe('12.000')
        ->and(StockMovement::where($ctx->keys())->sum('quantity'))->toBe('12.000');
});

it('rejects a delivery exceeding remaining ordered quantity', function () {
    $order = SalesOrder::factory()->confirmed()->withLine(quantity: 10, delivered: 8)->create();
    $delivery = DeliveryNote::factory()->draft()->forOrderLine($order->lines->first(), quantity: 3)->create();

    expect(fn () => app(PostDelivery::class)->execute($delivery, actor()))
        ->toThrow(ValidationException::class);
});

it('posts a balanced journal entry when an invoice is posted', function () {
    $invoice = Invoice::factory()->draft()->create([
        'subtotal' => 1000, 'tax_total' => 180, 'grand_total' => 1180,
    ]);

    app(PostInvoice::class)->execute($invoice, actor());

    $entry = $invoice->fresh()->journalEntry;
    expect($entry->lines()->sum('debit'))->toBe('1180.00')
        ->and($entry->lines()->sum('credit'))->toBe('1180.00')
        ->and($entry->status)->toBe(JournalStatus::Posted);
});

it('refuses to post into a closed period', function () {
    $invoice = Invoice::factory()->draft()->create(['invoice_date' => '2026-05-15']);
    AccountingPeriod::factory()->closed()->create([
        'company_id' => $invoice->company_id,
        'starts_on' => '2026-05-01', 'ends_on' => '2026-05-31',
    ]);

    expect(fn () => app(PostInvoice::class)->execute($invoice, actor()))
        ->toThrow(PeriodClosedException::class);
});

it('recomputes weighted average cost on inbound movements', function () {
    $ctx = seedProductInWarehouse();

    moveStock($ctx, '+10', cost: '100');   // avg 100
    moveStock($ctx, '+10', cost: '200');   // avg 150

    expect(StockBalance::where($ctx->keys())->value('avg_cost'))->toBe('150.0000');
});
```

Add a nightly reconciliation command (`erp:verify-ledgers`) run in CI against seeded data: balances vs movement sums, journal debit/credit equality, and `delivered_qty` vs posted delivery-line sums.

## Common Pitfalls

1. **A mutable `stock` column on products.** Two concurrent deliveries decrement it into nonsense, and no one can explain historical stock. The append-only ledger + cached balance under a row lock is non-negotiable.
2. **Posting a document and its journal entry in separate transactions** — a crash between them leaves invoices with no accounting trace (or vice versa). One transaction, or an outbox pattern if the ledger is a separate service.
3. **Deleting or editing posted documents** to "fix" mistakes — breaks the audit trail and disagrees with printed/emailed copies. Reverse and re-issue.
4. **Floating-point money and quantities** — use decimals in the DB and bcmath (or integer minor units) in PHP everywhere totals are computed; a 0.005 rounding drift between line totals and the journal entry will fail the balance check intermittently.
5. **Computing document totals in JavaScript and trusting them** — the server recomputes every total from lines; the client's numbers are display-only.
6. **`MAX(number) + 1` document numbering** — duplicate invoice numbers under concurrency; tax authorities do not find this amusing. Counter table with a row lock.
7. **Ignoring partial flows** — real orders deliver and invoice in fragments. Model `delivered_qty`/`invoiced_qty`/`received_qty`/`billed_qty` on lines from the start; bolting partials onto a boolean `is_delivered` design is a rewrite.
8. **Reporting straight off the ledgers forever** — trial balance over 3 years of journal_lines at request time. Roll up closed periods.

## Exercises

1. **Stock transfers**: implement warehouse-to-warehouse transfer documents that post paired `transfer_out`/`transfer_in` movements atomically, with an in-transit state and a receiving confirmation step.
2. **Customer payments & allocation**: add `payments` and `payment_allocations` (payment → invoices), post the journal (debit bank, credit receivables per party), auto-flip invoices to `paid` when fully allocated, and build an AR aging report (30/60/90 buckets) as a single query.
3. **Landed costs on GRN**: allow freight/duty amounts on a GRN to be distributed across received lines (by value or quantity), adjusting `unit_cost` before the ledger movement, and prove valuation reflects it.
4. **Ledger rebuild command**: write `erp:rebuild-balances {--company=}` that reconstructs `stock_balances` (quantities and weighted-average costs) purely from `stock_movements` in chunks, and a test proving rebuild equals live values after a randomized movement fuzz.
5. **Credit notes**: implement credit notes against posted invoices (full or partial, optionally restocking via the ledger), with the reversing journal entry and guards against crediting more than invoiced.
