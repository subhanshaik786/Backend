# Phase 10 · Lesson 3 — File Validation, API Validation & Error Handling

> **Phase 10 — Validation** · Estimated time: **4 hours**

## Learning Objectives

- [ ] Validate uploads with the fluent `File` rule object: types, size, dimensions
- [ ] Explain `mimes` vs `mimetypes` and why extension checks alone are worthless
- [ ] Produce and customize the JSON 422 error shape for APIs, including a consistent error envelope
- [ ] Override `failedValidation()` and `failedAuthorization()` deliberately
- [ ] Handle validation exceptions globally without breaking web/Inertia flows
- [ ] Describe Laravel Precognition and wire live server-driven validation into a Vue 3 form

## Why This Topic Exists

Two boundaries get teams into trouble after basic validation is mastered. First, **files**: an upload is attacker-controlled bytes with an attacker-controlled name — trusting the `.pdf` extension or the client's Content-Type is how PHP shells end up in `storage/`. Second, **machine consumers**: SPAs, mobile apps, and integration partners depend on error responses being *stable contracts*; an API that returns HTML redirects for one failure and ad-hoc JSON for another breaks every client. This lesson hardens both: byte-level file validation, a consistent 422 envelope, correct 403 semantics, global exception shaping — and Precognition, which reuses the same server rules for live front-end feedback so the contract never forks.

## Theory

### 1. File validation — the `File` rule object

```php
use Illuminate\Validation\Rule;
use Illuminate\Validation\Rules\File;

public function rules(): array
{
    return [
        // Employee contract upload
        'contract' => ['bail', 'required',
            File::types(['pdf'])
                ->min('10kb')
                ->max('10mb'),
        ],

        // Profile photo with dimension constraints
        'photo' => ['bail', 'nullable',
            File::image()
                ->max('2mb')
                ->dimensions(Rule::dimensions()
                    ->minWidth(200)->minHeight(200)
                    ->maxWidth(4000)->maxHeight(4000)),
        ],

        // Bulk import spreadsheet
        'import' => ['bail', 'required',
            File::types(['xlsx', 'csv'])->max('25mb'),
        ],
    ];
}
```

The fluent object reads better than string rules (`'mimes:pdf|max:10240'` — where `max` is in **kilobytes**, a classic confusion the `'10mb'` syntax avoids) and composes with `->rules([...])` for extras. `File::image()` covers jpg/jpeg/png/bmp/gif/webp; note it excludes `svg` by default — SVG is XML that can carry scripts, so allowing it (`File::image(allowSvg: true)`) demands sanitization before serving.

### 2. `mimes` vs `mimetypes` vs extensions — what is actually checked

Three different things can be checked, with very different trust levels:

| Check | Source of truth | Spoofable by attacker? |
|---|---|---|
| Filename extension (`extensions:` rule) | The client-chosen filename | Trivially — rename `shell.php` to `report.pdf` |
| `mimes:pdf` | **File contents** — Laravel guesses the MIME from magic bytes, then maps to extensions | Requires crafting content that passes sniffing |
| `mimetypes:application/pdf` | Same content sniffing, matched against raw MIME strings | Same — but you name MIME types, not extensions |

Key insight: despite the name, **`mimes:` inspects content, not the filename**. `mimes:pdf` means "the sniffed MIME type must be one that maps to the pdf extension." `mimetypes:` is the same detection matched literally (`mimetypes:video/mp4,application/pdf`) — useful when extension mapping is ambiguous (CSV famously sniffs as `text/plain`, so `mimetypes:text/plain,text/csv` is often needed).

Why extension checks are not enough:

```
Attacker workflow with extension-only checks:
  cp shell.php report.pdf         ← extension says "pdf"
  upload → passes 'extensions:pdf'
  find a path that executes or serves it raw → RCE / stored XSS

Content sniffing ('mimes:pdf') rejects it: the bytes don't start
with %PDF-, the guessed MIME is text/x-php or application/x-httpd-php.
```

Defense in depth for uploads: validate content type (`mimes`/`mimetypes`) **and** size **and** (for images) dimensions; store with a server-generated name (`$file->store()` already randomizes) on non-public, non-executing storage; never trust `getClientOriginalName()`/`getClientMimeType()` for anything security-relevant; and for high-risk intake (HR document inboxes) add malware scanning and serve via signed URLs with forced `Content-Disposition: attachment`.

```php
public function store(StoreContractRequest $request)
{
    $path = $request->file('contract')->store(
        "tenants/{$request->user()->tenant_id}/contracts", 'private'
    );

    ContractDocument::create([
        'employee_id'   => $request->integer('employee_id'),
        'path'          => $path,                                        // random name
        'original_name' => Str::limit($request->file('contract')->getClientOriginalName(), 120),
        'size_bytes'    => $request->file('contract')->getSize(),
        'mime'          => $request->file('contract')->getMimeType(),    // sniffed
    ]);
}
```

### 3. API validation — the 422 contract

For requests that expect JSON (`Accept: application/json` or XHR), a failed validation renders:

```json
{
    "message": "The email field is required. (and 1 more error)",
    "errors": {
        "email": ["The email field is required."],
        "lines.2.qty": ["Line 3: quantity must be at least 1."]
    }
}
```

Rules of the shape: HTTP status **422 Unprocessable Entity**; `errors` maps each failed field (dotted keys for nested) to an **array** of messages; `message` is a human summary. SPAs and mobile clients bind errors to inputs from this map — which is why it must never vary per endpoint.

**Customizing per-request** — override `failedValidation()` when a legacy client or partner contract demands a different envelope:

```php
use Illuminate\Contracts\Validation\Validator;
use Illuminate\Http\Exceptions\HttpResponseException;

class StoreWebhookEndpointRequest extends FormRequest
{
    protected function failedValidation(Validator $validator): void
    {
        throw new HttpResponseException(response()->json([
            'status'  => 'error',
            'code'    => 'VALIDATION_FAILED',
            'details' => collect($validator->errors()->toArray())
                ->map(fn ($messages, $field) => [
                    'field'    => $field,
                    'messages' => $messages,
                ])->values(),
        ], 422));
    }
}
```

Use this sparingly — one bespoke shape per partner contract, never per developer mood. For your own API, prefer shaping **globally** (next section) so every endpoint agrees.

**A consistent error envelope** — enterprise APIs benefit from one envelope for *all* error classes, not just validation:

```json
{
    "error": {
        "code": "VALIDATION_FAILED",     // machine-readable, stable
        "message": "The given data was invalid.",
        "fields": { "email": ["The email field is required."] },
        "trace_id": "0af7651916cd43dd8448eb211c80319c"
    }
}
```

`code` lets clients branch without parsing prose; `trace_id` ties the response to your logs/APM. Document it once (OpenAPI) and enforce it in exception handling.

### 4. Form Request authorization failures — the 403 path

`authorize()` returning `false` throws `AuthorizationException` → **403 Forbidden**. Keep the semantic split crisp: *may you attempt this* (403) vs *is the input valid* (422). Clients rely on it — a 403 sends users to "request access," a 422 highlights form fields.

```php
protected function failedAuthorization(): void
{
    // Default message is generic; customize when a precise reason is safe to share
    throw new AuthorizationException(
        'Only HR administrators can modify compensation records.'
    );
}
```

Two production notes: (1) when authorization depends on the *record* (`$this->route('employee')`), a cross-tenant probe should usually see **404** (model not found via scoped route binding), not 403 — a 403 confirms the record exists; (2) never leak the *reason* structure of permissions to unauthenticated callers — 401 (unauthenticated) and 403 (unauthorized) must also stay distinct.

### 5. Global exception handling for validation

Laravel 12 configures exception rendering in `bootstrap/app.php`. Shape API errors once, without disturbing web/Inertia redirect behavior:

```php
// bootstrap/app.php
use Illuminate\Foundation\Configuration\Exceptions;
use Illuminate\Validation\ValidationException;
use Illuminate\Auth\AuthenticationException;
use Illuminate\Auth\Access\AuthorizationException;

->withExceptions(function (Exceptions $exceptions) {
    $exceptions->render(function (ValidationException $e, $request) {
        if ($request->is('api/*') || $request->expectsJson()) {
            return response()->json([
                'error' => [
                    'code'     => 'VALIDATION_FAILED',
                    'message'  => $e->getMessage(),
                    'fields'   => $e->errors(),
                    'trace_id' => request()->header('X-Request-Id'),
                ],
            ], $e->status);   // 422 unless customized
        }
        // return null → default handling (redirect back with errors) for web/Inertia
    });

    $exceptions->render(function (AuthorizationException $e, $request) {
        if ($request->is('api/*')) {
            return response()->json([
                'error' => ['code' => 'FORBIDDEN', 'message' => $e->getMessage()],
            ], 403);
        }
    });

    $exceptions->dontReport(ValidationException::class);   // default, but be explicit
})
```

Critical detail: **return `null` for non-API requests** so Inertia's redirect-back-with-errors flow keeps working — globally forcing JSON on every `ValidationException` breaks every `useForm` in the app. `ValidationException` is also in the default "don't report" list: 422s are user behavior, not incidents; keep them out of Sentry noise (but do *count* them in metrics — a spike on one endpoint is a UX or abuse signal).

### 6. Precognition — live server-side validation for Vue

Precognition runs your *real* Form Request rules against a partial payload without executing the controller — the front end gets authoritative per-field feedback as the user types, with zero duplicated rule definitions.

```php
// routes/web.php
use App\Http\Requests\StoreLeaveRequestRequest;

Route::post('/leave-requests', [LeaveRequestController::class, 'store'])
    ->middleware([HandlePrecognitiveRequests::class]);   // opt the route in
```

```vue
<script setup>
import { useForm } from 'laravel-precognition-vue-inertia'

const form = useForm('post', route('leave-requests.store'), {
    employee_id: null,
    type: 'annual',
    starts_at: '',
    ends_at: '',
    reason: '',
})

// Validate a single field on blur — sends a Precognition request
// with only the touched fields; server runs ONLY those rules.
</script>

<template>
    <input v-model="form.starts_at" type="date"
           @change="form.validate('starts_at')" />
    <p v-if="form.invalid('starts_at')" class="text-red-600 text-sm">
        {{ form.errors.starts_at }}
    </p>

    <input v-model="form.ends_at" type="date"
           @change="form.validate('ends_at')" />
    <p v-if="form.invalid('ends_at')">{{ form.errors.ends_at }}</p>

    <button :disabled="form.processing || form.hasErrors">Submit</button>
</template>
```

Mechanics worth knowing: the request carries a `Precognition: true` header; the server runs `authorize()` + the rules for the named fields (`Precognition-Validate-Only` header), then returns 204 (valid) or 422 (field errors) *without* running the controller. Uploads and expensive rules can be excluded from precognitive runs via `$this->isPrecognitive()` in the request class. Debounce is built into the client (configurable). The final submit still runs full validation — Precognition is UX, the real request remains the gate.

```php
public function rules(): array
{
    return [
        'ends_at' => ['bail', 'required', 'date', 'after_or_equal:starts_at',
            // Skip the DB-hitting overlap check while typing; enforce on submit
            ...($this->isPrecognitive() ? [] : [new NoOverlappingLeave($this->employeeId())]),
        ],
    ];
}
```

## Real-World Use Cases

- **HRMS document vault** — contracts, IDs, certificates: `File::types(['pdf'])` + size caps, private disk, randomized names, signed download URLs with `attachment` disposition; content sniffing blocks the renamed-executable class of attack.
- **ERP supplier API** — partners integrate against a documented error envelope; `failedValidation()` stays default while the global handler adds `code` + `trace_id`; partner support tickets quote `trace_id` and land on the exact log line.
- **CRM CSV import** — `mimetypes:text/plain,text/csv` (because CSV sniffs as text/plain), 25 MB cap, then queued row-level validation reporting per-row errors as a downloadable report rather than a 10,000-key 422.
- **Employee photo upload** — dimension rules stop 1×1 tracking pixels and 12,000px originals; server re-encodes to strip EXIF (GPS!) before serving.
- **Leave request form (SaaS HRMS)** — Precognition validates dates on blur using the same Form Request as submit; the overlap DB rule runs only on the real POST.

## Best Practices

| Practice | Why |
|---|---|
| Validate file **content** (`mimes`/`mimetypes`/`File::types`), never extension alone | Extensions are attacker-chosen strings |
| Cap size on every upload; `bail` before file rules | Prevents abuse; skips sniffing absent/oversized files |
| Store uploads on private, non-executing disks with generated names | Even a hostile file becomes inert bytes |
| Treat the 422 shape as a versioned API contract | Clients bind UI to it; changes are breaking changes |
| Shape errors globally (bootstrap/app.php), not per-request | One envelope; `failedValidation()` only for partner contracts |
| Return `null` from render closures for non-API requests | Preserves Inertia/web redirect-with-errors behavior |
| Keep 401 / 403 / 404 / 422 semantics distinct | Clients (and pentesters) read status codes as meaning |
| Exclude expensive/DB rules from precognitive runs | Live typing must not hammer the database |
| Count 422s per endpoint in metrics, don't report them as errors | Spikes reveal UX problems and abuse probing |

## Common Mistakes

**Trusting the extension or client MIME**

```php
// ❌ extension and client-declared type are both attacker-controlled
'document' => ['required', 'extensions:pdf'],
$mime = $request->file('document')->getClientMimeType();

// ✅ sniffed content + size bounds
'document' => ['bail', 'required', File::types(['pdf'])->max('10mb')],
$mime = $request->file('document')->getMimeType();   // server-side sniff
```

**`max:` confusion on string file rules**

```php
// ❌ max here is KILOBYTES — this allows ~10 MB, not 10 KB... and devs guess wrong both ways
'photo' => 'image|max:10240',

// ✅ unambiguous fluent sizes
'photo' => [File::image()->max('10mb')],
```

**Storing with the original filename in a public disk**

```php
// ❌ path traversal / overwrite / executable-name risks, publicly fetchable
$request->file('contract')->storeAs('contracts', $file->getClientOriginalName(), 'public');

// ✅ random name, private disk; original name only as display metadata
$path = $request->file('contract')->store('contracts', 'private');
```

**Forcing JSON validation responses globally**

```php
// ❌ every Inertia form in the app now breaks (expects redirect, gets JSON)
$exceptions->render(fn (ValidationException $e, $request) =>
    response()->json(['errors' => $e->errors()], 422));

// ✅ scope to API traffic; fall through otherwise
$exceptions->render(function (ValidationException $e, $request) {
    if ($request->is('api/*') || $request->expectsJson()) {
        return response()->json([...], $e->status);
    }
    return null;
});
```

**Using 200 + error body, or 400 for validation**

```php
// ❌ clients must parse prose to detect failure; retries/monitoring semantics break
return response()->json(['success' => false, 'error' => 'invalid'], 200);

// ✅ 422 with the standard field map — let the framework throw
$request->validate([...]);
```

**Running DB-heavy rules on every precognitive keystroke**

```php
// ❌ overlap query fires on each blur/keypress across the company
'ends_at' => [new NoOverlappingLeave($id)],

// ✅ live checks stay cheap; expensive truth on submit
'ends_at' => [...($this->isPrecognitive() ? [] : [new NoOverlappingLeave($id)])],
```

## Performance Considerations

- **File rules are cheap; what surrounds them isn't.** MIME sniffing reads a few KB of magic bytes (~µs), but `dimensions` decodes image headers and PHP must first buffer the whole upload — enforce web-server caps (`client_max_body_size`, `upload_max_filesize`, `post_max_size`) aligned with your `max()` rules so 2 GB uploads die at nginx, not in PHP.
- **`bail` on file fields** prevents sniffing/dimension work when `required`/`types` already failed.
- **Big-array 422s are heavy**: validating a 10k-row import inline produces megabyte error payloads and seconds of rule evaluation. Accept the file with light validation (type/size), 202-accept, and validate rows in a queued job emitting a per-row error report.
- **Precognition multiplies request volume** — each validated field is an HTTP round-trip. The client debounces (default ~1.5 s); additionally rate-limit precognitive routes and keep their rule subsets index-backed and query-free where possible.
- **Exception rendering runs on every failure** — keep render closures allocation-light; don't resolve heavy services inside them.
- **Error-shape assembly**: transforming `$e->errors()` per response is trivial; what costs is logging full payloads on 422 (don't — log field names and counts, not values).

## Security Considerations

- **Uploads are the sharpest input**: enforce content sniffing + size + (images) dimensions; store outside the webroot on non-executing disks; randomize names; serve through controllers/signed URLs with `Content-Disposition: attachment` and an accurate, allow-listed `Content-Type`.
- **SVG and Office files deserve special fear**: SVG executes script when inlined (sanitize or rasterize); macro-bearing Office documents entering an HR inbox warrant AV scanning (ClamAV/ICAP) before humans open them.
- **Strip metadata from images** — employee photo EXIF can contain GPS coordinates of homes. Re-encode on ingest.
- **Error responses are reconnaissance**: keep 404-for-cross-tenant (scoped bindings), generic 403 messages, and identical unique-violation phrasing to avoid account/record enumeration; never echo submitted values back inside error messages.
- **`trace_id`, not stack traces**: production error envelopes carry correlation ids only. `APP_DEBUG=true` in production leaks env vars and code paths — treat it as an incident.
- **Precognition honors `authorize()`** — but confirm your precognitive routes still sit behind auth/tenant middleware; a validation oracle that skips authorization leaks schema and business rules to anonymous callers.
- **Log 422 *patterns*, not payloads**: field values in logs put PII (salaries, national IDs) in your logging pipeline; count failures per field/endpoint instead and alert on anomalies (abuse probing looks like systematic 422s).

## Hands-On Exercises

1. **Spoof lab.** Create a text file containing `<?php phpinfo();` renamed to `report.pdf`. Write tests proving it passes an `extensions:pdf` rule but fails `File::types(['pdf'])`. Document (in the test names) which check inspected what.
2. **Contract vault request.** Build `StoreContractRequest`: PDF only, 10 KB–10 MB, `bail`, employee-scoped `exists`; store on a `private` disk with a random name; add a signed-URL download route forcing attachment disposition. Feature-test upload, oversize rejection, spoofed-type rejection, and cross-tenant download denial.
3. **Envelope refactor.** Take an API with three endpoints returning three different error shapes. Centralize via `bootstrap/app.php` render closures into one envelope (`code`, `message`, `fields`, `trace_id`) for 422/403/404/500 — while proving (test) that the Inertia web form still receives redirect-with-errors.
4. **Custom partner shape.** A partner contract requires `{"status":"error","details":[{"field","messages"}]}`. Implement it via `failedValidation()` on exactly one Form Request; assert other endpoints keep the standard envelope.
5. **Precognition end-to-end.** Wire `laravel-precognition-vue-inertia` into the leave-request form: per-field validation on blur, overlap rule excluded from precognitive runs (`isPrecognitive()`), debounce verified in the network tab, and a rate limiter on the route. Bonus: show a "checking…" state via `form.validating`.

## Mini Project

**"Employee Document Center"** — uploads, API, and error contract in one module.

Requirements checklist:

- [ ] Upload endpoint: contract (pdf), certification (pdf/jpg/png), photo (image, 200–4000px square-ish) — each with its own `File` rule set and `bail`
- [ ] All files on a `private` disk under `tenants/{tenant}/employees/{employee}/...` with generated names; original name, size, sniffed MIME stored as metadata
- [ ] Download via signed URLs (15-min expiry), controller re-checks policy, forces `attachment`
- [ ] JSON API (`/api/v1/...`) returns the unified error envelope for 422/403/404 via global render closures; OpenAPI snippet documenting the envelope committed alongside
- [ ] Web/Inertia upload form uses Precognition for metadata fields (title, category, expiry date); file rules run only on real submit
- [ ] Tests: spoofed MIME rejected, oversize rejected at rule level, cross-tenant access 404s, envelope shape snapshot test, precognitive request returns 204/422 without creating records

## Enterprise Project Example

Invoice-attachment intake in a multi-tenant ERP — files arrive from the web app and from a partner API, one validation core serves both.

```php
// invoice_attachments: id, tenant_id, invoice_id, path, original_name,
//                      mime, size_bytes, scanned_at, scan_status

class StoreInvoiceAttachmentRequest extends FormRequest
{
    public function authorize(): bool
    {
        $invoice = $this->route('invoice');   // scoped binding → cross-tenant = 404
        return $this->user()->can('update', $invoice);
    }

    public function rules(): array
    {
        return [
            'attachment' => ['bail', 'required',
                File::types(['pdf', 'png', 'jpg'])
                    ->min('1kb')
                    ->max('15mb'),
            ],
            'kind' => ['required', Rule::in(['po', 'grn', 'delivery_note', 'other'])],
            'note' => ['nullable', 'string', 'max:255'],
        ];
    }
}

class InvoiceAttachmentController extends Controller
{
    public function store(StoreInvoiceAttachmentRequest $request, Invoice $invoice)
    {
        $file = $request->file('attachment');

        $attachment = $invoice->attachments()->create([
            'tenant_id'     => $invoice->tenant_id,
            'path'          => $file->store("tenants/{$invoice->tenant_id}/invoices/{$invoice->id}", 'private'),
            'original_name' => Str::limit($file->getClientOriginalName(), 120),
            'mime'          => $file->getMimeType(),
            'size_bytes'    => $file->getSize(),
            'scan_status'   => 'pending',
        ]);

        ScanAttachment::dispatch($attachment);   // AV scan before it's downloadable

        return $request->expectsJson()
            ? new InvoiceAttachmentResource($attachment)          // 201 via resource
            : back()->with('success', 'Attachment uploaded.');
    }
}
```

The partner API and the Inertia UI hit the same Form Request; the global exception layer gives the partner `{"error":{"code":"VALIDATION_FAILED",...}}` while the web form gets its redirect. Downloads stay blocked until `scan_status = 'clean'`, enforced in the download policy — validation, storage, and serving each apply their own layer of distrust.

## Interview Questions

1. **Why is checking a file's extension insufficient, and what does `mimes:` actually check?** The extension is part of the client-supplied filename — pure attacker input. `mimes:`/`mimetypes:` sniff the file's magic bytes server-side and compare the detected type; `mimes:` maps it to extensions, `mimetypes:` matches raw MIME strings.
2. **`mimes` vs `mimetypes` — when do you need the latter?** When extension↔MIME mapping is ambiguous or you must name exact types: CSVs sniff as `text/plain`, so `mimetypes:text/plain,text/csv`; or restricting video containers by exact MIME. Both read content; they differ in how you express the allow-list.
3. **Describe Laravel's default 422 JSON shape and why you shouldn't casually change it.** `{"message": "...", "errors": {"field": ["msg", ...]}}` with dotted keys for nested fields. Clients bind field errors to inputs against this contract; changing it is a breaking API change — customize globally and version it, or not at all.
4. **When would you override `failedValidation()`?** Only to honor an external contract (partner spec, legacy mobile client) on specific endpoints. App-wide shaping belongs in exception rendering so every endpoint — including ones you forgot — agrees.
5. **403 vs 422 vs 404 in Form Request terms?** `authorize()` false → 403 (may not attempt). Rules fail → 422 (input invalid). Scoped route binding missing/cross-tenant → 404 (don't confirm existence). Mixing them either confuses clients or leaks information.
6. **How do you add a consistent API error envelope without breaking Inertia forms?** Render closures in `bootstrap/app.php` that return JSON only when `$request->is('api/*') || $request->expectsJson()`, and `null` otherwise so web requests keep redirect-with-errors semantics.
7. **What is Precognition and what problem does it solve?** Middleware-driven "run validation without the controller": the Vue client sends partial payloads with `Precognition` headers; the server executes the real Form Request rules for just those fields and returns 204/422. It gives live, authoritative field feedback with zero rule duplication between Vue and PHP.
8. **How do you keep expensive rules out of Precognition's hot path?** Branch on `$this->isPrecognitive()` in `rules()` (spread-in the costly rules only for real submissions), rate-limit the route, and rely on client debouncing — the full rule set still guards the actual POST.

## Laravel Documentation References

- https://laravel.com/docs/12.x/validation#validating-files
- https://laravel.com/docs/12.x/validation#rule-mimes
- https://laravel.com/docs/12.x/validation#rule-mimetypes
- https://laravel.com/docs/12.x/validation#rule-dimensions
- https://laravel.com/docs/12.x/filesystem#file-uploads
- https://laravel.com/docs/12.x/validation#form-request-validation
- https://laravel.com/docs/12.x/errors#rendering-exceptions
- https://laravel.com/docs/12.x/precognition
- https://laravel.com/docs/12.x/urls#signed-urls

## Additional Resources

- OWASP File Upload Cheat Sheet — the checklist behind §2's defense-in-depth
- OWASP REST Security Cheat Sheet — status-code and error-handling guidance for the envelope design
- RFC 9457 (Problem Details for HTTP APIs) — a standardized alternative envelope worth evaluating
- Package: `laravel-precognition-vue-inertia` (npm) — the client used in this lesson
- Package: `spatie/laravel-medialibrary` — production-grade file handling (conversions, disks, responsive images)
- Tool: ClamAV + `sunspikes/clamav-validator` — malware scanning integration for document intake
- Article: Inertia.js docs on server-driven validation and error bags — how the pieces fit in an SPA
