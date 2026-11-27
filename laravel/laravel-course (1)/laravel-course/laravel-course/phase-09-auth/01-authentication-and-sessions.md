# Phase 9 · Lesson 1 — Authentication & Sessions

> **Phase 9 — Authentication & Authorization** · Estimated time: **4 hours**

## Learning Objectives

- [ ] Explain how guards and user providers cooperate in `config/auth.php`
- [ ] Trace the full session-based login flow: credentials → session → cookie → subsequent requests
- [ ] Use `Auth::attempt`, `Auth::login`, `Auth::logout`, and `Auth::logoutOtherDevices` correctly
- [ ] Implement "remember me" and understand the `remember_token` column
- [ ] Choose and configure the right session driver (file, database, redis) for an enterprise deployment
- [ ] Prevent session fixation with session regeneration and configure secure cookies
- [ ] Build a password reset flow and rate-limit login attempts
- [ ] Know what the starter kits give you and what they hide

## Why This Topic Exists

HTTP is stateless. Every request arrives with no memory of the one before it. Yet an HRMS must know that *this* request comes from HR manager Priya and not from a logged-out browser on a shared kiosk. Authentication answers "who is this?" once, then sessions carry that answer across thousands of subsequent requests without re-asking for the password.

Getting this wrong is not cosmetic. A session fixation flaw lets an attacker pre-plant a session ID and inherit a victim's login. A misconfigured cookie leaks sessions over plain HTTP. An unthrottled login form becomes a credential-stuffing target the day your company appears in a breach dump. Laravel ships hardened defaults for all of this — but you can only keep them hardened if you understand what each piece does.

## Theory

### 1. Guards and Providers: the Two Halves of Auth

`config/auth.php` wires two concepts together:

- A **guard** defines *how* users are authenticated for each request (session cookie? API token?).
- A **provider** defines *where* users come from (Eloquent model? custom LDAP directory?).

```php
// config/auth.php
'defaults' => [
    'guard' => env('AUTH_GUARD', 'web'),
    'passwords' => env('AUTH_PASSWORD_BROKER', 'users'),
],

'guards' => [
    'web' => [
        'driver' => 'session',   // HOW: session cookie
        'provider' => 'users',   // WHERE: the users provider below
    ],
],

'providers' => [
    'users' => [
        'driver' => 'eloquent',  // Eloquent-backed
        'model' => App\Models\User::class,
    ],
],
```

Multiple guards are common in enterprise apps — e.g. a separate `admin` guard backed by an `admins` table for a back-office ERP console:

```php
'guards' => [
    'web'   => ['driver' => 'session', 'provider' => 'users'],
    'admin' => ['driver' => 'session', 'provider' => 'admins'],
],

'providers' => [
    'users'  => ['driver' => 'eloquent', 'model' => App\Models\User::class],
    'admins' => ['driver' => 'eloquent', 'model' => App\Models\Admin::class],
],
```

Use a non-default guard explicitly: `Auth::guard('admin')->attempt($credentials)` and protect routes with `->middleware('auth:admin')`.

### 2. The Session-Based Login Flow

```
┌──────────┐  1. POST /login (email+password, CSRF token)   ┌───────────────┐
│  Browser │ ─────────────────────────────────────────────► │  Laravel      │
│          │                                                │               │
│          │       2. Auth::attempt() verifies hash         │  users table  │
│          │          against users.password                │  (bcrypt/     │
│          │                                                │   argon2id)   │
│          │  3. On success:                                │               │
│          │     - session ID REGENERATED (anti-fixation)   │               │
│          │     - user id stored in session payload        │ session store │
│          │                                                │ (file/db/     │
│          │  4. Response: Set-Cookie: laravel_session=abc  │  redis)       │
│          │ ◄───────────────────────────────────────────── │               │
│          │     (HttpOnly; Secure; SameSite=Lax; encrypted)│               │
│          │                                                │               │
│          │  5. GET /dashboard Cookie: laravel_session=abc │               │
│          │ ─────────────────────────────────────────────► │               │
│          │  6. StartSession middleware loads payload,     │               │
│          │     SessionGuard resolves user id → User model │               │
│          │  7. Auth::user() available everywhere          │               │
└──────────┘                                                └───────────────┘
```

Key points:

1. The cookie holds only an **encrypted session ID**, never user data.
2. The session payload (containing the user's primary key under a login key) lives server-side in the session store.
3. On every request, `StartSession` middleware hydrates the session; the `web` guard lazily resolves the user model the first time `Auth::user()` is called.

### 3. Auth Facade in Practice

```php
namespace App\Http\Controllers\Auth;

use App\Http\Controllers\Controller;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Auth;

class LoginController extends Controller
{
    public function store(Request $request): RedirectResponse
    {
        $credentials = $request->validate([
            'email' => ['required', 'email'],
            'password' => ['required'],
        ]);

        // Extra conditions are just more key-value pairs:
        $credentials['is_active'] = true;

        if (Auth::attempt($credentials, remember: $request->boolean('remember'))) {
            $request->session()->regenerate(); // MANDATORY: prevents session fixation

            return redirect()->intended('/dashboard');
        }

        return back()->withErrors([
            'email' => __('auth.failed'),
        ])->onlyInput('email');
    }

    public function destroy(Request $request): RedirectResponse
    {
        Auth::logout();

        $request->session()->invalidate();        // wipe session data
        $request->session()->regenerateToken();   // rotate CSRF token

        return redirect('/login');
    }
}
```

Other essential calls:

```php
Auth::login($user);                    // log in a known model (e.g. after registration)
Auth::loginUsingId(42);                // by primary key
Auth::once($credentials);              // authenticate for ONE request, no session
Auth::user();                          // current user or null
Auth::id();                            // current user's key or null
Auth::check();                         // bool

// Kill sessions on the user's other browsers/devices (requires the
// AuthenticateSession middleware to be enabled on the web group):
Auth::logoutOtherDevices($currentPassword);
```

`logoutOtherDevices` re-hashes the password fragment stored in each session; other devices fail the check on their next request and are logged out. Use it after password changes in your HRMS security settings page.

### 4. Remember Me

When `Auth::attempt($credentials, true)` succeeds, Laravel:

1. Generates a random `remember_token` (60 chars) and stores it on the `users` row.
2. Issues a long-lived `remember_web_*` cookie containing `id|token|password-hash-fragment`.
3. On a later visit with an expired session, `SessionGuard` silently re-authenticates from that cookie (`Auth::viaRemember()` returns `true` in that case).

Because the token is single-per-user, calling `logout()` cycles it and invalidates remember cookies everywhere. Treat "remembered" sessions as slightly less trusted: gate sensitive HRMS actions (viewing salary, changing bank details) behind `password.confirm` middleware, which forces a fresh password entry.

### 5. Password Hashing

Never store or compare plaintext. Laravel hashes via the `Hash` facade using bcrypt by default (argon2id available):

```php
// config/hashing.php
'driver' => env('HASH_DRIVER', 'bcrypt'),
'bcrypt' => ['rounds' => env('BCRYPT_ROUNDS', 12)],
```

```php
$user->password = Hash::make($request->password);   // or cast 'password' => 'hashed'
Hash::check($plain, $user->password);               // constant-time verify
Hash::needsRehash($user->password);                 // true after you raise rounds
```

The `hashed` cast on the User model means you can assign plaintext and the model hashes on write — one less place to forget `Hash::make`.

### 6. Session Drivers and Configuration

| Driver | Storage | Use when | Caveats |
|---|---|---|---|
| `file` | `storage/framework/sessions` | Local dev, single server | Useless behind a load balancer without sticky sessions |
| `database` | `sessions` table | Multi-server, want queryable sessions ("active devices" UI) | Adds a DB write per request; index `user_id` |
| `redis` | Redis | Production default for scale | Configure a dedicated connection; plan persistence/failover |
| `cookie` | Client-side (encrypted) | Almost never in enterprise | 4KB limit, payload travels every request |
| `array` | Memory | Tests only | Not persisted |

Production-critical settings in `config/session.php`:

```php
'lifetime' => env('SESSION_LIFETIME', 120),  // minutes of inactivity
'expire_on_close' => false,
'encrypt' => env('SESSION_ENCRYPT', false),  // cookie is already encrypted; this encrypts the stored payload
'secure' => env('SESSION_SECURE_COOKIE', true),   // HTTPS only — non-negotiable in prod
'http_only' => true,                              // JS cannot read the cookie
'same_site' => 'lax',                             // CSRF mitigation layer
'domain' => env('SESSION_DOMAIN'),                // set for SPA subdomains (see Sanctum lesson)
```

The `database` driver needs the migration: `php artisan session:table && php artisan migrate`. The table's `user_id` and `last_activity` columns let you build a "Browser Sessions" management panel.

### 7. Session Security: Regeneration and Fixation

**Session fixation**: an attacker obtains or sets a session ID (shared computer, leaked URL), lures the victim to log in under that ID, then reuses the same ID — now authenticated. The defense is absolute: **issue a brand-new session ID at every privilege change**.

```php
$request->session()->regenerate();       // new ID, keeps data — call on login
$request->session()->invalidate();       // new ID, flushes data — call on logout
```

Starter kits already do this; if you hand-roll auth, forgetting `regenerate()` is the classic mistake. Also enable `AuthenticateSession` so password changes invalidate other sessions:

```php
// bootstrap/app.php
->withMiddleware(function (Middleware $middleware) {
    $middleware->web(append: [
        \Illuminate\Session\Middleware\AuthenticateSession::class,
    ]);
})
```

### 8. Password Reset Flow

Laravel's password broker handles token creation, storage (hashed, in `password_reset_tokens`), expiry, and throttling.

```php
use Illuminate\Support\Facades\Password;

// 1. Request link
public function sendLink(Request $request)
{
    $request->validate(['email' => ['required', 'email']]);

    Password::sendResetLink($request->only('email'));

    // Return the SAME response for hit and miss to avoid user enumeration
    return back()->with('status', __('If that account exists, a reset link has been sent.'));
}

// 2. Consume token
public function reset(Request $request)
{
    $request->validate([
        'token' => ['required'],
        'email' => ['required', 'email'],
        'password' => ['required', 'confirmed', Password::min(12)->uncompromised()],
    ]);

    $status = Password::reset(
        $request->only('email', 'password', 'password_confirmation', 'token'),
        function ($user, $password) {
            $user->forceFill(['password' => $password])->save(); // 'hashed' cast hashes it
            $user->setRememberToken(Str::random(60));            // kill remember cookies
            event(new PasswordReset($user));
        }
    );

    return $status === Password::PASSWORD_RESET
        ? redirect()->route('login')->with('status', __($status))
        : back()->withErrors(['email' => [__($status)]]);
}
```

Broker settings live under `passwords` in `config/auth.php` (`expire` — token lifetime in minutes, `throttle` — seconds between requests per user).

### 9. Rate Limiting Login

Throttle by the **combination of username and IP** so an attacker can't lock a victim out (username-only key) or rotate IPs freely (IP-only key):

```php
use Illuminate\Cache\RateLimiting\Limit;
use Illuminate\Support\Facades\RateLimiter;
use Illuminate\Support\Str;

RateLimiter::for('login', function (Request $request) {
    $key = Str::lower($request->input('email')).'|'.$request->ip();

    return Limit::perMinute(5)->by($key)->response(
        fn () => response('Too many attempts. Try again shortly.', 429)
    );
});

// routes/web.php
Route::post('/login', [LoginController::class, 'store'])
    ->middleware(['guest', 'throttle:login']);
```

For manual control (custom lockout messages, audit events), use `RateLimiter::tooManyAttempts()` / `hit()` / `clear()` inside the controller, clearing the counter on success.

### 10. Starter Kits Overview

| Kit | Stack | What you get | Enterprise fit |
|---|---|---|---|
| Official Vue/React/Livewire starter kits (Laravel 12) | Inertia + Vue 3 / React, or Livewire | Login, registration, password reset, email verification, profile, optional WorkOS AuthKit (SSO/passkeys) | Best default for Inertia apps — this course's stack |
| Breeze (legacy) | Blade or Inertia | Minimal auth scaffolding | Fine, superseded by the new kits |
| Jetstream (legacy) | Livewire/Inertia | 2FA, browser session management, API tokens, teams | Feature-rich but opinionated |
| Fortify | Headless backend | All auth logic, no UI | Pair with fully custom frontends |

Starter kits are scaffolding, not black boxes: the controllers land in your `app/` directory. Read them once end-to-end — every security-relevant line above (regeneration, throttling, token rotation) appears in that generated code, and you own it after generation.

## Real-World Use Cases

- **HRMS employee portal**: `web` guard + database sessions so HR can force-logout a terminated employee instantly by deleting their session rows.
- **ERP back office with separate admin realm**: `admin` guard with its own `admins` provider, shorter session lifetime (30 min), and `password.confirm` on financial postings.
- **Multi-tenant SaaS**: session cookie scoped to `.app.example.com` via `SESSION_DOMAIN` so tenant subdomains share login; Redis session store shared across web nodes.
- **Payroll self-service**: `Auth::logoutOtherDevices()` invoked automatically when an employee updates their password from the security settings page.
- **Compliance (SOC 2 / ISO 27001)**: login throttling plus auth event listeners (`Login`, `Failed`, `Logout`) feeding an audit log table.

## Best Practices

| Practice | Why |
|---|---|
| Always call `session()->regenerate()` on login and `invalidate()` on logout | Kills session fixation |
| Use `redirect()->intended()` after login | Returns users to the protected page they originally requested |
| Return identical responses for valid and invalid emails in reset flows | Prevents user enumeration |
| Throttle login by email+IP composite key | Blocks stuffing without enabling victim lockout |
| Set `secure`, `http_only`, `same_site=lax` on session cookies | Baseline cookie hygiene |
| Prefer `database` or `redis` sessions in production | Load-balancer safe; enables device management UIs |
| Add `password.confirm` middleware on sensitive routes | Limits blast radius of a hijacked or remembered session |
| Listen to `Illuminate\Auth\Events\*` for audit logging | Compliance evidence with zero controller clutter |
| Use the `hashed` cast on the password attribute | Impossible to accidentally store plaintext |
| Keep guards per user-realm, not per feature | Guards model *who*; middleware and policies model *what* |

## Common Mistakes

**Forgetting session regeneration on login**

```php
// ❌ Session fixation vulnerability
if (Auth::attempt($credentials)) {
    return redirect('/dashboard');
}
```

```php
// ✅ New session ID on every privilege change
if (Auth::attempt($credentials)) {
    $request->session()->regenerate();
    return redirect()->intended('/dashboard');
}
```

**Manually comparing password hashes**

```php
// ❌ Not constant-time, bypasses rehash logic, weak algorithm
if ($user->password === md5($request->password)) { ... }
```

```php
// ✅ Let the framework verify
if (Hash::check($request->password, $user->password)) { ... }
// or simply Auth::attempt($credentials)
```

**Revealing whether an email exists**

```php
// ❌ Enumeration oracle
return back()->withErrors(['email' => 'No account found for this email.']);
```

```php
// ✅ Uniform message
return back()->withErrors(['email' => __('auth.failed')]);
```

**Throttling by IP only**

```php
// ❌ Attacker rotates IPs; offices behind NAT get collateral lockouts
Limit::perMinute(5)->by($request->ip());
```

```php
// ✅ Composite key
Limit::perMinute(5)->by(Str::lower($request->input('email')).'|'.$request->ip());
```

**Logging out without invalidating**

```php
// ❌ Session data (and CSRF token) survive
Auth::logout();
return redirect('/login');
```

```php
// ✅ Full teardown
Auth::logout();
$request->session()->invalidate();
$request->session()->regenerateToken();
return redirect('/login');
```

## Performance Considerations

- **Session driver latency is paid on every request.** `database` adds a read + write per request; index `sessions.user_id`. `redis` is typically sub-millisecond — the enterprise default.
- **`Auth::user()` is cached per request** — call it freely; only the first call hits the provider.
- **Bcrypt cost is a deliberate CPU tax.** Rounds 12 ≈ 250–300 ms on typical hardware. Fine for logins (rare); never call `Hash::make`/`check` inside loops or hot API paths.
- **Remember-me reduces hashing load** because re-auth happens via token comparison, not bcrypt.
- **Keep session payloads small** — IDs and small flags only; every mutation forces a store write.
- **Database session pruning**: expired rows accumulate; rely on the GC lottery in `config/session.php` or schedule a cleanup so the table stays lean.

## Security Considerations

- **HTTPS everywhere**: `SESSION_SECURE_COOKIE=true` in production; a session cookie sent over HTTP is a hijack waiting to happen.
- **Session fixation**: regenerate on login — never skip it in custom auth flows.
- **Credential stuffing**: throttling + `Password::uncompromised()` (checks haveibeenpwned's k-anonymity API) + optional 2FA.
- **User enumeration**: uniform errors on login, reset, and registration (consider verifying-email-style responses on register).
- **Remember cookies**: rotate `remember_token` on logout and password change; require password confirmation for sensitive actions.
- **Timing attacks**: `Hash::check` is constant-time; `Auth::attempt` also runs a dummy hash when the user is missing so response time doesn't leak account existence.
- **Do not log credentials**: scrub `password` from context in exception reporters and request logging middleware.
- **Lockout monitoring**: alert on spikes of `Illuminate\Auth\Events\Lockout` — that is a live attack signal.

## Hands-On Exercises

1. **Guard tour (warm-up)**: In a fresh Laravel 12 app, dump `config('auth')` and trace, in writing, how `Auth::user()` resolves through the `web` guard to the Eloquent provider. Add an `is_active` flag to `users` and make `Auth::attempt` respect it.
2. **Manual login controller**: Build `LoginController` (store/destroy) from scratch — validation, `attempt` with remember-me, `regenerate`, `intended`, full logout teardown. No starter kit.
3. **Database sessions + device list**: Switch to the `database` driver, migrate the sessions table, and build an Inertia page listing the user's active sessions (IP, user agent, last activity) with a "log out other devices" button using `Auth::logoutOtherDevices`.
4. **Throttled login with lockout UX**: Implement the email+IP rate limiter, surface "retry in N seconds" (from `RateLimiter::availableIn`) to the Vue form, and fire a custom `SuspiciousLoginActivity` event after 3 lockouts in an hour.
5. **Password reset, hardened**: Implement the full broker flow with enumeration-safe responses, 12-char minimum + `uncompromised()` rule, remember-token rotation, and a feature test asserting an expired token is rejected.

## Mini Project

**Build "SecureDesk Login" — the auth core for an HRMS portal.**

Requirements checklist:

- [ ] Session auth with `web` guard against an `employees`-linked `users` table
- [ ] Login form (Inertia + Vue 3) with remember-me checkbox and inline validation errors
- [ ] Session regeneration on login; invalidate + token regeneration on logout
- [ ] `database` session driver with an "Active Sessions" settings page
- [ ] "Log out other devices" flow requiring current password
- [ ] Rate limiting: 5 attempts/min per email+IP, lockout message with countdown
- [ ] Password reset flow with enumeration-safe messaging
- [ ] Auth events (`Login`, `Failed`, `Logout`, `Lockout`) written to an `auth_audit_logs` table
- [ ] Feature tests: successful login, wrong password, throttle kicks in, logout invalidates session

## Enterprise Project Example

In an HRMS, the `User` account is the login identity; the `Employee` is the HR record. Keep them separate — contractors may have employees without portal access, and service accounts have users without employees.

```php
// users: id, email, password, remember_token, is_active, last_login_at
// employees: id, user_id (nullable, unique), department_id, employee_code, joined_on

class User extends Authenticatable
{
    protected $hidden = ['password', 'remember_token'];

    protected function casts(): array
    {
        return ['password' => 'hashed', 'last_login_at' => 'datetime', 'is_active' => 'bool'];
    }

    public function employee(): HasOne
    {
        return $this->hasOne(Employee::class);
    }
}

// Listener: stamp last login + audit trail
class RecordSuccessfulLogin
{
    public function handle(Login $event): void
    {
        $event->user->forceFill(['last_login_at' => now()])->saveQuietly();

        AuthAuditLog::create([
            'user_id' => $event->user->id,
            'event' => 'login',
            'ip' => request()->ip(),
            'user_agent' => request()->userAgent(),
        ]);
    }
}
```

Offboarding an employee then becomes: set `users.is_active = false` (blocks new `attempt`s), delete their `sessions` rows (kills live sessions), and cycle `remember_token` (kills remembered browsers) — all in one `TerminateEmployeeAction`.

## Interview Questions

1. **What is the difference between a guard and a provider?**
   A guard defines how authentication state is checked per request (session, token); a provider defines where and how user records are retrieved (Eloquent model, database table). Guards consume providers.

2. **Why must you regenerate the session ID on login?**
   To prevent session fixation: if the pre-login session ID survives authentication, anyone who knew that ID (attacker who planted it) now owns an authenticated session.

3. **What does `Auth::attempt` actually do?**
   Retrieves a user via the provider using non-password credentials, verifies the password with a constant-time hash check, and on success logs the user into the session (and sets the remember cookie if requested). Returns bool.

4. **How does remember-me work and how is it invalidated?**
   A long-lived cookie stores user id + a random `remember_token` (+ password hash fragment). It is invalidated by cycling the token — which `logout()` and a proper password reset both do.

5. **When would you choose database sessions over redis?**
   When you need queryable session metadata (active device lists, force-logout by user) and your traffic doesn't justify Redis, or when Redis isn't in the stack. Redis wins on latency and scale; database wins on introspection with zero extra infrastructure.

6. **How do you safely rate-limit a login endpoint?**
   Named limiter keyed on lowercase email + IP, ~5/min, uniform 429 response; clear the counter on success. Email-only keys allow victim lockout attacks, IP-only keys are trivially rotated and punish NATed offices.

7. **What is `Auth::once` for?**
   Stateless, single-request authentication — no session or cookie is created. Useful for signed internal endpoints or basic-auth-style utilities.

8. **How does `logoutOtherDevices` work under the hood?**
   With `AuthenticateSession` middleware active, each session stores a hash fragment of the user's password. The method re-keys it for the current session and updates the password hash context so other sessions fail validation on their next request and are logged out.

## Laravel Documentation References

- https://laravel.com/docs/12.x/authentication
- https://laravel.com/docs/12.x/session
- https://laravel.com/docs/12.x/hashing
- https://laravel.com/docs/12.x/passwords
- https://laravel.com/docs/12.x/rate-limiting
- https://laravel.com/docs/12.x/starter-kits
- https://laravel.com/docs/12.x/fortify

## Additional Resources

- OWASP Session Management Cheat Sheet — canonical reference for fixation, cookie flags, timeout policy
- OWASP Authentication Cheat Sheet — enumeration, credential stuffing, lockout design
- *Securing Laravel* (securinglaravel.com) — Stephen Rees-Carter's newsletter; deep dives on Laravel auth internals
- Laracasts: "Laravel Authentication" series — watching the SessionGuard source walked through
- Package: `laragear/two-factor` or Fortify's built-in 2FA for TOTP second factors
- haveibeenpwned.com Pwned Passwords API — what `Password::uncompromised()` calls under the hood
