# Protéiné — Commerce & Loyalty Platform

[← Portfolio index](../../README.md)

## Context and problem
A specialty food business needs flexible product ordering, delivery slots, promotions and repeat-customer incentives.

## Engineering approach
A monorepo separates the storefront and API while sharing typed domain logic, validation and database models. Pricing decisions belong to the backend.

## Technical stack
Next.js, NestJS, TypeScript, Prisma, PostgreSQL, Zod.

## Engineering decisions and capabilities
### Pricing
Money is represented in integer minor units, and discounts are calculated centrally.

### Loyalty
The architecture supports repeat-customer rewards and configurable promotional eligibility.

### Order integrity
Order snapshots preserve historical product and pricing information after catalogue edits.

### Maintainability
Shared packages separate domain rules, database schema, validation and UI primitives.

## Conceptual architecture
```mermaid
flowchart LR
  C[Customer browser] --> W[Next.js web app]
  W --> A[NestJS API]
  A --> R[Pricing and loyalty domain]
  A --> D[Prisma data layer]
  R --> D
  D --> P[(PostgreSQL)]
```
The diagram is a simplified, sanitized view of the documented design, not a production topology or a disclosure of internal infrastructure.

## Engineering takeaway
Keep monetary calculations deterministic, separate business logic from rendering and preserve order history.

## Evidence and scope
This case study is based on project documentation and repository structure. Source code remains private; runtime behavior, test pass rates, deployment status and individual contribution boundaries have not been independently verified. No performance or business-impact metrics are claimed.

## Screenshots
Pending approval. Show approved storefront imagery and a synthetic promotion or order summary.
