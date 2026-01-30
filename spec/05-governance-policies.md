# 05 — Governance Policies

## 1. Data Quality (Shift-Left)

### Hard Rules (Reject → DLQ)
| Rule | Description | Action |
|------|-------------|--------|
| Required fields | `order_id`, `customer_id`, `order_ts` mandatory | REJECT |
| Currency format | ISO-4217 (3 uppercase letters) | REJECT |
| Numeric constraints | `amount >= 0`, `items[].qty >= 1`, `items[].price >= 0` | REJECT |
| Schema validation | Conformity to declared JSON Schema | REJECT |

### Soft Rules (Quarantine → Review)
| Rule | Description | Action |
|------|-------------|--------|
| Freshness | `order_ts` > now() − 24h | QUARANTINE |
| Outliers | `amount` outside [P1, P99] historical range | QUARANTINE + ALERT |
| Duplicates | Same `order_id` within 1h window | QUARANTINE |

### KPIs & SLOs
| Metric | Threshold | Alert |
|--------|-----------|-------|
| Reject rate | < 0.5% | > 1% → PagerDuty |
| Freshness P95 | < 5s | > 10s → Slack |
| Completeness | ≥ 99.5% | < 99% → Email owner |
| Availability | ≥ 99.9% | Downtime > 5min → Incident |

---

## 2. Security & Access

### PII Classification
| Level | Description | Treatment |
|-------|-------------|-----------|
| `none` | No personal data | Standard access |
| `low` | Indirect PII (e.g., order patterns) | Domain-restricted access |
| `high` | Direct PII (email, phone, address) | Masking, encryption, audit log |

### RBAC by Domain
```yaml
roles:
  - name: domain.reader
    permissions: [read, discover]
  - name: domain.contributor
    permissions: [read, discover, create, update]
  - name: domain.owner
    permissions: [read, discover, create, update, delete, approve_access]
  - name: platform.admin
    permissions: [all]
```

### Access Workflow
1. Consumer submits `POST /access-requests` with business justification
2. Data Product Owner receives notification (Teams/Email)
3. Owner approves/rejects in portal (SLA: 48h)
4. If approved → RBAC role assigned automatically
5. All access events logged for audit

---

## 3. Retention & Archiving

| Tier | Duration | Storage | Cost |
|------|----------|---------|------|
| Hot (RTI stream) | 7-30 days | Eventstream | $$$ |
| Warm (OneLake) | 30-365 days | Delta tables | $$ |
| Cold (archive) | 1-7 years | Compressed Parquet | $ |

### Purge Rules
- Automatic purge after retention expiration
- Exception: Data under *legal hold*
- Owner notification 7 days before purge

---

## 4. Audit & Compliance

### Audited Events
- Data Product creation/modification/deletion
- Schema changes (contract)
- Access to PII high data
- RBAC modifications

### Reports
- Fabric Dashboard: Real-time metrics
- Monthly export: SOC2/GDPR compliance
- Lineage report: Impact analysis
