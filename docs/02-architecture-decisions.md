# Architecture decisions

## ADR-001: One platform, role-aware experiences

Use one identity system and one shared rental domain. A user can be a landlord in one tenancy and a tenant in another.

Suggested routes:

- `/landlord`
- `/tenant`
- `/agent`
- `/admin`

Role and resource authorization is determined by the backend.

## ADR-002: Web-first PWA

V1 uses Next.js as a responsive PWA.

Reasons:

- landlord dashboards are naturally web-oriented
- tenant flows can be mobile-first
- faster deployment and iteration
- no app-store dependency
- one frontend codebase for the first launch

React Native with Expo may be introduced later for tenant and field-agent experiences when native camera, background upload, offline capture, or app-store distribution becomes important.

## ADR-003: Modular monolith

Use NestJS as one deployable backend divided into modules:

- Auth
- Users
- Properties
- Tenancies
- Agreements
- Documents
- Rent Dues
- Payments
- Inspections
- Notifications
- Support
- Admin
- Audit
- Partner Integrations

Do not split these into microservices in V1.

## ADR-004: PostgreSQL and Prisma

The domain is relational and requires:

- constraints
- transactions
- reporting
- payment consistency
- joins across users, properties, tenancies, dues, and payments

PostgreSQL is the source of truth. Prisma manages schema and migrations.

## ADR-005: Integration adapters

Payments, credit, insurance, e-sign, messaging, and storage must be integrated through adapter interfaces. Product code must not depend directly on a single provider's payload shape.

## ADR-006: REST and OpenAPI

Use REST for V1. The OpenAPI contract is versioned and reviewed with implementation.

## Suggested repository layout

```text
rentara/
├── apps/
│   ├── web/
│   └── api/
├── packages/
│   ├── contracts/
│   ├── validation/
│   ├── domain/
│   ├── api-client/
│   └── config/
├── prisma/
├── openapi/
├── docs/
└── tasks/
```
