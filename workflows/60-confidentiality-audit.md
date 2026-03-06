# Workflow: Confidentiality Audit

## Purpose
Pre-delivery audit to ensure no client-identifying information exists in deliverables.
**This workflow has VETO power. If it fails, delivery is blocked.**

## When to Run
- Before any document or file is shared with a customer
- Before committing client-folder content to git
- As the final step of every solution design (workflow 50, Phase 5)

---

## Codename Protocol Rules

### Codenames are OPAQUE
Codenames (A, B, E, K, O, P, R, V) have NO inherent meaning. They NEVER map to industry, region, or scope in any committed file.

### The Only Committable File Per Client
`clients/[CODE]/README.md` containing ONLY:
```markdown
# Project [CODE]
| Status | Active |
| Role   | AI/Cloud Architecture |
```

### What MUST NOT Appear in Committed Files
- Real customer name
- Industry vertical or market sector
- Geographic region or country name
- Employee count, revenue, or company size
- Contract value or pricing terms
- Customer's internal technology stack details
- Names of customer employees or executives
- Internal Oracle pricing (not on public price list)

---

## Audit Checklist

### Step 1: Content Scan
```bash
# Replace CUSTOMER_NAME with the actual name from your session
grep -ri "CUSTOMER_NAME" clients/[CODE]/
grep -ri "ACTUAL_INDUSTRY" clients/[CODE]/  # Replace with known industry
grep -ri "[0-9]+\s*(employees|staff|users|revenue|ARR)" clients/[CODE]/
```

### Step 2: File Location Verification
Confirm:
- [ ] Deliverables are in `clients/[CODE]/deliverables/` (must be gitignored)
- [ ] SOLUTION-DESIGN.md is in `clients/[CODE]/` (must be gitignored)
- [ ] No deliverables exist in `research/` or `projects/`
- [ ] No codename in any `research/topics/` filename

### Step 3: Git Safety
```bash
# Verify clients/.gitignore is blocking sensitive content
cat clients/.gitignore

# Confirm deliverables are untracked (not staged, not committed)
git status clients/[CODE]/

# If anything shows as tracked that shouldn't be:
# Add to clients/.gitignore immediately, then:
git rm --cached clients/[CODE]/deliverables/...
```

### Step 4: Image Audit
For every generated image, verify visually:
- [ ] No Oracle corporation logos
- [ ] No customer company logos
- [ ] No customer-specific branding or colors
- [ ] Service names use 2026 branding ("Oracle AI Database 26ai", not "23ai")

### Step 5: Document Language Check
In every delivered document:
- [ ] Customer referred to as "the organization" or "the customer"
- [ ] Solution name is generic (e.g., "AI Document Intelligence Platform")
- [ ] All data examples are synthetic and obviously mock
- [ ] No internal meeting notes, email quotes, or conversation transcripts

---

## Verdict

### PASS
All 5 steps completed with no violations.
→ Safe to deliver to customer.

### WARN
One or more potential issues found requiring human review.
→ Stop delivery, review flagged items with user before proceeding.

### FAIL
One or more violations confirmed.
→ Block delivery. List specific violations with file paths and line numbers.
→ Fix issues, re-run audit, get PASS before delivering.

---

## Emergency Protocol (If Confidential Data Was Committed)

1. **DO NOT push** to remote
2. `git reset HEAD~1` — undo last commit, keep files
3. Remove or sanitize sensitive content from files
4. Re-commit with clean content
5. If already pushed: Alert user immediately. May require force push with explicit user approval.

---

## gitignore Template for clients/

```
# clients/.gitignore — block all non-README content
*/deliverables/
*/notes/
*/docs/
*/SOLUTION-DESIGN.md
*/.private/
*.tmp
*.bak

# Allow only README.md per client
!*/README.md
```
