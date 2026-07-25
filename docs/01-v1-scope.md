# Rentara V1 scope

## V1 experiences

### Landlord dashboard

- create and manage properties
- create a tenancy
- invite landlord/tenant participants
- upload or generate agreement metadata
- view rent schedule and dues
- view verified payment status and receipts
- book inspections
- view inspection reports
- raise and track support or maintenance issues
- view partner insurance or credit references where applicable

### Tenant experience

- accept an invitation to a tenancy
- view agreement and rental summary
- view rent due
- initiate a partner-supported payment
- see verified payment and receipt
- book or participate in inspections
- raise a maintenance issue
- access partner credit and insurance journeys
- view rental timeline

### Rentara agent experience

- see assigned inspections
- follow a structured room-wise checklist
- capture photos, videos, notes, inventory, and meter readings
- work with draft/offline-tolerant capture later
- submit a report
- collect acknowledgement

### Internal admin

- search users, properties, and tenancies
- inspect payment and webhook status
- manage inspection assignments
- resolve support issues
- review audit history
- never bypass core authorization without an auditable admin action

## In scope for the first engineering milestone

- repository bootstrap
- authentication boundary
- users and multi-role assignments
- properties
- tenancies and participants
- tenancy activation workflow
- rent schedule and rent dues
- payment-intent boundary and webhook model
- inspection booking skeleton
- audit events
- OpenAPI contract
- automated tests

## Explicitly out of scope

- property discovery/classifieds
- Rentara reputation score
- security-deposit custody
- wallet or escrow
- lending from Rentara's balance sheet
- insurance underwriting by Rentara
- Aadhaar storage
- full legal-document automation
- fully native Android/iOS applications
- multi-city field-operations optimisation
