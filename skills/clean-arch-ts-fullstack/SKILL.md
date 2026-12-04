---
name: clean-arch-ts-fullstack
description: Enforce SOLID, KISS, DRY, YAGNI, GRASP, Clean Code, and Clean Architecture in TypeScript full-stack projects using Next.js (Zod, React Hook Form, TanStack Query, shadcn/ui, Tailwind CSS) and Node.js + Express + Prisma with concurrency control, N+1 prevention, transactions, and database indexes. Use whenever building, refactoring, reviewing, or structuring Node.js/Express/Prisma backends or Next.js/TypeScript frontends.
---

# clean-arch-ts-fullstack

Enforce SOLID principles, Clean Code, and Clean Architecture across TypeScript frontends (Next.js) and backends (Node.js, Express, Prisma), with strict relational database hygiene.

## Summary

This skill sets non-negotiable architectural and implementation standards for full-stack TypeScript applications. It keeps business rules independent of frameworks, applies SOLID, KISS, DRY, YAGNI, GRASP, and Clean Code pragmatically, standardizes Next.js forms and server state, and prevents race conditions, N+1 queries, and missing indexes in Prisma.

## When to Use

* Structuring or refactoring a Node.js + Express + Prisma backend following Clean Architecture and design principles
* Building or reviewing Next.js (App Router) pages, forms, UI components, and data-fetching hooks with TypeScript
* Designing Prisma schemas, indexes, transactions, or concurrency-safe write operations
* Conducting code reviews or architecture audits on TypeScript full-stack codebases

## Steps

### 1. Structure Backend with Clean Architecture and Design Principles

Organize backend code by dependency direction so inner layers never import outer frameworks or drivers:

* `src/domain/`: Entities, value objects, domain errors, and repository or gateway interfaces. Zero imports from Express, Prisma, or third-party SDKs.
* `src/application/`: Use cases, DTO schemas/types, and orchestration depending only on domain interfaces.
* `src/infrastructure/`: Prisma repository implementations, external service adapters, and database client setup.
* `src/presentation/`: Express routers, controllers, validation middlewares, and centralized error handlers.

Apply engineering principles pragmatically:

* **SOLID and GRASP:** Keep responsibilities focused, depend on abstractions at boundaries, and align roles with Information Expert, Low Coupling, and High Cohesion.
* **KISS and YAGNI:** Keep designs simple and avoid building speculative layers, patterns, or features before they are needed.
* **DRY and Clean Code:** Deduplicate true shared logic while keeping functions concise, clear, and readable.

### 2. Enforce Database Hygiene in Prisma

Prevent data corruption and performance bottlenecks on every schema change and query:

* **Transactions:** Wrap multi-step or multi-table mutations inside `prisma.$transaction(...)` so partial writes roll back atomically.
* **Avoid N+1 queries:** Fetch related records using `include` or `select` in a single query, or batch lookups with `in` filters and `Map` indexing instead of querying inside loops.
* **Concurrency control:** Use conditional updates (`updateMany` with `where` constraints or atomic increments/decrements), optimistic locking (`version` field check in `where`), or row-level locks (`SELECT ... FOR UPDATE` inside a transaction) for balance deductions, stock or inventory claims, status transitions, or bidding.
* **Indexes:** Add `@@index([...])` and `@@unique([...])` on foreign keys, filter columns, sort keys, and lookup predicates in `schema.prisma`.

### 3. Build Next.js Frontend with Strict TypeScript Stack

Keep the frontend strongly typed with clear separation between UI, forms, and server state:

* **TypeScript everywhere:** Enable `strict` mode, avoid `any`, and share or mirror API request/response contracts cleanly.
* **Validation and forms:** Define `zod` schemas as the single source of truth for form validation and payload parsing, wired to `react-hook-form` via `@hookform/resolvers/zod`.
* **Server state:** Use `@tanstack/react-query` (`useQuery`, `useMutation`, query key factories, and cache invalidation) for remote data fetching, caching, loading/error states, and mutations rather than ad-hoc `useEffect` fetches.
* **Styling and UI:** Build interfaces with `shadcn/ui` components and `tailwindcss` utility classes, keeping layout responsive and accessible.

## Gotchas

* Putting Prisma queries or `req`/`res` objects inside domain entities or use cases breaks Clean Architecture boundaries and makes unit testing painful.
* Over-engineering simple CRUD flows with unnecessary abstractions violates KISS and YAGNI.
* Checking availability in a `SELECT` and then running a plain `UPDATE` without a transaction or atomic `where` condition causes race conditions under concurrent requests.
* Firing requests inside `.map()` over a list of IDs introduces N+1 round trips; batch with `in` or eager loading instead.
* Duplicating validation rules between `react-hook-form` and API payloads causes drift; derive types directly with `z.infer<typeof schema>`.