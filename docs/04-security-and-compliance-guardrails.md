# Security and compliance guardrails

This document defines product-engineering boundaries, not legal advice.

## Payments

- Rentara integrates an authorised payment provider.
- Rentara V1 does not operate a wallet, escrow, pooled settlement account, or deposit-custody product.
- Do not store card credentials.
- Treat verified provider webhooks as the primary payment-confirmation mechanism.
- Verify signatures, timestamps, provider account, amount, currency, and idempotency identifiers.
- Reconcile payment and settlement records separately.

## Credit

- Credit is offered by a regulated third-party partner.
- Rentara stores only the minimum application reference and user-consented status data needed for the experience.
- Lender disclosures and final eligibility remain partner-owned.
- Do not describe credit as guaranteed.

## Insurance

- Insurance products are issued or distributed through an appropriately licensed partner.
- The partner owns regulated disclosures, quote, issuance, and claims workflows.
- Rentara stores policy references and user-consented status information.

## Personal data

- Collect data for a clear purpose and with an explicit user action.
- Apply role-based and tenancy-level authorization.
- Use signed, short-lived URLs for documents and inspection media.
- Support correction, export, retention, and deletion workflows as the product matures.
- Keep secrets and personal data out of application logs.
- Do not store Aadhaar numbers or Aadhaar document images in V1.
- Encrypt data in transit and use managed encryption at rest.
- Maintain auditable access for sensitive admin actions.

## Documents and media

- Store object metadata in PostgreSQL and bytes in object storage.
- Record checksum, uploader, MIME type, size, and tenancy scope.
- Scan uploaded files before making them available.
- Do not expose public bucket URLs for private documents.
