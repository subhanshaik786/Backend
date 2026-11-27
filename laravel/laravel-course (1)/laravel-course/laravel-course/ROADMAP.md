# Roadmap — Prerequisites & Topic Dependency Graph

> How every topic in this course connects, what you must know before starting, and the order that makes each concept feel obvious instead of confusing.

---

## 1. Prerequisite Roadmap

Complete (or verify you already have) each layer before starting Phase 1.

### Layer 0 — Machine Setup

- [ ] **PHP 8.3+** installed (`php -v`) — via Laravel Herd (recommended on Windows/macOS), XAMPP, or native
- [ ] **Composer 2.x** (`composer -V`)
- [ ] **Node.js 20+** and npm (`node -v`) — needed for Vite + Vue
- [ ] **MySQL 8** (or MariaDB/PostgreSQL) running locally + a GUI (TablePlus, HeidiSQL, DBeaver)
- [ ] **Redis** (Memurai on Windows, or Docker) — required from Phase 8 onward
- [ ] **Git** configured with your GitHub account
- [ ] **VS Code** with: PHP Intelephense, Laravel Extension Pack, Vue - Official (Volar)

### Layer 1 — Language Prerequisites (PHP)

You do not need to be a PHP expert, but these must not surprise you:

| Concept | You should be able to… |
|---|---|
| OOP | Write classes, interfaces, traits, abstract classes |
| Type system | Read `?string`, union types, `readonly`, enums |
| Namespaces | Understand `use`, PSR-4 autoloading |
| Closures | Write arrow functions `fn () =>` and closures with `use` |
| Arrays | Use `array_map`, `array_filter`, destructuring |
| Modern PHP | Constructor property promotion, named arguments, match |
| Errors | try/catch, custom exceptions |

### Layer 2 — SQL Prerequisites

- [ ] Write a `SELECT` with `WHERE`, `ORDER BY`, `LIMIT` by hand
- [ ] Explain what a primary key and a foreign key are
- [ ] Perform a basic `INNER JOIN` between two tables
- [ ] Know what an index is (deep coverage comes in Phase 7)

### Layer 3 — Web Fundamentals

- [ ] HTTP verbs (GET/POST/PUT/PATCH/DELETE) and status codes (200, 201, 302, 401, 403, 404, 422, 429, 500)
- [ ] What cookies, sessions, and headers are
- [ ] What JSON is and how APIs exchange it
- [ ] How DNS → server → application flow works at a high level

### Layer 4 — Frontend Prerequisite (needed by Phase 15, not before)

- [ ] Vue 3 Composition API: `ref`, `computed`, `watch`, components, props, emits, slots
- [ ] If you completed the 30-day Vue course — you are more than ready

---

## 2. Topic Dependency Graph

Read this top-to-bottom: an arrow means "required before".

```
                         ┌────────────────────────────┐
                         │  P1 Fundamentals           │
                         │  (container, providers,    │
                         │   lifecycle, artisan)      │
                         └─────────────┬──────────────┘
                                       │
                         ┌─────────────▼──────────────┐
                         │  P2 Routing ──► P3         │
                         │  Controllers & Validation  │
                         └─────────────┬──────────────┘
                                       │
                 ┌─────────────────────▼─────────────────────┐
                 │  P4 Database (migrations, factories)      │
                 └─────────────────────┬─────────────────────┘
                                       │
              ┌────────────────────────▼────────────────────────┐
              │  P5 Eloquent ──► P6 Relationships               │
              │        │                                        │
              │        └───────► P7 Query Builder & SQL         │
              └────────────────────────┬────────────────────────┘
                                       │
                 ┌─────────────────────▼─────────────────────┐
                 │  P8 Performance (needs P5–P7)             │
                 └─────────────────────┬─────────────────────┘
                                       │
      ┌───────────────┬────────────────┼───────────────┬──────────────┐
      ▼               ▼                ▼               ▼              ▼
 ┌─────────┐   ┌────────────┐   ┌───────────┐   ┌──────────┐   ┌──────────┐
 │ P9 Auth │   │ P10        │   │ P11 Files │   │ P12      │   │ P13      │
 │ & RBAC  │   │ Validation │   │           │   │ Queues   │   │ Events   │
 └────┬────┘   └─────┬──────┘   └─────┬─────┘   └────┬─────┘   └────┬─────┘
      │              │                │              │              │
      └──────┬───────┴────────────────┴──────┬───────┴──────────────┘
             ▼                               ▼
      ┌─────────────┐                ┌──────────────────┐
      │  P14 APIs   │───────────────►│  P15 Inertia+Vue │
      └─────────────┘                └────────┬─────────┘
                                              │
                        ┌─────────────────────▼─────────────────────┐
                        │  P16 Enterprise Architecture              │
                        │  P17 Multi-Tenancy (needs P9, P12)        │
                        │  P18 Security (audits everything above)   │
                        └─────────────────────┬─────────────────────┘
                                              │
                        ┌─────────────────────▼─────────────────────┐
                        │  P19 Testing ──► P20 Deployment           │
                        │  P21 Ecosystem (read alongside P16–P20)   │
                        └─────────────────────┬─────────────────────┘
                                              │
                        ┌─────────────────────▼─────────────────────┐
                        │  P22 Enterprise Modules ──► CAPSTONE      │
                        └───────────────────────────────────────────┘
```

### Key dependency rules

| Before you learn… | You must know… | Because… |
|---|---|---|
| Route model binding (P2.3) | Eloquent basics help, but not required | Binding resolves models; the lesson previews just enough |
| Relationships (P6) | Migrations + models (P4, P5) | Relations are meaningless without schema understanding |
| Performance (P8) | Eloquent + SQL (P5–P7) | You can't fix N+1 without understanding both layers |
| Policies (P9.3) | Controllers + models | Policies authorize model actions in controllers |
| Multi-tenancy (P17) | Auth, scopes, queues | Tenant context touches sessions, global scopes, and workers |
| Inertia (P15) | Controllers, validation, auth | Inertia is a delivery layer over everything server-side |
| Capstone | Everything | It deliberately exercises every phase |

---

## 3. Mastery Checkpoints

Use these gates to verify you're ready to move on. If any answer is "no", revisit before proceeding.

### Checkpoint A — after Phase 3
- [ ] I can explain the request lifecycle from `index.php` to a response without notes
- [ ] I can explain why `bind` vs `singleton` matters and when contextual binding is used
- [ ] I can build a validated CRUD flow with Form Requests and resource controllers

### Checkpoint B — after Phase 8
- [ ] I can design a normalized schema with correct indexes for a leave-management module
- [ ] I can write any relationship (including polymorphic) from memory
- [ ] Given a slow endpoint, I can find and fix N+1s and read an EXPLAIN plan

### Checkpoint C — after Phase 14
- [ ] I can implement login, RBAC with policies + spatie/permission, and per-role UIs
- [ ] I can build a filtered, sorted, paginated, rate-limited JSON API with Resources
- [ ] Background work (emails, exports) runs through queues with retry + failure handling

### Checkpoint D — after Phase 15
- [ ] I can build a full Inertia CRUD module (index/create/edit/delete) with useForm
- [ ] Filters, sorting, and pagination survive page reloads and the back button
- [ ] Auth state, permissions, and flash messages flow through shared props

### Checkpoint E — after Phase 21
- [ ] I can justify a service/action/DTO structure to another engineer
- [ ] I can add tenant isolation (data, cache, queue, storage) and prove it with tests
- [ ] CI runs Pint + PHPStan + Pest and deploys with zero downtime

### Final Gate — Capstone accepted
- [ ] The capstone in [capstone/SPECIFICATION.md](capstone/SPECIFICATION.md) passes its acceptance checklist
