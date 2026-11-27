# Phase 11 · Lesson 2 — Uploads, Downloads & Image Processing

> **Phase 11 — File Storage** · Estimated time: **5 hours**

## Learning Objectives

- [ ] Handle uploads securely: validate first, store with hashed names, never trust the client
- [ ] Organize files per tenant and module with a consistent key convention
- [ ] Serve downloads correctly: `download()`, `streamDownload()`, large-file streaming, range requests
- [ ] Process images with Intervention Image v3: resize, crop, thumbnails, optimization
- [ ] Move heavy image work into queued jobs
- [ ] Design a polymorphic `attachments` table that serves every module (HR, invoicing, CRM)
- [ ] Implement an HRMS document-management pattern (contracts, payslips, ID proofs)

## Why This Topic Exists

File upload is the single most attacker-friendly feature in a typical business app: the user hands your server an arbitrary byte blob with an arbitrary name and an arbitrary claimed type. Handled naively, that becomes remote code execution (a `.php` file in a public directory), stored XSS (an SVG with embedded script), path traversal (`../../.env` as a filename), or a disk-full outage (no size limits).

At the same time, enterprises live on documents — every employee has contracts, ID proofs, and payslips; every invoice has a PDF; every CRM deal has proposals. Without a unified attachment design, each module invents its own table (`employee_documents`, `invoice_files`, `deal_attachments`) with slightly different columns and slightly different bugs. This lesson establishes one secure pipeline and one polymorphic schema that every module reuses.

## Theory

### 1. Secure Upload Handling — Validate, Then Store

The order matters: **authorize → validate → store → record**. Nothing touches a disk until validation passes.

```php
// app/Http/Requests/StoreEmployeeDocumentRequest.php
final class StoreEmployeeDocumentRequest extends FormRequest
{
    public function authorize(): bool
    {
        return $this->user()->can('manageDocuments', $this->route('employee'));
    }

    public function rules(): array
    {
        return [
            'category' => ['required', Rule::enum(DocumentCategory::class)],
            'document' => [
                'required',
                File::types(['pdf', 'jpg', 'jpeg', 'png'])   // extension AND detected MIME must agree
                    ->min('10kb')                            // rejects zero-byte junk
                    ->max('10mb'),
            ],
        ];
    }
}
```

Key facts about validation:

- `File::types()` checks the **real MIME type** (detected from file contents via finfo) and the extension together. A `shell.php` renamed to `shell.pdf` fails because its detected MIME is not `application/pdf`.
- `mimes:pdf,jpg` = detected-content check; `extensions:` (Laravel 12) additionally pins the client extension. Use both for high-risk contexts.
- Always set `max:` — PHP's `upload_max_filesize`/`post_max_size` and your web server's `client_max_body_size` (nginx) must all be aligned, or users get opaque 413 errors before Laravel even runs.

Storing — `store` vs `storeAs`:

```php
// store(): Laravel generates a hashed, collision-free name — the DEFAULT choice
$path = $request->file('document')->store("documents/{$tenant->ulid}/employees/{$employee->id}", 'hr-documents');
// documents/01J.../employees/118/kX9fT2...Wq.pdf

// storeAs(): you control the name — only when the name is SYSTEM-generated, never user input
$path = $request->file('document')->storeAs(
    "payslips/{$tenant->ulid}/2026-07",
    "{$employee->id}.pdf",
    'hr-documents'
);
```

Why hashed names are the default:

1. **No trust in client filenames** — `../../evil.php`, `CON`, `résumé (final) (2).pdf`, 300-char names, null bytes: all neutralized.
2. **No collisions** — two "contract.pdf" uploads never overwrite each other.
3. **No enumeration** — `/payslips/117.pdf`, `/payslips/118.pdf` invites ID-walking; `kX9fT2...` does not.

Keep the human-readable original name in the **database**, not the key:

```php
$attachment = $employee->attachments()->create([
    'disk'          => 'hr-documents',
    'path'          => $path,
    'original_name' => $request->file('document')->getClientOriginalName(), // display only
    'mime_type'     => $request->file('document')->getMimeType(),
    'size_bytes'    => $request->file('document')->getSize(),
    'category'      => $request->enum('category', DocumentCategory::class),
    'uploaded_by'   => $request->user()->id,
]);
```

`getClientOriginalName()` is for display and download filenames only — escape it on output and sanitize it in `Content-Disposition` (Laravel's `download()` does this for you).

### 2. Organizing Files Per Tenant and Module

A flat bucket becomes unmanageable at ~10k files. Adopt one convention and enforce it in a single service:

```
documents/{tenant_ulid}/{module}/{owner_id}/{uuid}.{ext}

documents/01J8Y.../employees/118/0197d2ab-....pdf     ← contract
documents/01J8Y.../invoices/9021/0197d2ac-....pdf     ← supplier invoice
payslips/01J8Y.../2026-07/118.pdf                     ← generated, deterministic name
```

Why prefix by tenant first:

- **Lifecycle & offboarding** — deleting a churned tenant is "delete prefix `documents/{ulid}/`", one lifecycle rule or batch operation.
- **Per-tenant metrics** — storage billing per tenant = sum object sizes under one prefix.
- **Blast radius** — an IAM policy or presign bug scoped to a prefix leaks one tenant, not all.
- **Auditability** — a compliance export for tenant X is a prefix copy.

Enforce it centrally:

```php
final class DocumentPath
{
    public static function for(Tenant $tenant, string $module, Model $owner, string $extension): string
    {
        return sprintf(
            'documents/%s/%s/%d/%s.%s',
            $tenant->ulid,
            $module,                      // 'employees', 'invoices', 'leave-requests'
            $owner->getKey(),
            (string) Str::uuid(),
            strtolower($extension)
        );
    }
}
```

No controller ever concatenates a storage path by hand. One class, one convention, greppable.

### 3. Downloads

```php
// Simple: whole file lives on a disk, small/medium size
public function download(Attachment $attachment)
{
    $this->authorize('view', $attachment);

    return Storage::disk($attachment->disk)->download(
        $attachment->path,
        $attachment->original_name          // user sees "Employment Contract.pdf", not the UUID
    );
}

// Generated on the fly: no file exists yet — streamDownload
public function exportHeadcount(Department $department)
{
    return response()->streamDownload(function () use ($department) {
        $out = fopen('php://output', 'w');
        fputcsv($out, ['Employee', 'Designation', 'Joined']);
        $department->employees()->orderBy('joined_at')
            ->chunk(500, function ($employees) use ($out) {
                foreach ($employees as $e) {
                    fputcsv($out, [$e->full_name, $e->designation, $e->joined_at->toDateString()]);
                }
            });
        fclose($out);
    }, "headcount-{$department->code}.csv", ['Content-Type' => 'text/csv']);
}
```

Large-file rules:

- `Storage::download()` streams internally — it does not load the file into memory. The risk is **worker occupancy**, not RAM: for big private S3 files prefer a redirect to a `temporaryUrl` so S3 serves the bytes.
- `streamDownload` + `chunk()`/`cursor()` keeps both DB and PHP memory flat for million-row exports. Combine with a queued export + notification for anything slower than a few seconds.

**Range requests (overview).** Video players and resumable download managers send `Range: bytes=1000000-` headers. S3 and CDNs handle ranges natively — another reason to presign large media instead of proxying. If you must serve ranges from PHP, respond `206 Partial Content` with `Accept-Ranges`/`Content-Range` headers and `fseek` the stream; in practice, reach for the web server (nginx `X-Accel-Redirect`) or S3 rather than hand-rolling it.

### 4. Image Processing — Intervention Image v3

```bash
composer require intervention/image
```

v3 API (differs sharply from v2 — no more static `Image::make`):

```php
use Intervention\Image\ImageManager;
use Intervention\Image\Drivers\Gd\Driver;          // or Imagick\Driver — Imagick preferred in prod

$manager = new ImageManager(new Driver());

$image = $manager->read($request->file('photo')->getRealPath());

// Employee avatar pipeline
$avatar = $image
    ->cover(400, 400)                  // smart crop to exact square (replaces v2 fit())
    ->toWebp(quality: 82);             // modern format, ~30% smaller than JPEG

Storage::disk('public')->put("avatars/{$employee->id}.webp", (string) $avatar);

// Thumbnail set for a document gallery
foreach ([64 => 'xs', 256 => 'md', 1024 => 'lg'] as $size => $label) {
    $variant = $manager->read($original)
        ->scaleDown(width: $size)      // never upscales, preserves aspect ratio
        ->toWebp(quality: 80);
    Storage::disk('public')->put("gallery/{$photo->uuid}/{$label}.webp", (string) $variant);
}
```

Operation cheat sheet (v3 names):

| Goal | Method |
|---|---|
| Fit inside a box, keep ratio, never upscale | `scaleDown(w, h)` |
| Exact dimensions, crop overflow (avatars) | `cover(w, h)` |
| Exact dimensions, may distort | `resize(w, h)` |
| Crop a region | `crop(w, h, x, y)` |
| Strip EXIF (privacy: GPS in photos!) | re-encode via `toJpeg()`/`toWebp()` |
| Watermark | `place($logo, 'bottom-right', 10, 10)` |

**Queue the heavy work.** Decoding a 24 MP photo takes 1–3 s and tens of MB of RAM — never inside the request:

```php
// Controller: store the ORIGINAL fast, dispatch, respond
$path = $request->file('photo')->store("photos/originals/{$tenant->ulid}", 's3');
$photo = $employee->photos()->create(['path' => $path, 'status' => PhotoStatus::Processing]);
GenerateImageVariants::dispatch($photo);

// Job: read original from disk, write variants, flip status
final class GenerateImageVariants implements ShouldQueue
{
    use Queueable;

    public function __construct(public Photo $photo) {}

    public function handle(ImageManager $manager): void
    {
        $original = Storage::disk('s3')->get($this->photo->path);

        foreach ([64, 256, 1024] as $size) {
            $variant = $manager->read($original)->scaleDown(width: $size)->toWebp(82);
            Storage::disk('s3')->put($this->photo->variantPath($size), (string) $variant);
        }

        $this->photo->update(['status' => PhotoStatus::Ready]);
    }
}
```

The UI shows a "processing" placeholder until `status` flips — the standard pattern in every serious product.

### 5. The Polymorphic Attachments Table

One table serves every module:

```php
Schema::create('attachments', function (Blueprint $table) {
    $table->id();
    $table->foreignId('tenant_id')->constrained()->cascadeOnDelete();
    $table->morphs('attachable');                  // attachable_type + attachable_id, indexed
    $table->string('category', 50)->index();       // 'contract', 'id_proof', 'payslip', 'invoice_pdf'
    $table->string('disk', 50);
    $table->string('path', 500);
    $table->string('original_name', 255);
    $table->string('mime_type', 100);
    $table->unsignedBigInteger('size_bytes');
    $table->string('checksum_sha256', 64)->nullable();
    $table->foreignId('uploaded_by')->constrained('users');
    $table->timestamp('expires_at')->nullable();   // ID proofs / certifications expire
    $table->timestamps();
    $table->softDeletes();                         // retention: soft-delete first, purge later

    $table->index(['tenant_id', 'attachable_type', 'attachable_id']);
});
```

```php
// app/Models/Concerns/HasAttachments.php
trait HasAttachments
{
    public function attachments(): MorphMany
    {
        return $this->morphMany(Attachment::class, 'attachable');
    }

    public function attachmentsOf(string $category): MorphMany
    {
        return $this->attachments()->where('category', $category);
    }
}

// Usage — identical API on every model:
class Employee extends Model    { use HasAttachments; }
class Invoice extends Model     { use HasAttachments; }
class LeaveRequest extends Model{ use HasAttachments; }   // medical certificates

$employee->attachmentsOf('contract')->latest()->first();
$invoice->attachments()->create([...]);
```

Deleting the physical file belongs in one place — a model event or dedicated action, never scattered:

```php
// Attachment model
protected static function booted(): void
{
    static::forceDeleted(function (Attachment $attachment) {
        Storage::disk($attachment->disk)->delete($attachment->path);
    });
}
```

Soft delete keeps the row (and file) for the retention window; a scheduled purge command force-deletes rows past retention, which cascades to the physical delete.

## Real-World Use Cases

| Scenario | Pattern applied |
|---|---|
| HRMS onboarding: offer letter, signed contract, PAN/passport ID proof | `attachments` rows with categories `offer_letter`/`contract`/`id_proof`; `expires_at` on passports drives a "documents expiring in 60 days" HR dashboard |
| Leave request with medical certificate | `LeaveRequest` uses `HasAttachments`; approval screen presigns the certificate inline |
| ERP: supplier invoice PDFs attached to `Invoice` | Original preserved with checksum for audit; thumbnail of page 1 rendered by a queued job for the list view |
| CRM: proposal decks on a Deal | Version history = multiple attachments in category `proposal`, newest first |
| SaaS: tenant logo upload | Image pipeline: validate → `cover(512,512)` → WebP variants → CDN URL cached on the tenant row |

## Best Practices

| Practice | Why |
|---|---|
| Validate with `File::types()->max()` before any `store()` call | Content sniffing beats extension checks; caps abuse |
| Hashed names on disk, original name in DB | Traversal/collision/enumeration eliminated; UX preserved |
| One `DocumentPath` builder class | Convention is enforced, not remembered |
| Polymorphic `attachments` + trait | One schema, one policy, one purge job for the whole product |
| Store `disk`, `size_bytes`, `checksum_sha256` | Migrations, quotas, and integrity audits become queries |
| Queue image variants; original stored synchronously | Fast requests, retryable processing, "processing" UI state |
| Re-encode all images (never store user bytes as-is for display) | Strips EXIF/GPS and neutralizes polyglot payloads |
| Soft-delete attachments, scheduled hard purge | Matches enterprise retention policies; undo is possible |

## Common Mistakes

**Trusting the client filename**

```php
// ❌ Path traversal + overwrite + weird-character bugs
$file->storeAs('documents', $file->getClientOriginalName());

// ✅ System-generated key; original name only in the DB for display
$path = $file->store("documents/{$tenant->ulid}/employees/{$employee->id}", 'hr-documents');
```

**Validating extension only**

```php
// ❌ 'shell.pdf' that is really PHP passes an extension check
'document' => 'required|file',

// ✅ Content-detected MIME + extension + size bounds
'document' => ['required', File::types(['pdf'])->max('10mb')],
```

**Serving user SVG/HTML uploads inline from your domain**

```php
// ❌ SVG executes scripts when rendered inline → stored XSS
return Storage::response($attachment->path);   // Content-Type: image/svg+xml

// ✅ Force download for risky types, or re-rasterize SVGs; add nosniff
return Storage::download($attachment->path, $attachment->original_name);
```

**Processing images inside the request**

```php
// ❌ 3s request, 512 MB spike, timeout under load
$manager->read($file)->cover(400, 400)->toWebp();

// ✅ Store original, dispatch GenerateImageVariants job, show processing state
GenerateImageVariants::dispatch($photo)->afterCommit();
```

**Deleting DB row but orphaning the file (or vice versa)**

```php
// ❌ File remains on S3 forever; storage bill grows
$attachment->delete();

// ✅ Physical delete hooked to forceDeleted; soft delete first for retention
$attachment->delete();          // retention window
$attachment->forceDelete();     // event deletes the object
```

## Performance Considerations

- **Upload path**: the file lands in PHP's tmp dir first; `store()` then streams it to the disk. For very large files (>100 MB) consider direct-to-S3 browser uploads (presigned POST/PUT) so bytes never traverse your app servers.
- **Image decoding is the hot spot**: a 24 MP JPEG decodes to ~72 MB of raw pixels. Use Imagick over GD in production (better memory behavior, more formats), cap upload size, and process in queued jobs on a dedicated queue so payroll jobs are not stuck behind thumbnails.
- **Generate all variants in one job** from one decoded read where possible; re-reading the original per variant multiplies S3 GETs and decode time.
- **Serve variants, never originals, in lists** — a 50-row employee grid loading 5 MB originals is 250 MB of transfer; 64 px WebP thumbnails are ~2 KB each.
- **CSV/report exports**: `chunk()`/`cursor()` + `streamDownload` for interactive sizes; queued export job + notification with presigned link beyond that.
- **Database**: the `['tenant_id','attachable_type','attachable_id']` composite index makes per-record attachment lists O(log n); without it every document panel is a table scan.

## Security Considerations

- **Content-type sniffing defense**: serve user files with `X-Content-Type-Options: nosniff`; force `attachment` disposition for anything not explicitly whitelisted for inline display.
- **SVG is code, not an image** — it can carry scripts. Reject it, sanitize with a dedicated library, or rasterize to PNG on ingest.
- **Re-encode images** on ingest: kills EXIF GPS coordinates (a real privacy leak in employee photos) and destroys polyglot files (valid JPEG + valid ZIP/PHP).
- **Authorize every download** through a policy on the *parent* (`view` the Employee ⇒ may fetch its contract), and scope queries by `tenant_id` — an attachment ID from another tenant must 404, not 403.
- **Never serve from a path built from request input**; route-model-bind the `Attachment` and use its stored `disk`/`path`.
- **Quota per tenant** (sum `size_bytes`) to prevent a hostile tenant from filling your bucket and your bill.
- **Virus scanning**: for HR/finance documents route uploads through ClamAV (a queued scan job that quarantines via a `scan_status` column) before the file becomes downloadable to others.

## Hands-On Exercises

1. **Validation gauntlet.** Build the employee-document upload endpoint, then write tests that upload: a renamed `.php` file, an 11 MB PDF, a zero-byte file, and a legitimate PDF. Assert exactly one succeeds and the failures return the right validation errors.
2. **Attachment trait rollout.** Add `HasAttachments` to `Employee`, `Invoice`, and `LeaveRequest`. Seed demo data and build one reusable Vue `<AttachmentList>` that works for all three parents via a shared controller.
3. **Streaming export.** Implement the headcount CSV `streamDownload` with `chunk(500)`. Verify with 100k seeded employees that peak memory stays under 50 MB (`memory_get_peak_usage`).
4. **Avatar pipeline.** Upload → validate image → store original → queued job produces 64/256 px WebP `cover()` variants → Inertia page polls status until ready. Include `Storage::fake` + `Queue::fake` tests.
5. **Expiring documents report (hard).** Using `expires_at`, build a scheduled command that emails HR a list of ID proofs expiring within 60 days, grouped by department, with presigned links valid for 24 hours.

## Mini Project — Employee Document Center

A focused HRMS document module on top of Lesson 1's vault.

Requirements checklist:

- [ ] Upload endpoint with `File::types(['pdf','jpg','png'])->max('10mb')`, category enum (contract, id_proof, certification)
- [ ] Polymorphic `attachments` table + `HasAttachments` trait as designed above
- [ ] Hashed storage keys via `DocumentPath`; original filename preserved in DB
- [ ] Download via policy-guarded presigned redirect; list view shows name, category, size, uploader, date
- [ ] Soft delete with 30-day purge command (`documents:purge`) that force-deletes and removes objects
- [ ] Pest coverage: authorization matrix (HR vs employee vs other tenant), validation rejects, purge behavior

## Enterprise Project Example — Contract Lifecycle in an HRMS

```php
// Onboarding action: file stored after validation, DB facts in one transaction
final class AttachSignedContract
{
    public function __invoke(Employee $employee, UploadedFile $file, User $hrUser): Attachment
    {
        $path = DocumentPath::for($employee->tenant, 'employees', $employee, $file->extension());

        Storage::disk('hr-documents')->putFileAs(dirname($path), $file, basename($path));

        return DB::transaction(function () use ($employee, $file, $path, $hrUser) {
            // Supersede the previous active contract, keep it for audit
            $employee->attachmentsOf('contract')->update(['category' => 'contract_superseded']);

            $attachment = $employee->attachments()->create([
                'tenant_id'       => $employee->tenant_id,
                'category'        => 'contract',
                'disk'            => 'hr-documents',
                'path'            => $path,
                'original_name'   => $file->getClientOriginalName(),
                'mime_type'       => $file->getMimeType(),
                'size_bytes'      => $file->getSize(),
                'checksum_sha256' => hash_file('sha256', $file->getRealPath()),
                'uploaded_by'     => $hrUser->id,
            ]);

            activity()->performedOn($employee)->causedBy($hrUser)
                ->withProperties(['attachment_id' => $attachment->id])
                ->log('contract.attached');

            return $attachment;
        });
    }
}
```

The same `attachments` table simultaneously backs invoice PDFs in the ERP module and proposal decks in CRM — one purge job, one quota query, one policy pattern across the product.

## Interview Questions

1. **Why hash uploaded filenames instead of keeping the user's name?** Client names are attacker-controlled: traversal sequences, collisions, reserved names, enumeration. Hashed keys neutralize all four; the original name lives in the DB for display.
2. **`store()` vs `storeAs()` — when is each appropriate?** `store()` (hashed name) is the default for user uploads; `storeAs()` only for system-generated deterministic names like `payslips/2026-07/118.pdf` — never with raw user input.
3. **How does `File::types()` validation actually detect type?** Via finfo content sniffing of the actual bytes (magic numbers), not the extension or the client's `Content-Type` header — so renamed executables fail.
4. **Why is SVG upload dangerous and what are the mitigations?** SVG is XML that may embed JavaScript; rendered inline it executes in your origin (stored XSS). Reject, sanitize, rasterize, or serve download-only with nosniff.
5. **When do you presign vs proxy a download?** Presign when the object exists on S3 and authorization can be decided before issuing the URL — offloads bandwidth. Proxy (`download`/`streamDownload`) when content is generated on the fly, needs per-request control, or lives on a local disk.
6. **Why process images in queued jobs?** Decode cost (seconds, tens of MB RAM) would block workers and time out requests; queues give isolation, retries, dedicated concurrency, and a UI processing state.
7. **Design a table to attach files to any model — what does `morphs()` create and what index do you add?** `attachable_type` string + `attachable_id` unsigned bigint with a composite index; add `(tenant_id, attachable_type, attachable_id)` for tenant-scoped lookups.
8. **How do you avoid orphaned files when attachments are deleted?** Centralize physical deletion on the model's `forceDeleted` event, use soft deletes for the retention window, and run a reconciliation command comparing disk keys against DB paths.

## Laravel Documentation References

- https://laravel.com/docs/12.x/filesystem#file-uploads
- https://laravel.com/docs/12.x/validation#validating-files
- https://laravel.com/docs/12.x/requests#files
- https://laravel.com/docs/12.x/responses#file-downloads
- https://laravel.com/docs/12.x/eloquent-relationships#polymorphic-relationships
- https://laravel.com/docs/12.x/queues

## Additional Resources

- Intervention Image v3 docs — https://image.intervention.io/v3
- OWASP File Upload Cheat Sheet — https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html
- Package: `spatie/laravel-medialibrary` — the mature alternative to hand-rolling attachments; compare its conversions API with this lesson's design
- Package: `spatie/image-optimizer` — lossless post-processing (jpegoptim, pngquant, cwebp)
- AWS docs: browser-based direct uploads with presigned POST
- ClamAV + Laravel integration examples for upload scanning
