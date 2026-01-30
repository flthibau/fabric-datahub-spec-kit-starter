# 02 — Product Vision (Data Hub on Fabric RTI)

## Mission Statement

We provide a **Data Product Platform** (API + Fabric workload UI) that:

- Standardizes Data Product creation (contract, metadata, SLA)
- Automatically provisions RTI artifacts (Eventstream, KQL DB, tables)
- Enforces *shift-left data quality* and *data contracts*
- Offers a **self-service portal** for discovery and access requests

---

## Target Users

| Persona | Needs |
|---------|-------|
| **Data Producer** | Easy way to publish data with contracts and SLAs |
| **Data Consumer** | Discover, understand, and request access to data |
| **Domain Owner** | Govern and monitor their domain's Data Products |
| **Platform Admin** | Manage infrastructure, policies, and compliance |

---

## Key Capabilities

### 1. Data Product Registry
- Centralized catalog of all Data Products
- Rich metadata (owner, SLA, schema, lineage)
- Version history and compatibility tracking

### 2. Automated Provisioning
- One-click creation of RTI resources
- Eventstream + KQL DB + OneLake path
- Schema validation at ingestion

### 3. Self-Service Access
- Browse and search Data Products
- Request access with business justification
- Owner approval workflow

### 4. Governance & Quality
- Shift-left quality rules (hard/soft)
- SLA monitoring and alerting
- Audit trail for compliance

---

## Success Metrics

| Metric | Target |
|--------|--------|
| Time to publish a Data Product | < 1 hour |
| Time to discover and access | < 24 hours |
| Data quality (reject rate) | < 0.5% |
| SLA compliance | > 99.9% |
