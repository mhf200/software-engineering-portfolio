# Jouni Style — Fashion Commerce Platform

[← Portfolio index](../../README.md)

## Context and problem
A fashion retailer needs a cohesive mobile storefront and an administrative system for day-to-day commerce operations.

## Engineering approach
The project uses a Next.js application with a Prisma-backed relational data layer, administrative role boundaries and documented automated testing and deployment.

## Technical stack
Next.js, React, TypeScript, Prisma, PostgreSQL, Redis, Docker, Vitest, Playwright.

## Engineering decisions and capabilities
### Storefront
A responsive editorial shopping experience presents products and collections.

### Administration
Different administrative roles support store, order and content management responsibilities.

### Persistence
Relational data and migrations support repeatable database setup.

### Testing and deployment
Vitest, Playwright and Docker configuration provide paths for automated checks and reproducible deployment.

## Conceptual architecture
```mermaid
flowchart LR
  C[Shopper] --> N[Next.js app]
  M[Store staff] --> A[Admin interface]
  A --> N
  N --> V[Validation and domain logic]
  V --> P[Prisma]
  P --> D[(PostgreSQL)]
  N -. Optional .-> R[(Redis)]
```
The diagram is a simplified, sanitized view of the documented design, not a production topology or a disclosure of internal infrastructure.

## Engineering takeaway
Use role-aware application boundaries, database migrations and repeatable browser tests.

## Evidence and scope
This case study is based on project documentation and repository structure. Source code remains private; runtime behavior, test pass rates, deployment status and individual contribution boundaries have not been independently verified. No performance or business-impact metrics are claimed.

## Screenshots
Pending approval. Show approved desktop and mobile storefront views plus a demo administrative dashboard.
