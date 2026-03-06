# Workflow: OCI Security Review

## Purpose
Review and implement security architecture for OCI AI solutions: IAM, network, encryption, and compliance.

---

## Security Architecture Framework

### Layer 1: Identity and Access (IAM)

```
Users/Groups → Policies → Compartments → Resources
              ↕
         Dynamic Groups → Instance Principals → Service-to-Service
```

#### Compartment Structure (AI Workloads)
```
tenancy
└── ai-workloads (compartment)
    ├── ai-dev          (development environment)
    ├── ai-staging      (staging environment)
    └── ai-prod         (production environment)
        ├── genai       (OCI GenAI resources)
        ├── data        (ADB, Object Storage)
        └── compute     (OKE, Functions)
```

#### Terraform: Compartment + IAM
```hcl
resource "oci_identity_compartment" "ai_prod" {
  compartment_id = var.tenancy_ocid
  name           = "ai-prod"
  description    = "Production AI workloads"
}

resource "oci_identity_dynamic_group" "ai_agents" {
  compartment_id = var.tenancy_ocid
  name           = "ai-agent-instances"
  description    = "Dynamic group for AI agent instances"
  matching_rule  = "ALL {instance.compartment.id = '${oci_identity_compartment.ai_prod.id}'}"
}

resource "oci_identity_policy" "ai_agent_genai_policy" {
  compartment_id = var.tenancy_ocid
  name           = "ai-agent-genai-access"
  description    = "Allow AI agents to use OCI GenAI"
  statements = [
    "Allow dynamic-group ai-agent-instances to use generative-ai-family in compartment ai-prod",
    "Allow dynamic-group ai-agent-instances to use object-family in compartment ai-prod",
    "Allow dynamic-group ai-agent-instances to read secret-family in compartment ai-prod"
  ]
}
```

---

### Layer 2: Network Isolation

```
Internet
    ↓
[WAF + Load Balancer]  ← public subnet
    ↓
[Application Tier]     ← private subnet (OKE, Functions)
    ↓
[Data Tier]            ← private subnet (ADB, Object Storage)
    ↓
[Service Gateway]      → OCI Services (GenAI, Document Understanding)
```

#### Terraform: VCN + Private Subnets
```hcl
resource "oci_core_vcn" "ai_vcn" {
  compartment_id = oci_identity_compartment.ai_prod.id
  cidr_block     = "10.0.0.0/16"
  display_name   = "ai-workload-vcn"
  dns_label      = "aiworkload"
}

resource "oci_core_subnet" "app_private" {
  compartment_id    = oci_identity_compartment.ai_prod.id
  vcn_id            = oci_core_vcn.ai_vcn.id
  cidr_block        = "10.0.1.0/24"
  display_name      = "app-private-subnet"
  prohibit_public_ip_on_vnic = true
  dns_label         = "appprivate"
}

# Service Gateway (OCI services without internet)
resource "oci_core_service_gateway" "ai_sgw" {
  compartment_id = oci_identity_compartment.ai_prod.id
  vcn_id         = oci_core_vcn.ai_vcn.id
  display_name   = "ai-service-gateway"
  services {
    service_id = data.oci_core_services.all_oci_services.services[0].id
  }
}
```

---

### Layer 3: Encryption

| Data State | OCI Control | Standard |
|-----------|-------------|---------|
| At rest (ADB) | Transparent Data Encryption (TDE) | AES-256 |
| At rest (Object Storage) | Oracle-managed or customer-managed | AES-256 |
| In transit | TLS 1.3 | All endpoints |
| Keys | OCI Vault (HSM-backed option) | FIPS 140-2 Level 3 |
| Secrets | OCI Vault Secrets | Rotation supported |

```hcl
# Customer-Managed Key for Object Storage
resource "oci_kms_vault" "ai_vault" {
  compartment_id = oci_identity_compartment.ai_prod.id
  display_name   = "ai-workload-vault"
  vault_type     = "DEFAULT"  # or "VIRTUAL_PRIVATE" for dedicated HSM
}

resource "oci_kms_key" "storage_key" {
  compartment_id      = oci_identity_compartment.ai_prod.id
  display_name        = "ai-storage-key"
  management_endpoint = oci_kms_vault.ai_vault.management_endpoint
  key_shape {
    algorithm = "AES"
    length    = 32  # 256-bit
  }
}
```

---

### Layer 4: Compliance Mapping

| Requirement | OCI Control | Evidence |
|------------|-------------|---------|
| Data encryption at rest | TDE + OCI Vault | Audit logs, key metadata |
| Data encryption in transit | TLS 1.3 | Network flow logs |
| Access control | IAM policies + MFA | IAM audit trail |
| Network isolation | Private subnets + NSG | VCN flow logs |
| Data residency | Region selection | Tenancy region config |
| Audit trail | OCI Audit service | 90-day default retention |
| Vulnerability management | OCI Vulnerability Scanning | Weekly scan reports |
| GDPR right to erasure | ADB purge + Object Storage delete | Deletion audit log |

---

## Security Review Checklist

### IAM
- [ ] Least-privilege policies (no `manage all-resources`)
- [ ] MFA enforced for all human users
- [ ] Dynamic groups used for service-to-service (no API keys on compute)
- [ ] Compartment boundaries enforce workload isolation
- [ ] Policy reviewed for wildcards (`*`) — each one needs justification

### Network
- [ ] AI workloads on private subnets (no public IPs)
- [ ] Service Gateway configured for OCI service access
- [ ] NSGs restrict traffic to necessary ports only
- [ ] WAF configured on public-facing endpoints
- [ ] Bastion service used for administrative access (no jump hosts)

### Encryption
- [ ] TDE enabled on Oracle AI Database 26ai
- [ ] Object Storage buckets not publicly readable
- [ ] Credentials in OCI Vault Secrets (not in code, config, or env vars)
- [ ] TLS enforced on all load balancers
- [ ] Customer-managed keys configured if compliance requires it

### Compliance
- [ ] Data residency region matches requirements
- [ ] OCI Audit service enabled and retention configured
- [ ] Vulnerability scanning scheduled
- [ ] Compliance framework mapping document created

### AI-Specific
- [ ] GenAI requests don't include PII in prompts (if not required)
- [ ] Vector embeddings in private DB (not public cloud index)
- [ ] Agent tool permissions follow least-privilege
- [ ] No hardcoded model IDs — verify model availability dynamically
