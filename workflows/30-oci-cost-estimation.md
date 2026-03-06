# Workflow: OCI Cost Estimation and BOM

## Purpose
Build a verified Bill of Materials (BOM) for OCI AI solutions. Every price MUST be verified.

## MANDATORY Rule
**NEVER state OCI prices from memory.** Always verify at:
`https://www.oracle.com/cloud/price-list/`

Record verification date in every BOM. Prices change — stale BOM data destroys credibility.

---

## Two Billing Models (CRITICAL — Never Mix)

| Model Family | Billing | Unit | Notes |
|---|---|---|---|
| **Cohere** (Command A, Embed 4, Rerank) | Characters | Per 10,000 characters | 1 transaction = 1 character |
| **Meta Llama** (Llama 4, Llama 3.x) | Characters | Per 10,000 characters | Same as Cohere |
| **xAI Grok** | Tokens | Per 1M input / 1M output | Input and output priced separately |
| **Google Gemini** | Tokens | Per 1M input / 1M output | Input and output priced separately |
| **OpenAI-OSS** | Tokens | Per 1M input / 1M output | Input and output priced separately |

---

## BOM Template

```markdown
## Bill of Materials — [Solution Name]

**Prices verified:** [DATE] at https://www.oracle.com/cloud/price-list/
**Region:** [OCI Region]
**Commitment:** [PAYG / Annual Flex / Universal Credits]

### GenAI Costs (verify current model IDs and rates)

#### Cohere / Meta Llama (Character-Based)
| Service | Model | Est. Characters/Month | Rate ($/10K chars) | Monthly ($) |
|---------|-------|----------------------|-------------------|------------|
| LLM Inference | [model] | [X chars] | [VERIFIED] | $[calc] |
| Embeddings | Cohere Embed 4 | [X chars] | [VERIFIED] | $[calc] |
| Reranking | Cohere Rerank 3.5 | [X queries] | [VERIFIED] | $[calc] |

#### Grok / Gemini / OpenAI-OSS (Token-Based)
| Service | Model | Input Tokens/Mo | Output Tokens/Mo | Input Rate | Output Rate | Monthly ($) |
|---------|-------|-----------------|------------------|-----------|------------|------------|
| LLM Inference | [model] | [X] | [X] | [$/1M] | [$/1M] | $[calc] |

### Infrastructure Costs (verify rates)

| Service | Shape/Config | Qty | Monthly ($) | Annual ($) | Source |
|---------|-------------|-----|-------------|------------|--------|
| Oracle AI Database 26ai | [ECPU config] | 1 | $[VERIFIED] | $[calc] | price-list |
| OKE | Enhanced cluster | 1 | $[VERIFIED] | $[calc] | price-list |
| Compute | [Shape] | [N] | $[VERIFIED] | $[calc] | price-list |
| Object Storage | [TB] Standard | 1 | $[VERIFIED] | $[calc] | price-list |
| Load Balancer | [Mbps] | 1 | $[VERIFIED] | $[calc] | price-list |
| **TOTAL** | | | **$XX,XXX** | **$XXX,XXX** | |

### Tier Comparison

| Tier | Monthly | Annual | Key Differentiator |
|------|---------|--------|--------------------|
| Basic | $X,XXX | $XX,XXX | Shared inference, single ADB |
| Advanced | $XX,XXX | $XXX,XXX | Dedicated endpoints, HA ADB |
| Premium | $XXX,XXX | $X,XXX,XXX | DAC + fine-tuned models |

### Assumptions
- [List every assumption: region, commit level, traffic estimate, etc.]
- GenAI pricing assumes PAYG. Annual Flex may reduce by 30-40% — verify discount with Oracle.
```

---

## Cost Estimation Scripts

### Character-Based Cost Calculator (Cohere/Llama)
```python
def estimate_cohere_monthly_cost(
    avg_input_chars: int,
    avg_output_chars: int,
    requests_per_month: int,
    rate_per_10k_chars: float  # VERIFY at oracle.com/cloud/price-list/
) -> dict:
    """
    Estimate monthly cost for Cohere/Llama character-based billing.

    IMPORTANT: Verify rate_per_10k_chars before using.
    """
    total_chars = (avg_input_chars + avg_output_chars) * requests_per_month
    monthly_cost = (total_chars / 10_000) * rate_per_10k_chars

    return {
        "total_chars_per_month": total_chars,
        "monthly_cost_usd": round(monthly_cost, 2),
        "cost_per_request_usd": round(monthly_cost / requests_per_month, 6),
        "billing_note": "Cohere/Llama: character-based, 1 transaction = 1 character"
    }

# Example (verify rates at oracle.com/cloud/price-list/):
# estimate_cohere_monthly_cost(1000, 500, 100_000, 0.0018)  # Llama 4 rate - VERIFY
```

### Token-Based Cost Calculator (Grok/Gemini)
```python
def estimate_token_monthly_cost(
    avg_input_tokens: int,
    avg_output_tokens: int,
    requests_per_month: int,
    input_rate_per_1m: float,   # VERIFY at oracle.com/cloud/price-list/
    output_rate_per_1m: float   # VERIFY at oracle.com/cloud/price-list/
) -> dict:
    """
    Estimate monthly cost for Grok/Gemini/OpenAI-OSS token-based billing.
    Input and output are priced SEPARATELY.
    """
    total_input_tokens = avg_input_tokens * requests_per_month
    total_output_tokens = avg_output_tokens * requests_per_month

    input_cost = (total_input_tokens / 1_000_000) * input_rate_per_1m
    output_cost = (total_output_tokens / 1_000_000) * output_rate_per_1m

    return {
        "input_cost_usd": round(input_cost, 2),
        "output_cost_usd": round(output_cost, 2),
        "total_monthly_cost_usd": round(input_cost + output_cost, 2),
        "billing_note": "Grok/Gemini: token-based, input and output priced separately"
    }
```

---

## Common Anti-Patterns

| Don't | Do Instead |
|-------|-----------|
| "OCI is 80x cheaper" | Cite specific model comparison with date+source |
| Mix Cohere char costs with Grok token costs | Use model-specific calculators |
| Use training-data prices | Verify at oracle.com/cloud/price-list/ every time |
| Extrapolate one benchmark to all models | State exact comparison models |
| Skip PAYG vs committed pricing distinction | Always note commitment type |
