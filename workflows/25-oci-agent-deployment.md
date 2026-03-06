# Workflow: OCI Agent Deployment with Oracle ADK

## Purpose
Design and deploy AI agents using Oracle Agent Development Kit (ADK) and the Open Agent Specification.

## Reference
- Oracle ADK Docs: `https://docs.oracle.com/en-us/iaas/Content/generative-ai/agent-development-kit.htm`
- Oracle AI Agents: `https://docs.oracle.com/en-us/iaas/Content/generative-ai/agents.htm`

---

## Agent Architecture Patterns

### Pattern 1: Single Agent with Tools
```
User → Agent → Tool Router → [Tool A | Tool B | Tool C] → Response
```
Best for: Well-defined tasks, low latency requirements.

### Pattern 2: Orchestrator + Workers (Hub-and-Spoke)
```
User → Orchestrator → [Specialist A | Specialist B | Specialist C]
                    ↘ Aggregator → Final Response
```
Best for: Complex multi-domain tasks, parallel execution.

### Pattern 3: Select AI Agent (In-Database)
```
User Query → Oracle AI Database 26ai → Select AI → SQL + GenAI → Response
```
Best for: Data analytics, natural language to SQL, embedded agents.

---

## Step 1: Define Agent with Open Agent Specification

```yaml
# agent-spec.yaml — Open Agent Specification format
apiVersion: agents.oracle.com/v1
kind: Agent
metadata:
  name: document-intelligence-agent
  namespace: default
spec:
  model:
    provider: oci-genai
    modelId: cohere.command-a-03-2025  # Verify at: docs.oracle.com pretrained-models
    compartmentId: ${COMPARTMENT_ID}
  instructions: |
    You are a document intelligence specialist. Extract structured information
    from documents and answer questions grounded in document content.
    Always cite the source document and page number in your response.
  tools:
    - name: search_documents
      description: Search the document knowledge base using vector similarity
      parameters:
        query:
          type: string
          description: Search query to find relevant documents
        top_k:
          type: integer
          default: 5
    - name: extract_entities
      description: Extract named entities from text
      parameters:
        text:
          type: string
  memory:
    type: conversation
    max_turns: 20
```

## Step 2: Implement Tools

```python
from oracle_adk import Agent, tool

@tool
def search_documents(query: str, top_k: int = 5) -> list[dict]:
    """
    Search document knowledge base.
    This function is called by the agent when it invokes the search_documents tool.
    """
    import oracledb
    # See workflows/15-oci-vector-search.md for full implementation
    connection = oracledb.connect(dsn=os.environ["ADB_DSN"])
    results = retrieve_and_rerank(query, top_k * 3, top_k, connection, ...)
    return results


@tool
def extract_entities(text: str) -> dict:
    """Extract named entities using OCI Language service."""
    import oci
    config = oci.config.from_file()
    ai_language = oci.ai_language.AIServiceLanguageClient(config)

    detect_request = oci.ai_language.models.DetectLanguageEntitiesDetails(text=text)
    response = ai_language.detect_language_entities(detect_request)

    return {
        "entities": [
            {"text": e.text, "type": e.type, "score": e.score}
            for e in response.data.entities
        ]
    }
```

## Step 3: Deploy with Oracle ADK

```python
from oracle_adk import AgentConfig, AgentRuntime

def deploy_agent():
    config = AgentConfig.from_yaml("agent-spec.yaml")

    runtime = AgentRuntime(
        compartment_id=os.environ["COMPARTMENT_ID"],
        region="us-chicago-1"
    )

    # Deploy to OCI Agents service
    agent = runtime.deploy(config)
    print(f"Agent deployed: {agent.agent_id}")
    return agent


def run_agent(agent, user_message: str) -> str:
    """Send a message to the deployed agent and get a response."""
    session = agent.create_session()
    response = session.chat(user_message)
    return response.text
```

## Step 4: Select AI Agent (In-Database)

```sql
-- Set up Select AI Agent in Oracle AI Database 26ai
-- Select AI Agent runs inside the database with MCP support

-- Create GenAI profile
BEGIN
    DBMS_CLOUD_AI.CREATE_PROFILE(
        profile_name => 'GENAI_AGENT',
        attributes => '{
            "provider": "oci",
            "credential_name": "OCI_CRED",
            "region": "us-chicago-1",
            "model": "cohere.command-a-03-2025",
            "object_list": [
                {"owner": "SCHEMA_NAME", "name": "TABLE_NAME"}
            ]
        }'
    );
END;
/

-- Use Select AI for natural language to SQL
SELECT AI using GENAI_AGENT
'Show me the top 10 documents by similarity to patent claims in chemical synthesis'
WITH VECTOR_SEARCH;
```

## Multi-Agent Orchestration

```python
from oracle_adk import MultiAgentOrchestrator

orchestrator = MultiAgentOrchestrator(
    orchestrator_model="cohere.command-a-03-2025",  # Verify model ID
    compartment_id=COMPARTMENT_ID
)

# Register specialist agents
orchestrator.register_agent("researcher", researcher_agent)
orchestrator.register_agent("analyst", analyst_agent)
orchestrator.register_agent("writer", writer_agent)

# Orchestrator automatically decomposes tasks and routes to specialists
result = orchestrator.run(
    task="Research the latest developments in quantum-resistant encryption and write a technical summary",
    mode="parallel"  # or "sequential" for dependent tasks
)
```

## Security Requirements

```
IAM for Agents:
- Dynamic group: match rule for agent resource
- Policies: allow agent resource to use generative-ai-family in compartment
- OCI Vault: store API keys and DB credentials as secrets
- Never embed credentials in agent code or config

Network:
- Agents in private subnet
- Service Gateway for OCI service access
- No public internet access for agent compute
```

## Quality Gates

- [ ] Agent spec validates against Open Agent Specification schema
- [ ] All tools have proper error handling and timeout limits
- [ ] Credentials stored in OCI Vault (never in code)
- [ ] Agent respects compartment IAM boundary
- [ ] Tool responses are sanitized before returning to agent context
- [ ] Rate limiting configured to prevent runaway agent loops
