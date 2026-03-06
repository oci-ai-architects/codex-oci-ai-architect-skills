# Quickstart Guide — Codex OCI AI Architect Skills

## Prerequisites

1. **Codex CLI installed:**
   ```bash
   npm install -g @openai/codex
   # or
   brew install codex
   ```

2. **OpenAI API key configured** (for Codex CLI backend)

3. **OCI SDK installed** (for running generated code):
   ```bash
   pip install oci oracledb python-dotenv
   ```

---

## Setup (60 seconds)

### Option A: Full Setup
```bash
git clone https://github.com/oci-ai-architects/codex-oci-ai-architect-skills.git
cd your-project
cp /path/to/codex-oci-ai-architect-skills/AGENTS.md ./AGENTS.md
# Codex auto-loads AGENTS.md from project root
```

### Option B: Minimal (AGENTS.md only)
```bash
cd your-project
curl -O https://raw.githubusercontent.com/oci-ai-architects/codex-oci-ai-architect-skills/main/AGENTS.md
```

### Option C: Full repo as subdirectory
```bash
cd your-project
git clone https://github.com/oci-ai-architects/codex-oci-ai-architect-skills.git .oci-skills
# Reference workflows from .oci-skills/workflows/
```

---

## First Commands

### Test the setup
```bash
codex "What OCI GenAI models should I use for a RAG pipeline? Follow the model selection matrix in AGENTS.md"
```

### Start a solution design
```bash
codex "follow workflows/50-solution-design.md — customer codename K needs a patent intelligence platform on OCI"
```

### Generate OCI GenAI integration code
```bash
codex "follow workflows/10-oci-genai-integration.md — I need to integrate Cohere Command A for document classification, Python"
```

### Build a RAG pipeline
```bash
codex "follow workflows/20-oci-rag-pipeline.md — ingest PDFs from Object Storage, embed with Cohere, store in Oracle AI Database 26ai, retrieve with reranking"
```

### Cost estimate
```bash
codex "follow workflows/30-oci-cost-estimation.md — estimate costs for: Cohere Command A for 10M characters/month of contract analysis, plus Oracle AI Database 26ai"
```

---

## Workflow Execution Tips

### Reference a specific workflow file
```bash
codex "Read workflows/35-oci-security-review.md and apply the IAM checklist to my project"
```

### Activate a profile
```bash
codex "Read profiles/rag-engineer.md and use that context to help me implement vector search"
```

### Load specific instructions
```bash
codex "Read instructions/pricing-verification.md before answering any cost questions"
```

---

## Common Sessions

### Session: Customer solution design
```bash
# 1. Start with context
codex "oracle-work profile active. Working on codename B. Need a solution design for [describe scope]. Follow workflow 50"

# 2. Generate SDD
codex "Use the architecture decisions from our conversation and follow workflow 55 to generate the SDD"

# 3. Audit before delivery
codex "Follow workflow 60 to run a confidentiality audit on clients/B/"
```

### Session: Build RAG implementation
```bash
codex "profile: rag-engineer. Build a complete RAG pipeline for document Q&A on OCI. Oracle AI DB 26ai for storage, Cohere for embeddings and reranking. Follow workflows 15 and 20."
```

### Session: Agent development
```bash
codex "profile: agent-engineer. Design a multi-agent system for patent analysis: orchestrator + research specialist + synthesis specialist. Oracle ADK. Follow workflow 25."
```

---

## Nested AGENTS.md

You can add nested `AGENTS.md` files in subdirectories for context-specific instructions:

```
your-project/
├── AGENTS.md                    # Root: OCI AI Architect context
├── src/
│   └── AGENTS.md                # Subdirectory: implementation-specific rules
└── clients/
    └── AGENTS.md                # Client work: extra confidentiality rules
```

Codex loads all AGENTS.md files from root to current directory.

---

## Troubleshooting

| Issue | Fix |
|-------|-----|
| Codex ignoring AGENTS.md | Ensure file is at project root (same dir you run `codex` from) |
| Wrong OCI pricing | Say "verify pricing at oracle.com/cloud/price-list/ — don't use training data" |
| Old model names | Say "verify model IDs at docs.oracle.com pretrained-models, not training data" |
| HTML CDN issues | Say "use the pinned CDN versions from instructions/html-deliverable-standards.md" |
