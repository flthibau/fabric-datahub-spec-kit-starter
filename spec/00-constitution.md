# 00 — Constitution (Platform Guardrails)

> This document defines the non-negotiable principles and standards for the Fabric DataHub platform.
> Any deviation requires explicit approval from platform owners.

## Core Principles

1. **Data as a Product**: Every stream/table exposed to consumers must be encapsulated as a *Data Product* with Owner, SLA, contract, and documentation.

2. **Contract-First**: Versioned schema, declared compatibility, validation at ingestion (*shift-left*).

3. **Discoverability & Self-Service**: Catalog, mandatory metadata, access request workflow.

4. **Universal Data Products**: Each product is available **as stream** (RTI) and **as table** (OneLake) when applicable.

5. **Domain Ownership**: End-to-end responsibility by domain, including quality and support.

6. **Automation First**: Manual processes are bugs. Provisioning, validation, and governance must be automated.

7. **Observability by Default**: Every Data Product exposes metrics, logs, and traces for monitoring.

---

## Minimum Standards (MVP)

### Required Metadata
- `name`, `domain`, `owner`, `description`, `tags[]`, `sla.*`, `pii_level`, `retention`

### Schemas
- JSON Schema (default) + optional Avro/Protobuf
- Default compatibility rule: **BACKWARD**

### Quality
- *Hard* rules (reject) vs *soft* rules (quarantine)
- DLQ (Dead Letter Queue) mandatory

### Security
- RBAC per domain
- Least privilege principle
- PII masking as early as possible

---

## Semantic Versioning for Data Products

| Change Type | Version Bump | Compatibility |
|-------------|--------------|---------------|
| Remove required field | **MAJOR** (v1 → v2) | BREAKING — new endpoint |
| Rename field | **MAJOR** | BREAKING |
| Change field type | **MAJOR** | BREAKING |
| Add optional field | **MINOR** (v1.0 → v1.1) | BACKWARD compatible |
| Add enum value | **MINOR** | BACKWARD compatible |
| Fix description/docs | **PATCH** (v1.0.0 → v1.0.1) | Compatible |
| Fix quality rules bug | **PATCH** | Compatible |

### Coexistence Rules
- A **MAJOR** version creates a new Data Product (new `id`, new RTI endpoints)
- **MINOR/PATCH** versions are in-place; existing consumers are not impacted
- **Deprecation period**: minimum 30 days before sunset of a MAJOR version

---

## Lineage & Traceability

- Every Data Product **must** declare its sources (`lineage.upstream[]`)
- Lineage is automatically captured during RTI → OneLake provisioning
- Format: Fabric URIs (`fabric://rti/...`) or upstream Data Product identifiers

---

## Technology Stack

| Layer | Technology | Rationale |
|-------|------------|-----------|
| **Platform** | Microsoft Fabric | Enterprise analytics platform |
| **Real-time** | Fabric RTI (Eventstream, KQL DB) | Native streaming capabilities |
| **Storage** | OneLake (Delta tables) | Unified data lake |
| **Workload** | Fabric Extensibility Toolkit | Native Fabric integration |
| **Frontend** | React + TypeScript | FET standard stack |
| **Auth** | Microsoft Entra ID | Enterprise identity |
| **Schemas** | JSON Schema | Industry standard, tooling support |

---

## Non-Functional Requirements

| Requirement | Target | Measurement |
|-------------|--------|-------------|
| Availability | 99.9% | Uptime per month |
| Latency (stream) | < 5s P95 | Ingestion to query |
| Latency (table) | < 1h | Stream to table sync |
| Scalability | 10K Data Products | Per tenant |
| Recovery | RPO < 1h, RTO < 4h | Disaster recovery |

---

## Decision Log

| Date | Decision | Rationale | Owner |
|------|----------|-----------|-------|
| 2026-01-30 | Use FET over WDK | Modern toolkit, AI-enabled, simpler | @flthibau |
| 2026-01-30 | JSON Schema over Avro | Better tooling, Fabric native | @flthibau |
| 2026-01-30 | Spec Kit for SDD | Structured development, AI-assisted | @flthibau |
