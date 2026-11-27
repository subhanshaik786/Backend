# Phase 18 · Lesson 3 — API, File & Platform Security

> **Phase 18 — Security** · Estimated time: **5 hours**

## Learning Objectives

- [ ] Secure API tokens end to end: client storage, transport, and revocation
- [ ] Configure CORS correctly and explain what it does and does not protect
- [ ] Use rate limiting as abuse protection, not just fair-use throttling
- [ ] Recognize and prevent IDOR/BOLA with object-level authorization on every resource
- [ ] Validate, store, and serve file uploads safely (outside web root, randomized names, signed access)
- [ ] Prevent path traversal in file download endpoints
- [ ] Add security headers and structured audit logging for compliance
- [ ] Scan dependencies with `composer audit` and run a pre-launch security checklist

## Why This Topic Exists

Once an app leaves localhost, its attack surface explodes: every API endpoint is a door, every file upload is code someone else chose, every `id` in a URL is a guess an attacker will make. The failures here are rarely exotic — they're an endpoint that returns *any* payslip if you change the number, an "avatar" upload that's actually a PHP webshell, a CORS config copied from Stack Overflow that allows `*`, a dependency with a known CVE that nobody updated.

This lesson is the platform-hardening layer: the controls that assume authentication and authorization exist (earlier lessons) and defend the surfaces around them. For an HRMS or ERP handling regulated data, these are also the controls auditors test directly — object-level access, upload handling, audit trails, and patch currency are standard line items in SOC 2 and ISO 27001 reviews.

## Theory

### 1. API Token Security End to End

Tokens (Sanctum, Phase 9 Lesson 2) are bearer credentials — possession is access. Secure the whole lifecycle:

| Stage | Control |
|---|---|
| Transport | TLS only; reject plain HTTP. Tokens never in URLs/query strings (they leak into logs, history, referrers) |
| Client storage | Mobile: OS keychain/keystore. Browser first-party: cookie mode, not localStorage |
| Scope | Least-privilege abilities; short expirations |
| Revocation | Delete the token row on logout, password change, offboarding |
| Exposure | Scrub `Authorization` headers from logs and error reports |

```php
// Always in the Authorization header, never ?token=
Route::middleware('auth:sanctum')->get('/api/employees', ...);

// Scrub sensitive headers from exception context
// bootstrap/app.php
->withExceptions(function (Exceptions $exceptions) {
    $exceptions->dontFlash(['password', 'password_confirmation']);
});
```

### 2. CORS, Explained Properly

CORS is frequently misunderstood. It is a **browser** mechanism that decides whether *JavaScript on origin A may read a response from origin B*. It is **not** a server-side access control — curl, Postman, and mobile apps ignore it entirely. It protects your users' browsers; it does not protect your API.

```php
// config/cors.php
'paths' => ['api/*', 'sanctum/csrf-cookie', 'login', 'logout'],
'allowed_methods' => ['*'],
'allowed_origins' => [env('FRONTEND_URL', 'https://app.acme.com')],  // exact, never '*' with credentials
'allowed_headers' => ['*'],
'supports_credentials' => true,   // required for cookie-based SPA auth
```

Rules:

- **Never `allowed_origins: ['*']` with `supports_credentials: true`** — the spec forbids it and browsers reject it; it also signals a copy-paste config.
- **List exact origins**, ideally from env per environment.
- **Preflight (`OPTIONS`)** is automatic; just don't accidentally auth-gate it.
- Remember: authorization still happens server-side on every request. CORS is about which browser origins may *read* responses, nothing more.

### 3. Rate Limiting as Abuse Protection

Beyond login throttling, rate limits protect against scraping, enumeration, and resource exhaustion. Define named limiters keyed by the right identity — user for authenticated APIs, IP for public ones:

```php
// AppServiceProvider / bootstrap
RateLimiter::for('api', function (Request $request) {
    return $request->user()
        ? Limit::perMinute(120)->by($request->user()->id)       // per authenticated user
        : Limit::perMinute(30)->by($request->ip());             // per anonymous IP
});

// Tighter limit on expensive/enumerable endpoints
RateLimiter::for('exports', fn (Request $r) =>
    Limit::perMinute(5)->by($r->user()->id)
        ->response(fn () => response()->json(['message' => 'Export limit reached'], 429)));
```

```php
Route::middleware(['auth:sanctum', 'throttle:api'])->group(...);
Route::post('/reports/export', ExportController::class)->middleware('throttle:exports');
```

Responses include `X-RateLimit-Limit` / `X-RateLimit-Remaining` / `Retry-After` headers so well-behaved clients back off. Rate limiting is a **control against automated abuse**, complementing (never replacing) authorization.

### 4. IDOR / BOLA: Authorize Every Object

Insecure Direct Object Reference (a.k.a. Broken Object Level Authorization — #1 on the OWASP API Top 10) is the single most common API breach: an endpoint authenticates the user but never checks that the *specific object* belongs to them.

```
GET /api/payslips/1001   → Priya's payslip   (Priya is logged in — fine)
GET /api/payslips/1002   → Arjun's payslip   (Priya just changed the number — DATA BREACH)
```

The authentication check ("is someone logged in?") passes. The missing check is object-level ("may *this* user see *this* payslip?").

```php
// ❌ IDOR: any authenticated user reads any payslip by id
public function show(Payslip $payslip)
{
    return new PayslipResource($payslip);
}
```

```php
// ✅ Object-level authorization on every resource
public function show(Payslip $payslip)
{
    $this->authorize('view', $payslip);   // PayslipPolicy::view checks ownership/role
    return new PayslipResource($payslip);
}
```

Defense-in-depth: **scope the query so the object can't even be loaded** out of context:

```php
// The record is unreachable unless it belongs to the user — 404, not 403
public function show(Request $request, int $id)
{
    $payslip = $request->user()->payslips()->findOrFail($id);
    return new PayslipResource($payslip);
}
```

In multi-tenant systems, apply a global tenant scope so *every* query is tenant-bound automatically — one forgotten `where('tenant_id', ...)` is a cross-tenant breach. Never trust a client-supplied `tenant_id`; derive it from the authenticated context.

### 5. File Upload Security

Uploads are the classic remote-code-execution and storage-abuse vector. Layer the defenses:

```php
$request->validate([
    'document' => [
        'required', 'file',
        'mimetypes:application/pdf,image/png,image/jpeg',  // sniffs content, not just extension
        'max:5120',                                        // KB
    ],
]);
```

- **Validate by content (`mimetypes`), not just extension.** A file named `resume.pdf` can be a PHP script; `mimetypes` inspects the actual MIME.
- **Store outside the web root.** Use a private disk (`storage/app/private`, or a non-public S3 bucket) so files are never directly URL-reachable and can't be executed by the web server.
- **Randomize names.** Never keep the user's filename as the stored name — it enables overwrites and path tricks. `store()`/`storePublicly()` generate random names; keep the original only as a display attribute in the DB.

```php
// ✅ Private disk, framework-generated random name
$path = $request->file('document')->store('employee-docs', 'private');

EmployeeDocument::create([
    'employee_id'   => $employee->id,
    'path'          => $path,                              // random, e.g. employee-docs/9f3a...pdf
    'original_name' => $request->file('document')->getClientOriginalName(),  // display only, escaped on render
    'mime'          => $request->file('document')->getMimeType(),
]);
```

Serve private files only through an authorized (or signed) route — never a public URL:

```php
Route::get('/documents/{document}', function (EmployeeDocument $document) {
    Gate::authorize('view', $document);                   // object-level auth
    return Storage::disk('private')->download($document->path, $document->original_name);
})->middleware('auth')->name('documents.show');
```

### 6. Path Traversal

If a download endpoint builds a filesystem path from user input, an attacker submits `../../.env` to escape the intended directory.

```php
// ❌ Path traversal: ?file=../../../.env reads arbitrary files
public function download(Request $request)
{
    return response()->download(storage_path('app/'.$request->query('file')));
}
```

```php
// ✅ Never accept raw paths. Reference by id; the DB owns the real path.
public function download(EmployeeDocument $document)
{
    Gate::authorize('view', $document);
    return Storage::disk('private')->download($document->path, $document->original_name);
}
```

If you truly must accept a name, whitelist with `basename()` and confirm the resolved real path stays within the intended base directory (`str_starts_with(realpath($full), realpath($base))`). The robust pattern, though, is: users reference records by opaque id, the server resolves the path — user input never touches the filesystem string.

### 7. Security Headers

Set defense-in-depth headers globally via middleware:

```php
class SecurityHeaders
{
    public function handle(Request $request, Closure $next): Response
    {
        $response = $next($request);

        $response->headers->add([
            'X-Content-Type-Options'   => 'nosniff',                 // stop MIME sniffing
            'X-Frame-Options'          => 'DENY',                    // clickjacking
            'Referrer-Policy'          => 'strict-origin-when-cross-origin',
            'Permissions-Policy'       => 'geolocation=(), microphone=(), camera=()',
            'Strict-Transport-Security'=> 'max-age=31536000; includeSubDomains; preload', // HTTPS only
        ]);

        return $response;
    }
}
```

Pair with a Content-Security-Policy (Lesson 1) — ideally via `spatie/laravel-csp` with Vite nonces. Verify the result with securityheaders.com or Mozilla Observatory before launch. Don't send HSTS until you're committed to HTTPS everywhere (it's sticky).

### 8. Audit Logging for Compliance

Regulated systems must answer "who did what, when, to which record." Log security-relevant events to an immutable-ish store, separate from debug logs:

```php
// audit_logs: id, actor_id, action, auditable_type, auditable_id,
//             changes(json), ip, user_agent, created_at
class AuditLog extends Model
{
    protected $guarded = [];
    protected $casts = ['changes' => 'array'];

    public static function record(string $action, Model $subject, ?User $actor = null, array $changes = []): void
    {
        static::create([
            'actor_id'       => $actor?->id ?? auth()->id(),
            'action'         => $action,                    // 'payslip.viewed', 'salary.updated'
            'auditable_type' => $subject::class,
            'auditable_id'   => $subject->getKey(),
            'changes'        => $changes,
            'ip'             => request()->ip(),
            'user_agent'     => request()->userAgent(),
        ]);
    }
}
```

What to log: authentication events, authorization denials, reads of sensitive records (salary, payslip, disciplinary), all writes to regulated data, role/permission changes, exports. What **not** to log: passwords, tokens, decrypted PII values (log the fact of access, not the secret). Consider `owen-it/laravel-auditing` or `spatie/laravel-activitylog` rather than hand-rolling, and ship audit logs to a separate, append-only sink (e.g. a logging service) so an app-DB compromise can't rewrite history.

### 9. Dependency Scanning

Your code is a fraction of what ships; the rest is dependencies with their own CVEs (OWASP A06).

```bash
composer audit                      # checks installed packages against advisories
composer audit --format=json        # machine-readable for CI gating
npm audit --production              # frontend dependencies
```

Wire it into CI so a known-vulnerable dependency fails the build:

```yaml
# .github/workflows/ci.yml
- name: Security audit
  run: |
    composer audit
    npm audit --audit-level=high
```

Add automated update PRs (Dependabot/Renovate), pin versions with a committed `composer.lock`, and patch promptly — most breaches via components exploit a fix that was available for months.

## Real-World Use Cases

- **HRMS payslip API**: object-level `authorize('view', $payslip)` plus user-scoped queries — the textbook IDOR defense on regulated data.
- **Employee document vault**: private-disk storage, random names, content-type validation, downloads only through an authorized route; original filename shown but escaped.
- **ERP export endpoints**: a strict `throttle:exports` limiter (5/min/user) stops a compromised account from bulk-exfiltrating the customer table.
- **Multi-tenant SaaS**: global tenant scope on every model so no query can cross tenants; `tenant_id` never accepted from the client.
- **Compliance evidence**: audit log of every salary view/change and role assignment, shipped to an append-only sink for SOC 2.
- **Partner API**: CORS locked to the partner's exact origin for their browser widget; server-side authorization independent of CORS.

## Best Practices

| Practice | Category |
|---|---|
| Tokens in `Authorization` header only, over TLS, never in URLs | API |
| Exact CORS origins; never `*` with credentials | API |
| Rate-limit per user (auth) / per IP (anon); tighten expensive endpoints | API |
| `authorize()` on every object-returning endpoint; scope queries to the owner | IDOR/BOLA |
| Derive `tenant_id` from context, never from the request | Multi-tenant |
| Validate uploads by `mimetypes`, cap size, randomize names | Files |
| Store uploads on a private disk, serve via authorized/signed routes | Files |
| Reference files by id; never build paths from user input | Path traversal |
| Ship security headers + CSP; verify with an external scanner | Platform |
| Audit-log sensitive reads/writes to an append-only sink; never log secrets | Compliance |
| `composer audit` + `npm audit` in CI; automated update PRs | Dependencies |
| Keep `composer.lock` committed; patch promptly | Dependencies |

## Common Mistakes

**Authenticated but not object-authorized (IDOR)**

```php
// ❌ Logged-in check only; any id works
Route::get('/api/payslips/{payslip}', fn (Payslip $p) => new PayslipResource($p))
    ->middleware('auth:sanctum');
```

```php
// ✅ Object-level authorization or owner-scoped query
Route::get('/api/payslips/{payslip}', function (Payslip $payslip) {
    Gate::authorize('view', $payslip);
    return new PayslipResource($payslip);
})->middleware('auth:sanctum');
```

**Wildcard CORS with credentials**

```php
// ❌ Invalid + insecure
'allowed_origins' => ['*'],
'supports_credentials' => true,
```

```php
// ✅ Exact origins
'allowed_origins' => ['https://app.acme.com'],
'supports_credentials' => true,
```

**Trusting the file extension**

```php
// ❌ shell.php renamed to shell.jpg passes
$request->validate(['avatar' => 'required|mimes:jpg,png']);   // extension-based
```

```php
// ✅ Content-based validation + private storage
$request->validate(['avatar' => 'required|file|mimetypes:image/jpeg,image/png|max:2048']);
$path = $request->file('avatar')->store('avatars', 'private');
```

**Building paths from user input**

```php
// ❌ ?path=../../../.env
return Storage::download($request->query('path'));
```

```php
// ✅ Resolve path from a DB record referenced by id
$doc = $request->user()->documents()->findOrFail($request->integer('id'));
return Storage::disk('private')->download($doc->path);
```

**Serving uploads from the public disk**

```php
// ❌ Public URL to a document containing PII
$path = $request->file('contract')->store('contracts', 'public');  // world-readable URL
```

```php
// ✅ Private disk + authorized route
$path = $request->file('contract')->store('contracts', 'private');
// download only via Gate::authorize('view', $document) route
```

## Performance Considerations

- **Rate limiting uses the cache store**: on multi-server fleets point it at Redis so counters are shared, or a per-node limit becomes N× the intended global limit.
- **Owner-scoped queries add a `WHERE` that hits an index** — ensure `(user_id)` / `(tenant_id)` columns are indexed; the security win is also the fast path.
- **Serving files through PHP** (authorized routes) ties up a worker for the transfer. For large files use streamed downloads, or issue short-lived pre-signed cloud URLs (S3) so the object store serves bytes directly while your app only authorizes.
- **Audit logging is a write per event**: batch or queue high-volume audit writes, and index `(auditable_type, auditable_id)` and `(actor_id, created_at)` for retrieval without scanning.
- **`composer audit` in CI adds seconds**, not minutes — never a reason to skip it.
- **Security headers are static** — set once in middleware; negligible cost.

## Security Considerations

- **BOLA is the top API risk**: object-level authorization must be on *every* endpoint that takes an id, plus owner/tenant-scoped queries as a second layer.
- **CORS is not a security boundary**: never rely on it for access control; server-side authorization is the boundary.
- **Uploads are untrusted code**: content-type validation, size caps, random names, private storage, and never executing them (no uploads under a PHP-executable path).
- **Path traversal**: keep user input away from filesystem strings entirely; reference by id.
- **Tokens are secrets in transit and at rest**: TLS only, never in URLs, scrubbed from logs, revocable.
- **Audit integrity**: ship logs to an append-only sink; if attackers can edit the audit table, the trail is worthless in an investigation.
- **Patch currency is a control**: an unpatched CVE in a dependency bypasses all your careful code. Automate scanning and updates.
- **Fail closed**: unknown file type → reject; missing authorization → deny; unrecognized origin → no CORS grant.

## Hands-On Exercises

1. **IDOR hunt & fix**: Given an API returning `/api/payslips/{id}` with auth-only protection, demonstrate the breach by incrementing the id as another user, then fix it two ways (policy authorize + owner-scoped query) and add feature tests for both the 403 and 404 paths.
2. **Upload hardening**: Build an employee-document upload with `mimetypes` validation, size cap, private-disk storage, random names, and an authorized download route. Prove a `.php` file renamed `.pdf` is rejected and that documents have no public URL.
3. **Path-traversal lab**: Write a deliberately vulnerable download endpoint, exploit it to read `.env`, then refactor to id-based resolution and confirm the exploit fails.
4. **Abuse-aware rate limits**: Implement per-user/per-IP `api` limits and a strict `exports` limit. Write a test asserting the 6th export in a minute returns 429 with `Retry-After`.
5. **Pre-launch audit**: Run `composer audit` and `npm audit` on a real project, add them to CI as blocking steps, add the `SecurityHeaders` middleware, and score the app on securityheaders.com before/after.

## Mini Project

**Build "GuardRail" — a hardened document & payslip API for an HRMS.**

Requirements checklist:

- [ ] `PayslipController` and `EmployeeDocumentController` with object-level `authorize()` on every action
- [ ] Owner/tenant-scoped queries as a second layer; `tenant_id` derived from context, never request
- [ ] Uploads: `mimetypes` + size validation, private disk, random names, original name display-only
- [ ] Downloads only via authorized routes (or short-lived signed URLs); no public file URLs
- [ ] Named rate limiters: `api` (per user/IP) and `exports` (5/min/user) with proper 429s
- [ ] Locked CORS to the exact frontend origin with credentials
- [ ] `SecurityHeaders` middleware + CSP; verified externally
- [ ] `AuditLog` on payslip views, document downloads, and salary changes
- [ ] `composer audit` + `npm audit` gating CI
- [ ] Tests: IDOR 403/404, malicious upload rejected, path traversal blocked, export throttle

## Enterprise Project Example

A multi-tenant HRMS document module tying every control together:

```php
// employee_documents: id, tenant_id, employee_id, path, original_name, mime, uploaded_by
class EmployeeDocument extends Model
{
    protected static function booted(): void
    {
        // Global tenant scope: no query can ever cross tenants
        static::addGlobalScope('tenant', fn (Builder $q) =>
            $q->where('tenant_id', app('currentTenant')->id));
    }
}

class EmployeeDocumentController extends Controller
{
    public function store(StoreDocumentRequest $request, Employee $employee)
    {
        $this->authorize('uploadDocument', $employee);            // object-level

        $file = $request->file('document');                      // validated mimetypes+size in FormRequest

        $document = $employee->documents()->create([
            'tenant_id'     => app('currentTenant')->id,         // from context, never request
            'path'          => $file->store("t{$employee->tenant_id}/docs", 'private'),
            'original_name' => $file->getClientOriginalName(),
            'mime'          => $file->getMimeType(),
            'uploaded_by'   => $request->user()->id,
        ]);

        AuditLog::record('document.uploaded', $document, $request->user());

        return new DocumentResource($document);
    }

    public function download(Request $request, EmployeeDocument $document)
    {
        $this->authorize('view', $document);                     // tenant scope + policy
        AuditLog::record('document.downloaded', $document, $request->user());

        return Storage::disk('private')->download($document->path, $document->original_name);
    }
}
```

Every axis is covered: BOLA (policy + global tenant scope), file safety (validated, private, random-named), path traversal (id-referenced), audit (upload and download logged), and tenant isolation (scope + context-derived id). This is the shape auditors expect to see on a regulated document store.

## Interview Questions

1. **What is IDOR/BOLA and how do you prevent it in Laravel?**
   An endpoint authenticates the user but doesn't verify the specific object belongs to them, so changing an id exposes others' data. Prevent it with object-level `authorize()` (policies) plus owner/tenant-scoped queries so foreign records can't even load.

2. **Does CORS protect your API? Explain.**
   No. CORS is a browser rule governing whether JS on one origin may read another origin's response. Non-browser clients ignore it. Server-side authorization is the actual boundary; CORS just controls cross-origin browser reads.

3. **How do you validate file uploads securely?**
   Validate by content type (`mimetypes`, which sniffs the file) not extension, cap size, store on a private disk outside the web root, generate random names, and serve only through authorized/signed routes. Never place uploads where the server can execute them.

4. **How does path traversal happen and how do you stop it?**
   User input like `../../.env` is concatenated into a filesystem path, escaping the intended directory. Stop it by never building paths from input — reference files by DB id and let the server resolve the stored path; if unavoidable, `basename()` + realpath containment check.

5. **Where should API tokens be stored on clients?**
   Mobile: OS keychain/keystore. First-party browser apps: HttpOnly cookies (Sanctum SPA mode), not localStorage. Always transmit in the `Authorization` header over TLS, never in URLs.

6. **How do you use rate limiting as abuse protection?**
   Named limiters keyed per authenticated user (or per IP when anonymous), with tighter limits on expensive/enumerable endpoints (exports, search). Shared Redis store on multi-server, and standard 429 + `Retry-After` responses. It complements, never replaces, authorization.

7. **What belongs in an audit log and what must never?**
   Log auth events, authorization denials, sensitive reads, all writes to regulated data, role changes, and exports — with actor, action, target, IP, timestamp. Never log passwords, tokens, or decrypted PII; record that access happened, not the secret. Ship to an append-only sink.

8. **How do you keep dependencies from becoming the breach?**
   Run `composer audit` and `npm audit` as blocking CI steps, commit lockfiles, automate update PRs (Dependabot/Renovate), and patch promptly — most component breaches exploit fixes that were available long before.

## Laravel Documentation References

- https://laravel.com/docs/12.x/routing#rate-limiting
- https://laravel.com/docs/12.x/authorization
- https://laravel.com/docs/12.x/filesystem
- https://laravel.com/docs/12.x/validation#validating-files
- https://laravel.com/docs/12.x/sanctum
- https://laravel.com/docs/12.x/logging

## Additional Resources

- OWASP API Security Top 10 — https://owasp.org/API-Security/ (BOLA is #1)
- OWASP File Upload & Unrestricted File Upload Cheat Sheets
- OWASP Secure Headers Project — the canonical header list and rationale
- securityheaders.com and Mozilla Observatory — external header/config scanners
- Packages: `owen-it/laravel-auditing`, `spatie/laravel-activitylog` (audit), `spatie/laravel-csp` (headers)
- `composer audit`, Dependabot, Renovate, `gitleaks` — dependency and secret scanning
- Pre-launch: run through this checklist plus Lessons 1–2 controls as a formal go-live gate
