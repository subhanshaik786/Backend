# 60-Day Enterprise Mastery Plan

> **Deep track: 3–4 focused hours per day, sustainable alongside a job.** Same curriculum as the 30-day plan but with double the build time, deliberate practice days, and the capstone built *inside* the plan — you finish Day 60 with a deployed multi-tenant HRMS/ERP SaaS.

**Cadence:** 5 study days + 1 build day + 1 review day per week.

---

## Weeks 1–2 — Foundations (Days 1–14) · Phases 1–4

| Days | Focus |
|---|---|
| 1–2 | [1.1 Architecture & lifecycle](../phase-01-fundamentals/01-architecture-mvc-request-lifecycle.md) · [1.2 Config, Artisan, Composer](../phase-01-fundamentals/02-configuration-env-artisan-composer.md) |
| 3–4 | [1.3 Container & DI](../phase-01-fundamentals/03-service-container-dependency-injection.md) · [1.4 Providers & facades](../phase-01-fundamentals/04-service-providers-facades.md) |
| 5–6 | [2.1](../phase-02-routing/01-routing-essentials.md) · [2.2](../phase-02-routing/02-route-groups-middleware-rate-limiting.md) · [2.3 Routing](../phase-02-routing/03-resource-routes-model-binding.md) |
| 7 | **Build day:** routed + middleware-protected app shell |
| 8–9 | [3.1 Controllers](../phase-03-controllers/01-controllers-deep-dive.md) · [3.2 Form Requests](../phase-03-controllers/02-form-requests-and-validation.md) |
| 10–11 | [4.1 Migrations & indexes](../phase-04-database/01-configuration-and-migrations.md) · [4.2 Seeders, factories, transactions](../phase-04-database/02-seeders-factories-transactions.md) |
| 12–13 | **Build days:** full schema for the HR core (employees, departments, designations) with factories + seeders |
| 14 | **Review day:** Checkpoint A from [ROADMAP.md](../ROADMAP.md) |

## Weeks 3–4 — Eloquent Mastery (Days 15–28) · Phases 5–6

| Days | Focus |
|---|---|
| 15–16 | [5.1 Models & mass assignment](../phase-05-eloquent/01-models-and-mass-assignment.md) · [5.2 Casts & accessors](../phase-05-eloquent/02-casts-accessors-mutators.md) |
| 17–18 | [5.3 Scopes & soft deletes](../phase-05-eloquent/03-scopes-and-soft-deletes.md) · [5.4 Events & observers](../phase-05-eloquent/04-model-events-observers-boot.md) |
| 19 | [5.5 Keys & UUIDs](../phase-05-eloquent/05-keys-uuids-and-identity.md) |
| 20 | **Build day:** audit-log observer + soft-deleted archives |
| 21 | **Review day** |
| 22–23 | [6.1 One-to-many](../phase-06-relationships/01-one-to-one-and-one-to-many.md) · [6.2 Many-to-many](../phase-06-relationships/02-many-to-many-and-pivots.md) |
| 24–25 | [6.3 Through](../phase-06-relationships/03-through-relationships.md) · [6.4 Polymorphic](../phase-06-relationships/04-polymorphic-relationships.md) |
| 26 | [6.5 Querying relationships](../phase-06-relationships/05-querying-relationships.md) |
| 27 | **Build day:** projects, assignments (custom pivot), polymorphic attachments |
| 28 | **Review day:** re-draw the full ERD from memory |

## Weeks 5–6 — SQL, Performance & Auth (Days 29–42) · Phases 7–9

| Days | Focus |
|---|---|
| 29–30 | [7.1 Fundamentals](../phase-07-query-builder-sql/01-sql-and-query-builder-fundamentals.md) · [7.2 Joins](../phase-07-query-builder-sql/02-joins.md) |
| 31–32 | [7.3 Aggregates](../phase-07-query-builder-sql/03-grouping-aggregates-unions.md) · [7.4 Subqueries](../phase-07-query-builder-sql/04-subqueries-and-raw-expressions.md) · [7.5 EXPLAIN & indexes](../phase-07-query-builder-sql/05-explain-plans-and-indexing.md) |
| 33–34 | [8.1 N+1](../phase-08-performance/01-n-plus-one-and-eager-loading.md) · [8.2 Chunking](../phase-08-performance/02-chunking-lazy-collections-cursor.md) |
| 35 | [8.3 Caching & Redis](../phase-08-performance/03-caching-and-redis.md) · [8.4 Optimization](../phase-08-performance/04-query-and-application-optimization.md) |
| 36 | **Build day:** reporting dashboard queries, seeded with 100k+ rows, tuned with EXPLAIN |
| 37 | **Review day:** Checkpoint B |
| 38–39 | [9.1 Sessions](../phase-09-auth/01-authentication-and-sessions.md) · [9.2 Sanctum](../phase-09-auth/02-sanctum-and-api-authentication.md) |
| 40–41 | [9.3 Gates & policies](../phase-09-auth/03-gates-and-policies.md) · [9.4 Spatie RBAC](../phase-09-auth/04-roles-permissions-spatie.md) |
| 42 | **Build day:** 4-role permission matrix seeded + enforced |

## Weeks 7–8 — Application Services & APIs (Days 43–56 → compressed: 43–50) · Phases 10–14

| Days | Focus |
|---|---|
| 43 | [10.1](../phase-10-validation/01-validation-and-form-requests.md) · [10.2](../phase-10-validation/02-custom-conditional-nested-rules.md) · [10.3 Validation](../phase-10-validation/03-file-api-validation-error-handling.md) |
| 44 | [11.1 Storage](../phase-11-files/01-storage-and-filesystems.md) · [11.2 Uploads & images](../phase-11-files/02-uploads-downloads-images.md) |
| 45 | [12.1 Queues](../phase-12-queues/01-jobs-and-queue-fundamentals.md) · [12.2 Horizon](../phase-12-queues/02-failed-jobs-horizon-best-practices.md) |
| 46 | [13.1 Events](../phase-13-events-notifications/01-events-and-listeners.md) · [13.2 Broadcasting](../phase-13-events-notifications/02-broadcasting-and-realtime.md) · [13.3 Notifications](../phase-13-events-notifications/03-notifications-and-mail.md) |
| 47–48 | [14.1](../phase-14-apis/01-rest-design-and-api-resources.md) · [14.2](../phase-14-apis/02-pagination-filtering-sorting-searching.md) · [14.3 APIs](../phase-14-apis/03-versioning-rate-limiting-docs-errors.md) |
| 49 | **Build day:** leave-management module end-to-end (validation → storage → queued notifications → API) |
| 50 | **Review day:** Checkpoint C |

## Weeks 8–9 — Inertia + Vue Frontend (Days 51–56) · Phase 15

| Days | Focus |
|---|---|
| 51 | [15.1 Architecture & setup](../phase-15-inertia-vue/01-inertia-architecture-and-setup.md) · [15.2 Props & partial reloads](../phase-15-inertia-vue/02-shared-data-props-partial-deferred.md) |
| 52 | [15.3 Forms & useForm](../phase-15-inertia-vue/03-forms-useform-validation.md) · [15.4 Navigation & layouts](../phase-15-inertia-vue/04-navigation-links-layouts-state.md) |
| 53 | [15.5 Auth, flash, SSR](../phase-15-inertia-vue/05-auth-authorization-flash-ssr.md) |
| 54–55 | [15.6 Enterprise CRUD & real-time](../phase-15-inertia-vue/06-enterprise-crud-tables-realtime.md) — build the full Employees module UI |
| 56 | **Review day:** Checkpoint D |

## Week 9 — Enterprise Grade (Days 57–60 study) · Phases 16–21

| Days | Focus |
|---|---|
| 57 | [16.1](../phase-16-enterprise-architecture/01-solid-and-code-organization.md) · [16.2](../phase-16-enterprise-architecture/02-services-actions-dtos-repositories.md) · [16.3 Architecture](../phase-16-enterprise-architecture/03-domain-and-feature-structure.md) — refactor one module to domain structure |
| 58 | [17.1](../phase-17-multi-tenancy/01-tenancy-fundamentals-and-identification.md) · [17.2](../phase-17-multi-tenancy/02-database-strategies-and-isolation.md) · [17.3 Multi-tenancy](../phase-17-multi-tenancy/03-tenant-security-queues-cache-storage.md) — add tenant scoping |
| 59 | [18.x Security](../phase-18-security/01-owasp-in-laravel.md) audit + [19.x Testing](../phase-19-testing/01-testing-fundamentals-pest-phpunit.md) — write the suite |
| 60 | [20.x Deployment](../phase-20-deployment/01-production-configuration-optimization.md) + [21.1 Ecosystem](../phase-21-ecosystem/01-ecosystem-guide.md) — deploy with CI/CD |

> **Capstone phase (Days 61–90, self-paced):** work through the six [Phase 22 module designs](../phase-22-enterprise-modules/) one by one, building each into the [capstone](../capstone/SPECIFICATION.md). Suggested order: HRMS core → payroll → approvals/RBAC/audit → SaaS packaging → CRM or ERP track → reporting/dashboards.

---

## How the 60-Day Track Differs from the 30-Day Track

| | 30-Day | 60-Day |
|---|---|---|
| Hours/day | 6–8 | 3–4 |
| Build days | folded into each day | dedicated full days |
| Review/checkpoints | end of week | weekly + explicit gate days |
| Capstone | starts Day 30 | integrated; modules built during weeks 4–9, finished Days 61–90 |
| Best for | full-time learners | working professionals |

## Non-Negotiables

1. **Do not study on build days.** Building without a tutorial open is where competence forms.
2. **Review days are answer-out-loud days** — interview questions from every lesson that week.
3. **Ship the capstone publicly** (demo URL + GitHub README with screenshots). This is your proof of mastery.
