# Workflow: Intent Router

## Purpose
Classify the user's intent and select the right workflow chain before executing.

## When to Use
When you're not sure which workflow applies. Always a safe starting point.

## Classification Logic

Ask yourself (or confirm with user):

### Is this a customer engagement?
→ YES: Use `50-solution-design.md` (full) or `55-sdd-generator.md` (document only)

### Is this a technical implementation task?
| Task Type | Use Workflow |
|-----------|-------------|
| OCI tenancy setup | `01-oci-project-setup.md` |
| GenAI API integration | `10-oci-genai-integration.md` |
| Vector search / embeddings | `15-oci-vector-search.md` |
| RAG pipeline | `20-oci-rag-pipeline.md` |
| Agent deployment | `25-oci-agent-deployment.md` |
| Cost estimate / BOM | `30-oci-cost-estimation.md` |
| Security / compliance review | `35-oci-security-review.md` |
| Architecture diagram | `40-oci-architecture-diagram.md` |

### Is this a pre-delivery check?
→ Always run `60-confidentiality-audit.md` before any customer-facing delivery

## Mode Selection for Solution Design

| Mode | When | Workflow Chain |
|------|------|---------------|
| `quick` | Fast recommendation needed | router → one workflow → concise output |
| `design` | Architecture + documentation | 50 → 55 → 30 → 35 → 60 |
| `build` | Code + infrastructure | 01 → 10 → 15 → 20 → optional 25 → 35 |
| `full` | Complete customer delivery | 50 → 55 → 01 → 10 → 20 → 25 → 30 → 35 → 40 → 60 |

## Inputs to Capture Before Routing

Before executing any workflow, confirm:
- [ ] Objective clearly stated
- [ ] Codename provided (for customer work)
- [ ] Region / data residency constraints known
- [ ] Scale assumptions (users, data volume, requests/second)
- [ ] Timeline and budget (or explicit "TBD")

## Output
State the selected mode, workflow chain, and missing inputs before proceeding.
