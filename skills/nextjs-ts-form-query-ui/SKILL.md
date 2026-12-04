---
name: nextjs-ts-form-query-ui
description: Build and review TypeScript Next.js frontends using Zod, React Hook Form, TanStack Query, shadcn/ui, and Tailwind CSS with SOLID, KISS, DRY, YAGNI, GRASP, and Clean Code. Use when creating or refactoring Next.js pages, forms, UI components, validation schemas, or server-state hooks.
---

# nextjs-ts-form-query-ui

Build clean, strongly typed Next.js frontends in TypeScript using Zod, React Hook Form, TanStack Query, shadcn/ui, and Tailwind CSS.

## Summary

This skill standardizes form validation, server-state caching and mutations, and UI component structure in Next.js TypeScript projects. It combines SOLID, KISS, DRY, YAGNI, GRASP, and Clean Code to keep frontend modules cohesive and maintainable.

## When to Use

* Creating or refactoring Next.js pages, features, or UI components in TypeScript
* Building forms with `zod` schemas, `react-hook-form`, and `@hookform/resolvers/zod`
* Managing remote queries, cache invalidation, and mutations with `@tanstack/react-query`
* Applying SOLID, KISS, DRY, YAGNI, GRASP, or Clean Code with `shadcn/ui` and `tailwindcss`

## Steps

### 1. Enforce Strict TypeScript and Design Principles

* Enable TypeScript `strict` mode and avoid `any`; type props, payloads, and API responses explicitly.
* Apply SOLID, KISS, DRY, YAGNI, GRASP, and Clean Code: keep components and hooks cohesive, assign clear responsibilities (Low Coupling, High Cohesion), avoid unnecessary abstractions or speculative features (KISS, YAGNI), and reuse shared schemas/helpers where duplication is genuine (DRY).

### 2. Wire Forms with Zod and React Hook Form

* Define `zod` schemas as the single source of truth for validation rules and derive form and request types via `z.infer<typeof schema>`.
* Connect schemas to `useForm` using `zodResolver` from `@hookform/resolvers/zod`.
* Surface field errors and submission states clearly to the user.

### 3. Manage Server State with TanStack Query

* Use `useQuery` and `useMutation` from `@tanstack/react-query` with structured query keys for caching, loading/error states, and post-mutation invalidation.
* Avoid fetching remote data inside `useEffect` when TanStack Query fits the use case.

### 4. Compose UI with shadcn/ui and Tailwind CSS

* Build interfaces with `shadcn/ui` primitives and `tailwindcss` utility classes, ensuring responsive layouts and accessible controls.

## Gotchas

* Duplicating validation rules between form components and request payloads causes schema drift; keep one `zod` schema and infer its type.
* Triggering server fetches or mutations inside `useEffect` introduces race conditions and manual loading/error boilerplate that TanStack Query handles cleanly.
* Over-splitting simple UI elements into premature abstractions or stuffing business logic into layout components hurts clarity.