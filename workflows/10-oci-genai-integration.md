# Workflow: OCI GenAI Integration

## Purpose
Integrate OCI GenAI endpoints into Python applications. Covers authentication, model selection, chat, embeddings, and streaming.

## Prerequisites
- OCI tenancy with GenAI enabled
- API key or Instance Principal auth configured
- `oci` Python SDK installed: `pip install oci`

## Step 1: Authentication

### API Key (development)
```python
import oci

config = oci.config.from_file("~/.oci/config", profile_name="DEFAULT")
generative_ai_client = oci.generative_ai_inference.GenerativeAiInferenceClient(
    config=config,
    service_endpoint="https://inference.generativeai.us-chicago-1.oci.oraclecloud.com"
)
```

### Instance Principal (production on OCI)
```python
import oci

signer = oci.auth.signers.InstancePrincipalsSecurityTokenSigner()
generative_ai_client = oci.generative_ai_inference.GenerativeAiInferenceClient(
    config={},
    signer=signer,
    service_endpoint="https://inference.generativeai.us-chicago-1.oci.oraclecloud.com"
)
```

## Step 2: Model Selection

**VERIFY current model IDs at:**
`https://docs.oracle.com/en-us/iaas/Content/generative-ai/pretrained-models.htm`

Model IDs change — never hardcode from memory. Common patterns:
- Cohere Command A: `cohere.command-a-*`
- Llama 4 Maverick: `meta.llama-4-maverick-*`
- Grok Code Fast: `x-ai.grok-code-fast-1-*`
- Gemini 2.5 Flash: `google.gemini-2-5-flash-*`

## Step 3: Chat Completion

```python
from oci.generative_ai_inference import models as genai_models

def chat_with_oci(message: str, model_id: str, compartment_id: str) -> str:
    """
    Basic chat completion with OCI GenAI.
    Verify model_id at: https://docs.oracle.com/en-us/iaas/Content/generative-ai/pretrained-models.htm
    """
    chat_request = genai_models.CohereChatRequest(
        message=message,
        max_tokens=1000,
        temperature=0.7,
        frequency_penalty=0,
        top_p=0.75,
        top_k=0
    )

    chat_detail = genai_models.ChatDetails(
        compartment_id=compartment_id,
        serving_mode=genai_models.OnDemandServingMode(model_id=model_id),
        chat_request=chat_request
    )

    response = generative_ai_client.chat(chat_detail)
    return response.data.chat_response.text


# Usage
COMPARTMENT_ID = "ocid1.compartment.oc1..xxx"
MODEL_ID = "cohere.command-a-03-2025"  # Verify this at docs before use

result = chat_with_oci("What is Oracle AI Database 26ai?", MODEL_ID, COMPARTMENT_ID)
print(result)
```

## Step 4: Streaming

```python
def stream_chat(message: str, model_id: str, compartment_id: str):
    """Stream response tokens as they arrive."""
    chat_request = genai_models.CohereChatRequest(
        message=message,
        max_tokens=2000,
        is_stream=True
    )
    chat_detail = genai_models.ChatDetails(
        compartment_id=compartment_id,
        serving_mode=genai_models.OnDemandServingMode(model_id=model_id),
        chat_request=chat_request
    )

    response = generative_ai_client.chat(chat_detail)

    for event in response.data.events():
        content = event.data
        if hasattr(content, 'text'):
            print(content.text, end='', flush=True)
```

## Step 5: Embeddings (Cohere)

```python
def embed_texts(texts: list[str], model_id: str, compartment_id: str) -> list[list[float]]:
    """
    Generate embeddings for a list of texts.
    Use Cohere Embed 4 or Embed Multilingual 3.
    Billing: character-based (1 transaction = 1 character)
    """
    embed_request = genai_models.EmbedTextDetails(
        inputs=texts,
        serving_mode=genai_models.OnDemandServingMode(model_id=model_id),
        compartment_id=compartment_id,
        truncate="NONE",
        input_type="SEARCH_DOCUMENT"  # or SEARCH_QUERY for query-time
    )

    response = generative_ai_client.embed_text(embed_request)
    return response.data.embeddings


# Input types:
# SEARCH_DOCUMENT — for indexing documents
# SEARCH_QUERY    — for embedding user queries at retrieval time
# CLASSIFICATION  — for classification tasks
# CLUSTERING      — for clustering tasks
```

## Step 6: Cost Awareness

**Two billing models — verify at oracle.com/cloud/price-list/:**

| Model Family | Billing | What to Monitor |
|---|---|---|
| Cohere + Meta Llama | Characters (1 txn = 1 char) | Count characters, not tokens |
| Grok + Gemini + OpenAI-OSS | Tokens (input/output separate) | Count tokens, track I/O ratio |

```python
def estimate_cohere_cost(text: str, rate_per_10k_chars: float) -> float:
    """Rough cost estimate for Cohere character-based billing."""
    char_count = len(text)
    return (char_count / 10_000) * rate_per_10k_chars

# Verify current rates at: https://www.oracle.com/cloud/price-list/
```

## Common Issues

| Issue | Cause | Fix |
|-------|-------|-----|
| 404 on model ID | Stale model ID in code | Verify at pretrained-models docs |
| Auth failure | Wrong region endpoint | Match endpoint to your tenancy region |
| Rate limit | Too many concurrent requests | Add exponential backoff |
| Billing surprise | Mixed billing models | Separate Cohere (char) from Grok/Gemini (token) |
