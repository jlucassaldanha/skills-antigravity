---
name: clean-arch-node-express-prisma
description: Structure and review Node.js + Express + Prisma backends in TypeScript using SOLID, KISS, DRY, YAGNI, GRASP, Clean Code, and Clean Architecture, with transactions, concurrency control, N+1 prevention, and database indexes. Use when building, refactoring, or auditing Express/Prisma APIs, domain layers, use cases, or relational schemas.
---

# clean-arch-node-express-prisma

Build and maintain Node.js + Express + Prisma backends in TypeScript with SOLID, KISS, DRY, YAGNI, GRASP, Clean Code, Clean Architecture, and strict relational database safety.

## Summary

This skill separates domain rules and application use cases from Express HTTP transport and Prisma persistence details. It guides pragmatic design with SOLID, KISS, DRY, YAGNI, GRASP, and Clean Code while enforcing transactions, concurrency control, N+1 prevention, and database indexes.

## When to Use

* Creating or refactoring a Node.js + Express + Prisma backend project or feature module
* Separating domain entities, use cases, repositories, and Express routes, controllers, and middlewares
* Applying SOLID, KISS, DRY, YAGNI, GRASP, Clean Code, or Clean Architecture to backend code
* Writing Prisma queries, mutations, transactions, locks, or `schema.prisma` indexes

## Steps

### 1. Structure Layers with Clean Architecture

Keep dependencies pointing inward so outer frameworks never leak into business logic:

* `src/domain/`: Entities, value objects, domain errors, and repository or gateway interfaces with zero imports from Express or Prisma.
* `src/application/`: Use cases, input/output DTOs, and orchestration depending only on domain interfaces.
* `src/infrastructure/`: Prisma repository implementations, external adapters, and database client setup.
* `src/presentation/`: Express routers, controllers, request validation middlewares, and centralized error handling.

### 2. Apply SOLID, KISS, DRY, YAGNI, GRASP, and Clean Code

* **SOLID and GRASP:** Keep single responsibilities clear, depend on abstractions, assign Information Expert and Low Coupling/High Cohesion across modules, and isolate controller/orchestration duties.
* **KISS and YAGNI:** Prefer simple, direct solutions and only build abstractions, layers, or extensions when a concrete requirement calls for them.
* **DRY and Clean Code:** Extract genuinely repeated logic into shared helpers or schemas without over-abstracting distinct concepts; keep functions short, expressive, and easy to read.

### 3. Enforce Database Hygiene in Prisma

* **Transactions:** Wrap multi-step or multi-table state changes in `prisma.$transaction(...)` so partial writes roll back cleanly.
* **Avoid N+1:** Use `include` or `select` to fetch needed relations in a single query, or batch IDs with `in` and index results in a `Map` instead of querying inside loops.
* **Concurrency control:** Use conditional updates (`updateMany` with `where` constraints or atomic increments/decrements), optimistic locking (`version` check in `where`), or row-level locks (`SELECT ... FOR UPDATE` inside a transaction) for balances, stock, status transitions, or bids.
* **Indexes:** Add `@@index([...])` and `@@unique([...])` on foreign keys, filter columns, sort keys, and lookup predicates in `schema.prisma`.

## Gotchas

* Importing `PrismaClient` or Express `Request` and `Response` inside domain entities or use cases breaks Clean Architecture and makes unit testing harder.
* Introducing extra interfaces, factories, or indirection layers without a real variation point violates KISS and YAGNI.
* Reading state first and updating unconditionally in a separate query allows race conditions under concurrent requests.
* Running `prisma.<model>.findUnique(...)` inside a loop over items creates N+1 round trips.