# Delivery Roadmap

## Milestone 1 — Repository and application foundation
- [x] Establish TypeScript npm-workspaces monorepo
- [x] Add Express API bootstrap and database-aware health endpoints
- [x] Add React/Vite dashboard shell with clearly marked sample metrics
- [x] Add environment template, local MongoDB Compose service, and CI workflow
- [x] Document architecture boundaries and safety principles
- [x] Add baseline API tests for liveness, readiness, and structured 404 responses
- [ ] Verify clean install, automated tests, typechecks, and production builds in CI

## Milestone 2 — Enterprise identity and tenancy
- [x] User registration and login with bcrypt password hashing
- [x] Short-lived access tokens and rotating, revocable refresh sessions
- [x] Organization creation and initial owner membership
- [x] Organization membership listing and secure tenant switching
- [x] Role/permission model and server-side authorization middleware
- [x] Protected dashboard entry and client session lifecycle with in-memory access tokens
- [x] Tenant-scoped member administration and membership isolation in database queries
- [x] Tenant-scoped audit event model and organization/member security events
- [x] Tenant-scoped invitation creation, hashed one-time tokens, expiry, revocation, and authenticated acceptance
- [ ] Email delivery adapter and registration-time invitation acceptance
- [ ] Cross-tenant integration tests, transaction-backed concurrent last-owner protection, and full security review

## Milestone 3 — Facilities and energy assets
- [x] Tenant-scoped facility model with site hierarchy, address, timezone, floor area, and lifecycle status
- [x] Facility CRUD/list/detail APIs with bounded pagination, literal search, and hierarchy-cycle prevention
- [x] Meter, solar PV, inverter, battery, EV charger, HVAC, generator, transformer, and equipment asset registry
- [x] Asset lifecycle, status, manufacturer/model, serial, capacity, and metadata fields
- [x] Tenant-scoped asset CRUD/list/detail APIs with facility ownership validation and soft decommissioning
- [x] Audit events for facility and asset mutations
- [x] Responsive authenticated Facilities and Energy Assets registry views with create/register, search, summary counts, and decommission actions
- [ ] Cross-tenant database integration tests, facility detail/edit workflows, and bulk import
- [ ] Bulk import, facility geospatial search, and asset document attachments

## Milestone 4 — Telemetry and real-time operations
- [x] Tenant-bound device provisioning, one-time 256-bit credentials, hash-at-rest storage, and revocation
- [x] Authenticated HTTP ingestion contract with strict measurement/unit validation and timestamp bounds
- [x] Optional MQTT subscriber adapter and local simulated meter publisher
- [x] Idempotent event persistence, tenant/time indexes, and device last-seen tracking
- [x] Tenant-scoped historical reading API and authenticated Server-Sent Events stream
- [x] Live telemetry workspace with device provisioning, revocation, stream status, and incoming measurements
- [ ] Cross-tenant database integration tests, MQTT end-to-end tests, backpressure/dead-letter handling, replay, and retention automation

## Milestone 5 — Energy intelligence
- [x] Tenant-scoped hourly/daily energy import/export and measured demand aggregation
- [x] Flat-rate cost estimation using an explicitly supplied tariff assumption
- [x] Explainable rolling-baseline consumption anomaly screening
- [x] Authenticated Energy analytics workspace with date filters and CSV export
- [ ] Forecasting model, forecast evaluation, and tariff-calendar integration
- [ ] Alert acknowledgement, assignment, escalation, and resolution lifecycle

## Milestone 6 — Flexibility and optimization
- [x] Demand-response scenario creation and tenant-scoped history
- [x] Battery dispatch simulator with power, capacity, and reserve-state constraints
- [x] Explainable interval recommendations and optional indicative tariff estimate
- [x] Proposal approval/rejection workflow with audit history
- [x] Time-of-use battery tariff schedule heuristic with SoC, charge/discharge power, and round-trip-efficiency constraints\n- [ ] Solar-aware charging, renewable/load forecasting, EV/HVAC flexibility, and grid constraint optimization
- [ ] Physical dispatch integration, telemetry-confirmed execution, and outcome measurement

## Milestone 7 — Maintenance, sustainability, and AI assistant
- [ ] Equipment health indicators and maintenance work orders
- [ ] Emissions calculations with factor/source provenance
- [ ] Permission-scoped AI assistant with grounded responses
- [ ] AI-generated operational summaries with citations to platform records

## Milestone 8 — Production hardening
- [ ] Unit, integration, and end-to-end coverage
- [ ] Rate limiting, security headers, secrets and dependency review
- [ ] Structured logs, metrics, tracing, and alerting
- [ ] Backup/restore runbook and retention policies
- [ ] Accessibility, performance, and responsive design review
- [ ] Deployment pipeline and production documentation


## Product focus and portfolio boundary
Voltwise's product identity is **Distributed Energy Asset & Facility Operations**. Keep future milestones centered on facility/asset lifecycle, device provisioning, telemetry reliability, operational review, and human-approved flexibility simulation. Broad portfolio forecasting, invoice reconciliation, and automated incident intelligence belong to GridPulse's distinct product positioning and should not be duplicated here without a clear operational reason.

This is a prioritization boundary, not a removal of existing functionality. Existing implemented features and open roadmap items remain intact. Physical equipment control, predictive diagnosis, and AI forecasting must not be claimed unless separately implemented and validated.
