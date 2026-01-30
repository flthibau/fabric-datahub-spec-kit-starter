# 11 — Task Backlog

## How to Use This File

Tasks are organized by phase and priority. Each task has:
- **ID**: Unique identifier
- **Status**: `[ ]` Todo, `[x]` Done, `[-]` In Progress, `[~]` Blocked
- **Estimate**: Time estimate in hours
- **Dependencies**: Other tasks that must complete first

---

## Phase 1: Foundation

### Setup & Configuration

- [ ] **T1.1** Run FET setup script (1h)
  ```powershell
  cd ../fabric-extensibility-toolkit/scripts/Setup
  .\Setup.ps1 -WorkloadName "Org.DataHub"
  ```
  - Dependencies: None
  - Output: `.env.dev` configured, Entra App created

- [ ] **T1.2** Create DataProduct item type (1h)
  ```powershell
  .\CreateNewItem.ps1 -ItemName "DataProduct"
  ```
  - Dependencies: T1.1
  - Output: `Workload/app/items/DataProductItem/`, manifest files

- [ ] **T1.3** Configure Fabric workspace (1h)
  - Create workspace in Fabric portal
  - Assign capacity
  - Enable Developer Mode
  - Dependencies: None

- [ ] **T1.4** Verify development environment (2h)
  ```powershell
  cd ../scripts/Run
  .\StartDevServer.ps1
  .\StartDevGateway.ps1
  ```
  - Dependencies: T1.1, T1.2, T1.3
  - Verify: HelloWorld item loads in Fabric

---

## Phase 2: Core Item Implementation

### Data Models

- [ ] **T2.1** Create TypeScript types for DataProduct (2h)
  ```typescript
  // Workload/app/types/DataProduct.ts
  interface DataProduct {
    id: string;
    domain: string;
    owner: Owner;
    // ... from spec/03-data-product-template.md
  }
  ```
  - Dependencies: T1.2
  - Reference: `spec/03-data-product-template.md`

### UI Components

- [ ] **T2.2** Implement MetadataForm component (4h)
  ```
  Workload/app/components/DataProduct/MetadataForm.tsx
  ```
  - Fields: name, domain, owner, description, tags
  - Validation: required fields, naming conventions
  - Dependencies: T2.1

- [ ] **T2.3** Implement SlaForm component (2h)
  ```
  Workload/app/components/DataProduct/SlaForm.tsx
  ```
  - Fields: freshness, availability, completeness
  - Dependencies: T2.1

- [ ] **T2.4** Implement SecurityForm component (2h)
  ```
  Workload/app/components/DataProduct/SecurityForm.tsx
  ```
  - Fields: pii_level, rbac_roles
  - Dependencies: T2.1

- [ ] **T2.5** Implement SchemaEditor component (8h)
  ```
  Workload/app/components/DataProduct/SchemaEditor.tsx
  ```
  - JSON Schema editor (Monaco or similar)
  - Schema validation
  - Compatibility checking
  - Dependencies: T2.1

- [ ] **T2.6** Implement LineageForm component (4h)
  ```
  Workload/app/components/DataProduct/LineageForm.tsx
  ```
  - Add/remove upstream sources
  - Select relationship type
  - Dependencies: T2.1

### Item Editor

- [ ] **T2.7** Build DataProductItemEditor (8h)
  ```
  Workload/app/items/DataProductItem/DataProductItemEditor.tsx
  ```
  - Integrate all components with tabs
  - Use FET ItemEditor base component
  - Save/load from OneLake
  - Dependencies: T2.2, T2.3, T2.4, T2.5, T2.6

- [ ] **T2.8** Implement item persistence (4h)
  - Save DataProduct to OneLake
  - Load DataProduct from OneLake
  - Handle create vs update
  - Dependencies: T2.7

---

## Phase 3: Provisioning Engine

### API Clients

- [ ] **T3.1** Create FabricClient base class (2h)
  ```
  Workload/app/clients/FabricClient.ts
  ```
  - Authentication handling
  - Error handling
  - Base URL configuration

- [ ] **T3.2** Implement Eventstream client (4h)
  ```
  Workload/app/clients/EventstreamClient.ts
  ```
  - createEventstream()
  - getEventstream()
  - deleteEventstream()
  - Dependencies: T3.1

- [ ] **T3.3** Implement KQL Database client (4h)
  ```
  Workload/app/clients/KqlDatabaseClient.ts
  ```
  - createDatabase()
  - createTable()
  - Dependencies: T3.1

- [ ] **T3.4** Implement OneLake client (2h)
  ```
  Workload/app/clients/OneLakeClient.ts
  ```
  - createPath()
  - Dependencies: T3.1

### Provisioning Controller

- [ ] **T3.5** Create ProvisioningController (4h)
  ```
  Workload/app/controller/ProvisioningController.ts
  ```
  - provision(dataProduct): Creates all resources
  - deprovision(dataProduct): Deletes resources
  - Dependencies: T3.2, T3.3, T3.4

- [ ] **T3.6** Add Provision button to editor (2h)
  - Button in ribbon
  - Progress indicator
  - Success/error handling
  - Dependencies: T2.7, T3.5

- [ ] **T3.7** Store provisioned endpoints (2h)
  - Update DataProduct with rt_endpoints, table_endpoints
  - Update lifecycle status to "active"
  - Dependencies: T3.6

---

## Phase 4: Discovery & Access

### Catalog

- [ ] **T4.1** Create catalog entry point (4h)
  ```
  Workload/app/pages/Catalog.tsx
  ```
  - Workload entry point configuration
  - Route setup

- [ ] **T4.2** Implement DataProductCard component (4h)
  ```
  Workload/app/components/Catalog/DataProductCard.tsx
  ```
  - Preview card with key metadata
  - Status badge
  - Click to open

- [ ] **T4.3** Implement search functionality (4h)
  - Search by name, description, tags
  - Dependencies: T4.1

- [ ] **T4.4** Implement filters (4h)
  - Filter by domain, status, pii_level
  - Dependencies: T4.1

### Access Requests

- [ ] **T4.5** Create AccessRequest item type (2h)
  ```powershell
  .\CreateNewItem.ps1 -ItemName "AccessRequest"
  ```

- [ ] **T4.6** Implement AccessRequest form (4h)
  ```
  Workload/app/items/AccessRequestItem/
  ```
  - Select Data Product
  - Choose role
  - Enter justification
  - Dependencies: T4.5

- [ ] **T4.7** Implement approval workflow (8h)
  - Owner dashboard with pending requests
  - Approve/reject actions
  - Notification on status change
  - Dependencies: T4.6

- [ ] **T4.8** RBAC integration (4h)
  - Assign role on approval
  - Check permissions before access
  - Dependencies: T4.7

---

## Phase 5: Quality & Monitoring

### Quality Rules

- [ ] **T5.1** Implement QualityRulesEditor (4h)
  ```
  Workload/app/components/DataProduct/QualityRulesEditor.tsx
  ```
  - Define hard rules
  - Define soft rules
  - YAML preview
  - Dependencies: T2.7

- [ ] **T5.2** Create quality validation logic (8h)
  - Validate against schema
  - Apply hard rules
  - Apply soft rules
  - Dependencies: T5.1

### Monitoring

- [ ] **T5.3** Implement QualityDashboard (4h)
  ```
  Workload/app/components/DataProduct/QualityDashboard.tsx
  ```
  - Reject rate chart
  - Freshness chart
  - Completeness gauge
  - Dependencies: T2.7

- [ ] **T5.4** Create KQL queries for metrics (4h)
  - Query templates for common metrics
  - Dependencies: T3.3

- [ ] **T5.5** Set up alerting (4h)
  - SLA breach detection
  - Notification integration
  - Dependencies: T5.3

---

## Summary

| Phase | Tasks | Total Hours |
|-------|-------|-------------|
| Phase 1: Foundation | 4 | 5h |
| Phase 2: Core Item | 8 | 34h |
| Phase 3: Provisioning | 7 | 20h |
| Phase 4: Discovery | 8 | 34h |
| Phase 5: Quality | 5 | 24h |
| **Total** | **32** | **117h** |

---

## Sprint Planning Suggestion

### Sprint 1 (2 weeks)
- T1.1, T1.2, T1.3, T1.4 (Foundation)
- T2.1, T2.2, T2.3, T2.4 (Data models, basic forms)

### Sprint 2 (2 weeks)
- T2.5, T2.6, T2.7, T2.8 (Schema editor, full editor)

### Sprint 3 (2 weeks)
- T3.1 - T3.7 (Provisioning)

### Sprint 4 (2 weeks)
- T4.1 - T4.4 (Catalog)
- T4.5, T4.6 (Access requests)

### Sprint 5 (2 weeks)
- T4.7, T4.8 (Approval workflow)
- T5.1 - T5.5 (Quality & monitoring)
