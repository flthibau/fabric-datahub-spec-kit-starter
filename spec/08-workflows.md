# 08 — Workflows

## 1. Create Data Product (Happy Path)

```mermaid
sequenceDiagram
    participant Owner
    participant Portal
    participant RegistryAPI
    participant ProvisioningAPI
    participant FabricRTI
    participant OneLake

    Owner->>Portal: Create Data Product
    Portal->>RegistryAPI: POST /data-products (metadata + contract)
    RegistryAPI->>RegistryAPI: Validate JSON Schema
    RegistryAPI->>RegistryAPI: Check naming conventions
    RegistryAPI-->>Portal: 201 Created (id, status: draft)
    
    Owner->>Portal: Request provisioning
    Portal->>ProvisioningAPI: POST /provision/{id}
    ProvisioningAPI->>FabricRTI: Create Eventstream
    ProvisioningAPI->>FabricRTI: Create KQL Database
    ProvisioningAPI->>OneLake: Create Delta table path
    ProvisioningAPI->>RegistryAPI: PATCH status: active
    ProvisioningAPI-->>Portal: 200 OK (endpoints)
    
    Portal-->>Owner: Data Product active ✓
```

### Detailed Steps
1. **Submit metadata**: `POST /data-products` with complete template
2. **Validate contract**: JSON Schema validated, compatibility verified
3. **Provision**: Auto-create Eventstream + KQL DB + OneLake path
4. **Publish**: Appears in catalog, searchable

---

## 2. Update Data Product (New Version)

```mermaid
flowchart TD
    A[Owner submits change] --> B{Change type?}
    B -->|PATCH/MINOR| C[Validate BACKWARD compatibility]
    B -->|MAJOR| D[Create new Data Product v2]
    
    C --> E{Compatible?}
    E -->|Yes| F[Update in-place]
    E -->|No| G[Reject - suggest MAJOR]
    
    D --> H[New ID + endpoints]
    H --> I[Coexistence period v1 + v2]
    
    F --> J[Notify consumers]
    I --> J
```

### Compatibility Rules
| Change | Allowed in MINOR? | Action |
|--------|-------------------|--------|
| Add optional field | ✅ Yes | Update in-place |
| Remove field | ❌ No | Requires MAJOR |
| Change type | ❌ No | Requires MAJOR |
| Add enum value | ✅ Yes | Update in-place |

---

## 3. Deprecation & Sunset

```mermaid
stateDiagram-v2
    [*] --> Draft: Creation
    Draft --> Active: Provisioning OK
    Active --> Deprecated: Owner triggers deprecation
    Deprecated --> Sunset: After period (min 30d)
    Sunset --> [*]: Resources deleted
    
    Active --> Active: MINOR/PATCH updates
```

### Deprecation Process
1. **Owner triggers**: `PATCH /data-products/{id}` with `status: deprecated`
2. **Notification**: All consumers receive alert (email + Teams)
3. **Grace period**: Minimum 30 days (configurable)
4. **Migration support**: Documentation of migration path to v2
5. **Sunset**: After period, `DELETE /provision/{id}` removes resources
6. **Archive**: Metadata retained 1 year for audit

### Typical Timeline
| Day | Action |
|-----|--------|
| D+0 | Status → deprecated, notification |
| D+7 | Reminder to non-migrated consumers |
| D+21 | Final warning |
| D+30 | Sunset possible (if all migrated) |
| D+60 | Forced sunset |

---

## 4. Access Request

```mermaid
sequenceDiagram
    participant Consumer
    participant Portal
    participant AccessAPI
    participant Owner
    participant RBAC

    Consumer->>Portal: Request access to Data Product
    Portal->>AccessAPI: POST /access-requests
    AccessAPI->>Owner: Notification (Teams/Email)
    
    alt Approved
        Owner->>Portal: Approve
        Portal->>AccessAPI: PATCH /access-requests/{id} (approved)
        AccessAPI->>RBAC: Assign role
        AccessAPI->>Consumer: Notification (approved)
    else Rejected
        Owner->>Portal: Reject (with reason)
        Portal->>AccessAPI: PATCH /access-requests/{id} (rejected)
        AccessAPI->>Consumer: Notification (rejected + reason)
    end
```

### SLAs
| Metric | Target |
|--------|--------|
| Owner response time | < 48h |
| Auto-approval (same domain) | Immediate |
| Escalation if no response | D+3 → Platform Admin |

---

## 5. Incident Management

### Alert Flow
```
Quality KPI breach → Alert → On-call Owner → Investigate → Fix → Post-mortem
```

### Severity Levels
| Sev | Criteria | Response SLA | Example |
|-----|----------|--------------|---------|
| P1 | Data Product down | 15 min | Eventstream stopped |
| P2 | Major SLA breach | 1h | Freshness > 1min |
| P3 | Minor SLA breach | 4h | Reject rate > 1% |
| P4 | Slight degradation | 24h | Completeness 99.2% |
