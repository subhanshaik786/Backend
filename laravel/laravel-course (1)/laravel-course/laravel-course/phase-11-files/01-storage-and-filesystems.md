# Phase 11 · Lesson 1 — Storage & Filesystems

> **Phase 11 — File Storage** · Estimated time: **4 hours**

## Learning Objectives

- [ ] Explain how Flysystem abstracts filesystem operations behind a driver interface
- [ ] Configure local, public, and S3 disks in `config/filesystems.php`
- [ ] Use the public disk with `storage:link` correctly and know its limitations
- [ ] Set up S3 (credentials, bucket policy, visibility, temporary URLs) for production
- [ ] Use every important `Storage` facade operation confidently
- [ ] Choose the right disk per environment (local dev vs staging vs production)
- [ ] Stream large files to and from disks without exhausting memory
- [ ] Test storage code with `Storage::fake()` without touching a real disk

## Why This Topic Exists

Enterprise applications generate and consume files constantly: employee contracts, payslip PDFs, invoice attachments, product images, CSV imports, report exports. If you write `file_put_contents('/var/www/uploads/...')` directly, three problems appear immediately:

1. **Your code is welded to one server's disk.** The moment you scale to two app servers behind a load balancer, a file uploaded to server A does not exist on server B. Cloud object storage (S3, MinIO, GCS) solves this — but only if your code never assumed a local path.
2. **Environments differ.** Local development wants files on disk for easy inspection; production wants S3 with encryption and lifecycle rules. Without an abstraction, you would litter the codebase with `if (app()->environment('production'))`.
3. **Testing becomes destructive.** Tests that write real files are slow, leave junk behind, and can delete real data.

Laravel solves all three with **Flysystem**: one API (`Storage::disk('...')->put(...)`), many interchangeable backends. You write against the abstraction once; configuration decides where bytes physically land.

## Theory

### 1. Flysystem Architecture

Laravel's `Storage` facade resolves the `FilesystemManager`, which builds Flysystem adapters per configured disk:

```
Your code
   │  Storage::disk('s3')->put('payslips/2026-07/emp-118.pdf', $pdf)
   ▼
Storage facade ──► FilesystemManager (resolves disk by name, caches instance)
   ▼
Illuminate FilesystemAdapter (Laravel sugar: url(), temporaryUrl(), fake helpers)
   ▼
League\Flysystem\Filesystem (path normalization, visibility mapping)
   ▼
Adapter: LocalFilesystemAdapter │ AwsS3V3Adapter │ FtpAdapter │ (community: GCS, Azure)
   ▼
Physical storage: local disk / S3 bucket / etc.
```

Key takeaways:

- A **disk** is a named configuration (driver + options). A **driver** is the adapter type. You can have five disks all using the `s3` driver — one per document category or tenant region.
- The manager caches disk instances per request; calling `Storage::disk('s3')` repeatedly is cheap.
- Paths are always **relative to the disk root**. Never build absolute OS paths in business code.

### 2. Disk Configuration — `config/filesystems.php`

```php
// config/filesystems.php
return [
    'default' => env('FILESYSTEM_DISK', 'local'),

    'disks' => [
        // Private local files — NOT web accessible. Root: storage/app/private
        'local' => [
            'driver' => 'local',
            'root' => storage_path('app/private'),
            'serve' => true,          // Laravel 12: enables local temporaryUrl-style serving
            'throw' => false,         // return false on failure instead of throwing
            'report' => false,
        ],

        // Publicly served files (avatars, logos). Root: storage/app/public
        'public' => [
            'driver' => 'local',
            'root' => storage_path('app/public'),
            'url' => env('APP_URL').'/storage',
            'visibility' => 'public',
            'throw' => false,
        ],

        's3' => [
            'driver' => 's3',
            'key' => env('AWS_ACCESS_KEY_ID'),
            'secret' => env('AWS_SECRET_ACCESS_KEY'),
            'region' => env('AWS_DEFAULT_REGION'),
            'bucket' => env('AWS_BUCKET'),
            'url' => env('AWS_URL'),
            'endpoint' => env('AWS_ENDPOINT'),            // set for MinIO / DigitalOcean Spaces
            'use_path_style_endpoint' => env('AWS_USE_PATH_STYLE_ENDPOINT', false),
            'throw' => true,          // in production you WANT loud failures on S3 errors
            'report' => true,
        ],

        // A dedicated disk for sensitive HR documents, separate bucket + KMS key
        'hr-documents' => [
            'driver' => 's3',
            'key' => env('AWS_ACCESS_KEY_ID'),
            'secret' => env('AWS_SECRET_ACCESS_KEY'),
            'region' => env('AWS_DEFAULT_REGION'),
            'bucket' => env('HR_DOCS_BUCKET'),
            'visibility' => 'private',
            'throw' => true,
        ],
    ],

    'links' => [
        public_path('storage') => storage_path('app/public'),
    ],
];
```

Design notes:

- `throw` — with `false`, `put()` returns `false` on failure; with `true`, Flysystem throws (`UnableToWriteFile`, etc.). For payroll documents, throw: silent loss of a payslip is worse than a 500.
- Purpose-named disks (`hr-documents`, `invoices`) let you move a document category to another bucket/region without touching code.
- Never hardcode credentials; everything flows from `.env` → config → disk.

### 3. The Public Disk & `storage:link`

Files in `storage/app/public` are not web-accessible until you symlink them into the web root:

```bash
php artisan storage:link
# creates: public/storage -> storage/app/public
```

```php
$path = $request->file('avatar')->store('avatars', 'public'); // avatars/kJ8x....jpg
$url  = Storage::disk('public')->url($path);                  // https://app.test/storage/avatars/kJ8x....jpg
```

Rules of thumb:

- Use `public` **only** for genuinely public assets (company logos, product images). Anything tied to a person (ID proofs, contracts, payslips) must live on a private disk and be served through an authorizing controller or a temporary URL.
- The symlink must be recreated on each deploy target; containerized deploys should run `storage:link` in the entrypoint or bake the link into the image.
- `deploy` gotcha: some platforms replace the release directory — put `storage:link` in your deploy script after the release is activated.

### 4. S3 Setup for Production

Install the driver package:

```bash
composer require league/flysystem-aws-s3-v3 "^3.0" --with-all-dependencies
```

`.env` for production:

```dotenv
FILESYSTEM_DISK=s3
AWS_ACCESS_KEY_ID=            # empty on EC2/ECS — use the instance/task IAM role instead
AWS_SECRET_ACCESS_KEY=
AWS_DEFAULT_REGION=ap-south-1
AWS_BUCKET=acme-hrms-prod
```

Production checklist:

- **IAM, not root keys.** Create a policy scoped to the bucket: `s3:GetObject`, `s3:PutObject`, `s3:DeleteObject` on `arn:aws:s3:::acme-hrms-prod/*` and `s3:ListBucket` on the bucket ARN. On AWS compute, omit the keys entirely and let the SDK use the IAM role.
- **Block public access** at the bucket level for private disks. Serve files via temporary URLs.
- **Visibility** maps to S3 ACLs (`public` → `public-read`). With modern "ACLs disabled" buckets, leave everything private and control access via bucket policy + presigned URLs.
- **Encryption**: enable SSE-S3 or SSE-KMS by default on the bucket; HR data usually mandates KMS with key rotation.

Temporary (presigned) URLs — the standard way to let a browser download a private file:

```php
$url = Storage::disk('hr-documents')->temporaryUrl(
    "contracts/{$employee->id}/employment-agreement.pdf",
    now()->addMinutes(5),
    ['ResponseContentDisposition' => 'attachment; filename="employment-agreement.pdf"']
);
```

The URL is signed client-side by the SDK (no API call), expires automatically, and the download bypasses your app servers entirely — S3 serves the bytes.

### 5. The Storage Facade — Operations Reference

```php
use Illuminate\Support\Facades\Storage;

// Writing
Storage::put('reports/attrition-2026.csv', $csvString);
Storage::put('reports/big-export.csv', $streamResource);        // accepts a resource — streams
Storage::putFile('imports', $request->file('csv'));             // hashed filename
Storage::putFileAs('imports', $file, 'employees-2026-07.csv');  // explicit filename
Storage::prepend('logs/import.log', $line);
Storage::append('logs/import.log', $line);

// Reading
$contents = Storage::get('reports/attrition-2026.csv');         // whole file in memory
$json     = Storage::json('config/org-chart.json');             // get + json_decode
$stream   = Storage::readStream('exports/huge.csv');            // resource — constant memory

// Metadata & existence
Storage::exists('contracts/118.pdf');
Storage::missing('contracts/118.pdf');
Storage::size('contracts/118.pdf');            // bytes
Storage::lastModified('contracts/118.pdf');    // unix timestamp
Storage::mimeType('contracts/118.pdf');

// Copy / move / delete
Storage::copy('drafts/offer-118.pdf', 'final/offer-118.pdf');
Storage::move('incoming/scan.pdf', 'processed/scan.pdf');
Storage::delete('tmp/scan.pdf');
Storage::delete(['a.pdf', 'b.pdf']);

// Directories
Storage::files('payslips/2026-07');
Storage::allFiles('payslips');                 // recursive
Storage::directories('payslips');
Storage::makeDirectory('payslips/2026-08');    // no-op concept on S3 (flat keys)
Storage::deleteDirectory('tmp/batch-42');

// URLs & serving
Storage::url('avatars/x.jpg');                 // public disk / S3 public objects
Storage::temporaryUrl('contracts/118.pdf', now()->addMinutes(10));
Storage::download('contracts/118.pdf', 'contract.pdf');   // download response
Storage::response('contracts/118.pdf');                    // inline display
```

Remember: on S3 there are no real directories — `payslips/2026-07/emp-118.pdf` is one flat key. `makeDirectory` exists for local-disk parity only.

### 6. Choosing Disks Per Environment

```
Environment   Default disk   Why
──────────────────────────────────────────────────────────────
local dev     local          zero setup, inspect files in storage/app
CI tests      (faked)        Storage::fake() — nothing hits disk config
staging       s3 (MinIO or   parity with production; MinIO in docker-compose
              staging bucket) gives S3 API without AWS cost
production    s3             multi-server safe, durable, lifecycle rules
```

The decision lives in **one env var** (`FILESYSTEM_DISK`), not in code. Code should reference either the default disk (`Storage::put(...)`) or a purpose-named disk (`Storage::disk('hr-documents')`), never `Storage::disk('local')` sprinkled around — that silently breaks in production.

For dev/prod parity, run MinIO locally:

```yaml
# docker-compose.yml (excerpt)
minio:
  image: minio/minio
  command: server /data --console-address ":9001"
  ports: ["9000:9000", "9001:9001"]
  environment:
    MINIO_ROOT_USER: local-key
    MINIO_ROOT_PASSWORD: local-secret
```

Then point the `s3` disk at it: `AWS_ENDPOINT=http://minio:9000`, `AWS_USE_PATH_STYLE_ENDPOINT=true`.

### 7. Streaming To and From Disks

Loading a 900 MB export with `Storage::get()` allocates 900 MB of PHP memory. Streams keep memory flat (~8 KB buffers):

```php
// Disk-to-disk copy (e.g., migrating local → S3) with constant memory
$read = Storage::disk('local')->readStream('exports/huge.csv');
Storage::disk('s3')->writeStream('exports/huge.csv', $read);
if (is_resource($read)) {
    fclose($read);
}

// Streaming an S3 file to the browser through your app (when you must authorize per-request)
return response()->streamDownload(function () {
    $stream = Storage::disk('hr-documents')->readStream('exports/audit-2026.csv');
    fpassthru($stream);
    fclose($stream);
}, 'audit-2026.csv', ['Content-Type' => 'text/csv']);
```

`Storage::put($path, $resource)` also accepts a stream resource directly. Prefer temporary URLs over proxy-streaming when the client can talk to S3 — your PHP-FPM workers are a scarce resource.

### 8. Testing with `Storage::fake()`

```php
use Illuminate\Http\UploadedFile;
use Illuminate\Support\Facades\Storage;

it('stores the uploaded contract on the hr-documents disk', function () {
    Storage::fake('hr-documents');

    $employee = Employee::factory()->create();
    $file = UploadedFile::fake()->create('contract.pdf', 512, 'application/pdf');

    $this->actingAs($this->hrManager)
        ->post(route('employees.contracts.store', $employee), ['contract' => $file])
        ->assertRedirect();

    Storage::disk('hr-documents')->assertExists("contracts/{$employee->id}/contract.pdf");
    Storage::disk('hr-documents')->assertCount("contracts/{$employee->id}", 1);
});
```

`fake()` swaps the disk for a temp directory wiped between tests; assertions include `assertExists`, `assertMissing`, `assertCount`, `assertDirectoryEmpty`. No AWS credentials, no cleanup code, millisecond-fast.

## Real-World Use Cases

| Scenario | Disk strategy |
|---|---|
| HRMS: contracts, ID proofs, payslips | Private `hr-documents` S3 bucket, KMS encryption, presigned URLs with 5-minute expiry, per-employee prefixes |
| ERP: supplier invoices ingested from email | `invoices` disk; raw originals kept 7 years via S3 lifecycle → Glacier after 18 months |
| CRM: proposal PDFs shared with prospects | Presigned URLs embedded in email; expiry = offer validity window |
| SaaS: per-tenant branding assets (logos) | `public` visibility on S3 behind CloudFront; key prefix `tenants/{tenant}/branding/` |
| Nightly report exports | Written by queued jobs via `writeStream`; lifecycle rule deletes after 30 days |

## Best Practices

| Practice | Why |
|---|---|
| Reference purpose-named disks, not drivers | `Storage::disk('hr-documents')` survives a bucket/region/provider move |
| Store relative paths in the DB, never URLs | URLs change (CDN, bucket, expiry); paths are stable |
| `throw => true` for business-critical disks | Silent write failure of a payslip is a compliance incident |
| Default deny: private visibility everywhere | Make public an explicit, reviewed exception |
| Presigned URLs over proxy streaming | Offloads bandwidth from PHP workers to S3 |
| MinIO in docker-compose for dev/staging | Catches S3-specific behavior (flat keys, visibility) before production |
| One prefix convention, documented | `{module}/{tenant}/{owner-id}/{uuid}.{ext}` — predictable audits and lifecycle rules |
| Lifecycle rules for transient files | tmp/, exports/ auto-expire; storage cost stays flat |

## Common Mistakes

**Building absolute paths and bypassing the abstraction**

```php
// ❌ Breaks on S3, breaks on multi-server, untestable
file_put_contents(storage_path('app/contracts/'.$employee->id.'.pdf'), $pdf);

// ✅ Disk-agnostic, testable with Storage::fake()
Storage::disk('hr-documents')->put("contracts/{$employee->id}/agreement.pdf", $pdf);
```

**Storing full URLs in the database**

```php
// ❌ Presigned URL expires in minutes; row is now garbage
$employee->update(['contract_url' => Storage::temporaryUrl($path, now()->addHour())]);

// ✅ Store the path; generate URLs at read time
$employee->update(['contract_path' => $path]);
$url = Storage::disk('hr-documents')->temporaryUrl($employee->contract_path, now()->addMinutes(5));
```

**Using the public disk for sensitive documents**

```php
// ❌ Anyone who guesses/leaks the URL can read a payslip — no auth runs
$request->file('payslip')->store('payslips', 'public');

// ✅ Private disk + authorized, expiring access
$path = $request->file('payslip')->store("payslips/{$employee->id}", 'hr-documents');
```

**Loading huge files into memory**

```php
// ❌ 2 GB export → memory_limit fatal
$contents = Storage::get('exports/full-audit.csv');

// ✅ Constant memory
$stream = Storage::readStream('exports/full-audit.csv');
```

**Ignoring write results on a non-throwing disk**

```php
// ❌ put() returned false; you logged success anyway
Storage::put($path, $pdf);
Log::info('Payslip stored');

// ✅ Either configure throw => true, or check the result
if (! Storage::put($path, $pdf)) {
    throw new PayslipStorageException($path);
}
```

## Performance Considerations

- **Every S3 call is an HTTP round trip** (20–100 ms). `exists()` + `get()` + `size()` on one file = three round trips; fetch once and reuse. Avoid `exists()` checks in loops — list the prefix once with `files()`.
- **`allFiles()` on large prefixes** paginates through thousands of LIST requests. Track file inventory in your own `attachments` table instead of listing buckets at runtime.
- **Presigned URLs are computed locally** — generating 200 of them for a document list costs microseconds, not 200 API calls. Safe to do per-row.
- **Proxy-streaming ties up a PHP-FPM worker** for the entire download. 50 concurrent 500 MB downloads through the app = 50 dead workers. Presign instead.
- **Use `readStream`/`writeStream`** for anything above a few MB; memory stays flat.
- **CDN for public assets**: CloudFront in front of the bucket; `AWS_URL` points at the distribution so `Storage::url()` emits CDN URLs.
- **Parallel uploads** of many small files (report bundles) benefit from queued-job fan-out rather than sequential `put()` in one request.

## Security Considerations

- **Never trust client filenames or MIME claims** — covered in depth in Lesson 2; always validate before storing.
- **Private by default.** A misconfigured public bucket of HR documents is a reportable data breach in most jurisdictions. Enable S3 Block Public Access at the account level.
- **Short presigned expiries** (minutes, not days). The URL is a bearer token: anyone holding it can download.
- **Path traversal**: never interpolate raw user input into paths. Build paths from DB-sourced IDs, never from request strings, so `../../.env`-style input is impossible.
- **Separate buckets per sensitivity tier** (public assets vs HR docs) with separate IAM policies; the web-tier role should not be able to delete from the audit-archive bucket.
- **Encrypt at rest** (SSE-KMS for regulated data) and enforce a TLS-only bucket policy (`aws:SecureTransport`).
- **Audit access**: enable S3 server access logging or CloudTrail data events for buckets holding personal data.

## Hands-On Exercises

1. **Disk round-trip (warm-up).** Configure a `reports` local disk. Write a CSV of all departments to `exports/departments.csv`, read it back, assert contents match, then delete it. Do it once via the facade and once via an injected `Illuminate\Contracts\Filesystem\Factory`.
2. **MinIO parity.** Add MinIO to docker-compose, configure the `s3` disk against it, and prove `put`/`temporaryUrl`/`delete` work identically to local. Document one behavior difference you observed (hint: directories).
3. **Environment switch.** Make the default disk env-driven and write a feature test that runs the same upload endpoint against `Storage::fake()` — proving the controller has zero knowledge of which disk is live.
4. **Streaming migration command.** Build `php artisan files:migrate {from} {to}` that moves every file under a prefix between two disks using `readStream`/`writeStream`, printing a progress bar and verifying `size()` matches after each copy.
5. **Presigned download endpoint (hard).** `GET /contracts/{employee}/download` — authorize via policy, then redirect to a 5-minute presigned URL with forced `attachment` disposition. Test: authorized user gets a 302 to a signed URL; unauthorized gets 403.

## Mini Project — Tenant Document Vault (storage layer)

Build the storage foundation reused by later lessons.

Requirements checklist:

- [ ] `documents` disk (S3 driver, MinIO locally), `throw => true`, private visibility
- [ ] `DocumentStorage` service class: `store(Tenant $t, string $module, UploadedFile $f): string`, `url(string $path): string`, `delete(string $path): bool`
- [ ] Key convention enforced in one place: `documents/{tenant_ulid}/{module}/{uuid}.{ext}`
- [ ] Presigned URLs with 5-minute expiry and attachment disposition
- [ ] `files:orphans {tenant}` artisan command listing keys on disk with no matching DB row
- [ ] Pest tests using `Storage::fake('documents')` covering store, path stability, delete, and the key convention

## Enterprise Project Example — HRMS Payslip Archive

Monthly payroll finishes → a queued job renders and archives one PDF per employee.

```php
// Schema: payslips table stores the PATH, not a URL
Schema::create('payslips', function (Blueprint $table) {
    $table->id();
    $table->foreignId('tenant_id')->constrained();
    $table->foreignId('employee_id')->constrained();
    $table->string('period', 7);                     // '2026-07'
    $table->string('disk')->default('hr-documents'); // survives future disk migrations
    $table->string('path');                          // payslips/{tenant}/{period}/{employee}.pdf
    $table->unsignedBigInteger('size_bytes');
    $table->string('checksum_sha256', 64);           // integrity audits
    $table->timestamps();
    $table->unique(['tenant_id', 'employee_id', 'period']);
});
```

```php
final class ArchivePayslip
{
    public function __invoke(Employee $employee, PayrollRun $run, string $pdf): Payslip
    {
        $path = sprintf('payslips/%s/%s/%d.pdf', $employee->tenant->ulid, $run->period, $employee->id);

        Storage::disk('hr-documents')->put($path, $pdf); // throw => true: failures surface

        return Payslip::create([
            'tenant_id'       => $employee->tenant_id,
            'employee_id'     => $employee->id,
            'period'          => $run->period,
            'disk'            => 'hr-documents',
            'path'            => $path,
            'size_bytes'      => strlen($pdf),
            'checksum_sha256' => hash('sha256', $pdf),
        ]);
    }
}

// Download: authorize, then presign from the row's own disk column
public function download(Payslip $payslip)
{
    $this->authorize('view', $payslip);

    return redirect()->away(
        Storage::disk($payslip->disk)->temporaryUrl($payslip->path, now()->addMinutes(5))
    );
}
```

The `disk` column matters: when the company later moves 2019–2023 payslips to a Glacier-backed archive disk, old rows keep working without rewriting paths.

## Interview Questions

1. **What problem does Flysystem solve in Laravel?** It abstracts file operations behind one API so the physical backend (local disk, S3, FTP) is pure configuration; code stays identical across environments, and tests can swap in a fake.
2. **Difference between a disk and a driver?** A driver is the adapter implementation (local, s3); a disk is a named configuration using a driver. Many disks can share one driver with different buckets/roots/visibility.
3. **Why must uploads not go to the local disk in a load-balanced deployment?** Each server has its own filesystem; a file uploaded to one server 404s on the others. Shared object storage (or a shared mount) is required.
4. **How do temporary URLs work on S3, and why prefer them over streaming through the app?** The SDK signs the URL locally (no API call); S3 validates signature and expiry. They offload bandwidth and worker time from PHP to S3 and expire automatically.
5. **What does `php artisan storage:link` do and when is it not enough?** Symlinks `public/storage` → `storage/app/public` so public-disk files are web-servable. Not enough for private files (no auth runs), multi-server deploys, or read-only/ephemeral filesystems.
6. **How does `Storage::fake()` work?** It rebinds the named disk to a temp directory cleared between tests, and exposes assertions (`assertExists`, `assertCount`), so tests never touch real disks or credentials.
7. **Why store file paths rather than URLs in the database?** URLs are derived, environment-specific, and (for presigned ones) expiring. Paths plus a `disk` column are stable facts; URLs are generated at read time.
8. **`throw => true` vs `false` on a disk — how do you decide?** `false` returns booleans the caller must check; `true` raises Flysystem exceptions. For critical writes (payroll, legal docs) prefer `true` so failures cannot be silently ignored; best-effort caches may accept `false`.

## Laravel Documentation References

- https://laravel.com/docs/12.x/filesystem
- https://laravel.com/docs/12.x/filesystem#configuration
- https://laravel.com/docs/12.x/filesystem#the-public-disk
- https://laravel.com/docs/12.x/filesystem#file-urls
- https://laravel.com/docs/12.x/filesystem#temporary-urls
- https://laravel.com/docs/12.x/filesystem#testing
- https://laravel.com/docs/12.x/http-tests#testing-file-uploads

## Additional Resources

- Flysystem documentation — https://flysystem.thephpleague.com/docs/
- AWS S3 security best practices — https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html
- MinIO (S3-compatible local object storage) — https://min.io/
- Package: `league/flysystem-aws-s3-v3` — official S3 v3 adapter
- Package: `spatie/laravel-backup` — a real-world heavy user of the Storage abstraction; read its source
- Video: Laracasts "File Storage" series (Laravel path)
