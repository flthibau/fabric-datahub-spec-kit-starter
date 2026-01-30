# 07 — API Surface (Platform)

## 1. Registry API

### Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/data-products` | Create a new Data Product (validates contract + template) |
| `GET` | `/data-products` | List all Data Products (filterable by domain, status, tags) |
| `GET` | `/data-products/{id}` | Get complete metadata for a Data Product |
| `PATCH` | `/data-products/{id}` | Update metadata (status, description, etc.) |
| `DELETE` | `/data-products/{id}` | Delete a Data Product (requires sunset status) |
| `POST` | `/data-products/{id}/versions` | Create new version (compatibility check) |
| `GET` | `/data-products/{id}/versions` | List all versions |

### Request: Create Data Product
```json
{
  "domain": "sales",
  "name": "customer-orders",
  "owner": {
    "name": "Sales Data Team",
    "email": "sales-data@company.com"
  },
  "description": "Real-time customer orders",
  "tags": ["orders", "realtime", "sales"],
  "exposed_as": { "stream": true, "table": true },
  "sla": {
    "freshness": "<5s",
    "availability": "99.9%",
    "completeness": ">=99.5%"
  },
  "contract": {
    "schema_ref": "contracts/schemas/customer-order.schema.json",
    "format": "jsonschema",
    "compatibility": "BACKWARD"
  },
  "security": {
    "pii_level": "low",
    "rbac_roles": ["sales.reader"]
  },
  "lineage": {
    "upstream": [
      { "id": "sales.raw-pos-events.v1", "type": "eventstream", "relationship": "derived" }
    ]
  }
}
```

### Response: Created
```json
{
  "id": "sales.customer-orders.v1",
  "lifecycle": {
    "status": "draft",
    "created_at": "2026-01-30T10:00:00Z"
  }
}
```

---

## 2. Provisioning API

### Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/provision/{id}` | Provision RTI resources (Eventstream, KQL DB, OneLake) |
| `DELETE` | `/provision/{id}` | Deprovision resources (requires sunset status) |
| `GET` | `/provision/{id}/status` | Get provisioning status |

### Response: Provisioned
```json
{
  "data_product_id": "sales.customer-orders.v1",
  "status": "active",
  "rt_endpoints": {
    "eventstream": "fabric://rti/sales-workspace/evt-customer-orders",
    "kql_db": "fabric://rti/sales-workspace/kql-orders"
  },
  "table_endpoints": {
    "onelake_path": "/domains/sales/customer-orders/v1/table"
  },
  "provisioned_at": "2026-01-30T10:05:00Z"
}
```

---

## 3. Access API

### Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/access-requests` | Request access to a Data Product |
| `GET` | `/access-requests` | List access requests (filterable) |
| `GET` | `/access-requests/{id}` | Get request details |
| `PATCH` | `/access-requests/{id}` | Approve or reject request |

### Request: Access Request
```json
{
  "data_product_id": "sales.customer-orders.v1",
  "requester_email": "analyst@company.com",
  "requested_role": "sales.reader",
  "justification": "Need access for fraud detection dashboard"
}
```

### Response: Approved
```json
{
  "id": "ar-12345",
  "status": "approved",
  "reviewer_id": "owner@company.com",
  "reviewed_at": "2026-01-30T12:00:00Z",
  "role_assigned": "sales.reader"
}
```

---

## Security

### Authentication
- **AuthN**: Microsoft Entra ID (token via Fabric host API)
- **Token flow**: Fabric frontend acquires token → passes to workload

### Authorization
- **AuthZ**: RBAC per domain
- **Scopes**: Read, Write, Admin per Data Product
- **Enforcement**: Platform validates roles before API execution

---

## Error Responses

| Status | Code | Description |
|--------|------|-------------|
| 400 | `INVALID_SCHEMA` | Contract schema validation failed |
| 400 | `INCOMPATIBLE_VERSION` | Schema change breaks compatibility |
| 403 | `ACCESS_DENIED` | User lacks required role |
| 404 | `NOT_FOUND` | Data Product does not exist |
| 409 | `ALREADY_EXISTS` | Data Product ID already taken |
| 422 | `INVALID_STATE` | Action not allowed in current lifecycle state |
