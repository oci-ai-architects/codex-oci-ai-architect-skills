# Profile: Solution Design Mode

## Activate With
```
Use profile: solution-design
```

## Purpose
Customer-facing solution design delivery. Activates strict quality and confidentiality gates.

---

## Active Workflows (in order)
1. `workflows/50-solution-design.md` — 5-phase orchestrator
2. `workflows/55-sdd-generator.md` — structured SDD document
3. `workflows/30-oci-cost-estimation.md` — verified BOM
4. `workflows/35-oci-security-review.md` — security architecture
5. `workflows/40-oci-architecture-diagram.md` — visual assets
6. `workflows/60-confidentiality-audit.md` — pre-delivery audit (MANDATORY last step)

## Strict Rules in This Mode
- Never state pricing from memory — always verify at oracle.com/cloud/price-list/
- Never name the customer in any output file
- Never use @latest for CDN dependencies in HTML prototypes
- Never include Oracle logos in diagrams
- Never deliver without confidentiality audit PASS

## Deliverable Checklist
- [ ] `clients/[CODE]/SOLUTION-DESIGN.md` generated
- [ ] `clients/[CODE]/README.md` updated (codename + status only)
- [ ] 4 architecture images in `deliverables/images/`
- [ ] Interactive HTML prototype at `deliverables/html/index.html`
- [ ] `deliverables/docs/BOM.md` with verified pricing and dates
- [ ] Confidentiality audit: PASS

## CDN Pins (Never Change in Working Files)
- Tailwind CSS: `https://cdn.tailwindcss.com/3.4.17`
- Lucide icons: `https://unpkg.com/lucide@0.563.0/dist/umd/lucide.js`
- Mermaid: `https://cdn.jsdelivr.net/npm/mermaid@10/dist/mermaid.min.js`
