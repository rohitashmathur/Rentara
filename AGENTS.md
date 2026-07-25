# Rentara repository instructions

## Read before changing code

Read these files in order before implementing a task:

1. `docs/00-product-context.md`
2. `docs/01-v1-scope.md`
3. `docs/02-architecture-decisions.md`
4. `docs/03-domain-model.md`
5. `docs/04-security-and-compliance-guardrails.md`
6. The relevant file under `tasks/`

When product requirements conflict, stop and explain the conflict instead of silently choosing one.

## Product invariant

The central aggregate is `Tenancy`, also called the Rental Record. Agreements, participants, rent dues, payments, documents, inspections, insurance references, and credit references must attach to a tenancy.

A user may hold multiple roles at the same time. Never permanently classify a user as only LANDLORD or only TENANT.

## Technology constraints

- TypeScript in strict mode
- `pnpm` workspace
- Turborepo-style monorepo
- Next.js for responsive PWA
- NestJS modular monolith for backend
- PostgreSQL
- Prisma ORM
- Supabase Auth integration boundary
- Object storage integration boundary compatible with Supabase Storage or S3
- REST API described by OpenAPI
- Zod for shared request validation where appropriate

Do not introduce microservices, GraphQL, MongoDB, event sourcing, Kubernetes, or a native mobile app unless a later approved ADR requires it.

## Backend rules

- Keep business rules in domain/application services, not controllers.
- Every mutating endpoint requires authentication and tenancy-level authorization.
- Payment success must only be accepted from a verified provider webhook or a controlled manual-confirmation workflow.
- Never trust a frontend success callback as proof of payment.
- Payment and webhook handlers must be idempotent.
- Keep an append-only audit trail for sensitive state transitions.
- Use database transactions for tenancy activation, payment allocation, receipt generation, and other multi-write workflows.
- Store money using decimal database types; never floating point.
- Store timestamps in UTC.
- Prefer explicit state transitions over arbitrary status updates.

## Privacy and partner boundaries

- Do not store card credentials.
- Do not build a wallet, escrow, deposit-holding system, lending engine, or insurance underwriting engine in V1.
- Credit is supplied by a regulated third-party partner.
- Insurance is supplied through a licensed partner.
- Minimise identity data; do not add Aadhaar storage to V1.
- Documents and inspection media require authorization checks and signed access URLs.
- Avoid logging personal documents, access tokens, payment payload secrets, or unredacted sensitive fields.

## Engineering quality

For every implementation task:

1. Explain the plan.
2. Make the smallest coherent change.
3. Add or update tests.
4. Run formatting, linting, type checking, and tests.
5. Report commands run and results.
6. Update OpenAPI and domain documentation when behaviour changes.
7. Do not claim success when commands fail or are unavailable.

## Definition of done

A task is done only when:

- acceptance criteria are met
- migrations are included when required
- authorization is tested
- unhappy paths are tested
- API contract matches implementation
- no secrets are committed
- relevant documentation is updated
