# Profile: Agent Engineer Mode

## Activate With
```
Use profile: agent-engineer
```

## Purpose
Oracle ADK agent design and deployment. Multi-agent orchestration. Select AI Agent integration.

---

## Active Workflows
- `workflows/25-oci-agent-deployment.md` — agent deployment with ADK
- `workflows/15-oci-vector-search.md` — agent knowledge base
- `workflows/35-oci-security-review.md` — agent IAM requirements

## Agent Architecture Patterns

### Single Agent (simple tasks)
```
User → Agent → Tool Router → [Tool A | Tool B] → Response
```
Best for: well-defined domain, low latency

### Hub-and-Spoke (complex multi-domain)
```
User → Orchestrator → [Specialist A | Specialist B | Specialist C]
                    → Aggregator → Final Response
```
Best for: parallel execution, different expert domains

### In-Database Agent (Select AI)
```
User Query → Oracle AI Database 26ai → Select AI → SQL + GenAI → Response
```
Best for: data analytics, NL-to-SQL, database-native workflows

## Model Selection for Agents (Verify current IDs)
| Role | Model | Why |
|------|-------|-----|
| Orchestrator | Llama 4 Maverick | Best tool-calling, MoE, multilingual |
| Specialist agents | Cohere Command A Reasoning | Complex reasoning, 256K context |
| In-DB (Select AI) | Cohere Command A | Supported by DBMS_CLOUD_AI |
| Coding tools | Grok Code Fast 1 | Code generation quality |

## Agent Security (Non-Negotiable)
- Credentials in OCI Vault Secrets — NEVER in agent code or config
- Dynamic groups for agent IAM — NEVER human user API keys on compute
- Private subnets only — no public IPs for agent services
- Tool permissions follow least-privilege — each tool has specific IAM allow policy
- Rate limiting on tool invocations — prevent runaway agent loops

## Oracle ADK Key Patterns
```python
from oracle_adk import Agent, tool

@tool
def my_tool(param: str) -> dict:
    """Tool description — agent uses this to understand when to call the tool."""
    # Implementation
    pass

agent = Agent(
    model_id="[verified-model-id]",  # Always verify at docs
    tools=[my_tool],
    instructions="...",
    compartment_id=COMPARTMENT_ID
)
```

## Quality Gates
- [ ] Agent spec validates against Open Agent Specification schema
- [ ] All tool functions have proper error handling and timeouts
- [ ] Credentials in OCI Vault (zero hardcoded secrets)
- [ ] Agent stays within compartment IAM boundary
- [ ] Tool response sizes don't exceed context window
- [ ] Agent loops have maximum iteration limits
