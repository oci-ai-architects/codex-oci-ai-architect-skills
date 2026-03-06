# Workflow: Oracle Solution Design (5-Phase)

## Purpose
Orchestrate a complete OCI solution design from discovery to customer-ready deliverables.

## Inputs Required
- Codename (NEVER real customer name)
- Objective / problem statement
- Data residency / compliance constraints
- Scale: users, data volume, latency target
- Budget and timeline (or explicit "TBD")

## Deliverables
```
clients/[CODE]/
├── SOLUTION-DESIGN.md           (via workflow 55)
├── README.md                    (codename + status ONLY — committed)
└── deliverables/
    ├── docs/DISCOVERY.md
    ├── docs/BOM.md
    ├── images/architecture.png
    ├── images/user-journey.png
    ├── images/data-flow.png
    ├── images/tier-comparison.png
    └── html/index.html
```

---

## Phase 1: DISCOVER

### 1.1 Requirements Capture
Create `clients/[CODE]/deliverables/docs/DISCOVERY.md`:

```markdown
# Discovery: [Solution Name] | Codename: [CODE] | [YYYY-MM-DD]

## Business Context
- Problem: [pain today]
- Current State: [tools/processes]
- Success Criteria: [what good looks like]

## Top Use Cases
| # | Use Case | Priority | Data Sources | Expected Output |
|---|----------|----------|-------------|-----------------|

## Constraints
| Constraint | Value | Impact |
|-----------|-------|--------|
| Compliance | [GDPR/HIPAA/SOC2/None] | |
| Data Residency | [EU/US/Any] | |
| Timeline | | |
| Budget | [Range or TBD] | |
```

### 1.2 OCI Blueprints Check
Before designing anything custom, run this decision tree against:
`https://github.com/oracle-quickstart/oci-ai-blueprints`

```
Standard LLM inference?   → vLLM or Llama Stack Blueprint
Fine-tuning needed?       → LoRA Fine-Tuning Blueprint
Route optimization?       → AI Accelerator Pack - cuOPT
Video analysis?           → AI Accelerator Pack - VSS
Enterprise reasoning?     → AI Accelerator Pack - AI-Q
Custom requirements?      → oracle-devrel/technology-engineering patterns
```

### Quality Gate 1
- [ ] Top 3 use cases with priorities
- [ ] Constraints captured (compliance, residency, timeline, budget)
- [ ] AI Blueprints decision tree consulted
- [ ] GenAI model selection justified (if applicable)
- [ ] NO real customer names in any file

---

## Phase 2: ARCHITECT

### 2.1 OCI Service Selection
| Service | Purpose | Why | Alternative | Docs |
|---------|---------|-----|-------------|------|
| OCI GenAI | LLM inference | Managed, pay-per-token | Self-hosted vLLM | docs.oracle.com/iaas/Content/generative-ai/ |
| Oracle AI Database 26ai | Vector + relational | HNSW, Select AI Agent | Standalone vector DB | docs.oracle.com/en/database/oracle/oracle-database/26/ |
| OKE | Container orchestration | GPU scheduling | VM-based | docs.oracle.com/iaas/Content/ContEng/ |

### 2.2 Three Tiers (MANDATORY)
| Aspect | Basic | Advanced | Premium |
|--------|-------|----------|---------|
| Users | < 50 | 50-500 | 500+ |
| AI Models | OCI GenAI shared | Dedicated endpoints | DAC + fine-tuned |
| Monthly Est. | $X,XXX | $XX,XXX | $XXX,XXX |

### 2.3 Security Architecture
- IAM: Compartment isolation, dynamic groups, federated identity (SAML/OIDC)
- Encryption: TDE + OCI Vault, TLS 1.3 in transit
- Network: Private subnets, Service Gateway, NSGs, WAF for public endpoints
- Compliance: Map requirements to OCI controls with evidence artifacts

### 2.4 Pricing
- Verify ALL prices at: `https://www.oracle.com/cloud/price-list/` (MANDATORY)
- See `workflows/30-oci-cost-estimation.md` for full BOM process
- Note two billing models: Cohere/Llama (character-based) vs Grok/Gemini (token-based)

### Quality Gate 2
- [ ] Every OCI service verified against docs.oracle.com
- [ ] Prices verified at oracle.com/cloud/price-list/ with verification date
- [ ] No "X times cheaper" claims without specific model comparison
- [ ] Security architecture documented (IAM + encryption + network)
- [ ] 3 tiers defined

---

## Phase 3: VISUALIZE

### Required Visuals
| # | Image | File |
|---|-------|------|
| 1 | Master Architecture | architecture.png |
| 2 | User Journey | user-journey.png |
| 3 | Data Flow | data-flow.png |
| 4 | Tier Comparison | tier-comparison.png |

### Diagram Rules
- NO Oracle logos — text labels only ("Oracle Cloud", "OCI GenAI")
- Oracle Red (#C74634) accents
- Use "Oracle AI Database 26ai" not "23ai"
- Minimum 1920×1080

For Mermaid diagrams (in HTML deliverables):
```js
mermaid.initialize({
  theme: 'base',
  themeVariables: {
    primaryColor: '#fef2f2',
    primaryBorderColor: '#C74634',
    primaryTextColor: '#1e293b',
    fontFamily: 'Inter, system-ui, sans-serif'
  }
});
```

### Quality Gate 3
- [ ] Zero Oracle logos (visual inspection)
- [ ] Service names use 2026 branding
- [ ] 4 images generated and saved to deliverables/images/

---

## Phase 4: PROTOTYPE

### HTML Standards
Single HTML file. Pinned CDN versions (NEVER @latest):

```html
<script src="https://cdn.tailwindcss.com/3.4.17"></script>
<script src="https://unpkg.com/lucide@0.563.0/dist/umd/lucide.js"></script>
<script src="https://cdn.jsdelivr.net/npm/mermaid@10/dist/mermaid.min.js"></script>
```

Tailwind config:
```js
tailwind.config = {
  theme: {
    extend: {
      colors: { oracle: { red: '#C74634' } }
    }
  }
}
```

Always include:
```html
<div style="background:#C74634;color:white;text-align:center;padding:8px;font-weight:600">
  PROTOTYPE — For Demonstration Purposes Only
</div>
```

### Quality Gate 4
- [ ] Core interaction works end-to-end
- [ ] No broken buttons or dead links
- [ ] PROTOTYPE banner visible
- [ ] No real customer data
- [ ] Opens standalone (double-click browser)
- [ ] ALL CDN URLs pinned (zero @latest)

---

## Phase 5: DELIVER

### Confidentiality Audit (MANDATORY)
Run `workflows/60-confidentiality-audit.md` before ANY delivery.

### Final Checks
- [ ] Folder structure matches spec above
- [ ] README.md has codename only (no industry, no scope)
- [ ] Images are logo-free
- [ ] BOM prices have verification dates and sources
- [ ] Confidentiality audit PASSED

### Anti-Patterns
| Don't | Do Instead |
|-------|-----------|
| Skip discovery | Validate requirements first |
| Use memorized pricing | Verify every time at price-list |
| Use @latest CDN | Pin to specific versions |
| Create v2/ without being asked | Edit in-place |
| Deliver without confidentiality audit | Always run audit first |
