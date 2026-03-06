# Workflow: OCI Architecture Diagram Generation

## Purpose
Generate architecture diagrams for OCI AI solutions using Mermaid (in HTML) or external tools.

## Trademark Rules (Non-Negotiable)
- **NO Oracle logos** in any generated diagram
- Use text labels only: "Oracle Cloud", "OCI GenAI", "Oracle AI Database"
- Oracle Red (#C74634) for color accents
- Service names must use 2026 branding (26ai, not 23ai)

---

## Mermaid Diagrams (For HTML Deliverables)

Standard Mermaid config for OCI brand:
```js
mermaid.initialize({
  theme: 'base',
  themeVariables: {
    primaryColor: '#fef2f2',
    primaryBorderColor: '#C74634',
    primaryTextColor: '#1e293b',
    lineColor: '#94a3b8',
    fontFamily: 'Inter, system-ui, sans-serif',
    fontSize: '13px'
  },
  flowchart: { useMaxWidth: true, htmlLabels: true, curve: 'basis' }
});
```

### RAG Architecture Diagram
```
flowchart TB
    subgraph DS["Data Sources"]
        DOC["📄 Documents\nPDFs, Office"]
        DB["🗄️ Databases"]
        API["🌐 External APIs"]
    end

    subgraph ING["Ingestion Pipeline"]
        EXT["OCI Document\nUnderstanding"]
        CHUNK["Semantic\nChunker"]
        EMBED["OCI GenAI\nCohere Embed 4"]
    end

    subgraph STORE["Vector Store"]
        ADB["Oracle AI\nDatabase 26ai\nHNSW Index"]
    end

    subgraph QUERY["Query Pipeline"]
        QE["Query\nEmbedding"]
        HS["Hybrid Search\nVector + Keyword"]
        RR["Cohere\nRerank 3.5"]
        LLM["OCI GenAI\nCommand A / Llama 4"]
    end

    USER["👤 User Query"] --> QE
    DS --> EXT --> CHUNK --> EMBED --> ADB
    QE --> HS --> ADB
    ADB --> RR --> LLM --> ANS["✅ Grounded Answer"]
```

### Multi-Agent Architecture
```
flowchart TB
    USER["👤 User"] --> ORCH["🧠 Orchestrator\nOCI GenAI"]
    ORCH --> |Route| R["🔍 Researcher"]
    ORCH --> |Route| A["📊 Analyst"]
    ORCH --> |Route| W["✍️ Writer"]
    R --> |Results| AGG["Aggregator"]
    A --> |Results| AGG
    W --> |Results| AGG
    AGG --> |Final Response| USER

    subgraph TOOLS["Shared Tools"]
        VS["Vector Search\nOracle AI DB 26ai"]
        KB["Knowledge Base\nObject Storage"]
        SA["Select AI Agent\nIn-DB Queries"]
    end

    R & A & W --> TOOLS
```

### Solution Architecture Template (3-Tier)
```
flowchart TB
    subgraph SEC["Security & Governance"]
        IAM["OCI IAM\n+ Dynamic Groups"]
        VLT["OCI Vault\nSecrets + Keys"]
        WAF["WAF + Load\nBalancer"]
    end

    subgraph APP["Application Tier (Private Subnet)"]
        OKE["OKE\nContainers"]
        FN["OCI Functions\nServerless"]
        APIGW["API Gateway"]
    end

    subgraph AI["AI Services"]
        GENAI["OCI GenAI\nLLM + Embeddings"]
        DU["Document\nUnderstanding"]
        AGENT["Oracle ADK\nAgents"]
    end

    subgraph DATA["Data Tier (Private Subnet)"]
        ADB["Oracle AI Database 26ai\nVector + Relational"]
        OS["Object Storage\nData Lake"]
    end

    subgraph OBS["Observability"]
        MON["OCI Monitoring\n+ Alarms"]
        LOG["OCI Logging\n+ Audit"]
    end

    WAF --> APIGW --> OKE
    OKE --> GENAI & DU & AGENT
    OKE --> ADB & OS
    IAM & VLT --> OKE
    OKE --> MON & LOG
```

---

## Diagram Checklist

Before finalizing any diagram:
- [ ] No Oracle logos (text labels only)
- [ ] "Oracle AI Database 26ai" not "23ai" or "ADB"
- [ ] "OCI GenAI" not "Oracle GenAI" or "OCI AI"
- [ ] Oracle Red (#C74634) used for borders/accents
- [ ] Service Gateway shown for OCI service access (not internet)
- [ ] Security layer present (IAM, Vault)
- [ ] Observability layer present (Monitoring, Logging)
- [ ] 3-tier structure: Security | Application+AI | Data

---

## Architecture Diagram Set (For Customer Deliverables)

| # | Image | Audience | Description |
|---|-------|----------|-------------|
| 1 | Master Architecture | All | Full system with all tiers |
| 2 | User Journey | Executive | Business workflow, minimal technical |
| 3 | Data Flow | Technical | How data moves from source to answer |
| 4 | Tier Comparison | Commercial | Basic vs Advanced vs Premium |

---

## Text-Based Diagrams (For Markdown/Docs)

When images aren't possible, use ASCII art or text flow:

```
User Query
    ↓
[API Gateway]
    ↓
[OKE: Application Pod]
    ↓               ↓
[OCI GenAI]    [Oracle AI DB 26ai]
(LLM inference) (Vector + keyword search)
    ↑               ↑
    └───────────────┘
         ↓
    [Ranked Answer]
         ↓
    User Response
```
