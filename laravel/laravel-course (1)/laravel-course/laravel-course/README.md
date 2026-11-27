# Enterprise Laravel Mastery — Complete Learning Course

> **A complete, project-oriented curriculum to master Laravel for large-scale enterprise applications — HRMS, ERP, CRM, and multi-tenant SaaS — using Laravel 12 + Vue 3 + Inertia.js.**

Crafted in the style of a senior Laravel architect's onboarding program. This is **not a beginner tutorial**: every phase targets production-grade skills — scalability, maintainability, performance, and security.

---

## ⭐ Start Here

1. Read **[ROADMAP.md](ROADMAP.md)** — prerequisites, the topic dependency graph, and how phases build on each other.
2. Pick your plan: **[30-Day Intensive](plans/30-day-intensive.md)** (full-time) or **[60-Day Enterprise Mastery](plans/60-day-enterprise-mastery.md)** (deep, part-time friendly).
3. Open **[Phase 1 · Lesson 1](phase-01-fundamentals/01-architecture-mvc-request-lifecycle.md)** and start coding along.
4. Keep the **[Capstone Specification](capstone/SPECIFICATION.md)** in sight — everything you learn feeds into it.

---

## Who This Course Is For

- Developers who know a frontend framework (e.g. Vue) and want a serious backend skill set
- PHP developers moving from legacy codebases to modern Laravel
- Backend engineers preparing for Laravel roles at product companies
- Freelancers/founders building HRMS, ERP, CRM, or SaaS products
- Engineers who want to pass senior-level Laravel interviews

**Assumed knowledge:** basic PHP syntax, basic SQL, Git, and (for Phase 15) Vue 3 fundamentals.

---

## What You Will Master

By the end you will be able to design, build, secure, test, and deploy a **production-ready multi-tenant HRMS/ERP SaaS** — including payroll batch processing, approval workflows, RBAC, audit logging, real-time dashboards, and a full Inertia + Vue 3 frontend.

---

## Tech Stack Used Throughout

| Category | Tool |
|---|---|
| Framework | **Laravel 12** (PHP 8.3+) |
| Frontend | **Vue 3** (Composition API) + **Inertia.js v2** |
| Build Tool | **Vite** |
| Database | **MySQL 8** (PostgreSQL notes included) |
| Cache / Queues | **Redis** + **Horizon** |
| Auth | **Sanctum** + session auth (Breeze Inertia stack) |
| Permissions | **spatie/laravel-permission** |
| Real-time | **Laravel Reverb** + Laravel Echo |
| Testing | **Pest** (PHPUnit covered) |
| Code Style | **Pint** + Larastan/PHPStan |
| Deployment | nginx + php-fpm, Supervisor, GitHub Actions |

---

## Course Structure

The course is organized as **6 stages → 22 phases → 75 lessons**. Every lesson contains: learning objectives, theory, why the topic exists, real-world use cases, best practices, common mistakes, performance & security considerations, hands-on exercises, a mini project, an enterprise project example, interview questions, and documentation references.

```
Stage A  Foundations        → Phases 1–3    (framework core, routing, controllers)
Stage B  Data Layer         → Phases 4–8    (database, Eloquent, SQL, performance)
Stage C  Application Layer  → Phases 9–14   (auth, validation, files, queues, events, APIs)
Stage D  Frontend           → Phase 15      (Inertia.js + Vue 3)
Stage E  Enterprise Grade   → Phases 16–21  (architecture, tenancy, security, testing, deploy, ecosystem)
Stage F  Real Modules       → Phase 22 + Capstone
```

---

## Curriculum Index

### Phase 1 — Laravel Fundamentals
- [1.1 Architecture, MVC & the Request Lifecycle](phase-01-fundamentals/01-architecture-mvc-request-lifecycle.md)
- [1.2 Configuration, Env, Artisan & Composer](phase-01-fundamentals/02-configuration-env-artisan-composer.md)
- [1.3 Service Container & Dependency Injection](phase-01-fundamentals/03-service-container-dependency-injection.md)
- [1.4 Service Providers & Facades](phase-01-fundamentals/04-service-providers-facades.md)

### Phase 2 — Routing
- [2.1 Routing Essentials](phase-02-routing/01-routing-essentials.md)
- [2.2 Route Groups, Middleware & Rate Limiting](phase-02-routing/02-route-groups-middleware-rate-limiting.md)
- [2.3 Resource Routes & Route Model Binding](phase-02-routing/03-resource-routes-model-binding.md)

### Phase 3 — Controllers
- [3.1 Controllers Deep Dive](phase-03-controllers/01-controllers-deep-dive.md)
- [3.2 Form Requests & Validation Flow](phase-03-controllers/02-form-requests-and-validation.md)

### Phase 4 — Database
- [4.1 Configuration & Migrations](phase-04-database/01-configuration-and-migrations.md)
- [4.2 Seeders, Factories & Transactions](phase-04-database/02-seeders-factories-transactions.md)

### Phase 5 — Eloquent ORM
- [5.1 Models & Mass Assignment](phase-05-eloquent/01-models-and-mass-assignment.md)
- [5.2 Casts, Accessors & Mutators](phase-05-eloquent/02-casts-accessors-mutators.md)
- [5.3 Scopes & Soft Deletes](phase-05-eloquent/03-scopes-and-soft-deletes.md)
- [5.4 Model Events, Observers & Boot](phase-05-eloquent/04-model-events-observers-boot.md)
- [5.5 Keys, UUIDs & Identity](phase-05-eloquent/05-keys-uuids-and-identity.md)

### Phase 6 — Eloquent Relationships
- [6.1 One-to-One & One-to-Many](phase-06-relationships/01-one-to-one-and-one-to-many.md)
- [6.2 Many-to-Many & Pivots](phase-06-relationships/02-many-to-many-and-pivots.md)
- [6.3 Through Relationships](phase-06-relationships/03-through-relationships.md)
- [6.4 Polymorphic Relationships](phase-06-relationships/04-polymorphic-relationships.md)
- [6.5 Querying Relationships](phase-06-relationships/05-querying-relationships.md)

### Phase 7 — Query Builder & SQL
- [7.1 SQL & Query Builder Fundamentals](phase-07-query-builder-sql/01-sql-and-query-builder-fundamentals.md)
- [7.2 Joins](phase-07-query-builder-sql/02-joins.md)
- [7.3 Grouping, Aggregates & Unions](phase-07-query-builder-sql/03-grouping-aggregates-unions.md)
- [7.4 Subqueries & Raw Expressions](phase-07-query-builder-sql/04-subqueries-and-raw-expressions.md)
- [7.5 Explain Plans & Indexing](phase-07-query-builder-sql/05-explain-plans-and-indexing.md)

### Phase 8 — Performance
- [8.1 N+1 & Eager Loading](phase-08-performance/01-n-plus-one-and-eager-loading.md)
- [8.2 Chunking, Lazy Collections & Cursors](phase-08-performance/02-chunking-lazy-collections-cursor.md)
- [8.3 Caching & Redis](phase-08-performance/03-caching-and-redis.md)
- [8.4 Query & Application Optimization](phase-08-performance/04-query-and-application-optimization.md)

### Phase 9 — Authentication & Authorization
- [9.1 Authentication & Sessions](phase-09-auth/01-authentication-and-sessions.md)
- [9.2 Sanctum & API Authentication](phase-09-auth/02-sanctum-and-api-authentication.md)
- [9.3 Gates & Policies](phase-09-auth/03-gates-and-policies.md)
- [9.4 Roles & Permissions (Spatie)](phase-09-auth/04-roles-permissions-spatie.md)

### Phase 10 — Validation
- [10.1 Validation & Form Requests](phase-10-validation/01-validation-and-form-requests.md)
- [10.2 Custom, Conditional & Nested Rules](phase-10-validation/02-custom-conditional-nested-rules.md)
- [10.3 File & API Validation, Error Handling](phase-10-validation/03-file-api-validation-error-handling.md)

### Phase 11 — File Storage
- [11.1 Storage & Filesystems](phase-11-files/01-storage-and-filesystems.md)
- [11.2 Uploads, Downloads & Image Processing](phase-11-files/02-uploads-downloads-images.md)

### Phase 12 — Queues
- [12.1 Jobs & Queue Fundamentals](phase-12-queues/01-jobs-and-queue-fundamentals.md)
- [12.2 Failed Jobs, Horizon & Best Practices](phase-12-queues/02-failed-jobs-horizon-best-practices.md)

### Phase 13 — Events, Notifications & Mail
- [13.1 Events & Listeners](phase-13-events-notifications/01-events-and-listeners.md)
- [13.2 Broadcasting & Real-Time (Reverb)](phase-13-events-notifications/02-broadcasting-and-realtime.md)
- [13.3 Notifications & Mail](phase-13-events-notifications/03-notifications-and-mail.md)

### Phase 14 — REST APIs
- [14.1 REST Design & API Resources](phase-14-apis/01-rest-design-and-api-resources.md)
- [14.2 Pagination, Filtering, Sorting & Searching](phase-14-apis/02-pagination-filtering-sorting-searching.md)
- [14.3 Versioning, Rate Limiting, Docs & Errors](phase-14-apis/03-versioning-rate-limiting-docs-errors.md)

### Phase 15 — Inertia.js + Vue 3
- [15.1 Inertia Architecture & Setup](phase-15-inertia-vue/01-inertia-architecture-and-setup.md)
- [15.2 Shared Data, Props, Partial & Deferred Loads](phase-15-inertia-vue/02-shared-data-props-partial-deferred.md)
- [15.3 Forms, useForm & Validation](phase-15-inertia-vue/03-forms-useform-validation.md)
- [15.4 Navigation, Links, Layouts & State](phase-15-inertia-vue/04-navigation-links-layouts-state.md)
- [15.5 Auth, Authorization, Flash & SSR](phase-15-inertia-vue/05-auth-authorization-flash-ssr.md)
- [15.6 Enterprise CRUD, Tables & Real-Time](phase-15-inertia-vue/06-enterprise-crud-tables-realtime.md)

### Phase 16 — Enterprise Architecture
- [16.1 SOLID & Code Organization](phase-16-enterprise-architecture/01-solid-and-code-organization.md)
- [16.2 Services, Actions, DTOs & Repositories](phase-16-enterprise-architecture/02-services-actions-dtos-repositories.md)
- [16.3 Domain & Feature-Based Structure](phase-16-enterprise-architecture/03-domain-and-feature-structure.md)

### Phase 17 — Multi-Tenancy
- [17.1 Tenancy Fundamentals & Identification](phase-17-multi-tenancy/01-tenancy-fundamentals-and-identification.md)
- [17.2 Database Strategies & Isolation](phase-17-multi-tenancy/02-database-strategies-and-isolation.md)
- [17.3 Tenant Security, Queues, Cache & Storage](phase-17-multi-tenancy/03-tenant-security-queues-cache-storage.md)

### Phase 18 — Security
- [18.1 OWASP in Laravel (CSRF, XSS, SQLi, Mass Assignment)](phase-18-security/01-owasp-in-laravel.md)
- [18.2 Encryption, Hashing & Signed URLs](phase-18-security/02-encryption-hashing-signed-urls.md)
- [18.3 API, File & Platform Security](phase-18-security/03-api-file-and-platform-security.md)

### Phase 19 — Testing
- [19.1 Testing Fundamentals: Pest & PHPUnit](phase-19-testing/01-testing-fundamentals-pest-phpunit.md)
- [19.2 Feature, HTTP & Database Testing](phase-19-testing/02-feature-http-database-testing.md)
- [19.3 Mocking, Factories & Coverage](phase-19-testing/03-mocking-factories-coverage.md)

### Phase 20 — Deployment
- [20.1 Production Configuration & Optimization](phase-20-deployment/01-production-configuration-optimization.md)
- [20.2 Queues, Supervisor & Scheduler](phase-20-deployment/02-queues-supervisor-scheduler.md)
- [20.3 Logging, Monitoring & CI/CD](phase-20-deployment/03-logging-monitoring-cicd.md)

### Phase 21 — Laravel Ecosystem
- [21.1 The Ecosystem Guide (Sanctum → Pennant)](phase-21-ecosystem/01-ecosystem-guide.md)

### Phase 22 — Enterprise Project Modules
- [22.1 HRMS Core: Employees, Attendance & Leave](phase-22-enterprise-modules/01-hrms-core-employees-attendance-leave.md)
- [22.2 Payroll & Recruitment](phase-22-enterprise-modules/02-payroll-and-recruitment.md)
- [22.3 ERP: Inventory, Sales, Purchase & Accounting](phase-22-enterprise-modules/03-erp-inventory-sales-purchase-accounting.md)
- [22.4 CRM Module](phase-22-enterprise-modules/04-crm-module.md)
- [22.5 Workflows, Approvals, Audit Logs & RBAC](phase-22-enterprise-modules/05-workflows-approvals-audit-rbac.md)
- [22.6 SaaS, Notifications, Reporting & Dashboards](phase-22-enterprise-modules/06-saas-notifications-reporting-dashboards.md)

---

## 📚 Planning & Career Library

- [**ROADMAP.md**](ROADMAP.md) — prerequisites + full topic dependency graph
- [**30-Day Intensive Plan**](plans/30-day-intensive.md) — full-time schedule (6–8 h/day)
- [**60-Day Enterprise Mastery Plan**](plans/60-day-enterprise-mastery.md) — deep track (3–4 h/day)
- [**Capstone Specification**](capstone/SPECIFICATION.md) — the multi-tenant HRMS/ERP SaaS you will build

---

## How To Use This Course

1. **Follow the phase order.** Each phase assumes everything before it (see the dependency graph in ROADMAP.md).
2. **Code along in one evolving project.** From Phase 4 onward you build one HRMS-flavored app that grows with every lesson — don't create throwaway projects per lesson.
3. **Do every "Hands-On Exercises" block before reading the mini project.** Reading is not learning; typing is.
4. **Interview questions are checkpoints.** If you can't answer them aloud, re-read the lesson.
5. **Commit daily** with meaningful messages — the course project doubles as portfolio evidence.
6. **Build the capstone.** The final multi-tenant HRMS/ERP SaaS is the actual proof of mastery.

---

## Suggested Weekly Rhythm

| Day | Focus |
|---|---|
| Mon–Fri | 1–2 lessons/day: theory → exercises → mini project |
| Sat | Build day: enterprise project examples + capstone progress |
| Sun | Review: re-answer interview questions from the week, refactor |
