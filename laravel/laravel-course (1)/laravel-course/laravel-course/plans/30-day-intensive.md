# 30-Day Intensive Learning Plan

> **Full-time track: 6–8 focused hours per day.** For career-switchers, sabbaticals, or anyone who can treat this like a job. Every day maps to specific lessons — links go straight to the material.

**Rule of thumb per day:** ~40% reading/theory, ~40% coding the exercises & mini projects, ~20% building the running course project.

---

## Week 1 — Foundations & Data Layer Core (Days 1–7)

| Day | Focus | Lessons |
|---|---|---|
| 1 | Architecture, MVC, lifecycle, project setup | [1.1](../phase-01-fundamentals/01-architecture-mvc-request-lifecycle.md), [1.2](../phase-01-fundamentals/02-configuration-env-artisan-composer.md) |
| 2 | Container, DI, providers, facades | [1.3](../phase-01-fundamentals/03-service-container-dependency-injection.md), [1.4](../phase-01-fundamentals/04-service-providers-facades.md) |
| 3 | Routing end-to-end | [2.1](../phase-02-routing/01-routing-essentials.md), [2.2](../phase-02-routing/02-route-groups-middleware-rate-limiting.md), [2.3](../phase-02-routing/03-resource-routes-model-binding.md) |
| 4 | Controllers + validation flow | [3.1](../phase-03-controllers/01-controllers-deep-dive.md), [3.2](../phase-03-controllers/02-form-requests-and-validation.md) |
| 5 | Migrations, seeders, factories, transactions | [4.1](../phase-04-database/01-configuration-and-migrations.md), [4.2](../phase-04-database/02-seeders-factories-transactions.md) |
| 6 | Eloquent models, mass assignment, casts | [5.1](../phase-05-eloquent/01-models-and-mass-assignment.md), [5.2](../phase-05-eloquent/02-casts-accessors-mutators.md) |
| 7 | Scopes, soft deletes, events, observers, keys | [5.3](../phase-05-eloquent/03-scopes-and-soft-deletes.md), [5.4](../phase-05-eloquent/04-model-events-observers-boot.md), [5.5](../phase-05-eloquent/05-keys-uuids-and-identity.md) |

**Week 1 deliverable:** an HR-flavored app skeleton with Employees + Departments CRUD, migrations, factories, seeded data, and an audit observer.

---

## Week 2 — Relationships, SQL & Performance (Days 8–14)

| Day | Focus | Lessons |
|---|---|---|
| 8 | 1:1, 1:N relationships | [6.1](../phase-06-relationships/01-one-to-one-and-one-to-many.md) |
| 9 | M:N + pivots, through relations | [6.2](../phase-06-relationships/02-many-to-many-and-pivots.md), [6.3](../phase-06-relationships/03-through-relationships.md) |
| 10 | Polymorphic + querying relationships | [6.4](../phase-06-relationships/04-polymorphic-relationships.md), [6.5](../phase-06-relationships/05-querying-relationships.md) |
| 11 | SQL + Query Builder fundamentals, joins | [7.1](../phase-07-query-builder-sql/01-sql-and-query-builder-fundamentals.md), [7.2](../phase-07-query-builder-sql/02-joins.md) |
| 12 | Grouping, aggregates, subqueries, raw | [7.3](../phase-07-query-builder-sql/03-grouping-aggregates-unions.md), [7.4](../phase-07-query-builder-sql/04-subqueries-and-raw-expressions.md) |
| 13 | Explain plans, indexing, N+1, eager loading | [7.5](../phase-07-query-builder-sql/05-explain-plans-and-indexing.md), [8.1](../phase-08-performance/01-n-plus-one-and-eager-loading.md) |
| 14 | Chunking, caching, Redis, optimization | [8.2](../phase-08-performance/02-chunking-lazy-collections-cursor.md), [8.3](../phase-08-performance/03-caching-and-redis.md), [8.4](../phase-08-performance/04-query-and-application-optimization.md) |

**Week 2 deliverable:** the app gains projects/assignments (M:N), polymorphic documents, a department-headcount report page, and a measured N+1 cleanup (record before/after query counts).

---

## Week 3 — Auth, Application Services & APIs (Days 15–21)

| Day | Focus | Lessons |
|---|---|---|
| 15 | Sessions, login, Sanctum | [9.1](../phase-09-auth/01-authentication-and-sessions.md), [9.2](../phase-09-auth/02-sanctum-and-api-authentication.md) |
| 16 | Gates, policies, roles & permissions | [9.3](../phase-09-auth/03-gates-and-policies.md), [9.4](../phase-09-auth/04-roles-permissions-spatie.md) |
| 17 | Validation depth (custom, nested, files) | [10.1](../phase-10-validation/01-validation-and-form-requests.md), [10.2](../phase-10-validation/02-custom-conditional-nested-rules.md), [10.3](../phase-10-validation/03-file-api-validation-error-handling.md) |
| 18 | Storage, uploads, image processing | [11.1](../phase-11-files/01-storage-and-filesystems.md), [11.2](../phase-11-files/02-uploads-downloads-images.md) |
| 19 | Queues, jobs, Horizon | [12.1](../phase-12-queues/01-jobs-and-queue-fundamentals.md), [12.2](../phase-12-queues/02-failed-jobs-horizon-best-practices.md) |
| 20 | Events, broadcasting, notifications, mail | [13.1](../phase-13-events-notifications/01-events-and-listeners.md), [13.2](../phase-13-events-notifications/02-broadcasting-and-realtime.md), [13.3](../phase-13-events-notifications/03-notifications-and-mail.md) |
| 21 | REST APIs end-to-end | [14.1](../phase-14-apis/01-rest-design-and-api-resources.md), [14.2](../phase-14-apis/02-pagination-filtering-sorting-searching.md), [14.3](../phase-14-apis/03-versioning-rate-limiting-docs-errors.md) |

**Week 3 deliverable:** login + RBAC (4 roles), leave-request module with file attachments, queued email notifications, and a versioned JSON API for employees with filtering/sorting/pagination.

---

## Week 4 — Inertia, Enterprise Practices & Capstone Start (Days 22–30)

| Day | Focus | Lessons |
|---|---|---|
| 22 | Inertia architecture, setup, props | [15.1](../phase-15-inertia-vue/01-inertia-architecture-and-setup.md), [15.2](../phase-15-inertia-vue/02-shared-data-props-partial-deferred.md) |
| 23 | Forms, navigation, layouts | [15.3](../phase-15-inertia-vue/03-forms-useform-validation.md), [15.4](../phase-15-inertia-vue/04-navigation-links-layouts-state.md) |
| 24 | Inertia auth, flash, SSR + full CRUD pattern | [15.5](../phase-15-inertia-vue/05-auth-authorization-flash-ssr.md), [15.6](../phase-15-inertia-vue/06-enterprise-crud-tables-realtime.md) |
| 25 | Architecture: SOLID, services, actions, DTOs | [16.1](../phase-16-enterprise-architecture/01-solid-and-code-organization.md), [16.2](../phase-16-enterprise-architecture/02-services-actions-dtos-repositories.md), [16.3](../phase-16-enterprise-architecture/03-domain-and-feature-structure.md) |
| 26 | Multi-tenancy | [17.1](../phase-17-multi-tenancy/01-tenancy-fundamentals-and-identification.md), [17.2](../phase-17-multi-tenancy/02-database-strategies-and-isolation.md), [17.3](../phase-17-multi-tenancy/03-tenant-security-queues-cache-storage.md) |
| 27 | Security hardening | [18.1](../phase-18-security/01-owasp-in-laravel.md), [18.2](../phase-18-security/02-encryption-hashing-signed-urls.md), [18.3](../phase-18-security/03-api-file-and-platform-security.md) |
| 28 | Testing with Pest | [19.1](../phase-19-testing/01-testing-fundamentals-pest-phpunit.md), [19.2](../phase-19-testing/02-feature-http-database-testing.md), [19.3](../phase-19-testing/03-mocking-factories-coverage.md) |
| 29 | Deployment + ecosystem | [20.1](../phase-20-deployment/01-production-configuration-optimization.md), [20.2](../phase-20-deployment/02-queues-supervisor-scheduler.md), [20.3](../phase-20-deployment/03-logging-monitoring-cicd.md), [21.1](../phase-21-ecosystem/01-ecosystem-guide.md) |
| 30 | Capstone kickoff: read Phase 22 module designs, start the spec | [Phase 22 modules](../phase-22-enterprise-modules/), [Capstone](../capstone/SPECIFICATION.md) |

**Week 4 deliverable:** the course app converted to Inertia + Vue with a polished Employees module, tenant scoping, a passing Pest suite, and a CI pipeline. Capstone begins Day 30 and continues after the 30 days.

---

## Daily Routine

```
09:00–10:30  Theory: read the day's lesson(s), take notes
10:30–12:30  Hands-on exercises (type everything)
13:30–15:30  Mini project(s) of the day
15:30–17:00  Course project: apply today's topic to the running HR app
17:00–17:30  Interview questions aloud + git commit + notes
```

## Rules

1. **Never skip the exercises.** Reading Laravel and knowing Laravel are different skills.
2. **One running project.** Days 5–29 all build on the same HR app — this compounds.
3. **If a day overflows, cut scope, not sleep.** Move remaining lessons to Sunday; the order matters more than the pace.
4. **Answer interview questions out loud.** If you stumble, mark the lesson for review.
