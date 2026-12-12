# Diab Artwork — Personalized Commerce Platform

[← Portfolio index](../../README.md)

## Context and problem
A personalized gift retailer needs bilingual product discovery, inventory tracking and flexible gift and ordering workflows.

## Engineering approach
Repository documentation describes a Next.js catalogue that evolved into a database-backed shop with server-side price checks and management tools. Optional gift-builder features are documented; current public availability has not been confirmed.

## Technical stack
Next.js, React, TypeScript, SQLite, Tailwind CSS, Motion.

## Engineering decisions and capabilities
### Bilingual experience
Arabic and English storefront content supports different reading directions.

### Order and stock logic
Server-side price checks and documented stock changes protect order consistency.

### Personalization
The repository describes gift configuration, customization and gift-card workflows.

### Management
Administrative tools cover products, orders, settings and reporting.

## Conceptual architecture
```mermaid
flowchart LR
  C[Customer] --> W[Bilingual storefront]
  G[Optional gift configuration] --> W
  W --> S[Server-side commerce logic]
  A[Admin interface] --> S
  S --> D[(SQLite)]
  S --> F[Media storage]
```
The diagram is a simplified, sanitized view of the documented design, not a production topology or a disclosure of internal infrastructure.

## Engineering takeaway
Keep pricing and stock decisions server-side; maintain accurate documentation as product scope evolves.

## Evidence and scope
This case study is based on project documentation and repository structure. Source code remains private; runtime behavior, test pass rates, deployment status and individual contribution boundaries have not been independently verified. No performance or business-impact metrics are claimed.

## Screenshots
Pending approval. Show approved product catalogue and a synthetic personalized gift or order flow only if that feature is currently enabled.
