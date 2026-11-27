# Phase 9 · Lesson 2 — Sanctum & API Authentication

> **Phase 9 — Authentication & Authorization** · Estimated time: **4 hours**

## Learning Objectives

- [ ] Explain Sanctum's two distinct modes and when each applies
- [ ] Configure SPA cookie-based auth: stateful domains, CORS, and the CSRF cookie handshake
- [ ] Trace the full SPA login flow (CSRF cookie → login → session cookie → XSRF header)
- [ ] Issue, scope, expire, and revoke personal access tokens with abilities
- [ ] Implement a mobile-app token flow with device-named tokens
- [ ] Choose between Sanctum, Passport, and JWT with defensible reasoning
- [ ] Protect routes with `auth:sanctum` and check abilities in middleware
- [ ] Test token- and cookie-authenticated endpoints with `Sanctum::actingAs`

## Why This Topic Exists

Session cookies work beautifully for same-origin browser apps — but the moment your Vue SPA lives on `app.example.com` while the API lives on `api.example.com`, or a mobile app needs to call your HRMS API, plain session auth stops being enough. Historically teams reached for OAuth2 servers or JWT libraries, inheriting enormous complexity (token signing, refresh rotation, key management) for what is usually a simple need: "let my own frontend and my own mobile app talk to my own API."

Sanctum exists to solve exactly that, two ways: it lets your first-party SPA keep using Laravel's battle-tested session cookies (with CSRF protection intact), and it provides lightweight database-backed API tokens for mobile apps and third-party integrations. Understanding which mode you are in — and never mixing their mental models — is the core skill of this lesson.

## Theory

### 1. The Two Modes, Side by Side

| | SPA cookie mode | API token mode |
|---|---|---|
| Credential on the wire | Encrypted session cookie | `Authorization: Bearer <token>` header |
| Server state | Session (redis/database) | `personal_access_tokens` row |
| CSRF protection needed | Yes (cookie is auto-sent) | No (header is never auto-sent) |
| Who uses it | Your own SPA / Inertia app on a first-party domain | Mobile apps, CLIs, third-party integrations |
| Revocation | Kill the session | Delete the token row |
| Scoping | Full user powers | Per-token abilities |

One golden rule: **a first-party SPA on your own (sub)domain should use cookie mode, not tokens**. Tokens in a browser must live in JS-readable storage, which makes them XSS-stealable; the HttpOnly session cookie is not.

An Inertia.js app is even simpler: it is served *by* Laravel on the same origin, so it is plain session auth from Lesson 1 — Sanctum's stateful mode matters when you split a standalone Vue SPA from the API, and its token mode matters for mobile/integrations.

### 2. SPA Cookie Mode: Configuration

Three pieces must agree — stateful domains, CORS, and the session cookie domain:

```php
// config/sanctum.php
'stateful' => explode(',', env(
    'SANCTUM_STATEFUL_DOMAINS',
    'localhost,127.0.0.1,app.example.com'
)),
```

```php
// config/cors.php
'paths' => ['api/*', 'login', 'logout', 'sanctum/csrf-cookie'],
'allowed_origins' => [env('FRONTEND_URL', 'https://app.example.com')],
'supports_credentials' => true,   // REQUIRED: allows cookies cross-origin
```

```dotenv
# .env — cookie must be valid for both app. and api. subdomains
SESSION_DOMAIN=.example.com
SANCTUM_STATEFUL_DOMAINS=app.example.com
SESSION_SECURE_COOKIE=true
```

And the frontend must send credentials:

```ts
// axios bootstrap in the Vue SPA
axios.defaults.withCredentials = true;
axios.defaults.withXSRFToken = true;   // send X-XSRF-TOKEN from the XSRF-TOKEN cookie
axios.defaults.baseURL = 'https://api.example.com';
```

`statefulApi()` in `bootstrap/app.php` enables the middleware that makes requests from stateful domains use session auth:

```php
->withMiddleware(function (Middleware $middleware) {
    $middleware->statefulApi();
})
```

### 3. SPA Login Flow — the CSRF Cookie Handshake

```
Vue SPA (app.example.com)                 Laravel API (api.example.com)
        │                                          │
        │ 1. GET /sanctum/csrf-cookie              │
        │ ────────────────────────────────────────►│
        │ 2. Set-Cookie: XSRF-TOKEN=...            │  (plus laravel_session)
        │ ◄────────────────────────────────────────│
        │                                          │
        │ 3. POST /login                           │
        │    Cookie: laravel_session               │
        │    X-XSRF-TOKEN: <read from cookie>      │  axios does this automatically
        │ ────────────────────────────────────────►│
        │ 4. Auth::attempt → session regenerated   │
        │    Set-Cookie: laravel_session=<new>     │
        │ ◄────────────────────────────────────────│
        │                                          │
        │ 5. GET /api/employees                    │
        │    Cookie: laravel_session               │
        │    X-XSRF-TOKEN: ...                     │
        │ ────────────────────────────────────────►│
        │ 6. EnsureFrontendRequestsAreStateful     │
        │    sees Referer/Origin in stateful list  │
        │    → session guard authenticates user    │
        │ ◄──────────────── 200 JSON ──────────────│
```

Step 1 exists because the SPA never renders a Blade form containing a CSRF token — it must fetch one. The `XSRF-TOKEN` cookie is deliberately **not** HttpOnly so axios can read it and echo it back as a header; the session cookie stays HttpOnly. A `419` response always means this handshake broke: missing `withCredentials`, wrong `SESSION_DOMAIN`, or the origin missing from `stateful`.

### 4. API Token Mode: Issuing and Using Tokens

The `User` model uses `HasApiTokens`. Tokens are random 40+ char strings; only a **SHA-256 hash** is stored in `personal_access_tokens` — the plaintext is shown exactly once.

```php
use Laravel\Sanctum\HasApiTokens;

class User extends Authenticatable
{
    use HasApiTokens, Notifiable;
}
```

```php
// Issue a token with abilities and expiry
$token = $user->createToken(
    name: 'payroll-integration',
    abilities: ['invoices:read', 'invoices:export'],
    expiresAt: now()->addDays(90),
);

return response()->json(['token' => $token->plainTextToken]); // "1|xxxxxxxx..."
```

```http
GET /api/invoices HTTP/1.1
Authorization: Bearer 1|xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
Accept: application/json
```

Checking abilities:

```php
// In a controller / policy
if ($request->user()->tokenCan('invoices:export')) { ... }

// As route middleware
Route::get('/invoices/export', ExportInvoicesController::class)
    ->middleware(['auth:sanctum', 'abilities:invoices:read,invoices:export']); // ALL required

Route::get('/invoices', ListInvoicesController::class)
    ->middleware(['auth:sanctum', 'ability:invoices:read,invoices:admin']);    // ANY suffices
```

Global expiration and pruning:

```php
// config/sanctum.php
'expiration' => 60 * 24 * 90,   // minutes; null = never (set one in enterprise!)
```

```php
// routes/console.php — delete expired token rows daily
Schedule::command('sanctum:prune-expired --hours=24')->daily();
```

### 5. Revocation

```php
// Revoke current token (e.g. "log out this device")
$request->user()->currentAccessToken()->delete();

// Revoke a specific token from a device-management screen
$request->user()->tokens()->where('id', $tokenId)->delete();

// Revoke everything (password change, offboarding)
$request->user()->tokens()->delete();
```

Because tokens are database rows, revocation is immediate and absolute — no waiting for a JWT to expire, no blocklist infrastructure.

### 6. Mobile App Token Flow

Mobile apps post credentials once, receive a token, and store it in the platform keystore (iOS Keychain / Android Keystore — never plain SharedPreferences).

```php
// routes/api.php
Route::post('/mobile/login', function (Request $request) {
    $request->validate([
        'email' => ['required', 'email'],
        'password' => ['required'],
        'device_name' => ['required', 'string', 'max:100'], // "Priya's iPhone 15"
    ]);

    $user = User::where('email', $request->email)->first();

    if (! $user || ! Hash::check($request->password, $user->password)) {
        throw ValidationException::withMessages(['email' => [__('auth.failed')]]);
    }

    return response()->json([
        'token' => $user->createToken(
            $request->device_name,
            ['leave:read', 'leave:apply', 'payslip:read'],
            now()->addDays(30),
        )->plainTextToken,
    ]);
})->middleware('throttle:6,1');
```

Naming tokens after devices gives users a self-service "Manage Devices" screen: list `$user->tokens` (name, `last_used_at`), delete to remote-logout a lost phone.

### 7. Sanctum vs Passport vs JWT

| Criterion | Sanctum | Passport | JWT (e.g. php-open-source-saver/jwt-auth) |
|---|---|---|---|
| Protocol | Custom lightweight | Full OAuth2 server | Stateless signed tokens |
| Server state | DB row per token / session | OAuth clients, auth codes, tokens | None (that's the point) |
| Instant revocation | ✅ delete row | ✅ revoke token | ❌ needs blocklist or short TTL + refresh |
| Third parties log in "with your app" | ❌ | ✅ (authorization code flow) | ❌ |
| Per-token scopes | ✅ abilities | ✅ scopes | Manual claims |
| Complexity | Low | High (keys, clients, grants) | Medium, easy to get wrong |
| Typical enterprise use | First-party SPA + mobile + partner API keys | Public API platform, "Sign in with YourApp" | Cross-service auth in polyglot microservices |

Decision rule: **Sanctum by default.** Reach for Passport only when external applications need delegated OAuth2 access on behalf of your users. Reach for JWT only when a stateless token must be verified by non-Laravel services without a shared database — and then prefer short lifetimes plus refresh rotation.

### 8. Protecting Routes and Getting the User

`auth:sanctum` is dual-mode: it authenticates via session for stateful (SPA) requests and via bearer token otherwise — one middleware for both clients.

```php
// routes/api.php
Route::middleware('auth:sanctum')->group(function () {
    Route::get('/me', fn (Request $request) => $request->user());
    Route::apiResource('leave-requests', LeaveRequestController::class);
});
```

```php
$request->user();                          // authenticated user (either mode)
$request->user()->currentAccessToken();    // token model, or TransientToken for SPA sessions
```

Note for SPA-mode requests: `tokenCan()` returns `true` for everything (a `TransientToken`), because a logged-in first-party session has full user powers — authorization there is the job of policies (next lesson), not token abilities.

### 9. Testing with Sanctum::actingAs

```php
use Laravel\Sanctum\Sanctum;

public function test_payslip_export_requires_ability(): void
{
    Sanctum::actingAs(
        User::factory()->create(),
        ['payslip:read'],                   // granted abilities
    );

    $this->getJson('/api/payslips/42/export')
        ->assertForbidden();                // lacks payslip:export

    Sanctum::actingAs(User::factory()->create(), ['payslip:export']);

    $this->getJson('/api/payslips/42/export')
        ->assertOk();
}

// Grant everything:
Sanctum::actingAs($user, ['*']);
```

For SPA-mode feature tests, plain `$this->actingAs($user)` with session auth is usually closer to reality.

## Real-World Use Cases

- **HRMS Vue SPA at `hr.acme.com` + API at `api.acme.com`**: Sanctum stateful mode; `SESSION_DOMAIN=.acme.com`; no tokens in the browser at all.
- **Employee mobile app**: device-named tokens with `leave:*` and `payslip:read` abilities, 30-day expiry, keystore storage, "Manage Devices" screen for remote logout.
- **Partner payroll provider pulling invoices**: a service-account user with a 90-day `invoices:read` token, rotated via scheduled reminder before expiry.
- **ERP internal admin CLI**: short-lived token minted by an artisan command for batch imports, revoked on completion.
- **Offboarding**: `TerminateEmployeeAction` deletes all tokens + sessions in one transaction — every device and integration loses access instantly.

## Best Practices

| Practice | Why |
|---|---|
| Cookie mode for anything running in a browser you own | HttpOnly cookies are XSS-theft-resistant; localStorage tokens are not |
| Always set a token expiration (`config/sanctum.php`) | Unexpiring credentials are audit findings waiting to happen |
| Scope every token with least-privilege abilities | A leaked `invoices:read` token can't approve leave |
| Name tokens after devices/integrations | Enables self-service revocation and audit trails |
| Schedule `sanctum:prune-expired` | Keeps `personal_access_tokens` from growing unbounded |
| Throttle token-issuing endpoints hard | They accept raw passwords — same risk as /login |
| Revoke all tokens on password change and offboarding | Tokens are independent of sessions; both must be killed |
| Lock CORS `allowed_origins` to exact frontend URLs | Wildcards with credentials are invalid anyway; explicit lists prevent mistakes |
| Send `Accept: application/json` from API clients | Clients get 401 JSON instead of a redirect to /login |

## Common Mistakes

**Storing SPA tokens in localStorage**

```ts
// ❌ XSS can read this — game over
const { data } = await axios.post('/api/token-login', creds);
localStorage.setItem('token', data.token);
```

```ts
// ✅ First-party SPA: cookie mode, no token in JS at all
await axios.get('/sanctum/csrf-cookie');
await axios.post('/login', creds);   // session cookie is HttpOnly
```

**Forgetting the CSRF cookie call before login**

```ts
// ❌ 419 CSRF token mismatch
await axios.post('/login', creds);
```

```ts
// ✅ Handshake first
await axios.get('/sanctum/csrf-cookie');
await axios.post('/login', creds);
```

**Wrong cookie/CORS pairing for subdomains**

```dotenv
# ❌ Cookie scoped to api.example.com only; SPA never authenticates
SESSION_DOMAIN=null
```

```dotenv
# ✅ Shared parent domain + exact CORS origin + credentials support
SESSION_DOMAIN=.example.com
SANCTUM_STATEFUL_DOMAINS=app.example.com
# config/cors.php: 'allowed_origins' => ['https://app.example.com'], 'supports_credentials' => true
```

**Trusting `tokenCan` as authorization for SPA sessions**

```php
// ❌ TransientToken: this is ALWAYS true for cookie-authenticated SPA users
if ($request->user()->tokenCan('payslip:delete')) {
    $payslip->delete();
}
```

```php
// ✅ Real authorization via policy; abilities only limit what a TOKEN may do
Gate::authorize('delete', $payslip);
```

**Issuing wildcard, never-expiring tokens by default**

```php
// ❌ Full-power credential that lives forever
$user->createToken('integration');
```

```php
// ✅ Least privilege, bounded lifetime
$user->createToken('integration', ['invoices:read'], now()->addDays(90));
```

## Performance Considerations

- **Every bearer-token request costs one lookup** on `personal_access_tokens` (by hashed token) plus an `UPDATE` to `last_used_at`. On very hot APIs, that update becomes write pressure — Sanctum lets you customize the token model to throttle it (e.g. update at most once per minute).
- **Prune expired tokens** (`sanctum:prune-expired`) — millions of dead rows slow the auth lookup index.
- **SPA mode costs the same as session auth** (session store read) — usually cheaper than the token DB path when sessions live in Redis.
- **The `/sanctum/csrf-cookie` call is once per browser session**, not per request — don't call it before every axios request.
- **Avoid `tokens()->delete()` in request hot paths**; offboarding-style mass revocations belong in queued jobs when a user can have hundreds of tokens.

## Security Considerations

- **Token storage is the client's weakest link**: keystore on mobile, HttpOnly cookies for browsers; never localStorage, never source control, never log files.
- **Only hashes at rest**: a database dump does not expose usable tokens — but your `plainTextToken` responses must still travel over TLS only.
- **Abilities are not user authorization**: a token ability says what the *credential* may attempt; policies still decide what the *user* may touch. Enforce both on token routes.
- **Throttle `/mobile/login` and token-mint endpoints** exactly like `/login` — they accept passwords.
- **Rotate on compromise**: password change, suspected leak, and employee exit must revoke sessions *and* tokens.
- **Keep the stateful domain list tight**: adding a wildcard or a staging domain that hosts user content effectively grants that origin cookie-authenticated API access.
- **CORS is not authentication**: it protects browsers from reading cross-origin responses; curl ignores it. Never treat an origin check as an auth check.

## Hands-On Exercises

1. **Handshake autopsy**: Stand up a Vue SPA (Vite dev server) against a Laravel API on another port. Capture the `/sanctum/csrf-cookie` → `/login` → `/api/me` sequence in the network tab and annotate every cookie and header. Break `SESSION_DOMAIN` on purpose and document the failure mode.
2. **Ability-scoped tokens**: Build `POST /api/integrations/tokens` that mints tokens restricted to a submitted subset of `['invoices:read','invoices:export','employees:read']`, rejecting unknown abilities. Protect an export route with the `abilities` middleware.
3. **Device manager**: Create the mobile login endpoint (device_name, throttled) plus a "Manage Devices" Inertia page listing tokens with `last_used_at`, each deletable. Deleting the current device's token must log that device out on its next call.
4. **Revocation matrix test**: Write feature tests proving that (a) password change revokes all tokens, (b) deleting one token leaves others working, (c) expired tokens 401 even before pruning runs.
5. **Passport decision memo**: Given a scenario — "external vendors want their apps to access customer HRMS data with customer consent" — write a one-page recommendation (Sanctum vs Passport) citing the comparison criteria from this lesson.

## Mini Project

**Build "FieldForce API" — token auth for an HRMS mobile companion app.**

Requirements checklist:

- [ ] `POST /api/mobile/login` issuing device-named tokens with `leave:read`, `leave:apply`, `payslip:read` abilities and 30-day expiry
- [ ] Throttle: 6 attempts/min per email+IP; enumeration-safe error message
- [ ] `GET /api/me`, `GET /api/leave-requests`, `POST /api/leave-requests` behind `auth:sanctum` + ability middleware
- [ ] `DELETE /api/mobile/logout` revoking only the current token
- [ ] Devices screen endpoint: list tokens (name, last_used_at, expires_at), delete by id
- [ ] Global expiration configured; `sanctum:prune-expired` scheduled
- [ ] Password-change listener revoking all tokens
- [ ] Test suite using `Sanctum::actingAs` covering ability grants and denials

## Enterprise Project Example

A SaaS HRMS exposes the same API to its own SPA (cookie mode) and to partner integrations (token mode). Partner access is modeled as service-account users per tenant:

```php
// tenants: id, name, ...
// users: id, tenant_id, email, is_service_account
// personal_access_tokens: tokenable_id -> users.id, name, abilities, expires_at

class ProvisionPartnerToken
{
    public function __invoke(Tenant $tenant, string $partnerName, array $abilities): string
    {
        $serviceUser = User::firstOrCreate(
            ['tenant_id' => $tenant->id, 'email' => "svc+{$partnerName}@{$tenant->slug}.internal"],
            ['name' => "Service: {$partnerName}", 'is_service_account' => true,
             'password' => Str::password(64)],
        );

        // One live token per partner: revoke, then reissue
        $serviceUser->tokens()->where('name', $partnerName)->delete();

        return $serviceUser->createToken(
            $partnerName,
            $abilities,                     // e.g. ['employees:read', 'invoices:read']
            now()->addDays(90),
        )->plainTextToken;
    }
}
```

Every API route then layers three checks: `auth:sanctum` (identity), ability middleware (credential scope), and a policy that confirms the resource belongs to the token owner's `tenant_id` (authorization). The tenant scoping is what stops Partner A's token reading Partner B's employees — abilities alone cannot do that.

## Interview Questions

1. **What are Sanctum's two modes and when do you use each?**
   Cookie-based SPA auth (session + CSRF, for first-party browser apps on stateful domains) and bearer API tokens (for mobile apps, CLIs, integrations). Browser-owned first-party frontends should use cookies; everything else uses tokens.

2. **Why is `/sanctum/csrf-cookie` needed before SPA login?**
   The SPA has no server-rendered form, so it must obtain a CSRF token. The endpoint sets the `XSRF-TOKEN` cookie, which axios reflects as the `X-XSRF-TOKEN` header, letting `ValidateCsrfToken` verify the request.

3. **How are Sanctum tokens stored and why?**
   As SHA-256 hashes in `personal_access_tokens`; the plaintext is returned once at creation. A database leak therefore doesn't yield usable credentials.

4. **What is a `TransientToken` and what trap does it create?**
   The pseudo-token attached when `auth:sanctum` authenticates via session. `tokenCan()` returns true for every ability on it, so ability checks must never substitute for policy authorization on SPA requests.

5. **Sanctum vs Passport in one sentence each?**
   Sanctum: lightweight first-party auth (SPA cookies + simple tokens). Passport: a full OAuth2 authorization server for third-party delegated access. Choose Passport only when external apps act on behalf of your users.

6. **Why are JWTs hard to revoke and how does Sanctum avoid that?**
   JWTs are validated by signature alone, so a stolen one is valid until expiry unless you add a server-side blocklist — which reintroduces state. Sanctum tokens are database rows: delete the row, access dies instantly.

7. **How would you secure the token endpoint for a mobile app?**
   Validate credentials with enumeration-safe errors, throttle by email+IP, require a device_name, issue least-privilege abilities with an expiry, and deliver only over TLS. Store client-side in Keychain/Keystore.

8. **What three configs must align for cross-subdomain SPA auth?**
   `SANCTUM_STATEFUL_DOMAINS` containing the SPA origin, `SESSION_DOMAIN` set to the shared parent domain, and CORS with exact `allowed_origins` plus `supports_credentials: true` (and `withCredentials` on the client).

## Laravel Documentation References

- https://laravel.com/docs/12.x/sanctum
- https://laravel.com/docs/12.x/passport
- https://laravel.com/docs/12.x/authentication
- https://laravel.com/docs/12.x/routing#rate-limiting
- https://laravel.com/docs/12.x/http-tests

## Additional Resources

- OWASP: Token storage guidance in the HTML5 Security Cheat Sheet (localStorage vs cookies)
- *Securing Laravel* newsletter — issues on Sanctum internals and SPA auth pitfalls
- Laracasts: "Laravel API Authentication with Sanctum" course
- Sanctum source (`Guard::__invoke`) — read it; the dual-mode logic is under 100 lines
- RFC 6749 (OAuth2) — skim to understand what Passport implements and Sanctum deliberately doesn't
- Package: `laravel/passport` for OAuth2; `php-open-source-saver/jwt-auth` if JWT is externally mandated
