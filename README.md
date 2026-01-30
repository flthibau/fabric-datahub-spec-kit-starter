# Fabric DataHub — Spec Kit Starter

A **starter kit** for building a **Data Products platform** on top of **Microsoft Fabric RTI**, inspired by Confluent's approach (Data as a Product, Data Contracts, Discoverability, Stream Governance) and powered by **GitHub Spec Kit** (Spec-Driven Development).

## 🎯 Vision

Build a **native Fabric workload** that exposes **Data Products** with:
- **Data Contracts** (JSON Schema, BACKWARD compatibility)
- **Automated provisioning** RTI (Eventstream, KQL DB) + OneLake
- **Self-service portal** for discovery and access requests
- **Shift-left governance** (quality, SLA, security)

---

## 🛠️ Prerequisites

### 1. Spec Kit (GitHub)
```bash
# Install with uv (recommended)
uv tool install specify-cli --from git+https://github.com/github/spec-kit.git
specify --version
```
📚 Repo: https://github.com/github/spec-kit

### 2. Fabric Extensibility Toolkit (Microsoft)
```bash
# Fork and clone the official Starter-Kit
git clone https://github.com/microsoft/fabric-extensibility-toolkit.git
```
📚 Repo: https://github.com/microsoft/fabric-extensibility-toolkit  
📚 Docs: https://learn.microsoft.com/fabric/extensibility-toolkit

### 3. Fabric Environment
- **Fabric Tenant** with assigned capacity
- **Fabric Workspace** for development
- **Entra App** (auto-created by FET setup or existing)
- **Developer Mode** enabled in Fabric settings

---

## 🚀 Quick Start

### Step 1: Initialize Spec Kit in this repo
```bash
cd fabric-datahub-spec-kit-starter

# Initialize Spec Kit (merge with existing specs)
specify init . --ai copilot --force
```

### Step 2: Drive development with slash commands
In VS Code with GitHub Copilot:
```
/speckit.constitution   # Review principles (see spec/00-constitution.md)
/speckit.specify        # Clarify requirements
/speckit.clarify        # Identify unclear areas
/speckit.plan           # Create technical plan
/speckit.tasks          # Generate tasks
/speckit.implement      # Implement
```

### Step 3: Configure Fabric Extensibility Toolkit
```bash
# Clone FET in a separate folder or as submodule
git clone https://github.com/microsoft/fabric-extensibility-toolkit.git ../fabric-extensibility-toolkit

# Run FET setup
cd ../fabric-extensibility-toolkit/scripts/Setup
.\Setup.ps1 -WorkloadName "Org.DataHub"
```

### Step 4: Create Data Product items
```bash
# Create a new item type for Data Product
.\CreateNewItem.ps1 -ItemName "DataProduct"

# Start dev environment
cd ../Run
.\StartDevServer.ps1
.\StartDevGateway.ps1
```

---

## 📁 Project Structure

```
fabric-datahub-spec-kit-starter/
├── spec/                           # 📋 SDD Specifications (Spec-Driven Development)
│   ├── 00-constitution.md          # Founding principles
│   ├── 01-glossary.md              # Definitions
│   ├── 02-product-vision.md        # Product vision
│   ├── 03-data-product-template.md # Data Product YAML template
│   ├── 04-data-contract-template.json # JSON Schema template
│   ├── 05-governance-policies.md   # Quality/security/retention policies
│   ├── 06-architecture.md          # Logical architecture
│   ├── 07-api-surface.md           # Registry/Provisioning/Access APIs
│   └── 08-workflows.md             # Workflows (create, update, deprecate)
├── registry/                       # 📦 Sample Data Products
│   └── sales.customer-orders.v1/
│       ├── contract/               # Product schema
│       └── metadata/               # Complete metadata
├── contracts/schemas/              # 📄 Reusable JSON schemas
├── policies/                       # ⚖️ Quality rules and SLAs
│   └── quality-rules.yaml
├── scripts/                        # 🔧 Utility commands
└── .github/workflows/              # 🔄 CI/CD contract validation
    └── spec-validate.yml
```

---

## 🔗 FET + Spec Kit Integration

| This repo (Specs) | FET (Implementation) |
|-------------------|----------------------|
| `spec/03-data-product-template.md` | → `Workload/Manifest/items/DataProductItem/` |
| `spec/07-api-surface.md` | → `Workload/app/clients/` + `controller/` |
| `registry/*/metadata.json` | → Data stored in OneLake |
| `contracts/schemas/*.json` | → Validation in ItemEditor UI |

### Recommended Workflow

```mermaid
flowchart LR
    A[Spec Kit] -->|/speckit.specify| B[Clarified Specs]
    B -->|/speckit.plan| C[Technical Plan]
    C -->|/speckit.tasks| D[Tasks]
    D -->|/speckit.implement| E[FET Code]
    E -->|StartDevServer| F[Local Test]
    F -->|BuildAll| G[Deploy to Fabric]
```

---

## 📦 Fabric Items to Create

| Item Type | Description | Storage |
|-----------|-------------|---------|
| `DataProduct` | Represents a complete Data Product | OneLake + metadata |
| `DataContract` | Versioned schema with compatibility | OneLake |
| `AccessRequest` | Access request with approval workflow | Fabric APIs |

---

## 🔧 Useful Commands

### Spec Kit
```bash
specify check              # Check installed tools
specify init . --ai copilot # Initialize in current repo
```

### FET (from fabric-extensibility-toolkit repo)
```bash
.\scripts\Setup\Setup.ps1 -WorkloadName "Org.DataHub"
.\scripts\Setup\CreateNewItem.ps1 -ItemName "DataProduct"
.\scripts\Run\StartDevServer.ps1
.\scripts\Run\StartDevGateway.ps1
.\scripts\Build\BuildAll.ps1 -Environment prod
```

---

## 📚 Resources

- **Spec Kit**: https://github.com/github/spec-kit
- **Fabric Extensibility Toolkit**: https://github.com/microsoft/fabric-extensibility-toolkit
- **FET Documentation**: https://learn.microsoft.com/fabric/extensibility-toolkit
- **Fabric RTI**: https://learn.microsoft.com/fabric/real-time-intelligence/
- **Confluent Data Products**: https://docs.confluent.io/cloud/current/stream-governance/

---

## 📋 Next Steps

1. [ ] Initialize Spec Kit (`specify init . --ai copilot`)
2. [ ] Review `spec/00-constitution.md` with `/speckit.constitution`
3. [ ] Fork FET and configure `Org.DataHub` workload
4. [ ] Create `DataProduct` item with `CreateNewItem.ps1`
5. [ ] Implement DataProduct UI with FET components (ItemEditor, OneLakeView)
6. [ ] Connect to Fabric RTI APIs (Eventstream, KQL DB)
7. [ ] Publish to Workload Hub

---

## 🤝 Contributing

Contributions are welcome! Please read the specs in `spec/` before submitting PRs.

## 📄 License

MIT

---

**Note**: This starter contains only **specifications** and **sample data**. The Fabric workload code will be generated in a separate FET repo, driven by these specs.
