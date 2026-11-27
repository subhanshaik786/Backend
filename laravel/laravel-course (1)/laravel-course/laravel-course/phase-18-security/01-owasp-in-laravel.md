# Phase 18 · Lesson 1 — OWASP Top 10 in Laravel

> **Phase 18 — Security** · Estimated time: **5 hours**

## Learning Objectives

- [ ] Map the OWASP Top 10 categories to concrete Laravel features and failure modes
- [ ] Explain how a CSRF attack works and how Laravel's token verification defeats it
- [ ] Handle the SPA/Sanctum CSRF cookie correctly and exclude webhook routes safely
- [ ] Distinguish stored, reflected, and DOM XSS; use Blade escaping and treat `{!! !!}` and `v-html` as loaded weapons
- [ ] Explain how query bindings prevent SQL injection and where raw queries reopen the hole
- [ ] Recognize column-name injection via user-controlled `orderBy` and whitelist it away
- [ ] Walk through a real mass-assignment exploit and defend with `$fillable` + validated DTOs
- [ ] Sketch a threat model for an HRMS before writing security code

## Why This Topic Exists

Frameworks don't get hacked; applications do. Laravel ships strong defaults — CSRF middleware, escaped templates, parameterized queries — and every one of them has an escape hatch (`$except`, `{!! !!}`, `DB::raw`, `forceFill`). Real breaches almost always walk through an escape hatch someone opened for convenience and forgot.

The OWASP Top 10 is the industry's shared vocabulary for the most common ways web applications fail. An HRMS holds salaries, bank accounts, and disciplinary records; an ERP holds the company's money. Auditors, pen-testers, and enterprise customers will talk to you in OWASP terms, and your job is to know precisely which Laravel mechanism answers each category — and where that mechanism stops protecting you.

## Theory

### 1. Threat Model First, Controls Second

Before controls, know what you protect and from whom. A lightweight threat model for an HRMS:

```
Assets                     Actors                      Entry points
──────────────             ─────────────────           ───────────────────
Salaries, bank details     Anonymous internet          /login, /password-reset
PII (addresses, IDs)       Authenticated employee      Every authorized page/API
Leave/attendance records   Malicious insider (HR?)     Admin panels, exports
Invoices, approvals        Compromised browser (XSS)   File uploads, webhooks
Audit logs                 Automated bots              Third-party integrations
```

Ask per asset: who may read/write it (→ authorization), how does it travel (→ TLS, signed URLs), how could input reach it (→ injection), and what evidence exists after an incident (→ audit logs).

### 2. OWASP Top 10 (2021) Mapped to Laravel

| # | Category | Typical Laravel failure | Primary defense |
|---|---|---|---|
| A01 | Broken Access Control | Missing `authorize()`, IDOR on route ids | Policies on every route (Phase 9), scoped queries |
| A02 | Cryptographic Failures | Plaintext salaries, leaked APP_KEY | `encrypted` casts, key management (next lesson) |
| A03 | Injection | `DB::raw` with user input, `orderBy($request->sort)` | Bindings, whitelists (§6–7) |
| A04 | Insecure Design | No threat model, trust in client-side checks | Design reviews, server-side enforcement |
| A05 | Security Misconfiguration | `APP_DEBUG=true` in prod, open CORS | Hardened env, config audits |
| A06 | Vulnerable Components | Stale composer/npm packages | `composer audit`, Dependabot (Lesson 3) |
| A07 | Auth Failures | No throttling, weak sessions | Phase 9 Lesson 1 controls |
| A08 | Integrity Failures | Unsigned webhooks, unverified uploads | Signature verification, signed URLs |
| A09 | Logging Failures | No audit trail, secrets in logs | Audit logging (Lesson 3), log scrubbing |
| A10 | SSRF | Fetching user-supplied URLs server-side | URL allowlists, egress rules |

The rest of this lesson goes deep on the three classics — CSRF, XSS, SQLi — plus mass assignment, because those four are where Laravel-specific knowledge pays off most.

### 3. CSRF: the Attack

Cross-Site Request Forgery abuses the browser's habit of attaching cookies to every request to a domain — regardless of which site *triggered* the request.

```
Victim (logged into hrms.acme.com; session cookie present)
   │
   │ 1. Visits evil.example (malicious ad, phishing link)
   ▼
┌─────────────────────────────────────────────────────┐
│ evil.example page contains:                         │
│ <form action="https://hrms.acme.com/bank-details"   │
│       method="POST" id="f">                         │
│   <input name="iban" value="ATTACKER_IBAN">         │
│ </form>                                             │
│ <script>document.getElementById('f').submit()</script>
└─────────────────────────────────────────────────────┘
   │ 2. Browser POSTs to hrms.acme.com
   │    ...and automatically attaches the session cookie
   ▼
hrms.acme.com: request looks authenticated.
Without CSRF protection → employee's salary account changed.
```

The attacker never reads a response and never steals the cookie — they only need the *side effect*. That's why CSRF defenses focus on state-changing verbs (POST/PUT/PATCH/DELETE), and why GET handlers must never mutate state.

### 4. Laravel's Token Verification (and Sanctum's Cookie Flow)

Laravel stores a random token in the session and requires every state-changing request to echo it — something `evil.example` cannot read (same-origin policy) and therefore cannot forge.

```blade
<form method="POST" action="/bank-details">
    @csrf   {{-- <input type="hidden" name="_token" value="..."> --}}
</form>
```

`ValidateCsrfToken` middleware (on the `web` group) compares `_token` (or the `X-CSRF-TOKEN` / `X-XSRF-TOKEN` headers) with the session token using a constant-time comparison; mismatch → HTTP 419.

For SPAs and Inertia apps the flow is header-based: Laravel sets an `XSRF-TOKEN` cookie (readable by JS, unlike the session cookie); axios automatically reflects it back as the `X-XSRF-TOKEN` header. A separate Vue SPA first calls `GET /sanctum/csrf-cookie` to receive that cookie before login. `SameSite=Lax` on the session cookie is a second, independent layer — cross-site form POSTs won't carry the cookie in modern browsers — but do not rely on it alone.

**Excluding webhook routes safely.** Stripe or a payroll provider POSTs to you without your CSRF token — those routes must be excluded, but never with a broad brush:

```php
// bootstrap/app.php
->withMiddleware(function (Middleware $middleware) {
    $middleware->validateCsrfTokens(except: [
        'webhooks/stripe',        // ✅ exact, single-purpose paths
        'webhooks/payroll/*',
    ]);
})
```

Every excluded route must authenticate by other means — verify the provider's HMAC signature:

```php
// app/Http/Middleware/VerifyStripeSignature.php (sketch)
$computed = hash_hmac('sha256', $signedPayload, config('services.stripe.webhook_secret'));

if (! hash_equals($computed, $signatureFromHeader)) {
    abort(403, 'Invalid webhook signature.');
}
```

Excluding `'*'` or `'api/*'` "because 419s are annoying" removes CSRF protection from everything — the correct fix for SPA 419s is the cookie handshake, never exclusion.

### 5. XSS: Stored, Reflected, DOM

Cross-Site Scripting = attacker-controlled content executing as script in a victim's browser, inheriting their session.

| Variant | Path | HRMS example |
|---|---|---|
| **Stored** | Payload saved in DB, rendered to other users | `<script>` in a leave-request reason, shown to the approving manager |
| **Reflected** | Payload in the request, echoed in the response | Search page printing `?q=<script>...` unescaped |
| **DOM** | Client-side JS injects `location.hash`/user data into the DOM | Vue code piping a query param into `v-html` |

Blade escapes by default — `{{ $comment }}` runs `htmlspecialchars`, turning `<script>` into inert text. The escape hatch renders raw:

```blade
{{ $leaveRequest->reason }}     {{-- ✅ escaped, always safe --}}
{!! $leaveRequest->reason !!}   {{-- ❌ raw: XSS if user-influenced --}}
```

`{!! !!}` is only ever acceptable for content that is **sanitized server-side** or generated entirely by trusted code. For rich text (job descriptions, announcements), sanitize with an allowlist on write *and* ideally on render:

```php
// composer require mews/purifier  (HTMLPurifier wrapper)
$clean = Purifier::clean($request->input('description'), [
    'HTML.Allowed' => 'p,b,i,strong,em,ul,ol,li,a[href],br',
]);
```

**Vue side**: interpolation (`{{ }}`) and `v-bind` are escaped/attribute-safe. The dangerous sink is `v-html`:

```vue
<!-- ❌ DOM XSS if announcement.body ever contains user input -->
<div v-html="announcement.body" />

<!-- ✅ default rendering is escaped -->
<p>{{ announcement.body }}</p>

<!-- ✅ if rich text is a requirement: sanitize (server-side and/or DOMPurify) -->
<div v-html="sanitizedBody" />  <!-- sanitizedBody = DOMPurify.sanitize(body) -->
```

Also beware `:href` with user-supplied URLs (`javascript:` scheme) — validate scheme server-side.

**CSP overview**: a Content-Security-Policy header is the last line — even if a payload lands, the browser refuses inline/foreign script:

```
Content-Security-Policy: default-src 'self'; script-src 'self' 'nonce-{random}';
                         object-src 'none'; base-uri 'self'
```

With Vite you'll use nonces (`Vite::useCspNonce()`) so your own bundles run while injected inline script dies. Treat CSP as defense-in-depth, not a substitute for escaping.

### 6. SQL Injection: How Bindings Protect You

Injection happens when data is concatenated into query *structure*. Bindings keep data and structure separate: the driver sends the SQL template and the values independently, so a value can never become syntax.

```php
// ❌ Classic injection: email = anything' OR '1'='1
$users = DB::select("SELECT * FROM users WHERE email = '{$request->email}'");

// ✅ Parameterized — the value is data, never SQL
$users = DB::select('SELECT * FROM users WHERE email = ?', [$request->email]);

// ✅ Query Builder and Eloquent bind automatically
User::where('email', $request->email)->first();
```

The **raw danger zone** is every method with `raw` in its name: `DB::raw`, `whereRaw`, `selectRaw`, `orderByRaw`, `havingRaw`. They exist for legitimate SQL expressions — and they accept your string verbatim:

```php
// ❌ User input interpolated into a raw fragment
Invoice::whereRaw("status = '{$request->status}'")->get();

// ✅ Raw fragment with bindings — structure fixed, data bound
Invoice::whereRaw('LOWER(status) = ?', [strtolower($request->status)])->get();
```

Rule: raw methods may contain *your* SQL and `?` placeholders — never an interpolated request value.

### 7. Column-Name Injection via orderBy

Bindings protect **values**. Identifiers — column names, directions, table names — cannot be bound, so user-controlled sorting is a real injection vector even through the Query Builder:

```php
// ❌ /employees?sort=salary);DROP TABLE employees;-- or a subquery probe
Employee::orderBy($request->input('sort'), $request->input('dir'))->get();
```

`orderBy` wraps identifiers, which blunts some payloads, but subquery-based probes and error oracles remain — and `orderByRaw` has no protection at all. Whitelist, always:

```php
$sortable = ['last_name', 'department_id', 'joined_on', 'employee_code'];

$sort = in_array($request->input('sort'), $sortable, true)
    ? $request->input('sort')
    : 'last_name';

$dir = $request->input('dir') === 'desc' ? 'desc' : 'asc';

$employees = Employee::orderBy($sort, $dir)->paginate(25);
```

Or validate declaratively: `'sort' => ['sometimes', Rule::in($sortable)]`. The same rule covers user-chosen filter columns, `groupBy`, and column pickers on export screens.

### 8. Mass Assignment as a Security Issue

Mass assignment fills model attributes from an array. If the array is `$request->all()` and the model is permissive, attackers set fields you never rendered a form input for.

**Exploit walkthrough.** The `users` table has an `is_admin` column. Profile update code:

```php
// ❌ The vulnerable line
public function update(Request $request)
{
    $request->user()->update($request->all());
    return back();
}
```

The legitimate form posts `name` and `email`. The attacker opens dev tools (or uses curl):

```bash
curl -X POST https://hrms.acme.com/profile \
  -H "Cookie: laravel_session=..." -H "X-XSRF-TOKEN: ..." \
  -d "name=Dev+Kumar&email=dev@acme.com&is_admin=1"
```

If `User::$guarded = []` (or `is_admin` is fillable), the attacker is now an administrator. The same pattern elevates `salary`, `approved_by`, `tenant_id`, `status` — any column an internal process was supposed to own. This is exactly how the 2012 GitHub/Rails public-key incident worked.

Defenses, layered:

```php
// 1. Model: explicit allowlist of user-writable columns
class User extends Authenticatable
{
    protected $fillable = ['name', 'email', 'phone'];   // is_admin absent → ignored
}

// 2. Controller: pass only validated fields, never all()
$request->user()->update($request->validated());        // via a FormRequest

// 3. Privileged writes are explicit and separately authorized
$this->authorize('promote', $targetUser);
$targetUser->forceFill(['is_admin' => true])->save();
```

`$request->validated()` matters even with `$fillable`: it documents intent per endpoint and protects models someone later relaxes. In `strict()` mode (`Model::preventSilentlyDiscardingAttributes()`), discarded attributes throw in dev — enable it so mistakes surface loudly before production.

## Real-World Use Cases

- **HRMS bank-detail change**: CSRF token + `password.confirm` + email notification on change — the trio that turns the §3 attack into a non-event.
- **Leave request comments rendered to managers**: escaped by default in Vue; the one rich-text field (HR announcements) goes through Purifier with a tight allowlist.
- **ERP invoice list with sortable columns**: whitelist-validated `sort`/`dir` params; export column picker validated with `Rule::in`.
- **Employee self-service profile**: `$fillable` limited to contact fields; salary, grade, and `department_id` only writable through HR endpoints with policies.
- **Payroll provider webhook**: CSRF-excluded exact path + HMAC signature middleware + idempotency key check.

## Best Practices

| Practice | Category |
|---|---|
| Never mutate state in GET handlers | CSRF |
| Exclude only exact webhook paths from CSRF; verify HMAC on each | CSRF |
| Fix SPA 419s with the Sanctum cookie handshake, never exclusions | CSRF |
| Treat `{!! !!}` and `v-html` as code-review flags requiring justification | XSS |
| Sanitize rich text on write with an allowlist (Purifier/DOMPurify) | XSS |
| Ship a CSP with nonces as defense-in-depth | XSS |
| Interpolate nothing into raw query methods; bind with `?` | SQLi |
| Whitelist every user-controlled identifier (sort, filter, group) | SQLi |
| `$fillable` on every model; `$request->validated()` in every write path | Mass assignment |
| Enable `Model::shouldBeStrict()` in non-production | Mass assignment |
| Keep `APP_DEBUG=false` and generic error pages in production | Misconfiguration |
| Threat-model new modules before building them | Design |

## Common Mistakes

**Blanket CSRF exclusions**

```php
// ❌ Disables CSRF for the entire app surface
$middleware->validateCsrfTokens(except: ['*']);
```

```php
// ✅ Exact webhook paths only, each with signature verification
$middleware->validateCsrfTokens(except: ['webhooks/stripe']);
```

**Raw output for convenience**

```blade
{{-- ❌ "the formatting looked wrong escaped" --}}
{!! $employee->notes !!}
```

```blade
{{-- ✅ escape; if formatting is needed, render sanitized HTML from a purifier --}}
{{ $employee->notes }}
```

**Interpolated raw where clauses**

```php
// ❌ whereRaw with interpolation
Employee::whereRaw("department_id = {$request->department}")->get();
```

```php
// ✅ builder binding — no raw needed at all
Employee::where('department_id', $request->integer('department'))->get();
```

**User-controlled orderBy**

```php
// ❌ identifier injection
Invoice::orderBy($request->sort)->get();
```

```php
// ✅ whitelist
Invoice::orderBy(in_array($request->sort, ['number', 'issued_on', 'total'], true)
    ? $request->sort : 'issued_on')->get();
```

**update($request->all())**

```php
// ❌ every column in the POST body is a candidate write
$employee->update($request->all());
```

```php
// ✅ validated allowlist via FormRequest
$employee->update($request->validated());
```

## Performance Considerations

- **CSRF verification is a hash comparison** — negligible. Session I/O (already paid) dominates.
- **HTML purification is not free**: HTMLPurifier on large documents costs tens of milliseconds — sanitize on *write* (once), store clean HTML, render fast.
- **Prepared statements help performance**: drivers can cache plans for parameterized queries; bindings are the fast path as well as the safe one.
- **CSP adds header bytes only**; nonce generation is trivial. Report-only mode during rollout produces report traffic — sample it.
- **Whitelist checks (`in_array`, `Rule::in`)** are O(n) over tiny arrays — never a reason to skip them.

## Security Considerations

- **Defense in depth**: CSRF token *and* SameSite cookies; escaping *and* CSP; `$fillable` *and* validated input. Any single control will eventually be bypassed by a mistake — layers survive mistakes.
- **GET must be side-effect free**: a state-changing GET is exploitable with a bare `<img src>` and bypasses CSRF entirely.
- **Sanitize on the boundary you control**: never trust that upstream sanitized; clean on write and escape on render.
- **Identifiers are not values**: no binding protects a column name — whitelist every user-chosen identifier.
- **Assume the client is hostile**: hidden fields, disabled inputs, and JS validation are UX, not security; re-check everything server-side.
- **Fail closed**: unknown sort column → default, not error-into-raw; missing policy → deny; invalid webhook signature → 403.
- **Keep `APP_DEBUG=false` in production**: debug pages leak env vars, queries, and stack traces — an information-disclosure finding on their own.

## Hands-On Exercises

1. **CSRF live-fire (lab)**: In a throwaway app with a vulnerable POST endpoint, build an attacker page that auto-submits, confirm the exploit, then add `@csrf` and watch the 419. Write up why the token stops it.
2. **XSS hunt**: Seed a leave request whose reason contains `<script>alert(document.cookie)</script>`. Prove it's inert in `{{ }}`/Vue interpolation, then deliberately break it with `{!! !!}` and `v-html`, then fix with Purifier + DOMPurify.
3. **Injection audit**: Given a controller using `whereRaw`, `orderBy($request->sort)`, and string-concatenated `DB::select`, rewrite all three to safe forms and add a `Rule::in` whitelist for sorting. Add a test asserting a malicious `sort` param falls back to default.
4. **Mass-assignment exploit + fix**: Reproduce the `is_admin=1` privilege escalation against a `$guarded = []` model via curl, then close it with `$fillable`, `validated()`, and a separate authorized promotion path. Enable `Model::shouldBeStrict()` and observe the thrown exception.
5. **CSP rollout**: Add a report-only CSP with Vite nonces, load the app, read the violation reports, tighten to enforcing. Document which inline scripts needed nonces.

## Mini Project

**Build "HardenDesk" — a security-review harness for an HRMS module.**

Requirements checklist:

- [ ] A `LeaveRequest` CRUD module with a rich-text reason field
- [ ] CSRF enforced on all mutations; one signed webhook route excluded correctly with HMAC verification
- [ ] Reason rendered escaped everywhere; announcements field sanitized with an allowlist on write
- [ ] Sortable/filterable index with whitelist-validated `sort`, `dir`, and filter columns
- [ ] All models with explicit `$fillable`; every write uses `$request->validated()`
- [ ] `Model::shouldBeStrict()` enabled outside production
- [ ] Enforcing CSP with Vite nonces
- [ ] A `tests/Feature/SecurityTest.php` proving: CSRF 419, XSS inertness, injection fallback, mass-assignment rejection

## Enterprise Project Example

An HRMS "Employee Notes" feature — HR writes rich-text notes visible to managers — touches three OWASP categories at once:

```php
// employee_notes: id, employee_id, author_id, body_html, created_at
class StoreEmployeeNote extends FormRequest
{
    public function authorize(): bool
    {
        return $this->user()->can('note.create', $this->route('employee')); // A01
    }

    public function rules(): array
    {
        return ['body' => ['required', 'string', 'max:10000']];
    }

    public function bodyHtml(): string
    {
        return Purifier::clean($this->validated()['body'], [           // A03/XSS
            'HTML.Allowed' => 'p,br,b,i,strong,em,ul,ol,li',
        ]);
    }
}

class EmployeeNoteController extends Controller
{
    public function store(StoreEmployeeNote $request, Employee $employee)
    {
        $note = $employee->notes()->create([                           // mass-assignment safe
            'author_id' => $request->user()->id,                       // server-set, not from input
            'body_html' => $request->bodyHtml(),
        ]);

        AuditLog::record('note.created', $note, $request->user());     // A09
        return back();
    }
}
```

```vue
<!-- Rendering: body_html is already sanitized server-side; still prefer explicit intent -->
<article v-html="note.body_html" />   <!-- acceptable ONLY because Purifier ran on write -->
```

`author_id` is set from the authenticated user, never the request; the policy authorizes; Purifier neutralizes XSS; the audit log satisfies A09. One feature, four controls, each mapped to a category an auditor will name.

## Interview Questions

1. **How does Laravel's CSRF protection actually work?**
   A per-session random token is embedded in forms (`@csrf`) or sent via the `X-XSRF-TOKEN` header from the `XSRF-TOKEN` cookie; `ValidateCsrfToken` compares it to the session token in constant time on state-changing requests. A cross-site attacker can't read the token (same-origin policy), so can't forge it.

2. **Why can't you just exclude `api/*` from CSRF to fix SPA 419s?**
   That strips CSRF from your whole API. The real fix is the Sanctum stateful cookie handshake (`/sanctum/csrf-cookie`) so the SPA sends a valid token. Only exact, signature-verified webhook paths belong in the exclusion list.

3. **Difference between stored, reflected, and DOM XSS?**
   Stored: payload persists in the DB and hits other users. Reflected: payload in the request is echoed back in the response. DOM: client-side JS writes untrusted data into the DOM (e.g. `v-html`). All three run attacker script with the victim's privileges.

4. **When is `{!! !!}` or `v-html` acceptable?**
   Only for HTML that was sanitized server-side with an allowlist (or generated by fully trusted code). User-influenced content must be purified on write and ideally sanitized again on render.

5. **How do bindings prevent SQL injection, and where do they stop protecting you?**
   Bindings send SQL structure and values separately so a value can't become syntax. They protect *values* only — identifiers (column names, sort directions) can't be bound, so user-controlled `orderBy`/`groupBy` needs an explicit whitelist.

6. **Walk through a mass-assignment privilege escalation.**
   A permissive model (`$guarded = []`) updated from `$request->all()` lets an attacker POST an extra field like `is_admin=1`. The framework fills it because nothing forbids it. Defenses: `$fillable` allowlist, `$request->validated()`, and server-set privileged fields via explicit, authorized code.

7. **What does a CSP buy you and what are its limits?**
   It instructs the browser to refuse inline/foreign scripts, containing an XSS payload even if one lands. Limits: it's defense-in-depth (not a replacement for escaping), needs nonces/hashes to allow your own inline scripts, and misconfiguration can break the app.

8. **Why must GET requests be side-effect free?**
   GETs can be triggered cross-site by `<img>`, `<script>`, or prefetching with cookies attached and no CSRF token required — a mutating GET is trivially forgeable. State changes must use POST/PUT/PATCH/DELETE under CSRF protection.

## Laravel Documentation References

- https://laravel.com/docs/12.x/csrf
- https://laravel.com/docs/12.x/blade#displaying-data
- https://laravel.com/docs/12.x/queries
- https://laravel.com/docs/12.x/eloquent#mass-assignment
- https://laravel.com/docs/12.x/validation
- https://laravel.com/docs/12.x/sanctum#spa-authentication

## Additional Resources

- OWASP Top 10 (2021) — https://owasp.org/Top10/ — read each category's "How to Prevent"
- OWASP Cheat Sheet Series — CSRF, XSS Prevention, SQL Injection Prevention, Mass Assignment
- *Securing Laravel* by Stephen Rees-Carter — the definitive Laravel-specific security resource
- Package: `mews/purifier` (HTMLPurifier), `spatie/csp` (fluent CSP policies)
- `DOMPurify` — client-side sanitization for any unavoidable `v-html`
- PortSwigger Web Security Academy — free, hands-on labs for CSRF, XSS, SQLi
