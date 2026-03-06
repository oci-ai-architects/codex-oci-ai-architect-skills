# Profile: Oracle Work Mode

## Activate With
```
Use profile: oracle-work
```

## Purpose
Full Oracle day job context. Customer engagement work, deliverable creation, internal projects.

---

## Context Model
- Customers are referenced by OPAQUE codenames (A, B, E, K, O, P, R, V)
- Provide context at session start: "Working on K today — [describe what you need]"
- Real customer names stay in conversation only, NEVER in files
- All committed files use codenames only

## Workflow Priority
1. Start with `workflows/00-workflow-router.md` if intent is unclear
2. For customer work: `workflows/50-solution-design.md`
3. Always end with `workflows/60-confidentiality-audit.md`

## Output Standards
- Every solution needs a visual architecture
- Every BOM needs verification date from oracle.com/cloud/price-list/
- Every client README.md contains: codename + status + role ONLY
- Every prototype labeled "PROTOTYPE — For Demonstration Purposes Only"

## Folder Structure
```
clients/[CODE]/
├── README.md               ← ONLY committed file per client
└── deliverables/           ← gitignored
    ├── html/
    ├── images/
    └── docs/
```

## Quality Bar
Before delivering anything, ask:
- Would McKinsey present this to a Fortune 500 CEO?
- Does it make the customer say "wow" within 3 seconds?
- Is every pricing claim verified with source and date?
- Has the confidentiality audit passed?

## Daily Workflow
- Capture wins and blockers as they happen
- End of day: log to `reports/daily/YYYY-MM-DD.md`
