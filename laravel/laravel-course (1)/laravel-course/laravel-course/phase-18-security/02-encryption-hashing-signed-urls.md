# Phase 18 · Lesson 2 — Encryption, Hashing & Signed URLs

> **Phase 18 — Security** · Estimated time: **4 hours**

## Learning Objectives

- [ ] Explain the fundamental difference between encryption and hashing and choose correctly per use case
- [ ] Encrypt sensitive columns (salary, bank details) with the `Crypt` facade and `encrypted` casts
- [ ] Manage `APP_KEY` safely and understand what key rotation does and doesn't do
- [ ] Use the `Hash` facade with bcrypt vs argon2id and tune work factors sensibly
- [ ] Generate and validate signed URLs for payslip downloads, invites, and unsubscribe links
- [ ] Protect signed routes with the `signed` middleware and handle tampering/expiry
- [ ] Keep secrets out of git and manage environment configuration through CI safely

## Why This Topic Exists

Two questions look similar but demand opposite tools. "Is this the right password?" — you must *never* be able to read the stored password back, so you hash. "What is this employee's bank account number?" — payroll must read it back to pay them, so you encrypt. Confusing the two is a career-defining mistake: hash a bank number and payroll breaks; "encrypt" a password (reversibly) and a database leak hands attackers every credential.

Beyond storage, enterprises constantly need to hand someone a URL that proves "the server authorized this, and it hasn't been altered" — a payslip download link in an email, a one-click unsubscribe, a time-limited invite — without building a login for each. Signed URLs solve that with a keyed signature. And underneath all of it sits `APP_KEY`: lose control of it and every encrypted value and signed URL in the system is forfeit. This lesson makes those decisions boringly routine.

## Theory

### 1. Encryption vs Hashing

| | Encryption | Hashing |
|---|---|---|
| Reversible? | Yes, with the key | No, one-way |
| Purpose | Store data you must read back | Verify a secret without storing it |
| Key/salt | Symmetric key (`APP_KEY`) | Per-hash random salt (built in) |
| HRMS examples | Salary, IBAN, national ID, API secrets | Login passwords, security answers |
| If DB leaks | Safe *if* the key didn't leak too | Safe; only slow brute force per hash |
| Laravel tool | `Crypt`, `encrypted` casts | `Hash` (bcrypt/argon2id) |

Decision rule: **must a human or process read the original value later?** Yes → encrypt. No, you only ever compare → hash. A password you only ever *check* → hash. A bank number payroll must *use* → encrypt.

A third category — **HMAC / signatures** — is keyed hashing for integrity ("did this data arrive unaltered from someone holding the key?"). Signed URLs and webhook verification live here.

### 2. Encrypting Data: Crypt and encrypted Casts

Laravel encryption is AES-256-GCM (authenticated) keyed by `APP_KEY`. Authenticated means tampering is detected on decrypt.

```php
use Illuminate\Support\Facades\Crypt;

$cipher = Crypt::encryptString($employee->bank_account);   // opaque string
$plain  = Crypt::decryptString($cipher);                   // throws DecryptException if tampered/wrong key
```

In practice, prefer the `encrypted` cast so the model handles it transparently:

```php
class Employee extends Model
{
    protected function casts(): array
    {
        return [
            'bank_account'   => 'encrypted',
            'national_id'    => 'encrypted',
            'salary'         => 'encrypted',        // stored encrypted, used as string
            'emergency_json' => 'encrypted:array',  // encrypt a whole array/collection
        ];
    }
}

$employee->bank_account = 'AT61 1904 3002 3457 3201';  // encrypted on save
echo $employee->bank_account;                          // decrypted on access
```

Critical trade-off: **encrypted columns are opaque to the database**. You cannot `where('bank_account', $x)`, index it meaningfully, or sort by it — the ciphertext differs every time (random IV). If you must look up by an encrypted value, store a **blind index**: a separate deterministic HMAC column you *can* query.

```php
// Store both: encrypted value (to read back) + HMAC (to search by)
$employee->national_id = $plainId;                                   // encrypted cast
$employee->national_id_hash = hash_hmac('sha256', $plainId, config('app.blind_index_key'));

// Later, find without decrypting every row:
Employee::where('national_id_hash', hash_hmac('sha256', $query, config('app.blind_index_key')))->first();
```

### 3. APP_KEY Management and Rotation

`APP_KEY` (base64, 32 bytes) keys all encryption, signed URLs, and encrypted cookies. Rules:

- **Generate once per environment** with `php artisan key:generate`; never commit it; never share dev/staging/prod keys.
- **Losing it is catastrophic and irreversible**: every encrypted column and signed URL becomes undecryptable garbage. Back it up in your secrets manager, not just the server.
- **Changing it invalidates everything encrypted with the old key** — all sessions log out, all `encrypted` columns fail to decrypt, all outstanding signed URLs 403.

Laravel 12 supports graceful rotation via `APP_PREVIOUS_KEYS`:

```dotenv
APP_KEY=base64:NEW_KEY_HERE
APP_PREVIOUS_KEYS=base64:OLD_KEY_HERE
```

New writes use `APP_KEY`; decryption falls back through `APP_PREVIOUS_KEYS`. The rotation procedure:

```
1. Move current APP_KEY into APP_PREVIOUS_KEYS, set a fresh APP_KEY. Deploy.
   → new data encrypts with new key; old data still decrypts via previous key.
2. Run a re-encryption job over every encrypted column (decrypt, save → re-encrypts with new key).
3. Once nothing references the old key, remove it from APP_PREVIOUS_KEYS. Deploy.
```

```php
// Re-encryption job (chunked to avoid loading the whole table)
Employee::chunkById(500, function ($employees) {
    foreach ($employees as $employee) {
        $employee->save();   // decrypt(old) on read already happened; save re-encrypts with new key
    }
});
```

### 4. Hashing: bcrypt vs argon2id and Cost Tuning

```php
use Illuminate\Support\Facades\Hash;

Hash::make($password);                       // uses config/hashing.php default
Hash::check($plain, $hashed);                // constant-time compare
Hash::needsRehash($hashed);                  // true after you raise the work factor
```

```php
// config/hashing.php
'driver' => env('HASH_DRIVER', 'bcrypt'),
'bcrypt' => ['rounds' => env('BCRYPT_ROUNDS', 12)],
'argon'  => ['memory' => 65536, 'threads' => 1, 'time' => 4],
```

| | bcrypt | argon2id |
|---|---|---|
| Maturity | Decades, ubiquitous | Modern (PHC winner), memory-hard |
| Resists GPU/ASIC | Moderate | Strong (memory cost) |
| Tuning knob | `rounds` (cost) | `memory`, `time`, `threads` |
| Default choice | Laravel default, safe | Prefer if PHP built with libsodium and you can tune memory |

Tune so a single hash takes **~250–500 ms** on production hardware — painful for attackers, invisible to users. Re-tune as hardware improves and rehash opportunistically on login:

```php
if (Hash::check($request->password, $user->password)) {
    if (Hash::needsRehash($user->password)) {
        $user->forceFill(['password' => Hash::make($request->password)])->save();
    }
    // ...log in
}
```

Never build your own scheme (md5/sha1 + salt): they're fast, which is exactly wrong for passwords.

### 5. Signed URLs: temporarySignedRoute

A signed URL carries an HMAC signature (keyed by `APP_KEY`) over its parameters. Any tampering — changing an id, extending the expiry — invalidates the signature. No session needed, so it works from an email link.

```php
use Illuminate\Support\Facades\URL;

// Time-limited payslip download link (email it to the employee)
$url = URL::temporarySignedRoute(
    'payslips.download',
    now()->addMinutes(30),
    ['payslip' => $payslip->id]
);

// Non-expiring signed link (use sparingly — unsubscribe, invite)
$invite = URL::signedRoute('team.invite.accept', ['token' => $inviteToken]);

// Add extra bound params (they're covered by the signature)
$unsub = URL::signedRoute('newsletter.unsubscribe', ['user' => $user->id]);
```

Validating — two options:

```php
// A) Route middleware (cleanest): rejects invalid/expired with 403 automatically
Route::get('/payslips/{payslip}/download', DownloadPayslipController::class)
    ->name('payslips.download')
    ->middleware('signed');

// B) Manual check in the controller (when you need custom handling)
public function download(Request $request, Payslip $payslip)
{
    if (! $request->hasValidSignature()) {
        abort(403, 'This link is invalid or has expired.');
    }
    // ...stream the file
}
```

Signed does **not** mean authorized: anyone holding the link can use it until it expires. For payslips, still confirm the link's `payslip` belongs to the intended recipient, keep expiries short, and treat the URL as a bearer secret (it grants access by possession).

### 6. Signature Validation Middleware and Edge Cases

The `signed` middleware validates against the current absolute URL. Two production gotchas:

- **Proxies/HTTPS termination**: if the app sits behind a load balancer that terminates TLS, ensure `TrustProxies` is configured so Laravel builds the same scheme/host it signed with — otherwise every signature fails.
- **Ignoring params that change** (analytics query strings appended by mail clients): use `hasValidSignatureWhileIgnoring(['utm_source'])` or the middleware form `signed:relative` when host differences bite.

```php
Route::get('/unsubscribe/{user}', UnsubscribeController::class)
    ->name('newsletter.unsubscribe')
    ->middleware('signed');   // 403 on tamper/expiry before the controller runs
```

For expired-but-tamper-free links, catch `InvalidSignatureException` in the exception handler to render a friendly "request a new link" page instead of a bare 403.

### 7. Secrets Management: Keeping Them Out of Git

`.env` holds `APP_KEY`, DB passwords, third-party API keys — and must never enter version control.

```gitignore
# .gitignore (Laravel ships these)
.env
.env.backup
.env.production
```

```dotenv
# .env.example — committed, VALUES BLANK, documents required keys
APP_KEY=
DB_PASSWORD=
STRIPE_SECRET=
PAYROLL_WEBHOOK_SECRET=
```

Principles:

- **Commit `.env.example` (empty), never `.env`.** New devs copy and fill it.
- **Access secrets only through `config()`, never `env()` outside config files** — `php artisan config:cache` in production returns `null` for `env()` calls made in app code.
- **In CI/CD**, inject secrets as masked pipeline variables or from a vault (GitHub Actions Secrets, GitLab CI variables, AWS Secrets Manager, HashiCorp Vault); the runner writes them into the environment at deploy, never into the repo.
- **Rotate on exposure**: a secret pushed to git is compromised the instant it's pushed — rotate it, don't just delete the commit (history and forks retain it).
- **Scan for leaks**: run `gitleaks` or GitHub secret scanning in CI to catch accidental commits before merge.

```yaml
# .github/workflows/deploy.yml (sketch) — secrets come from the platform, not the repo
env:
  APP_KEY: ${{ secrets.APP_KEY }}
  DB_PASSWORD: ${{ secrets.DB_PASSWORD }}
```

## Real-World Use Cases

- **HRMS salary & bank storage**: `encrypted` casts on `salary`, `bank_account`, `national_id`; a `national_id_hash` blind index for de-duplication lookups; access further gated by policy.
- **Payslip download emails**: `temporarySignedRoute` valid 30 minutes, `signed` middleware, plus an ownership check — the link expires and can't be re-pointed at another employee's payslip.
- **Team invitations (SaaS)**: `signedRoute` carrying an invite token; acceptance verifies signature then consumes a single-use DB token so the link can't be replayed.
- **One-click unsubscribe**: signed, non-expiring, user-bound URL — legally required to work without login.
- **Encrypted third-party credentials**: a tenant's outbound SMTP/API secrets stored with `encrypted` casts, decrypted only in the queue worker that uses them.
- **Key rotation drill**: annual `APP_KEY` rotation via `APP_PREVIOUS_KEYS` + re-encryption job as a compliance control.

## Best Practices

| Practice | Why |
|---|---|
| Hash passwords, encrypt readable secrets — never swap them | Reversibility must match the use case |
| Use `encrypted` casts over manual `Crypt` calls | Transparent, consistent, harder to forget |
| Add a blind-index HMAC column for any encrypted value you must search | Encrypted columns can't be queried |
| Back up `APP_KEY` in a secrets manager | Loss is irreversible data destruction |
| Rotate keys with `APP_PREVIOUS_KEYS` + re-encryption job, then drop the old key | Zero-downtime rotation |
| Tune hash cost to ~250–500 ms; rehash on login with `needsRehash` | Stays ahead of hardware |
| Prefer `signed` middleware; keep expiries short | Automatic rejection, limited exposure window |
| Treat signed URLs as bearer secrets + add ownership checks | Signed ≠ authorized |
| Never call `env()` outside config files | Breaks under `config:cache` |
| Commit `.env.example` only; scan for leaked secrets in CI | Keeps credentials out of history |
| Rotate any secret the moment it touches git | Push = compromise |

## Common Mistakes

**Encrypting passwords (reversible) instead of hashing**

```php
// ❌ A key leak reveals every password; also breaks Auth::attempt
$user->password = Crypt::encryptString($request->password);
```

```php
// ✅ One-way hash
$user->password = Hash::make($request->password);  // or the 'hashed' cast
```

**Querying an encrypted column**

```php
// ❌ Ciphertext differs every time — this never matches
Employee::where('national_id', $request->national_id)->first();
```

```php
// ✅ Query the blind-index HMAC, decrypt the row you found
Employee::where('national_id_hash',
    hash_hmac('sha256', $request->national_id, config('app.blind_index_key')))->first();
```

**Treating a signed URL as authorization**

```php
// ❌ Valid signature, but nothing stops employee A opening employee B's payslip link
Route::get('/payslips/{payslip}/download', fn (Payslip $p) => $p->stream())
    ->middleware('signed');
```

```php
// ✅ Signature AND ownership
public function download(Request $request, Payslip $payslip)
{
    abort_unless($request->hasValidSignature(), 403);
    abort_unless($payslip->employee->user_id === $request->user()?->id, 403);
    return $payslip->stream();
}
```

**Rolling your own hashing**

```php
// ❌ Fast hash + reused salt = crackable in bulk
$hash = sha1($password . 'staticsalt');
```

```php
// ✅ Adaptive, per-hash salt, constant-time verify
$hash = Hash::make($password);
```

**Reading secrets via env() in app code under config:cache**

```php
// ❌ Returns null once config is cached in production
$key = env('PAYROLL_WEBHOOK_SECRET');
```

```php
// ✅ Route it through config
// config/services.php: 'payroll' => ['webhook_secret' => env('PAYROLL_WEBHOOK_SECRET')]
$key = config('services.payroll.webhook_secret');
```

## Performance Considerations

- **Encrypted columns cost CPU on every read/write** and inflate storage (~1.3x + IV/tag overhead). Encrypt only genuinely sensitive fields, not entire tables.
- **No indexing on ciphertext**: filtering/sorting encrypted columns forces full decryption in PHP. Blind-index HMAC columns restore O(log n) lookups for exact matches (never ranges).
- **Hashing is deliberately slow** (250–500 ms): keep it on auth paths only. Never hash in loops, list rendering, or per-row transforms.
- **Signed URL generation and validation are single HMAC operations** — cheap; sign freely.
- **Re-encryption jobs are I/O + CPU heavy**: chunk (`chunkById`), queue them, run off-peak, and monitor — a naive `Employee::all()` on a large table exhausts memory.
- **`config:cache` in production** eliminates per-request `.env` parsing — a real latency win, and the reason `env()` in app code returns null there.

## Security Considerations

- **The key is the crown jewel**: encryption is only as safe as `APP_KEY`. Store it in a secrets manager with tight access; a DB dump plus a leaked key equals plaintext.
- **Authenticated encryption catches tampering**: `DecryptException` on read may signal corruption *or* an attack — log and alert, don't silently swallow it.
- **Blind-index keys are separate secrets**: use a distinct key from `APP_KEY` so a blind-index leak doesn't weaken primary encryption, and rotate them too.
- **Signed ≠ authenticated ≠ authorized**: a signature proves integrity and server origin, not identity. Add ownership checks and short expiries; assume links get forwarded.
- **Password hashes still need protection**: slow hashing buys time, not immunity. Combine with breach-check (`Password::uncompromised()`), throttling, and 2FA.
- **Secrets in logs/exceptions**: scrub `password`, tokens, and decrypted values from log context and error reports; `APP_DEBUG=false` in production.
- **Rotate on personnel change**: when someone with production access leaves, rotate shared secrets and consider an `APP_KEY` rotation for high-sensitivity systems.

## Hands-On Exercises

1. **Encrypt & search**: Add `encrypted` casts to `Employee` for `bank_account` and `national_id`, plus a `national_id_hash` blind index. Prove you can find an employee by national ID without decrypting the whole table, and that a direct `where` on the encrypted column returns nothing.
2. **Key rotation drill**: With seeded encrypted data, perform a full `APP_KEY` rotation using `APP_PREVIOUS_KEYS` and a chunked re-encryption job. Verify old rows decrypt throughout, then remove the previous key and confirm everything still reads.
3. **Cost tuning**: Benchmark `Hash::make` at bcrypt rounds 10/12/14 and argon2id at two memory settings on your target hardware. Pick values landing near 300 ms and justify the choice. Implement opportunistic rehash on login.
4. **Signed payslip flow**: Build `temporarySignedRoute` payslip links (30-min expiry), protect with `signed` middleware plus an ownership check, and write feature tests for valid, expired, tampered-id, and wrong-owner cases.
5. **Secret hygiene**: Add `gitleaks` to a CI workflow, commit a fake secret to a branch, watch it fail, and document the rotate-not-delete response. Move a hard-coded API key into `config()` and confirm it survives `config:cache`.

## Mini Project

**Build "VaultDesk" — sensitive-data handling for an HRMS employee record.**

Requirements checklist:

- [ ] `Employee` with `encrypted` casts on `salary`, `bank_account`, `national_id`, `emergency_contacts` (array)
- [ ] Blind-index `national_id_hash` (separate key) enabling exact-match lookup and duplicate detection
- [ ] Passwords hashed via the `hashed` cast; login performs opportunistic rehash
- [ ] Payslip download via `temporarySignedRoute` + `signed` middleware + ownership check
- [ ] Non-expiring signed unsubscribe link, user-bound, single-use token consumed on accept
- [ ] `APP_KEY` rotation command using `APP_PREVIOUS_KEYS` + queued chunked re-encryption
- [ ] `.env.example` documenting every required secret; `config()` access only; CI secret scan
- [ ] Tests: encryption round-trip, blind-index lookup, signed-link matrix, rehash-on-login

## Enterprise Project Example

An HRMS payroll module storing bank details and issuing payslip links:

```php
// employees: id, user_id, department_id, salary(enc), bank_account(enc),
//            national_id(enc), national_id_hash(indexed)
class Employee extends Model
{
    protected function casts(): array
    {
        return [
            'salary'       => 'encrypted',
            'bank_account' => 'encrypted',
            'national_id'  => 'encrypted',
        ];
    }

    public function setNationalIdAttribute($value): void
    {
        $this->attributes['national_id'] = $value;  // encrypted cast handles storage
        $this->attributes['national_id_hash'] =
            hash_hmac('sha256', $value, config('security.blind_index_key'));
    }
}

class PayslipLinkService
{
    public function forEmployee(Payslip $payslip): string
    {
        return URL::temporarySignedRoute(
            'payslips.download',
            now()->addMinutes(30),
            ['payslip' => $payslip->id, 'employee' => $payslip->employee_id],
        );
    }
}

// routes/web.php
Route::get('/payslips/{payslip}/download', DownloadPayslipController::class)
    ->name('payslips.download')
    ->middleware(['auth', 'signed']);   // signed link AND authenticated session
```

```php
class DownloadPayslipController extends Controller
{
    public function __invoke(Request $request, Payslip $payslip): StreamedResponse
    {
        abort_unless($payslip->employee->user_id === $request->user()->id, 403);

        return Storage::disk('payslips')->download($payslip->path);
    }
}
```

Salary and bank details rest encrypted; national ID is encrypted yet still deduplicable via its blind index; payslip links expire in 30 minutes and enforce both signature and ownership. Each control maps to an audit question: "How is PII protected at rest?" (encryption), "Can links be forwarded to steal payslips?" (short expiry + ownership), "Where are keys kept?" (secrets manager).

## Interview Questions

1. **Encryption vs hashing — how do you decide?**
   Ask whether the original value must be readable later. Yes → encrypt (reversible, keyed). No, you only compare → hash (one-way). Passwords hash; bank numbers encrypt.

2. **Why can't you query an `encrypted` column, and what's the fix?**
   Each encryption uses a random IV, so ciphertext differs every time and equality never matches. Store a deterministic HMAC (blind index) in a separate indexed column and query that.

3. **What happens if you change `APP_KEY`, and how do you rotate safely?**
   All data encrypted with the old key becomes undecryptable and signed URLs/sessions invalidate. Rotate with `APP_PREVIOUS_KEYS`: new key encrypts new writes, old key still decrypts, run a re-encryption job, then drop the old key.

4. **bcrypt vs argon2id — when and how do you tune?**
   bcrypt is the mature default (tune `rounds`); argon2id is memory-hard and GPU-resistant (tune memory/time) when libsodium is available. Target ~250–500 ms per hash and rehash on login via `needsRehash`.

5. **Does a valid signed URL mean the request is authorized?**
   No. It proves integrity and server origin only. Anyone holding the link can use it until expiry, so add ownership/authorization checks and keep lifetimes short.

6. **How does a signed URL detect tampering?**
   The URL includes an HMAC signature (keyed by `APP_KEY`) over its path, params, and expiry. Changing any of them changes the expected signature, so validation fails with a 403.

7. **Why must you avoid `env()` outside config files?**
   In production `php artisan config:cache` serializes config and stops loading `.env`; `env()` calls in app code then return null. Read everything through `config()`.

8. **A secret was pushed to git — what now?**
   Consider it compromised immediately and rotate it (new value everywhere). Deleting the commit is insufficient — history, forks, and clones retain it. Add secret scanning to prevent recurrence.

## Laravel Documentation References

- https://laravel.com/docs/12.x/encryption
- https://laravel.com/docs/12.x/hashing
- https://laravel.com/docs/12.x/urls#signed-urls
- https://laravel.com/docs/12.x/eloquent-mutators#encrypted-casting
- https://laravel.com/docs/12.x/configuration#environment-configuration

## Additional Resources

- OWASP Cryptographic Storage Cheat Sheet — algorithm choices, key management
- OWASP Password Storage Cheat Sheet — argon2id/bcrypt parameters, current guidance
- *Securing Laravel* — encryption casts, key rotation, and signed-URL chapters
- Paragon Initiative: "Building Searchable Encrypted Databases" — the blind-index pattern in depth
- Package: `gitleaks`, `trufflehog` — secret scanning in CI
- HashiCorp Vault / AWS Secrets Manager docs — production secret storage and rotation
