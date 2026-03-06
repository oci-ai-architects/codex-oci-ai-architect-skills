# codex-oci-ai-architect-skills

**OpenAI Codex CLI skills, AGENTS.md configs, and workflows for OCI AI Architects.**

Community-led reference implementations and patterns for AI Architects working with Oracle Cloud Infrastructure.

> **DISCLAIMER:** Unofficial community project. Not affiliated with, endorsed by, or sponsored by Oracle Corporation. Oracle, OCI, and related marks are trademarks of Oracle Corporation.

---

## What This Is

A structured knowledge base for [OpenAI Codex CLI](https://github.com/openai/codex) that makes you a more effective OCI AI Architect. Drop it in your project and Codex automatically loads the `AGENTS.md` context.

### What's Included

| Folder | Contents |
|--------|----------|
| `AGENTS.md` | Root instructions — auto-loaded by Codex CLI |
| `workflows/` | 11 structured workflows covering full solution lifecycle |
| `profiles/` | Domain-specific focus profiles (RAG, agents, solution design, oracle-work) |
| `instructions/` | Modular instruction sets for fine-grained context control |
| `docs/` | Quickstart guide and reference material |

---

## Quick Start

### 1. Clone or copy into your project

```bash
# Option A: Full repo
git clone https://github.com/oci-ai-architects/codex-oci-ai-architect-skills.git

# Option B: Just the AGENTS.md (minimal)
curl -O https://raw.githubusercontent.com/oci-ai-architects/codex-oci-ai-architect-skills/main/AGENTS.md
```

### 2. Place AGENTS.md at your project root

Codex CLI auto-loads any `AGENTS.md` found at the project root. No config needed.

```
your-project/
├── AGENTS.md          ← auto-loaded by codex
├── src/
└── ...
```

### 3. Use a workflow

```bash
# Start a solution design
codex "follow workflows/50-solution-design.md for client codename K — AI document intelligence platform"

# Generate architecture cost estimate
codex "follow workflows/30-oci-cost-estimation.md — RAG pipeline with OCI GenAI, 10M tokens/month"

# Deploy an OCI GenAI integration
codex "follow workflows/10-oci-genai-integration.md — integrate Cohere Command A for document classification"
```

### 4. Load a profile for focused work

```bash
codex "use profile: solution-design — customer K needs a patent intelligence platform on OCI"
codex "use profile: rag-engineer — design vector search with Oracle AI Database 26ai"
codex "use profile: agent-engineer — build multi-agent orchestration with Oracle ADK"
```

---

## Workflows

| # | Workflow | Purpose |
|---|----------|---------|
| 00 | `00-workflow-router.md` | Intent classification → workflow selection |
| 01 | `01-oci-project-setup.md` | OCI tenancy, compartments, IAM setup |
| 10 | `10-oci-genai-integration.md` | OCI GenAI API integration (Python/Terraform) |
| 15 | `15-oci-vector-search.md` | Vector search with Oracle AI Database 26ai |
| 20 | `20-oci-rag-pipeline.md` | Full RAG pipeline design and implementation |
| 25 | `25-oci-agent-deployment.md` | Agent deployment with Oracle ADK |
| 30 | `30-oci-cost-estimation.md` | Verified BOM with oracle.com/cloud/price-list/ |
| 35 | `35-oci-security-review.md` | IAM, network, compliance architecture |
| 40 | `40-oci-architecture-diagram.md` | Architecture diagram generation |
| 50 | `50-solution-design.md` | Full 5-phase customer solution design |
| 55 | `55-sdd-generator.md` | Solution Design Document generation |
| 60 | `60-confidentiality-audit.md` | Pre-delivery confidentiality audit |

---

## Companion Repos

| Tool | Repo |
|------|------|
| **Claude Code** | [claude-code-oci-ai-architect-skills](https://github.com/oci-ai-architects/claude-code-oci-ai-architect-skills) |
| **Cline / Cursor / RooCode / Windsurf** | [cline-oci-ai-architect-skills](https://github.com/oci-ai-architects/cline-oci-ai-architect-skills) |
| **Codex CLI** | This repo |
| **OCI Starter Kit** | [oci-ai-coe-starter-kit](https://github.com/oci-ai-architects/oci-ai-coe-starter-kit) |

---

## Trademark Notice

Oracle, OCI, Oracle Cloud Infrastructure, and related marks are trademarks of Oracle Corporation. This is an unofficial community project and is not affiliated with, endorsed by, or sponsored by Oracle Corporation.

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) | [License: MIT](LICENSE)
