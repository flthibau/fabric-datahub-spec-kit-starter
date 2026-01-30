# 00 — Constitution (Platform Guardrails)

## Core Principles

1. **Data as a Product**: Every stream/table exposed to consumers must be encapsulated as a *Data Product* with Owner, SLA, contract, and documentation.

2. **Contract-First**: Versioned schema, declared compatibility, validation at ingestion (*shift-left*).

3. **Discoverability & Self-Service**: Catalog, mandatory metadata, access request workflow.

4. **Universal Data Products**: Each product is available **as stream** (RTI) and **as table** (OneLake) when applicable.

5. **Domain Ownership**: End-to-end responsibility by domain, including quality and support.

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
