# Charlie — Mobility Management Platform

[← Portfolio index](../../README.md)

## Context and problem
A multi-service mobility platform needs to coordinate customer bookings, dispatch, driver activity and staff administration without duplicating business rules.

## Engineering approach
A shared Django service layer handles booking rules and persistence; a separate Next.js public frontend consumes the REST API. Staff, customers and drivers have dedicated interfaces.

## Technical stack
Django, Django REST Framework, Next.js, PostgreSQL, Docker, Pytest.

## Engineering decisions and capabilities
### Booking lifecycle
A shared booking model with service-specific details and transitions supports taxi, rental, driver and delivery workflows.

### Role-based access
Separate customer, driver, dispatcher and admin surfaces use role and object-level access boundaries.

### Data integrity
Central business rules coordinate assignments, scheduling and booking changes.

### Quality assurance
The repository documents automated tests for authorization, booking transitions, scheduling conflicts and other critical workflows.

## Conceptual architecture
```mermaid
flowchart LR
  U[Customer] --> W[Next.js storefront]
  W --> A[Django REST API]
  D[Driver PWA] --> S[Django service layer]
  B[Staff dashboard] --> S
  A --> S
  S --> P[(PostgreSQL)]
```
The diagram is a simplified, sanitized view of the documented design, not a production topology or a disclosure of internal infrastructure.

## Engineering takeaway
Separate public UI from shared domain logic; verify permissions and state transitions with test fixtures.

## Evidence and scope
This case study is based on project documentation and repository structure. Source code remains private; runtime behavior, test pass rates, deployment status and individual contribution boundaries have not been independently verified. No performance or business-impact metrics are claimed.

## Screenshots
Pending approval. Show a sanitized booking flow, a mock dispatch dashboard and a driver interface using synthetic records.
