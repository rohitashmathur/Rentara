# Domain model

## Central aggregate: Tenancy

A `Tenancy` represents one residential rental relationship for one property or property unit during a defined period.

The Tenancy owns or references:

- participants
- agreement versions
- documents
- rent dues
- payment intents and transactions
- receipts
- inspection bookings and reports
- future maintenance records
- future insurance and credit references
- audit events

## Important invariants

1. A tenancy must have at least one primary landlord and one primary tenant before activation.
2. A property cannot have overlapping ACTIVE tenancies unless explicitly approved for a multi-occupancy model.
3. A tenancy's rent amount and due day are snapshotted at activation.
4. Historical rent dues are never silently recalculated after activation.
5. Payment success is immutable except through explicit refund or reversal states.
6. Payment allocations cannot exceed the successful transaction amount.
7. A receipt is generated only from confirmed payment allocation.
8. Inspection reports are versioned or superseded; submitted evidence is not overwritten.
9. Sensitive state transitions create audit events.
10. External provider events are stored and processed idempotently.

## Aggregate boundaries

### User

Identity and role assignments. A user can participate in many tenancies in different roles.

### Property

A physical residential property or unit. Ownership records attach users to properties.

### Tenancy

The operational rental record.

### Payment

Provider-independent payment intent, transaction, allocation, and receipt records.

### Inspection

Booking, assignment, report, checklist items, and media evidence.

## Suggested tenancy lifecycle

```text
DRAFT
  -> PENDING_TENANT
  -> ACTIVE
  -> NOTICE_PERIOD
  -> ENDED

DRAFT or PENDING_TENANT
  -> CANCELLED
```

State transitions should be implemented as explicit application commands.
