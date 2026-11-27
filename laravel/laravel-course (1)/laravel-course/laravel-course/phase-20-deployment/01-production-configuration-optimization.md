# Phase 20 · Lesson 1 — Production Configuration & Optimization

> **Phase 20 — Deployment** · Estimated time: **5 hours**

## Learning Objectives

- [ ] Configure a production `.env` correctly and explain why `APP_DEBUG=false` is non-negotiable
- [ ] Choose production drivers for mail, queue, cache, and session
- [ ] Apply Laravel's optimization commands and know exactly what each caches
- [ ] Configure opcache and Composer's autoloader for production
- [ ] Sketch the nginx + php-fpm request path and tune the essentials
- [ ] Set correct storage permissions and trusted-proxy configuration behind load balancers
- [ ] Describe zero-downtime deployment anatomy (releases + symlink) as used by Envoyer/Deployer

## Why This Topic Exists

The gap between "works on staging" and "survives production" is configuration. An HRMS leaking stack traces exposes database credentials and employee data in one screenshot. A CRM without config caching wastes 30% of every request re-parsing config files. An ERP deployed by `git pull` serves half-old, half-new code to users mid-deploy — with a payroll run in flight.

Production configuration is a security boundary, a performance multiplier, and an availability guarantee at once. Laravel gives you the levers; this lesson is about setting every one of them deliberately.

## Theory

### 1. Production .env Hygiene

```dotenv
APP_NAME="Acme HRMS"
APP_ENV=production
APP_KEY=base64:...            # generated once, backed up, NEVER rotated casually (encrypted data!)
APP_DEBUG=false
APP_URL=https://hrms.acme.com

LOG_CHANNEL=stack
LOG_LEVEL=info                # not debug

DB_CONNECTION=mysql
DB_HOST=10.0.2.11             # private network address, never public
DB_DATABASE=hrms
DB_USERNAME=hrms_app          # least-privilege user: no DROP, no GRANT
DB_PASSWORD=...               # from a secret manager, injected at deploy

CACHE_STORE=redis
SESSION_DRIVER=redis
SESSION_SECURE_COOKIE=true
QUEUE_CONNECTION=redis
REDIS_HOST=10.0.2.12

MAIL_MAILER=ses               # or smtp to a transactional provider — never 'log' in prod
```

Rules:

- `.env` is **not in git** — ever. Provision it via your deploy tool or a secret manager (Vault, AWS SSM/Secrets Manager); keep a committed `.env.example` documenting every key without values.
- One `.env` per environment; no `if (env('APP_ENV') === ...)` branching in app code. Code reads `config()`, config reads `env()` — only in `config/*.php`. After `config:cache`, `env()` returns `null` everywhere else, which turns violations into immediate bugs (a feature).
- `APP_KEY` encrypts sessions, cookies, and any `encrypted` casts (salary fields!). Losing it means losing that data; rotating it requires re-encryption migration. Back it up like a database.

**Why `APP_DEBUG=true` in production is catastrophic:** the debug page renders the exception with full stack trace, source snippets, environment variables (DB passwords, API keys, `APP_KEY`), request payloads, and session data. One unhandled exception on a public route becomes a full credential disclosure — attackers deliberately trigger errors to harvest it. Automated scanners fingerprint exposed debug pages within hours of deployment. `APP_ENV=production` + `APP_DEBUG=false` renders a bare 500 page instead; details go to logs and your error tracker.

### 2. Production Drivers per Concern

| Concern | Dev default | Production choice | Why |
|---|---|---|---|
| Cache | `database`/`file` | `redis` | Sub-ms reads, atomic ops, shared across web/queue nodes |
| Session | `database`/`file` | `redis` (or `database`) | File sessions break with 2+ web servers |
| Queue | `sync` | `redis` (+ Horizon) or SQS | `sync` blocks HTTP requests on payslip PDFs |
| Mail | `log` | SES/Postmark/SMTP relay | Deliverability, bounce handling |
| Filesystem | `local` | `s3` (or NFS) | Multi-server + backup story |

The rule behind the table: **any driver backed by the local disk dies the moment you have two servers**. Sessions, cache, uploads — all must move to shared services before horizontal scaling.

### 3. Optimization Commands

```bash
composer install --no-dev --optimize-autoloader   # no dev packages, classmap authoritative
php artisan optimize                              # runs all of the below in Laravel 11/12:
#   config:cache   → bootstrap/cache/config.php   (one PHP array; .env no longer read)
#   route:cache    → compiled route table          (closures NOT allowed in routes)
#   view:cache     → precompiled Blade templates
#   event:cache    → discovered event listeners
```

| Command | What it does | Failure mode if skipped |
|---|---|---|
| `config:cache` | Merges all `config/*.php` + `.env` into one cached array | Every request re-reads ~40 files + parses `.env` |
| `route:cache` | Serializes the compiled route collection | Route registration cost per request; large apps pay 10–30 ms |
| `view:cache` | Compiles every Blade template ahead of time | First visitor to each page pays compilation |
| `event:cache` | Caches event discovery scan | Directory scan per boot |
| `optimize:clear` | Clears all of the above | Run when caches are stale/corrupt |

Critical operational fact: **caches are built per release and must be rebuilt on every deploy** — a stale `config.php` cache pointing at old values is a classic 3 a.m. incident. `php artisan optimize` belongs in the deploy script after `composer install`, before the symlink flip.

`--optimize-autoloader` (or `composer dump-autoload -o --classmap-authoritative`) converts PSR-4 runtime lookups into a generated classmap — meaningful CPU savings on large codebases, and `--no-dev` keeps faker/pest/ignition out of the production vendor tree (ignition in prod is itself an information-disclosure risk).

### 4. OPcache

PHP recompiles every file on every request unless opcache holds the compiled bytecode in shared memory.

```ini
; /etc/php/8.3/fpm/conf.d/99-opcache.ini
opcache.enable=1
opcache.memory_consumption=256        ; MB; watch opcache_get_status() for waste
opcache.max_accelerated_files=20000   ; Laravel + vendor easily exceeds the 10k default
opcache.validate_timestamps=0         ; NEVER stat files in prod — deploys restart fpm instead
opcache.interned_strings_buffer=16
opcache.jit=off                       ; JIT rarely helps typical Laravel workloads; measure first
```

`validate_timestamps=0` is the big one: PHP never checks mtimes, so file changes are invisible until `php-fpm` reloads — which is exactly what you want with atomic symlink deploys (`sudo systemctl reload php8.3-fpm` as the final deploy step). Also enable `opcache.enable_cli=1` only if long-running CLI workers benefit; queue workers hold code in memory anyway.

### 5. Server Stack: nginx + php-fpm

```
Browser
   │ HTTPS 443
   ▼
┌─────────────┐   static?  ┌──────────────────────────┐
│    nginx     │──────────▶│ /public assets (css/js)  │  served directly, far-future cache
│  (TLS, gzip) │           └──────────────────────────┘
│              │   *.php / everything else
│              │──────────────────┐ FastCGI (unix socket)
└─────────────┘                   ▼
                        ┌───────────────────┐      ┌────────────┐
                        │  php-fpm pool      │────▶│  MySQL      │
                        │  (N worker procs)  │────▶│  Redis      │
                        │  opcache shared    │      └────────────┘
                        └───────────────────┘
```

```nginx
server {
    listen 443 ssl http2;
    server_name hrms.acme.com;
    root /var/www/hrms/current/public;      # note: current symlink, and ONLY /public

    index index.php;
    charset utf-8;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        fastcgi_pass unix:/run/php/php8.3-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;  # realpath: opcache + symlink safety
        include fastcgi_params;
    }

    location ~ /\.(?!well-known).* { deny all; }   # block .env, .git, dotfiles
    client_max_body_size 20m;                       # match php upload_max_filesize
}
```

php-fpm pool sizing (`/etc/php/8.3/fpm/pool.d/www.conf`):

```ini
pm = dynamic
pm.max_children = 40        ; ≈ (RAM available for PHP) / (avg worker RSS, e.g. 60–90MB)
pm.start_servers = 8
pm.min_spare_servers = 4
pm.max_spare_servers = 12
pm.max_requests = 1000      ; recycle workers to cap slow leaks
request_terminate_timeout = 60s
```

Two essentials people get wrong: the web root must be `public/` (never the project root — that exposes `.env`), and `SCRIPT_FILENAME` must use `$realpath_root` so opcache keys resolve through the deploy symlink to the real release path.

### 6. Storage Permissions

Only two trees need to be writable by the fpm user: `storage/` and `bootstrap/cache/`.

```bash
cd /var/www/hrms/current
sudo chown -R deploy:www-data storage bootstrap/cache
sudo chmod -R ug+rwx storage bootstrap/cache      # 775 dirs / 664 files; setgid keeps group:
sudo find storage bootstrap/cache -type d -exec chmod g+s {} \;
```

Never `chmod -R 777` — that hands every local process write access to session files and logs. In the releases model, `storage/` lives in a `shared/` directory symlinked into each release so logs and uploads survive deploys.

### 7. HTTPS and Trusted Proxies

Behind a load balancer or Cloudflare, PHP sees the proxy's IP and `http://`. Laravel must be told which proxies to trust so `X-Forwarded-*` headers are honored — otherwise signed URLs break, `url()` generates http links, and rate limiting keys on the LB's IP:

```php
// bootstrap/app.php (Laravel 12)
->withMiddleware(function (Middleware $middleware) {
    $middleware->trustProxies(
        at: ['10.0.0.0/8'],                     // your LB subnet — not '*' unless the network guarantees it
        headers: Request::HEADER_X_FORWARDED_FOR
            | Request::HEADER_X_FORWARDED_HOST
            | Request::HEADER_X_FORWARDED_PORT
            | Request::HEADER_X_FORWARDED_PROTO,
    );
})
```

Pair with `SESSION_SECURE_COOKIE=true`, HSTS at nginx, and `URL::forceScheme('https')` if any proxy layer is lossy. Trusting `*` while directly internet-reachable lets clients spoof their IP to your rate limiter and audit logs — an enterprise compliance problem, not a nicety.

### 8. Zero-Downtime Deploy Anatomy

`git pull && composer install` on a live directory serves mixed code versions and a broken autoloader for the duration. The releases + symlink model makes the switch atomic:

```
/var/www/hrms/
├── current -> releases/20260726103000        # atomic symlink flip
├── releases/
│   ├── 20260726103000/    # new release: full clone, built, cached
│   └── 20260725091500/    # previous (instant rollback target)
└── shared/
    ├── .env               # symlinked into each release
    └── storage/           # persistent logs/uploads
```

Deploy sequence (what Envoyer/Deployer automate):

1. Clone/upload code into `releases/<timestamp>`.
2. Symlink `shared/.env` and `shared/storage` into it.
3. `composer install --no-dev --optimize-autoloader`.
4. Build assets (`npm ci && npm run build`) — or upload prebuilt artifacts from CI.
5. `php artisan migrate --force` (expand-only migrations; Lesson 3).
6. `php artisan optimize` + `php artisan storage:link`.
7. **Flip:** `ln -sfn releases/<ts> current` — atomic at the filesystem level.
8. `systemctl reload php8.3-fpm` (opcache reset) + `php artisan queue:restart`.
9. Health check; on failure flip the symlink back — rollback in one command.

Envoyer is Laravel's hosted UI for exactly this flow (with health checks and heartbeats); Deployer is the open-source PHP CLI equivalent (`deployer.org`) with a `laravel` recipe. Keep 3–5 old releases for instant rollback; prune the rest.

## Real-World Use Cases

| Scenario | Configuration angle |
|---|---|
| **HRMS with salary data** | `APP_DEBUG=false` + encrypted casts + backed-up `APP_KEY`; a debug page here leaks the key that decrypts every salary. |
| **ERP on two web nodes** | Redis sessions/cache and S3 uploads made the second node possible; file drivers had caused random logouts behind the load balancer. |
| **CRM behind Cloudflare** | Trusted-proxy config restored real client IPs to the audit log — a compliance requirement for SOC 2 access reviews. |
| **Multi-tenant SaaS deploys at noon** | Releases + symlink + `queue:restart` lets them ship 5×/day with zero dropped requests and payroll jobs finishing on the old code safely. |

## Best Practices

- Treat `.env` as radioactive: secret-manager sourced, never committed, never readable via the web root, permissions `640` (deploy user + fpm group).
- `php artisan optimize` on every deploy, `optimize:clear` never needed in a healthy pipeline (each release starts with empty `bootstrap/cache`).
- No route closures — `route:cache` refuses them; use controllers everywhere.
- Pin PHP ini essentials in deploy-managed files: `memory_limit`, `upload_max_filesize`/`post_max_size` (match nginx `client_max_body_size`), `expose_php=Off`.
- Reload (not restart) php-fpm post-deploy: `reload` drains gracefully; `restart` drops in-flight requests.
- Keep a written rollback procedure: flip symlink, reload fpm, `queue:restart` — and rehearse it quarterly.
- Run `php artisan about` and `php artisan config:show` on the server to verify what production *actually* resolved.

## Common Mistakes

**❌ `env()` in application code**

```php
// app/Services/PayrollService.php
$rate = env('OVERTIME_MULTIPLIER', 1.5);   // null after config:cache → silent 1.5 for everyone? No: null!
```

**✅ Config file indirection**

```php
// config/payroll.php
'overtime_multiplier' => env('OVERTIME_MULTIPLIER', 1.5),
// service:
$rate = config('payroll.overtime_multiplier');
```

**❌ Deploying by mutating the live directory**

```bash
cd /var/www/hrms && git pull && composer install   # mixed versions served for ~90 seconds
```

**✅ Build a new release, flip atomically**

```bash
ln -sfn /var/www/hrms/releases/20260726103000 /var/www/hrms/current
systemctl reload php8.3-fpm && php artisan queue:restart
```

**❌ Web root at the project root**

```nginx
root /var/www/hrms/current;    # /.env, /storage/logs/laravel.log now downloadable
```

**✅ Web root at public/, dotfiles denied**

```nginx
root /var/www/hrms/current/public;
location ~ /\.(?!well-known).* { deny all; }
```

**❌ Trusting all proxies while internet-reachable**

```php
$middleware->trustProxies(at: '*');   // anyone can spoof X-Forwarded-For to your rate limiter
```

**✅ Trust exactly the LB subnet**

```php
$middleware->trustProxies(at: ['10.0.0.0/8']);
```

## Performance Considerations

- `config:cache` + `route:cache` + opcache with `validate_timestamps=0` together typically cut framework boot from ~30–50 ms to ~5–10 ms per request — the cheapest performance win available.
- Composer classmap-authoritative autoloading removes filesystem stats per class load; on a 10k-class ERP that is thousands of stats per request avoided.
- Size `pm.max_children` from measured worker RSS (`ps -ylC php-fpm8.3 --sort:rss`), not guesses; too high causes swap-death under load, too low queues requests at nginx.
- Serve static assets directly from nginx with `expires 1y` + hashed filenames (Vite does the hashing); PHP should never touch a `.css` request.
- `opcache.memory_consumption` too small silently degrades: watch `oom_restarts` and cache-full status in `opcache_get_status()`.
- HTTP keep-alive between LB and nginx, and a Redis connection via persistent phpredis, both shave connection setup per request.

## Security Considerations

- `APP_DEBUG=false` verified by an automated post-deploy smoke check (hit a known-error route; assert generic 500), not by hope.
- Debug/profiling packages (Telescope, Debugbar, Ignition) must be `require-dev` and/or hard-disabled in production via their `enabled` config — Telescope in prod has leaked request payloads including passwords.
- Least-privilege DB user: the app user gets DML only; migrations can run as a separate user with DDL rights.
- `expose_php=Off` in php.ini and `server_tokens off;` in nginx — remove version fingerprints.
- TLS: modern ciphers only, HSTS with preload once stable, and redirect 80 → 443 permanently.
- `.env` file permissions and web-root placement are the top two audit findings in real Laravel pentests — check both in CI with a deploy-time assertion script.
- Secrets rotate through the secret manager + rolling deploy; `APP_KEY` rotation is a planned migration (re-encrypt), never a casual change.

## Hands-On Exercises

1. **Debug-leak autopsy.** On a throwaway VM, set `APP_DEBUG=true`, trigger an exception, and inventory every secret visible on the error page. Then set `false` and write the post-deploy smoke check (curl + grep) that would catch a regression.
2. **Cache-discipline drill.** Introduce an `env()` call inside a controller, run `config:cache`, and observe the failure. Fix it via a config file; add the Pest `arch()` rule from Phase 19 that forbids the pattern permanently.
3. **Build the deploy script.** Write `deploy.sh` implementing the 9-step releases/symlink sequence against a local directory tree, including rollback (`deploy.sh rollback`). Prove atomicity by running `curl` in a loop during a deploy.
4. **Tune php-fpm from data.** Load-test with `wrk` or `ab`, measure worker RSS, compute `pm.max_children` for a 4 GB node, and document the math in the pool config comments.
5. **Proxy truth test.** Behind a local nginx acting as a proxy, log `request()->ip()` with and without `trustProxies` configured; then attempt to spoof `X-Forwarded-For` from curl and show it is ignored when only the proxy subnet is trusted.

## Mini Project

Produce a **production readiness kit** for an Inertia HRMS:

- `deploy/` directory containing: nginx vhost, php-fpm pool file, opcache ini, `deploy.sh` (releases + symlink + optimize + fpm reload + queue:restart), and `rollback.sh`.
- A `php artisan app:verify-production` command asserting: debug off, config/route/view cached, storage writable, `.env` not world-readable, HTTPS URL scheme, Redis reachable.
- README runbook: first-deploy steps, rollback procedure, and the smoke-check curl commands. Verified end-to-end on a fresh Ubuntu VM or Docker container.

## Enterprise Project Example

Multi-tenant SaaS (HRMS + billing) on two web nodes and one worker node:

```
                    ┌── web-1 (nginx+fpm) ──┐
Cloudflare → ALB ───┤                       ├── MySQL (primary + replica)
                    └── web-2 (nginx+fpm) ──┘── Redis (sessions, cache, queues)
                        worker-1 (Horizon)  ──── S3 (invoices, payslips)
```

- `Tenant` resolution middleware reads the host header — which only works because trusted proxies forward `X-Forwarded-Host` from the ALB subnet.
- `Invoice` PDFs stream from S3 with temporary signed URLs; nothing tenant-readable sits on local disk.
- `Employee.salary_cents` uses an `encrypted` cast — the `APP_KEY` backup/rotation runbook is therefore part of the DR plan, tested annually.
- Deploys: CI builds assets once, ships an artifact to both web nodes, flips symlinks within the same second, then `queue:restart` lets `LeaveRequest` notification jobs finish on fresh code.

## Interview Questions

1. **Why exactly is `APP_DEBUG=true` in production catastrophic?**
   The error page discloses stack traces, source, request data, and environment variables — including DB credentials and `APP_KEY`. That converts any unhandled exception into a credential-disclosure vulnerability that scanners actively hunt for.

2. **What breaks when you call `env()` outside config files?**
   After `config:cache`, dotenv is not loaded and `env()` returns `null` for everything not in the real process environment — code silently misbehaves in production only. The contract: code → `config()`, config → `env()`.

3. **What does `php artisan optimize` run in Laravel 12?**
   Config, route, view, and event caching (a combined bootstrap cache). It must run per release, after `composer install`, before traffic switches.

4. **Why `opcache.validate_timestamps=0`, and what must accompany it?**
   It removes per-request file stat calls — but PHP will never see changed files, so every deploy must end with an fpm reload; combined with `$realpath_root` in nginx it also prevents serving stale code through the release symlink.

5. **How does the releases/symlink model achieve zero downtime and instant rollback?**
   The new release is fully built off-path; `ln -sfn` flips `current` atomically so every new request sees complete new code; rollback is flipping the symlink to the previous release — no rebuild.

6. **Why do file-based sessions break behind a load balancer?**
   Each node has its own disk; without sticky sessions a user's next request lands on a node without their session file — random logouts. Centralize in Redis or the database.

7. **What is the risk of `trustProxies(at: '*')`?**
   If any client can reach the app without passing through your proxy, it can forge `X-Forwarded-For`/`-Proto`, poisoning rate limits, audit logs, and even scheme detection. Trust only the known proxy CIDRs.

8. **Which directories must be writable in production and why not 777?**
   Only `storage/` and `bootstrap/cache/`, owned deploy-user:fpm-group at 775/664. 777 lets any local process read/write sessions, logs, and compiled views — lateral-movement fuel after any other compromise.

## Laravel Documentation References

- Deployment — https://laravel.com/docs/12.x/deployment
- Configuration — https://laravel.com/docs/12.x/configuration
- Optimization (deployment) — https://laravel.com/docs/12.x/deployment#optimization
- Trusted Proxies — https://laravel.com/docs/12.x/requests#configuring-trusted-proxies
- Encryption (APP_KEY) — https://laravel.com/docs/12.x/encryption

## Additional Resources

- Envoyer — https://envoyer.io
- Deployer (open-source) — https://deployer.org
- PHP OPcache directives — https://www.php.net/manual/en/opcache.configuration.php
- nginx + php-fpm pitfalls — https://www.nginx.com/resources/wiki/start/topics/examples/phpfcgi/
- Laravel Forge (managed provisioning) — https://forge.laravel.com
