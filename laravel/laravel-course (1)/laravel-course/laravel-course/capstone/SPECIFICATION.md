# Capstone — "Nexus HR" · Multi-Tenant HRMS/ERP SaaS

> **The final project.** A production-ready, multi-tenant HRMS/ERP SaaS built with Laravel 12, Inertia.js v2, and Vue 3. It deliberately exercises every phase of this course. Treat this document as the acceptance contract: when every checklist item passes, you have mastered the course.

---

## 1. Product Overview

**Nexus HR** is a subscription SaaS where companies (tenants) manage their workforce: employees, attendance, leave, payroll, approvals, and reporting — with role-based access for Admins, HR, Managers, and Employees.

**Actors**

| Actor | Description |
|---|---|
| Platform Owner | You — manages tenants, plans, platform health |
| Tenant Admin | Company owner; configures company, billing, roles |
| HR Officer | Manages employees, leave policies, payroll runs |
| Manager | Approves leave/timesheets for their department |
| Employee | Self-service: profile, attendance, leave, payslips |

**Tech stack (fixed):** Laravel 12 · PHP 8.3 · MySQL 8 · Redis · Horizon · Reverb · Sanctum · spatie/laravel-permission · Inertia v2 + Vue 3 + Vite · Pest · GitHub Actions.

---

## 2. Architecture Requirements

- **Tenancy:** single shared database with `tenant_id` scoping (Phase 17 strategy 1), subdomain identification (`acme.nexushr.test`), a `BelongsToTenant` trait applying a global scope + creating hook, and tenant context bound in the container per request **and restored inside queued jobs**.
- **Structure:** domain-oriented — `app/Domains/{Employees,Attendance,Leave,Payroll,Approvals,Billing,Reporting}` with Actions, DTOs, Events, Models, Policies per domain (Phase 16).
- **Frontend:** Inertia + Vue 3 with persistent `AppLayout`, shared props for auth/permissions/flash/tenant, SSR enabled for public pages.
- **AuthZ:** policies for every model + spatie permissions seeded per tenant; permission checks shared to Vue as ability props — UI never decides authorization alone.
- **Auditing:** every state-changing action on Employees, Leave, and Payroll writes an audit record (observer or event listener) with before/after JSON, actor, tenant, IP.

```
Browser (Vue 3 + Inertia)
   │  X-Inertia requests
   ▼
nginx → php-fpm → Laravel kernel
   │  ├─ IdentifyTenant middleware (subdomain → Tenant → container)
   │  ├─ Auth (session/Sanctum) → policies + permissions
   │  └─ Controllers → Actions/Services → Models (tenant-scoped)
   ├─ Redis: cache · sessions · queues (Horizon workers, tenant-aware jobs)
   ├─ Reverb: private tenant channels for real-time updates
   └─ MySQL: single DB, tenant_id on every tenant-owned table
```

---

## 3. Functional Modules & Acceptance Criteria

### M1 — Platform & Tenancy
- [ ] Tenant signup provisions: tenant row, subdomain, admin user, default roles/permissions, sample data
- [ ] Subdomain resolves tenant; unknown subdomain → branded 404
- [ ] Central (non-tenant) admin panel lists tenants with usage stats
- [ ] A feature test proves cross-tenant data access is impossible (two tenants, same IDs)

### M2 — Auth & RBAC
- [ ] Session login (Breeze Inertia), password reset, email verification, login rate limiting
- [ ] Roles: Admin, HR, Manager, Employee — permission matrix seeded per tenant
- [ ] Policies on every model; 403 pages rendered as Inertia error pages
- [ ] Vue nav and buttons react to shared ability props (no dead links for unauthorized users)

### M3 — Employee Management
- [ ] Employees CRUD with: profile, department, designation, manager (self-relation), status history
- [ ] Server-driven index table: search, filter (department/status), sort, pagination — state survives reload & back button
- [ ] Polymorphic documents (contract, ID proof) stored privately, downloaded via signed URLs only
- [ ] Org chart endpoint built with a recursive/through relationship, cached per tenant

### M4 — Attendance & Leave
- [ ] Daily check-in/out with shift rules; late/absent flags computed
- [ ] Leave types + policies (annual quota, carry-forward); balances auto-accrued monthly (scheduler)
- [ ] Leave request flow: employee applies (date-overlap custom rule) → manager approves/rejects → balance updates in a DB transaction
- [ ] Real-time: manager sees new pending requests appear without refresh (Reverb + targeted reload)

### M5 — Payroll
- [ ] Salary structures with components (earnings/deductions, percentage or fixed)
- [ ] Monthly payroll run as a queued **batch** over all employees with progress UI; failures retryable
- [ ] Finalized runs immutable; payslip PDFs generated to private storage; employee downloads via temporary signed URL
- [ ] All money handled in integer minor units via a Money cast — zero float arithmetic

### M6 — Approvals Engine (cross-cutting)
- [ ] Configurable approval chains (sequential steps by role or specific user) applied to Leave and, optionally, expense claims
- [ ] Polymorphic `approvals` table; state machine transitions guarded server-side
- [ ] Delegation: a manager can delegate approvals for a date range
- [ ] Database notifications + mail for pending/resolved approvals; in-app notification center with unread count

### M7 — Reporting & Dashboard
- [ ] Role-aware dashboard: KPI cards (headcount, on-leave-today, pending approvals, payroll cost) — every card cached with explicit invalidation
- [ ] Reports: headcount by department, leave utilization, attendance summary, payroll register — filterable and exported to CSV via queued job + notification with download link
- [ ] All report queries use aggregates/joins (no N+1); the heaviest one documented with its EXPLAIN plan

### M8 — Billing (SaaS)
- [ ] Plans (Starter/Pro) gating limits (e.g. max employees) and features via Pennant flags
- [ ] Subscription state on tenant (trial, active, past_due) enforced by middleware; Cashier/Stripe in test mode acceptable

---

## 4. Non-Functional Requirements

### Performance
- [ ] Seed 5 tenants × 2,000 employees × 12 months of attendance (≈ 3.5M rows) — index strategy documented
- [ ] Employee index page ≤ 15 queries and < 300 ms locally at that volume
- [ ] `preventLazyLoading()` enabled in non-production; zero lazy-loading violations in the test suite
- [ ] Payroll run for 2,000 employees completes via queued batch without exhausting memory (chunk/lazy verified)

### Security
- [ ] All OWASP basics from Phase 18: CSRF active, no unescaped output, no raw SQL with user input, `$fillable` everywhere
- [ ] Salary and bank fields encrypted at rest (encrypted casts); APP_DEBUG=false in production
- [ ] Every file download authorized + signed; uploads validated by mime/size and stored outside public root
- [ ] Rate limiting: login, API, and exports; per-tenant limiter on expensive endpoints
- [ ] `composer audit` clean; security checklist from lesson 18.3 completed and committed

### Testing (Pest)
- [ ] ≥ 80 feature/unit tests including: tenant isolation, every policy, leave-overlap rule, payroll math (dataset-driven), approval state machine, export job
- [ ] Queue/Mail/Notification/Storage fakes used correctly; one Inertia page test per module (`assertInertia`)
- [ ] CI green: Pint → Larastan → Pest (parallel) on every push

### Deployment
- [ ] Production build deployed (VPS or PaaS): nginx + php-fpm, Supervisor running Horizon, scheduler cron, Reverb service
- [ ] Zero-downtime deploy script (releases + symlink) with config/route/view caching and `queue:restart`
- [ ] Structured JSON logs with tenant/user context; error tracker wired; `/up` health endpoint monitored

---

## 5. Milestones

| Milestone | Scope | Exit test |
|---|---|---|
| **MS1 — Skeleton** | Tenancy + auth + RBAC (M1, M2) | Cross-tenant isolation test passes |
| **MS2 — HR Core** | Employees + documents (M3) | Index table meets query/latency budget |
| **MS3 — Operations** | Attendance + leave + approvals (M4, M6) | Approval chain + real-time demo |
| **MS4 — Money** | Payroll (M5) | Batch run + immutable payslips |
| **MS5 — Insight** | Dashboard + reports (M7) | Cached KPIs + queued export |
| **MS6 — SaaS** | Billing + flags (M8) | Plan limits enforced |
| **MS7 — Production** | NFRs + deploy | CI green, live URL, load-seeded demo |

Recommended order: MS1 → MS2 → MS3 → MS4 → MS5 → MS6 → MS7. Do not start a milestone until the previous exit test passes.

---

## 6. Deliverables

1. **GitHub repository** — clean history, README with architecture diagram, ERD, setup guide, and screenshots
2. **Live demo** — seeded demo tenant with one-click role switching (demo credentials on the login page)
3. **Engineering notes** (`docs/` in the repo):
   - ERD + index strategy and the EXPLAIN plan of the heaviest report
   - Tenancy design decision record (why shared-DB, trade-offs, migration path to DB-per-tenant)
   - Security checklist (completed) and test coverage summary
4. **Demo video (optional but recommended)** — 5 minutes: signup → employee → leave approval (real-time) → payroll run → report export

## 7. Final Acceptance Checklist

- [ ] All module criteria (M1–M8) checked
- [ ] All non-functional requirements checked
- [ ] All seven milestones' exit tests pass
- [ ] A stranger can clone, `composer setup`, and run the app from the README alone
- [ ] You can whiteboard the architecture and defend every major decision — this is your interview story

> **When this page is fully checked, you are not "someone learning Laravel" — you are someone who has shipped an enterprise-grade multi-tenant SaaS.**
