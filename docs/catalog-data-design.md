
# QueueCloud - Catalog Module Data Design

## Owner
Pavithra

## Architecture Decision
Organization-specific service categories (Option A).

## 1. SERVICE_CATEGORY

- category_id (Primary Key)
- organization_id (Organization reference)
- category_name
- is_active

## 2. SERVICE

- service_id (Primary Key)
- organization_id (Organization reference)
- category_id (Category reference)
- service_name
- description
- estimated_duration_minutes
- is_active
- created_at
- updated_at

## 3. SERVICE_COUNTER_ELIGIBILITY

- service_id (Service reference)
- counter_id (Administration counter reference)

Composite Primary Key:
- service_id + counter_id

## Relationships

1. One organization has multiple categories.
2. One organization has multiple services.
3. One category contains multiple services.
4. One service can have multiple eligible counters.
5. One counter can handle multiple services.

## Business Rules

1. Each category belongs to one organization.
2. Each service belongs to one organization.
3. A service category must belong to the same organization.
4. Category names must be unique within an organization.
5. Inactive categories cannot receive new services.
6. Inactive services cannot be booked.
7. A service cannot be assigned twice to the same counter.
8. Only eligible and available counters can receive allocations.

## Module Ownership

- Organization records are managed by Organization Module.
- Service categories and services are managed by Catalog Module.
- Counter records are managed by Administration Module.
- Queue Module uses eligible counter information.

## Module Communication

- Organization provides organization information.
- Booking requests service information.
- Catalog provides eligible counter IDs.
- Smart Queue Allocation uses service duration and counter eligibility.
- Reporting receives queue statistics.

## Status
Phase 2 - Catalog Entity Relationship Design
Status: Finalized - Pending Team Review
