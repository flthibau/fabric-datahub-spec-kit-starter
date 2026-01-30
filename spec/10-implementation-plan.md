# 10 — Implementation Plan

## Overview

This plan describes how to implement the Fabric DataHub platform using:
- **Fabric Extensibility Toolkit (FET)** for the workload
- **Fabric RTI** for real-time data (Eventstream, KQL DB)
- **OneLake** for persistent storage
- **Entra ID** for authentication

---

## Phase 1: Foundation (Week 1-2)

### 1.1 FET Workload Setup
```
📁 fabric-extensibility-toolkit/
├── Workload/
│   ├── .env.dev
│   ├── app/
│   │   ├── items/
│   │   │   └── DataProductItem/          ← Create this
│   │   │       ├── DataProductItemEditor.tsx
│   │   │       ├── DataProductItemView.tsx
│   │   │       └── index.ts
│   │   ├── components/
│   │   │   └── DataProduct/              ← Reusable components
│   │   │       ├── MetadataForm.tsx
│   │   │       ├── SchemaEditor.tsx
│   │   │       ├── LineageGraph.tsx
│   │   │       └── QualityDashboard.tsx
│   │   └── clients/
│   │       └── FabricRtiClient.ts        ← RTI API wrapper
│   └── Manifest/
│       └── items/
│           └── DataProductItem/
│               ├── DataProductItem.json
│               └── DataProductItem.xml
```

### 1.2 Tasks
| Task | Description | Est. |
|------|-------------|------|
| T1.1 | Run FET Setup.ps1 with WorkloadName "Org.DataHub" | 1h |
| T1.2 | Create DataProduct item with CreateNewItem.ps1 | 1h |
| T1.3 | Configure Entra App for authentication | 2h |
| T1.4 | Set up dev workspace in Fabric | 1h |
| T1.5 | Verify HelloWorld item works | 2h |

---

## Phase 2: Core Item Implementation (Week 3-4)

### 2.1 DataProduct Item Editor

```tsx
// DataProductItemEditor.tsx - Structure
<ItemEditor>
  <Ribbon>
    <SaveButton />
    <ProvisionButton />
    <DeprecateButton />
  </Ribbon>
  
  <Tabs>
    <Tab label="Overview">
      <MetadataForm />        {/* name, domain, owner, description, tags */}
      <SlaForm />             {/* freshness, availability, completeness */}
      <SecurityForm />        {/* pii_level, rbac_roles */}
    </Tab>
    
    <Tab label="Contract">
      <SchemaEditor />        {/* JSON Schema editor with validation */}
      <CompatibilityInfo />   {/* BACKWARD/FORWARD/FULL */}
    </Tab>
    
    <Tab label="Lineage">
      <LineageGraph />        {/* upstream/downstream visualization */}
    </Tab>
    
    <Tab label="Quality">
      <QualityRulesEditor />  {/* hard/soft rules */}
      <QualityMetrics />      {/* reject rate, freshness, completeness */}
    </Tab>
    
    <Tab label="Access">
      <ConsumersList />       {/* who has access */}
      <AccessRequests />      {/* pending requests */}
    </Tab>
  </Tabs>
</ItemEditor>
```

### 2.2 Tasks
| Task | Description | Est. |
|------|-------------|------|
| T2.1 | Implement MetadataForm component | 4h |
| T2.2 | Implement SchemaEditor with JSON Schema validation | 8h |
| T2.3 | Implement SLA and Security forms | 4h |
| T2.4 | Create DataProduct TypeScript types from template | 2h |
| T2.5 | Implement save/load to OneLake | 4h |

---

## Phase 3: Provisioning Engine (Week 5-6)

### 3.1 Architecture

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│  DataHub Portal │────▶│  Provisioning    │────▶│  Fabric APIs    │
│  (FET Workload) │     │  Controller      │     │  (REST)         │
└─────────────────┘     └──────────────────┘     └─────────────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │  Created Resources   │
                    ├──────────────────────┤
                    │ • Eventstream        │
                    │ • KQL Database       │
                    │ • KQL Tables         │
                    │ • OneLake Path       │
                    └──────────────────────┘
```

### 3.2 Fabric RTI API Integration
```typescript
// FabricRtiClient.ts
class FabricRtiClient {
  async createEventstream(workspaceId: string, name: string, schema: JsonSchema): Promise<EventstreamInfo>
  async createKqlDatabase(workspaceId: string, name: string): Promise<KqlDatabaseInfo>
  async createKqlTable(dbId: string, tableName: string, schema: JsonSchema): Promise<KqlTableInfo>
  async createOneLakePath(workspaceId: string, path: string): Promise<OneLakeInfo>
}
```

### 3.3 Tasks
| Task | Description | Est. |
|------|-------------|------|
| T3.1 | Implement FabricRtiClient | 8h |
| T3.2 | Create ProvisioningController | 4h |
| T3.3 | Add provision button to ItemEditor | 2h |
| T3.4 | Handle provisioning status and errors | 4h |
| T3.5 | Store endpoints in item metadata | 2h |

---

## Phase 4: Discovery & Access (Week 7-8)

### 4.1 Catalog View

```tsx
// DataHubCatalog.tsx - Workload entry point
<CatalogView>
  <SearchBar onSearch={handleSearch} />
  <Filters>
    <DomainFilter />
    <StatusFilter />
    <PiiLevelFilter />
  </Filters>
  <DataProductGrid>
    {products.map(p => <DataProductCard key={p.id} product={p} />)}
  </DataProductGrid>
</CatalogView>
```

### 4.2 Access Request Workflow
```
Consumer requests access
        │
        ▼
  ┌─────────────┐
  │ Create      │
  │ AccessRequest│
  └─────────────┘
        │
        ▼
  ┌─────────────┐     ┌─────────────┐
  │ Notify      │────▶│ Owner       │
  │ Owner       │     │ Dashboard   │
  └─────────────┘     └─────────────┘
        │
        ▼
  ┌─────────────┐
  │ Approved?   │
  └─────────────┘
    │         │
   Yes        No
    │         │
    ▼         ▼
  Assign    Notify
  RBAC      Requester
  Role      (rejected)
```

### 4.3 Tasks
| Task | Description | Est. |
|------|-------------|------|
| T4.1 | Create CatalogView component | 8h |
| T4.2 | Implement search and filters | 4h |
| T4.3 | Create AccessRequest item type | 4h |
| T4.4 | Implement approval workflow | 8h |
| T4.5 | Add notifications (Teams integration) | 4h |

---

## Phase 5: Quality & Monitoring (Week 9-10)

### 5.1 Quality Rules Engine
- Validate incoming events against JSON Schema
- Apply hard rules → reject to DLQ
- Apply soft rules → quarantine for review
- Calculate quality metrics

### 5.2 Tasks
| Task | Description | Est. |
|------|-------------|------|
| T5.1 | Implement QualityRulesEditor | 4h |
| T5.2 | Create quality validation logic | 8h |
| T5.3 | Build QualityDashboard component | 4h |
| T5.4 | Set up KQL queries for metrics | 4h |
| T5.5 | Create alerting rules | 4h |

---

## Technical Decisions

### Storage Model
```
OneLake/
└── domains/
    └── {domain}/
        └── {product-name}/
            └── v{major}/
                ├── _metadata/
                │   └── dataproduct.json    ← Item metadata
                ├── _contract/
                │   └── schema.json         ← JSON Schema
                ├── _quality/
                │   └── rules.yaml          ← Quality rules
                └── data/
                    └── *.parquet           ← Actual data (Delta)
```

### State Management
- Item state stored in OneLake (via FET)
- Transient state in React (useState/useReducer)
- No external database required for MVP

### API Strategy
- Use Fabric Public REST APIs directly
- Wrap in TypeScript clients for type safety
- Authentication via Fabric host SDK

---

## Milestones

| Milestone | Target | Deliverables |
|-----------|--------|--------------|
| M1: Foundation | Week 2 | FET setup, HelloWorld working |
| M2: Core Editor | Week 4 | DataProduct item with metadata & schema |
| M3: Provisioning | Week 6 | Auto-create RTI resources |
| M4: Discovery | Week 8 | Catalog, search, access requests |
| M5: MVP | Week 10 | Quality rules, monitoring dashboard |

---

## Risks & Mitigations

| Risk | Impact | Mitigation |
|------|--------|------------|
| Fabric API limitations | High | Early prototyping, fallback to manual |
| FET learning curve | Medium | Follow official docs, use AI assistance |
| RTI provisioning complexity | High | Start with manual, automate incrementally |
| Performance at scale | Medium | Pagination, lazy loading, caching |
