# Instruction Module: Oracle Naming Standards (2026)

## Purpose
Ensure correct Oracle product branding in all generated content.

---

## Product Names (Current as of 2026)

| Use This | Not This | Notes |
|----------|----------|-------|
| Oracle AI Database 26ai | Oracle Database 23ai | 26ai is the current release (GA Jan 2026) |
| Oracle AI Database 26ai | Autonomous Database 23ai | Apply the Oct 2025 Release Update |
| Autonomous AI Database | Autonomous DB 23ai | Autonomous version of 26ai |
| AI Vector Search | ADB Vector Search | Feature name within 26ai |
| Select AI Agent | Select AI | New name for in-DB agent capability |
| OCI GenAI | Oracle GenAI | Service name |
| OCI Generative AI | Oracle Generative AI | Full service name |
| Oracle ADK | Oracle Agent Development Kit | Always use full name first mention |
| OCI AI Blueprints | OCI GenAI Blueprints | GitHub quickstart repo |

## Database Branding Details
- **Version:** Oracle AI Database 26ai (not version 23.x anymore)
- **GA Date:** January 2026
- **Upgrade path:** Apply Oct 2025 Release Update to 23ai — no complex upgrade needed
- **Premier Support:** Ends December 31, 2031
- **Key Features:** AI Vector Search, Select AI Agent, Unified Hybrid Vector Search, RAFT replication

## Model Naming
Always verify model IDs from official catalog before using:
`https://docs.oracle.com/en-us/iaas/Content/generative-ai/pretrained-models.htm`

Model families (verify specific version IDs at runtime):
- `cohere.command-a-*` — Cohere Command A series
- `meta.llama-4-*` — Llama 4 series
- `x-ai.grok-*` — Grok series
- `google.gemini-*` — Gemini series

## Architecture Labels
When labeling services in diagrams or documents:

| Correct Label | Not This |
|---------------|----------|
| Oracle AI Database 26ai | ADB, Autonomous DB, 23ai |
| OCI GenAI | OCI AI, GenAI Service |
| OCI Object Storage | OCI Storage, OS |
| Oracle Kubernetes Engine (OKE) | OCI Kubernetes |
| OCI Document Understanding | OCI Documents |
| Oracle ADK | OCI Agents SDK |

## Diagram Specific
- Text labels only — no Oracle trademark logos in any generated image
- Use "Oracle Cloud" as container label for OCI boundary
- Oracle Red: `#C74634` — use for borders and accents, not fill of large areas

## Support & Docs URLs
- Oracle AI Database 26ai: `https://docs.oracle.com/en/database/oracle/oracle-database/26/`
- OCI GenAI: `https://docs.oracle.com/iaas/Content/generative-ai/`
- Oracle ADK: `https://docs.oracle.com/en-us/iaas/Content/generative-ai/agent-development-kit.htm`
- AI Blueprints: `https://github.com/oracle-quickstart/oci-ai-blueprints`
