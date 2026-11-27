# Phase 1 · Lesson 2 — Configuration, .env, Artisan & Composer

> **Phase 1 — Laravel Fundamentals** · Estimated time: **4 hours**

## Learning Objectives

- [ ] Explain how Laravel's configuration system layers `config/*.php` over environment variables
- [ ] Use `config:cache` correctly and explain why `env()` must never be called outside `config/`
- [ ] Manage per-environment configuration and secrets for dev, staging, and production
- [ ] Use the essential built-in Artisan commands fluently and write custom commands with arguments, options, and progress output
- [ ] Read any `composer.json`, explain PSR-4 autoloading, semver constraints, and `require` vs `require-dev`
- [ ] Choose the right Laravel global helper for a task and know when helpers hurt testability

## Why This Topic Exists

The same codebase must run on a developer's laptop, a CI runner, a staging server, and a production cluster — each with different databases, mail drivers, API keys, and debug settings. Hard-coding any of those values makes the code environment-specific and turns every deploy into a search-and-replace exercise; committing secrets to git is a breach waiting to happen.

Laravel's answer is a three-layer system: **environment variables** (differ per machine, never committed) feed **config files** (committed, structured, cacheable), which the app reads through **`config()`**. Artisan is the operational surface for that app — migrations, caches, queues, scheduled jobs — and Composer is the supply chain that assembles the framework and packages deterministically. An enterprise team that is fuzzy on any of these three ships stale config, leaked secrets, or "works on my machine" dependency drift.

## Theory

### 1. The configuration system

Every file in `config/` returns an array. Values are read with dot notation:

```php
config('database.connections.mysql.host');
config('services.slack.webhook_url');
config('hrms.leave.max_carry_forward_days', 10); // default fallback
```

Custom enterprise config file:

```php
// config/hrms.php
return [
    'leave' => [
        'annual_quota_days' => env('HRMS_ANNUAL_QUOTA', 20),
        'max_carry_forward_days' => env('HRMS_MAX_CARRY_FORWARD', 10),
        'approval_levels' => 2,
    ],
    'payroll' => [
        'lock_day_of_month' => 25,
        'currency' => env('HRMS_CURRENCY', 'USD'),
    ],
];
```

Rules that keep this system sane:

- `config/*.php` files are **committed** — they define structure and defaults.
- `.env` is **never committed** — it holds machine-specific values and secrets.
- `env()` is called **only inside `config/` files**. Application code calls `config()`.
- Runtime overrides (`config(['hrms.payroll.currency' => 'EUR'])`) affect only the current request/process — useful in tests, dangerous as an architecture.

### 2. Config caching — the rule that bites everyone

`php artisan config:cache` merges every config file into a single cached array (`bootstrap/cache/config.php`). After that, **`.env` is not read at all** — `env()` returns `null` for anything not already baked into the cache.

```
Without cache:  request → load .env → load 30 config files → config()
With cache:     request → require 1 cached array            → config()
                          (.env is IGNORED)
```

Consequences:

- Calling `env('STRIPE_KEY')` in a controller works in dev (no cache) and silently returns `null` in production (cached). This is the classic "payments broke only in prod" bug.
- Deploy scripts must re-run `config:cache` after every release or `.env` change.
- `php artisan config:clear` removes the cache; `config:cache` clears then rebuilds.

### 3. Environment variables & .env best practices

```dotenv
# .env — local development (never committed)
APP_NAME="Acme HRMS"
APP_ENV=local
APP_KEY=base64:GENERATED_BY_key:generate
APP_DEBUG=true
APP_URL=http://hrms.test

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_DATABASE=hrms
DB_USERNAME=hrms
DB_PASSWORD=secret

QUEUE_CONNECTION=redis
CACHE_STORE=redis
SESSION_DRIVER=redis

STRIPE_KEY=sk_test_xxx
HRMS_ANNUAL_QUOTA=20
```

Per-environment strategy:

| Environment | Source of env values | APP_DEBUG | Notes |
|---|---|---|---|
| local | `.env` file, developer-owned | true | `.env.example` documents every key |
| testing | `.env.testing` + phpunit.xml overrides | true | sqlite/array drivers for speed |
| staging | Deploy tooling / secret manager | false | Mirrors production services |
| production | Secret manager (Vault, AWS SSM/Secrets Manager) or locked-down `.env` | false | Values injected at deploy, config cached |

Practices that matter at enterprise scale:

- **`.env.example` is documentation.** Every new key gets added there with a safe placeholder, in the same PR that introduces it.
- **Secrets belong in a secret manager**, not chat, not email, not git history. If a secret ever lands in git, rotate it — deleting the commit is not enough.
- **`APP_KEY` is critical**: it encrypts sessions, cookies, and `encrypt()`ed data. Losing it invalidates encrypted data; leaking it lets attackers forge cookies. Back it up like a secret, never regenerate casually in production.
- **Validate critical env at boot** (fail fast): a provider can assert that `services.stripe.secret` is non-empty when `app()->isProduction()`.

### 4. Artisan — essential built-ins

| Command | Use |
|---|---|
| `php artisan about` | Environment, cache status, drivers overview |
| `php artisan serve` | Dev server (use Herd/Sail/Valet for real work) |
| `php artisan tinker` | REPL with your app loaded — test queries, services |
| `php artisan migrate` / `migrate:rollback` / `migrate:fresh --seed` | Schema lifecycle |
| `php artisan db:seed` | Run seeders |
| `php artisan make:model Invoice -mfsc` | Model + migration, factory, seeder, controller |
| `php artisan make:controller`, `make:request`, `make:middleware`, `make:job`, `make:command`, `make:policy` | Generators |
| `php artisan route:list --except-vendor` | Inspect routing table |
| `php artisan config:cache`, `route:cache`, `view:cache`, `event:cache` | Production caches |
| `php artisan optimize` / `optimize:clear` | Run/clear all caches at once |
| `php artisan queue:work --tries=3 --max-time=3600` | Queue worker |
| `php artisan schedule:run` / `schedule:work` | Scheduler (cron entry / dev loop) |
| `php artisan down --secret="deploy-peek"` / `up` | Maintenance mode with bypass token |
| `php artisan storage:link` | Symlink public storage |
| `php artisan key:generate` | Generate APP_KEY (setup only) |

### 5. Writing custom Artisan commands

Enterprise apps run their business on custom commands: payroll runs, invoice generation, tenant provisioning.

```php
// app/Console/Commands/RunPayroll.php
namespace App\Console\Commands;

use App\Models\Tenant;
use App\Services\Payroll\PayrollRunner;
use Illuminate\Console\Command;

class RunPayroll extends Command
{
    protected $signature = 'payroll:run
                            {period : Payroll period, e.g. 2026-07}
                            {--tenant=* : Limit to specific tenant IDs}
                            {--dry-run : Calculate without persisting}';

    protected $description = 'Calculate and persist payroll for the given period';

    public function handle(PayrollRunner $runner): int
    {
        $period = $this->argument('period');

        $tenants = Tenant::query()
            ->when($this->option('tenant'), fn ($q, $ids) => $q->whereIn('id', $ids))
            ->active()
            ->get();

        if (! $this->option('dry-run') && ! $this->confirm("Run payroll {$period} for {$tenants->count()} tenants?")) {
            return self::FAILURE;
        }

        $this->withProgressBar($tenants, function (Tenant $tenant) use ($runner, $period) {
            $runner->runFor($tenant, $period, dryRun: (bool) $this->option('dry-run'));
        });

        $this->newLine();
        $this->info('Payroll run complete.');

        return self::SUCCESS;
    }
}
```

Key points:

- **Signature DSL**: `{arg}` required, `{arg?}` optional, `{arg=default}`, `{--flag}`, `{--opt=}`, `{--opt=*}` array.
- Return `self::SUCCESS` / `self::FAILURE` — exit codes drive CI and cron alerting.
- Dependencies are injected into `handle()` from the container.
- Schedule it in `routes/console.php`:

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('payroll:run '.now()->format('Y-m'))
    ->monthlyOn(25, '02:00')
    ->onOneServer()
    ->withoutOverlapping()
    ->emailOutputOnFailure(config('hrms.ops_email'));
```

### 6. Composer deep dive

**composer.json anatomy:**

```json
{
    "name": "acme/hrms",
    "type": "project",
    "require": {
        "php": "^8.3",
        "laravel/framework": "^12.0",
        "inertiajs/inertia-laravel": "^2.0",
        "spatie/laravel-permission": "^6.0"
    },
    "require-dev": {
        "fakerphp/faker": "^1.23",
        "larastan/larastan": "^3.0",
        "laravel/pint": "^1.13",
        "pestphp/pest": "^3.0"
    },
    "autoload": {
        "psr-4": {
            "App\\": "app/",
            "Database\Factories\\": "database/factories/",
            "Database\Seeders\\": "database/seeders/"
        }
    },
    "autoload-dev": {
        "psr-4": { "Tests\\": "tests/" }
    },
    "scripts": {
        "lint": "pint --test",
        "analyse": "phpstan analyse",
        "test": "pest --parallel"
    },
    "config": {
        "optimize-autoloader": true,
        "sort-packages": true
    }
}
```

**PSR-4 autoloading**: namespace prefix → base directory. `App\Services\Payroll\PayrollRunner` maps to `app/Services/Payroll/PayrollRunner.php`. Composer generates a classmap in `vendor/composer/`; class not found after adding a mapping? Run `composer dump-autoload`.

**Semver constraints:**

| Constraint | Allows | Use for |
|---|---|---|
| `^12.0` | >=12.0 <13.0 | Default — minor + patch updates |
| `~12.4` | >=12.4 <13.0 | Minimum minor version |
| `~12.4.0` | >=12.4.0 <12.5.0 | Patch updates only |
| `12.4.1` | Exactly that | Emergency pins (temporary, documented) |
| `*` / `dev-main` | Anything / branch | Never in enterprise production |

**require vs require-dev**: `require` ships to production; `require-dev` (test frameworks, static analysis, debugbar) is skipped by `composer install --no-dev`. A debug tool in `require` bloats and can weaponize production; a runtime dep in `require-dev` crashes production only.

**composer.lock is the deployment truth**: `composer install` reads the lock file (exact versions, reproducible); `composer update` re-resolves constraints and rewrites the lock. Production and CI run `install`, never `update`. The lock file is always committed.

### 7. Laravel global helpers worth knowing

| Helper | Purpose | Note |
|---|---|---|
| `config('key', $default)` | Read config | The standard way |
| `app(Service::class)` | Resolve from container | Prefer constructor injection |
| `route('employees.show', $employee)` | URL from named route | Never hard-code URLs |
| `to_route('dashboard')` | Redirect to named route | Cleaner than `redirect()->route()` |
| `now()` / `today()` | Carbon instances | Mock with `Carbon::setTestNow()` |
| `collect($items)` | Collection wrapper | Fluent array operations |
| `str($value)` / `Str::` | Fluent strings | `str($name)->slug()` |
| `abort_if($cond, 403)` | Guard clause aborts | Readable authorization guards |
| `throw_if($cond, DomainException::class)` | Conditional throw | Domain invariants |
| `retry(3, fn () => $api->call(), 100)` | Retry with backoff | Flaky external services |
| `rescue(fn () => risky(), $fallback)` | Swallow + report | Non-critical side paths |
| `once(fn () => expensive())` | Memoize per object/request | Repeated computed values |
| `logger('msg', $ctx)` / `report($e)` | Logging / exception reporting | |
| `dd()` / `dump()` | Debug output | Never commit; CI should grep-block `dd(` |

When helpers hurt: `app()` and facades inside domain classes hide dependencies. In `app/Services` and `app/Actions`, prefer constructor injection so dependencies are visible and mockable.

## Real-World Use Cases

- **Multi-tenant SaaS**: platform-level settings (Stripe keys, mail provider) live in env/config; per-tenant settings (logo, leave quotas, payroll currency) live in a `tenant_settings` table. Knowing the boundary prevents "we need a deploy to change a tenant's quota."
- **HRMS payroll operations**: `payroll:run 2026-07 --dry-run` lets finance preview a payroll before the scheduled 25th-of-month run executes `onOneServer()` across a multi-server deployment.
- **ERP deploy pipeline**: CI runs `composer install --no-dev --prefer-dist --optimize-autoloader`, then `config:cache`, `route:cache`, `view:cache`, `event:cache`, then restarts queue workers — every step exists because of how config and autoloading work.
- **CRM secret rotation**: the Stripe key rotates quarterly. Because all code reads `config('services.stripe.secret')`, rotation is: update secret manager → redeploy → `config:cache`. No code change.

## Best Practices

| Practice | Why |
|---|---|
| `env()` only in `config/`; `config()` everywhere else | Survives config caching |
| Commit `.env.example`, never `.env` | Documentation without leakage |
| Run `config:cache` + `route:cache` in every production deploy | Performance + catches closure routes early |
| `composer install` (never `update`) in CI/production | Reproducible builds from the lock file |
| Pin PHP version in `composer.json` (`"php": "^8.3"`) | Prevents platform drift between dev and prod |
| Custom commands return proper exit codes | Cron/CI alerting depends on them |
| `schedule:run` cron entry on every server + `onOneServer()` per task | HA scheduling without duplicate runs |
| Namespace custom config (`config/hrms.php`) | Avoid dumping app settings into `app.php` |
| Validate critical config at boot in production | Fail at deploy, not at first customer request |

## Common Mistakes

**❌ `env()` in application code**

```php
public function charge(Invoice $invoice)
{
    $stripe = new StripeClient(env('STRIPE_SECRET')); // null when config is cached
}
```

**✅ Config-backed access**

```php
// config/services.php: 'stripe' => ['secret' => env('STRIPE_SECRET')],
public function charge(Invoice $invoice)
{
    $stripe = new StripeClient(config('services.stripe.secret'));
}
```

---

**❌ Running `composer update` on the production server**

```bash
composer update   # rewrites composer.lock with whatever resolves today
```

**✅ Deterministic install**

```bash
composer install --no-dev --prefer-dist --optimize-autoloader
```

---

**❌ Business schedule hidden in a controller or crontab spaghetti**

```cron
0 2 25 * * php /var/www/artisan payroll:run   # undocumented, single point of drift
```

**✅ One cron entry, schedule as code**

```cron
* * * * * php /var/www/artisan schedule:run >> /dev/null 2>&1
```

```php
Schedule::command('payroll:run')->monthlyOn(25, '02:00')->onOneServer()->withoutOverlapping();
```

---

**❌ Secrets committed "temporarily"**

```dotenv
# .env.example
STRIPE_SECRET=sk_live_51Hxxxx   # real key in the example file
```

**✅ Placeholders only, real values in a secret manager**

```dotenv
STRIPE_SECRET=   # set per environment; see ops/secrets.md
```

## Performance Considerations

- **`config:cache`** eliminates ~30 file loads + `.env` parsing per request. **`route:cache`** serializes the compiled route table — the single biggest boot win for apps with hundreds of routes.
- **`composer install --optimize-autoloader`** (or `optimize-autoloader: true`) converts PSR-4 lookups into a classmap array — meaningful with 10k+ vendor classes. `--classmap-authoritative` goes further for immutable production filesystems.
- **`php artisan optimize`** runs config, route, view and event caching in one step in Laravel 12.
- **Scheduler density**: every scheduled task boots the framework. Dozens of `everyMinute()` tasks on one box add up — offload heavy tasks to queued jobs (`->onQueue()` via dispatching commands) and keep `schedule:run` thin.
- **Tinker in production**: fine for reads, but it boots a full app instance; avoid long-running tinker sessions holding DB connections.

## Security Considerations

- **`.env` exposure is the #1 Laravel breach vector.** Web root must be `public/`; block dotfiles at the web server; never leave `.env.bak` or `.env.old` in the repo or web root.
- **`APP_DEBUG=false` in production** — debug pages leak env vars, DB credentials, and query bindings.
- **Rotate any secret that touches git history**; `git filter-repo` does not un-leak a key that was ever pushed.
- **Composer supply chain**: commit `composer.lock`, run `composer audit` in CI (fails on known CVEs), prefer packages with signed releases and active maintenance; consider a private Satis/Private Packagist mirror for enterprise.
- **Artisan in production**: restrict who can SSH and run `migrate:fresh` (it drops all tables). Guard destructive commands with `->confirmToProceed()` (the `ConfirmableTrait`) which prompts in production.
- **Maintenance mode bypass secrets** (`down --secret=`) are shared URLs — rotate them after each maintenance window.

## Hands-On Exercises

1. **Config discipline sweep**: Add `config/hrms.php` with leave and payroll settings backed by env vars. Grep the codebase for `env(` outside `config/` and fix every hit. Prove correctness by running `config:cache` and re-running your test suite.
2. **Break it on purpose**: Cache config, then change `HRMS_ANNUAL_QUOTA` in `.env` and show via tinker that `config('hrms.leave.annual_quota_days')` is stale. Write the correct deploy command sequence that fixes it.
3. **Custom command**: Build `invoices:overdue-report {--days=30} {--format=table|csv}` that lists overdue invoices per customer with a progress bar, writes CSV to `storage/app/reports/`, and returns FAILURE when any invoice is >90 days overdue. Add a Pest test using `artisan()` assertions.
4. **Composer archaeology**: In a fresh Laravel app, explain each block of `composer.json` in comments; then add a package with `--dev`, move it to `require`, and inspect the `composer.lock` diff for both operations. Document what changed and why.
5. **Scheduled + observable**: Schedule the exercise-3 command daily at 06:00 with `onOneServer()`, `withoutOverlapping()`, and `emailOutputOnFailure()`. Simulate failure and verify the exit code propagates (`php artisan schedule:run; echo $?`).

## Mini Project

**Build: "Ops Console" — operational tooling for an invoicing module**

Requirements checklist:

- [ ] `config/billing.php` with tax rate, grace days, and reminder cadence — all env-backed with sane defaults
- [ ] `billing:send-reminders {--dry-run}` command: finds overdue invoices, queues reminder notifications, prints a summary table
- [ ] `billing:close-month {period}` command: locks invoices for a period inside a transaction; `--force` required in production via `ConfirmableTrait`
- [ ] Both commands scheduled appropriately in `routes/console.php` with overlap protection
- [ ] `composer.json` scripts: `lint`, `analyse`, `test` — all green in CI
- [ ] Deploy script (`deploy.sh`) with the full production sequence: install → migrate --force → caches → queue:restart
- [ ] Pest tests for both commands covering dry-run, success, and failure exit codes

## Enterprise Project Example

**ERP billing module: month-end close driven by config + Artisan.**

```sql
invoices        (id, tenant_id, customer_id, number, amount_cents, currency,
                 status, issued_on, due_on, locked_at)
billing_periods (id, tenant_id, period, closed_at, closed_by)
```

```php
// config/billing.php
return [
    'grace_days' => env('BILLING_GRACE_DAYS', 5),
    'reminder_cadence_days' => [7, 14, 30],
    'close_day' => env('BILLING_CLOSE_DAY', 1),
];

// app/Console/Commands/CloseBillingMonth.php (core of handle())
$period = $this->argument('period'); // e.g. 2026-06
if (! $this->confirmToProceed()) {
    return self::FAILURE; // production guard
}

DB::transaction(function () use ($period) {
    Invoice::query()
        ->forPeriod($period)
        ->whereNull('locked_at')
        ->update(['locked_at' => now()]);

    BillingPeriod::create([
        'period' => $period,
        'closed_at' => now(),
        'closed_by' => 'system:artisan',
    ]);
});
```

The finance team's runbook is now: "the close runs on the 1st at 02:00; to preview, run `billing:close-month 2026-06 --pretend` in staging." Operations became code — versioned, tested, and reviewable.

## Interview Questions

1. **Why must `env()` never be called outside config files?**
   Once `config:cache` runs, `.env` is not loaded and `env()` returns null. Config files are the only layer read at cache-build time; app code must go through `config()`.

2. **What exactly does `config:cache` produce and when must it be re-run?**
   A single PHP array file at `bootstrap/cache/config.php` merging all config with env values resolved. Re-run after every deploy and any `.env` change.

3. **Difference between `composer install` and `composer update`?**
   `install` reads `composer.lock` for exact versions (reproducible); `update` re-resolves constraints from `composer.json` and rewrites the lock. Production/CI use `install` only.

4. **Explain `^2.4` vs `~2.4` vs `~2.4.0`.**
   `^2.4` = >=2.4 <3.0; `~2.4` = >=2.4 <3.0 (same range for two-segment); `~2.4.0` = >=2.4.0 <2.5.0 (patch-only). `^` is the semver-friendly default.

5. **How does PSR-4 autoloading map a class to a file?**
   A namespace prefix maps to a base directory; the remainder of the FQCN becomes the sub-path. `App\Services\Payroll\PayrollRunner` → `app/Services/Payroll/PayrollRunner.php`. Composer compiles this into generated autoload files; `dump-autoload` refreshes them.

6. **How do you run a scheduled task exactly once across a multi-server fleet?**
   Cron runs `schedule:run` on every server; mark the task `->onOneServer()`, which takes an atomic cache lock (requires a shared cache store like Redis) so only the first server executes it.

7. **A queue worker keeps using old code after deploy. Why, and what's the fix?**
   Workers are long-lived processes with code loaded in memory; deploys don't affect them. Run `php artisan queue:restart` (workers finish the current job then exit; supervisor restarts them).

8. **Where do secrets live in a mature Laravel deployment?**
   In a secret manager (Vault/AWS Secrets Manager/SSM), injected into the environment or a generated `.env` at deploy time, then baked into cached config. Never in git, and any leaked secret is rotated, not just deleted.

## Laravel Documentation References

- https://laravel.com/docs/12.x/configuration
- https://laravel.com/docs/12.x/artisan
- https://laravel.com/docs/12.x/scheduling
- https://laravel.com/docs/12.x/deployment
- https://laravel.com/docs/12.x/helpers
- https://laravel.com/docs/12.x/strings
- https://laravel.com/docs/12.x/collections

## Additional Resources

- getcomposer.org documentation — autoloading, versions, and scripts chapters
- *Laravel: Up & Running* (Matt Stauffer) — configuration and Artisan chapters
- Laracasts: "Composer for Beginners" and command-line Laravel series
- semver.org — the semantic versioning specification
- Packages: `laravel/pint` (style), `larastan/larastan` (static analysis), `spatie/laravel-csp` — examples of well-structured `composer.json` files to read
- Article: "Laravel config caching pitfalls" (Laravel News) — real-world cache bugs
