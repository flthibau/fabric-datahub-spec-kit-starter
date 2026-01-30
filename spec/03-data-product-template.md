# 03 — Data Product Template

A Data Product is defined using the following YAML structure:

```yaml
id: <domain>.<name>.v<major>
domain: <domain>
owner:
  name: <team/owner>
  email: <group@company.com>
description: <short business description>
tags: [<tag1>, <tag2>]

# Exposure modes
exposed_as:
  stream: true
  table: true

# Real-time endpoints (provisioned automatically)
rt_endpoints:
  eventstream: fabric://rti/<workspace>/<eventstreamName>
  kql_db: fabric://rti/<workspace>/<kqlDbName>

# Table endpoints (provisioned automatically)
table_endpoints:
  onelake_path: /domains/<domain>/<name>/v<major>/table

# Service Level Agreements
sla:
  freshness: "<5s"
  availability: "99.9%"
  completeness: ">= 99.5%"

# Data retention policies
retention:
  raw_stream: "30d"
  curated_table: "365d"

# Data Contract reference
contract:
  schema_ref: contracts/schemas/<name>.schema.json
  format: jsonschema
  compatibility: BACKWARD

# Quality rules reference
quality_rules_ref: policies/quality-rules.yaml

# Security classification
security:
  pii_level: none|low|high
  rbac_roles: [<role1>, <role2>]

# Lineage tracking
lineage:
  upstream:
    - id: <source-product-id>          # e.g., sales.raw-events.v1
      type: data-product|eventstream|external
      relationship: derived|aggregated|enriched
  downstream: []                       # auto-populated by platform

# Registered consumers
consumers:
  - <systemA>
  - <dashboardB>

# Lifecycle management
lifecycle:
  status: draft|active|deprecated|sunset
  created_at: <ISO8601>
  deprecated_at: null
  sunset_at: null
```

---

## Field Descriptions

| Field | Required | Description |
|-------|----------|-------------|
| `id` | ✅ | Unique identifier: `<domain>.<name>.v<major>` |
| `domain` | ✅ | Business domain (e.g., sales, finance, hr) |
| `owner` | ✅ | Team or person responsible |
| `description` | ✅ | Business description (what, why, for whom) |
| `tags` | ✅ | Searchable keywords |
| `exposed_as` | ✅ | Stream and/or table availability |
| `sla` | ✅ | Service level commitments |
| `contract` | ✅ | Schema reference and compatibility mode |
| `security` | ✅ | PII level and access roles |
| `lineage` | ✅ | Data sources (upstream) |
| `lifecycle` | ✅ | Current status and dates |
| `rt_endpoints` | Auto | Provisioned RTI endpoints |
| `table_endpoints` | Auto | Provisioned OneLake path |
| `consumers` | Optional | List of known consumers |
