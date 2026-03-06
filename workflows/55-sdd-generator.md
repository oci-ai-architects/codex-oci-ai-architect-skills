# Workflow: Solution Design Document Generator

## Purpose
Generate a structured Solution Design Document (SDD) at `clients/[CODE]/SOLUTION-DESIGN.md`.

## Prerequisite
Architecture decisions from workflow 50-solution-design Phases 1-2 must be complete (or provided in conversation).

## Confidentiality
File is gitignored via `clients/.gitignore`. Use codename only. Customer = "the organization".

---

## SDD Structure

Generate each section in order:

```markdown
# [Generic Solution Name] — Solution Design

**Prepared for:** The Organization
**Codename:** [CODE]
**Date:** [YYYY-MM-DD]
**Version:** 1.0

---

## 1. Executive Summary

[3-5 sentences. Business outcome focus. Non-technical. Tier recommendation included.]

---

## 2. Business Context

### Problem Statement
[What pain exists today?]

### Current State
[What tools/processes are in use?]

### Desired Future State
[What success looks like after implementation]

---

## 3. Requirements Summary

### Functional Requirements
| # | Requirement | Priority | OCI Service | Notes |
|---|-------------|----------|-------------|-------|

### Non-Functional Requirements
| # | Requirement | Target | OCI Control |
|---|-------------|--------|-------------|
| Performance | Response latency | < Xs P95 | OCI Load Balancer + OKE |
| Availability | Uptime | 99.X% | Multi-AD deployment |
| Security | Encryption | AES-256 | TDE + OCI Vault |
| Compliance | Framework | [GDPR/HIPAA/etc] | OCI compliance controls |

---

## 4. Solution Architecture

### 4.1 Architecture Overview

[High-level architecture description. Reference architecture.png]

Key design decisions:
- [Decision 1 with rationale]
- [Decision 2 with rationale]

### 4.2 OCI Service Selection

| Service | Purpose | Why This Service | Alternative Considered | Docs |
|---------|---------|-----------------|----------------------|------|
| OCI GenAI | LLM inference | Managed, pay-per-token | Self-hosted vLLM | [link] |
| Oracle AI Database 26ai | Vector + relational | HNSW, Select AI Agent | Standalone vector DB | [link] |

**Note:** Verify all model IDs at `docs.oracle.com/en-us/iaas/Content/generative-ai/pretrained-models.htm`

### 4.3 Data Architecture

- Storage: [Object Storage for raw → ADB for processed + vectors]
- Vector strategy: [HNSW index, dimension size, distance metric]
- Data residency: [Region + OCI compliance controls]

### 4.4 Integration Architecture

- APIs: [REST/gRPC, OCI API Gateway]
- Events: [OCI Streaming / Queue if async]
- Third-party: [External integrations]

### 4.5 Security Architecture

| Layer | Control | Standard |
|-------|---------|---------|
| Identity | IAM + dynamic groups + MFA | Least privilege |
| Encryption at rest | TDE + OCI Vault | AES-256 |
| Encryption in transit | TLS 1.3 | All endpoints |
| Network | Private subnets + Service Gateway + WAF | Zero public AI workloads |
| Compliance | [Framework] mapping | See security review |

---

## 5. Implementation Approach

### 5.1 Tier Definitions

| Aspect | Basic | Advanced | Premium |
|--------|-------|----------|---------|
| Users | < 50 | 50-500 | 500+ |
| Availability | 99.5% | 99.9% | 99.95% |
| AI Models | OCI GenAI shared | Dedicated endpoints | DAC + fine-tuned |
| Vector Search | HNSW basic | Hybrid (vector + keyword) | GraphRAG + reranking |
| Support | Standard | Business | Enterprise |
| Monthly Est. | $X,XXX | $XX,XXX | $XXX,XXX |

### 5.2 Phased Roadmap

| Phase | Scope | Duration | Deliverables |
|-------|-------|----------|-------------|
| 1: Foundation | IAM, VCN, ADB, Object Storage | Weeks 1-4 | Infrastructure ready |
| 2: Core AI | GenAI integration, embeddings, basic RAG | Weeks 5-8 | Working prototype |
| 3: Advanced | Agents, hybrid search, reranking | Weeks 9-12 | Production-ready |
| 4: Optimize | Fine-tuning, cost optimization, monitoring | Weeks 13-16 | Full production |

*Timeline is indicative. Customer input required before committing to dates.*

### 5.3 Dependencies and Assumptions

| Item | Type | Notes |
|------|------|-------|
| OCI tenancy access | Dependency | Customer provides with appropriate limits |
| Data availability | Dependency | Sample dataset needed for Week 1 |
| [Model] availability in region | Assumption | Verify at model catalog before start |

---

## 6. Cost Estimation (BOM)

**Prices verified:** [DATE] at https://www.oracle.com/cloud/price-list/
**Commitment:** [PAYG / Annual Flex]
**Region:** [target region]

### Per-Tier Monthly Estimate

| Service | Basic ($) | Advanced ($) | Premium ($) |
|---------|-----------|-------------|-------------|
| OCI GenAI | $X,XXX | $XX,XXX | $XXX,XXX |
| Oracle AI Database 26ai | $XXX | $X,XXX | $XX,XXX |
| Compute/OKE | $XXX | $X,XXX | $XX,XXX |
| Storage | $XX | $XXX | $X,XXX |
| **TOTAL/MONTH** | **$X,XXX** | **$XX,XXX** | **$XXX,XXX** |

*All figures verified against oracle.com/cloud/price-list/ on [DATE]. See BOM.md for full breakdown.*

---

## 7. Risk Assessment

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|-----------|
| Model availability change | Low | High | Verify before start; fallback model identified |
| Data quality issues | Medium | High | Data profiling in Phase 1 |
| Scope expansion | Medium | Medium | Fixed phase scope; change control process |
| OCI service limits | Low | Medium | Request limit increases in Week 1 |
| Compliance gaps | Low | High | Security review before Phase 3 launch |

---

## 8. Success Criteria

| Metric | Target | Measurement |
|--------|--------|-------------|
| RAG response latency | P95 < 5s | OCI Monitoring |
| Answer accuracy | > 85% on evaluation set | Human evaluation |
| System uptime | 99.9% | OCI Health Checks |
| User adoption | 80% of target users active | Usage analytics |
| Cost vs. estimate | Within 15% of BOM | Monthly cost review |

---

## Appendix A: OCI Service Reference

| Service | Current URL |
|---------|------------|
| OCI GenAI | https://docs.oracle.com/iaas/Content/generative-ai/ |
| Oracle AI Database 26ai | https://docs.oracle.com/en/database/oracle/oracle-database/26/ |
| OCI Pretrained Models | https://docs.oracle.com/en-us/iaas/Content/generative-ai/pretrained-models.htm |
| OCI AI Blueprints | https://github.com/oracle-quickstart/oci-ai-blueprints |
| OCI Price List | https://www.oracle.com/cloud/price-list/ |

---

## Appendix B: Glossary

| Term | Definition |
|------|-----------|
| ADK | Oracle Agent Development Kit |
| ADB | Autonomous Database |
| DAC | Dedicated AI Cluster |
| HNSW | Hierarchical Navigable Small World (vector index algorithm) |
| RAG | Retrieval-Augmented Generation |
| Select AI | Oracle AI Database 26ai feature for NL-to-SQL and in-DB agents |
```

---

## Generation Checklist

- [ ] Executive summary is 3-5 sentences, non-technical
- [ ] Customer never named — use "the organization"
- [ ] Service selection table references official docs
- [ ] 3 tiers defined (Basic / Advanced / Premium)
- [ ] BOM includes verification date
- [ ] 5+ risks in risk table
- [ ] Success criteria are measurable KPIs
- [ ] File saved to `clients/[CODE]/SOLUTION-DESIGN.md`
- [ ] Run `workflows/60-confidentiality-audit.md` after generation
