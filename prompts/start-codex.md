Read `AGENTS.md` and every document it references.

Then review `tasks/001-bootstrap-and-tenancy-core.md`, `prisma/schema.prisma`, and `openapi/rentara-tenancy-v1.yaml`.

Before editing files:

1. Summarize your understanding of Rentara V1 in no more than 12 bullets.
2. Identify any inconsistencies or invalid constructs in the proposed Prisma schema or OpenAPI contract.
3. Propose a phased implementation plan with review checkpoints.
4. State the exact commands you expect to run.

After I approve the plan, implement Task 001. Keep the architecture as a TypeScript modular monolith. Do not add features outside the approved task. Add tests for authorization, idempotency, state transitions, and optimistic concurrency. Run formatting, linting, type-checking, migrations, and tests, and report the actual results.
