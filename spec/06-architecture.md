# 06 — Logical Architecture

## High-Level Overview

```
[Sources] → [RTI Eventstreams] → [KQL DB] → (Real-time Streams)
                                   ↓
                              [OneLake Tables] → (Analytics)
```

---

## Component Diagram

```mermaid
flowchart TB
    subgraph Sources
        S1[IoT Devices]
        S2[Applications]
        S3[External APIs]
    end
    
    subgraph DataHub Platform
        subgraph Workload["Fabric Workload (FET)"]
            UI[DataHub Portal]
            API[Platform APIs]
        end
        
        subgraph Registry
            META[Metadata Store]
            SCHEMA[Schema Registry]
        end
        
        subgraph Provisioning
            PROV[Provisioning Engine]
        end
    end
    
    subgraph Fabric RTI
        ES[Eventstream]
        KQL[KQL Database]
    end
    
    subgraph OneLake
        DELTA[Delta Tables]
    end
    
    Sources --> ES
    ES --> KQL
    KQL --> DELTA
    
    UI --> API
    API --> Registry
    API --> PROV
    PROV --> ES
    PROV --> KQL
    PROV --> DELTA
```

---

## Data Flow

1. **Ingestion**: Sources push events to Eventstream
2. **Validation**: Schema validation at ingestion (reject → DLQ)
3. **Processing**: KQL DB for real-time queries
4. **Persistence**: Delta tables in OneLake for analytics
5. **Discovery**: Metadata indexed in Registry for search

---

## Key Integrations

| Component | Fabric Service | Purpose |
|-----------|----------------|---------|
| Eventstream | RTI | Real-time ingestion |
| KQL Database | RTI | Stream processing & queries |
| OneLake | Storage | Unified data lake |
| Entra ID | Identity | Authentication & RBAC |
| Fabric APIs | Platform | CRUD operations |

---

## Deployment Model

- **Workload**: Hosted by customer, rendered in Fabric via iFrame
- **Manifest-driven**: Entry points declared in FET manifest
- **Multi-tenant**: Workload code in customer's cloud, Fabric provides context
