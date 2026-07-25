# Rentara Codex Starter

This repository pack transfers the current Rentara product and architecture context into a form Codex can reliably use.

## What this pack contains

- `AGENTS.md` — repository-wide instructions for Codex
- `docs/` — product scope, architecture, domain model, and guardrails
- `prisma/schema.prisma` — first-pass relational model centred on the Tenancy/Rental Record
- `openapi/rentara-tenancy-v1.yaml` — first-pass API contract
- `tasks/001-bootstrap-and-tenancy-core.md` — the first implementation task
- `prompts/start-codex.md` — a ready-to-paste Codex prompt

## Recommended workflow

1. Create a new GitHub repository, for example `rentara-platform`.
2. Extract this pack into the repository root.
3. Commit it as the initial context commit.
4. Open the repository in Codex.
5. Paste the prompt from `prompts/start-codex.md`.
6. Review the implementation plan before allowing broad code changes.
7. Ask Codex to execute the task in small, reviewable commits.

## Product direction

Rentara V1 is a hybrid rental operating platform for individual landlords and tenants:

- landlord dashboard
- tenant mobile-first web experience
- digital rental record
- agreements and documents
- rent dues, payments, receipts, and ledger
- partner-led rent credit
- partner-led rental insurance
- bookable move-in, move-out, and periodic inspections by Rentara agents

The central domain object is the **Tenancy**, also called the **Rental Record**.
