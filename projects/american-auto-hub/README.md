# American Auto Hub — Automotive Retail Platform

[← Portfolio index](../../README.md)

## Context and problem
Automotive customers need to find appropriate parts, while the business needs a manageable catalogue, inventory, fulfillment and reporting.

## Engineering approach
The application combines a typed storefront with a relational catalogue, vehicle compatibility data, order workflows and a dedicated administration interface.

## Technical stack
Next.js, React, TypeScript, Prisma, PostgreSQL, Recharts.

## Engineering decisions and capabilities
### Product discovery
Vehicle make/model and fitment data complement product categories and search.

### Commerce
Cart and checkout workflows support customer orders and order confirmation.

### Business operations
Administrative screens support catalogue maintenance, stock tracking, fulfillment and settings.

### Reporting
Revenue, profit and product performance views support store management.

## Conceptual architecture
```mermaid
flowchart LR
  C[Customer] --> W[Next.js storefront]
  O[Store operator] --> A[Admin dashboard]
  W --> L[Commerce logic]
  A --> L
  L --> P[Prisma]
  P --> D[(PostgreSQL)]
  A --> R[Reporting charts]
```
The diagram is a simplified, sanitized view of the documented design, not a production topology or a disclosure of internal infrastructure.

## Engineering takeaway
Model product compatibility alongside commerce records; keep business reporting connected to order data.

## Evidence and scope
This case study is based on project documentation and repository structure. Source code remains private; runtime behavior, test pass rates, deployment status and individual contribution boundaries have not been independently verified. No performance or business-impact metrics are claimed.

## Screenshots
Pending approval. Show approved vehicle filtering, a product page and a report populated with synthetic figures.
