# Instruction Module: OCI Pricing Verification

## Load With
Include this in your AGENTS.md or reference in session:
```
Load instruction: pricing-verification
```

---

## The Rule
**NEVER state OCI prices from memory.** Model training data is always stale for pricing.

## Verification Sources (In Order)
1. **Price List:** https://www.oracle.com/cloud/price-list/
2. **Cost Estimator:** https://www.oracle.com/cloud/costestimator.html
3. **Service Docs:** https://docs.oracle.com/iaas/Content/{service}/

## Two Billing Models (CRITICAL)

### Model A: Character-Based (Cohere + Meta Llama)
- **Unit:** 1 transaction = 1 character
- **Billing:** Per 10,000 characters
- **Models:** All Cohere (Command A, Embed, Rerank), All Meta Llama (4, 3.x)
- **Cost driver:** Total input + output characters combined

### Model B: Token-Based (Grok + Gemini + OpenAI-OSS)
- **Unit:** Tokens
- **Billing:** Per 1M input tokens + Per 1M output tokens (separate)
- **Models:** All xAI Grok, All Google Gemini, OpenAI-OSS (120b, 20b)
- **Cost driver:** Input and output priced DIFFERENTLY — track separately

**Critical:** Never calculate a Cohere cost using token counts, or a Grok cost using character counts.

## BOM Requirements
Every Bill of Materials MUST include:
- Verification date: `Prices verified [YYYY-MM-DD] at oracle.com/cloud/price-list/`
- Per-service source URL
- Billing model clearly labeled (character-based vs token-based)
- Assumptions list (region, commitment level, usage estimates)
- Separate rows for input and output costs (token-based models)

## Correct vs Incorrect Claims

**WRONG:** "OCI is 80x cheaper than OpenAI"
**WRONG:** "Cohere Command A costs $X per 1M tokens"
**WRONG:** "GenAI on OCI costs [price from 2024]"

**RIGHT:** "For patent classification, Llama 4 Maverick at $0.0018/10K chars vs [competitor model] at $X/1M tokens offers [comparison] for high-character workloads. Verified [DATE] at oracle.com/cloud/price-list/"

## GPU Compute Reference (Verify Before Use)
| Shape | GPU | Typical Use | Monthly Est. |
|-------|-----|-------------|-------------|
| BM.GPU.A10.4 | A10 | Inference | Verify |
| BM.GPU.L40S.4 | L40S | Inference | Verify |
| BM.GPU.A100-v2.8 | A100 | Training/Inference | Verify |
| BM.GPU.H100.8 | H100 | Large model training | Verify |
| BM.GPU.H200.8 | H200 | Largest models | Verify |

*Always verify at oracle.com/cloud/price-list/ — shapes and prices change.*
