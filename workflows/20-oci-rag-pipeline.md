# Workflow: OCI RAG Pipeline

## Purpose
Design and implement a production RAG pipeline on OCI: ingestion → embedding → retrieval → generation.

## Architecture

```
Data Sources → Chunking → Embedding → Vector Store
                                          ↓
User Query → Query Embed → Hybrid Search → Reranking → LLM Generation → Response
```

## RAG Pipeline Stages (Order Matters)

| Stage | Component | OCI Service |
|-------|-----------|-------------|
| 1. Ingest | Document loader | OCI Object Storage |
| 2. Extract | Text/structure extraction | OCI Document Understanding |
| 3. Chunk | Semantic splitter | Application code |
| 4. Embed | Embedding model | OCI GenAI - Cohere Embed 4 |
| 5. Store | Vector index | Oracle AI Database 26ai (HNSW) |
| 6. Retrieve | Hybrid search | AI Database 26ai + keyword |
| 7. Rerank | Relevance scoring | OCI GenAI - Cohere Rerank 3.5 |
| 8. Generate | LLM response | OCI GenAI - Cohere Command A / Llama 4 |
| 9. Evaluate | Answer quality | Custom metrics or LLM-as-judge |

> **Note:** Reranking is a RETRIEVAL stage, not orchestration. LLM generation is GENERATION, not orchestration.

## Step 1: Document Ingestion

```python
import oci
import os
from pathlib import Path

def upload_documents_to_object_storage(
    bucket_name: str,
    local_folder: str,
    namespace: str,
    compartment_id: str
):
    """Upload documents to OCI Object Storage for processing."""
    config = oci.config.from_file()
    object_storage = oci.object_storage.ObjectStorageClient(config)

    for file_path in Path(local_folder).glob("**/*"):
        if file_path.is_file():
            object_name = str(file_path.relative_to(local_folder))
            with open(file_path, "rb") as f:
                object_storage.put_object(
                    namespace_name=namespace,
                    bucket_name=bucket_name,
                    object_name=object_name,
                    put_object_body=f
                )
            print(f"Uploaded: {object_name}")
```

## Step 2: Text Extraction

```python
def extract_text_with_document_understanding(
    object_storage_source: dict,
    compartment_id: str
) -> str:
    """
    Use OCI Document Understanding for structured document extraction.
    Better than raw text parsing for PDFs, scanned docs, forms.
    """
    config = oci.config.from_file()
    doc_client = oci.ai_document.AIServiceDocumentClient(config)

    # Create text extraction job
    create_processor_job_details = oci.ai_document.models.CreateProcessorJobDetails(
        display_name="text-extraction-job",
        input_location=oci.ai_document.models.ObjectStorageLocations(
            object_locations=[oci.ai_document.models.ObjectLocation(**object_storage_source)]
        ),
        output_location=oci.ai_document.models.OutputLocation(
            namespace_name=object_storage_source["namespace_name"],
            bucket_name=object_storage_source["bucket_name"],
            prefix="output/"
        ),
        processor_config=oci.ai_document.models.GeneralProcessorConfig(
            features=[oci.ai_document.models.DocumentTextExtractionFeature()]
        ),
        compartment_id=compartment_id
    )

    job = doc_client.create_processor_job(create_processor_job_details)
    return job.data.id
```

## Step 3: Chunking

```python
def semantic_chunk(text: str, chunk_size: int = 800, overlap: int = 100) -> list[str]:
    """
    Simple sliding window chunker. For production, use sentence-boundary aware splitting.
    Optimal chunk_size: 512-1024 tokens (roughly 400-800 words for English).
    """
    words = text.split()
    chunks = []
    start = 0

    while start < len(words):
        end = min(start + chunk_size, len(words))
        chunk = " ".join(words[start:end])
        chunks.append(chunk)
        start += (chunk_size - overlap)

    return chunks
```

## Step 4: Embedding + Storage

See `workflows/15-oci-vector-search.md` for full implementation.

Key points:
- Use `SEARCH_DOCUMENT` input_type when indexing
- Batch embed up to 96 texts per Cohere API call
- Store in Oracle AI Database 26ai with HNSW index

## Step 5: Retrieval with Reranking

```python
def retrieve_and_rerank(
    query: str,
    top_k_retrieve: int,
    top_k_final: int,
    connection,
    compartment_id: str,
    embed_model_id: str,
    rerank_model_id: str
) -> list[dict]:
    """
    Two-stage retrieval: vector similarity → reranking.
    Retrieve more candidates than needed, then rerank for precision.
    """
    # Stage 1: Vector search (retrieve 3-5x final count for reranking)
    candidates = search_similar(connection, query, top_k_retrieve, compartment_id, embed_model_id)

    # Stage 2: Rerank with Cohere Rerank 3.5
    signer = oci.auth.signers.InstancePrincipalsSecurityTokenSigner()
    client = oci.generative_ai_inference.GenerativeAiInferenceClient(
        config={}, signer=signer,
        service_endpoint="https://inference.generativeai.us-chicago-1.oci.oraclecloud.com"
    )

    rerank_request = oci.generative_ai_inference.models.RerankTextDetails(
        query=query,
        documents=[c["chunk_text"] for c in candidates],
        serving_mode=oci.generative_ai_inference.models.OnDemandServingMode(model_id=rerank_model_id),
        compartment_id=compartment_id,
        top_n=top_k_final
    )

    rerank_response = client.rerank_text(rerank_request)

    # Return reranked results in order
    reranked = []
    for result in rerank_response.data.results:
        idx = result.index
        reranked.append({
            **candidates[idx],
            "relevance_score": result.relevance_score
        })
    return reranked
```

## Step 6: Generation with Grounded Context

```python
def generate_rag_response(
    query: str,
    context_chunks: list[dict],
    model_id: str,
    compartment_id: str
) -> str:
    """Generate a grounded response using retrieved context."""
    context_text = "\n\n---\n\n".join([c["chunk_text"] for c in context_chunks])

    prompt = f"""You are an expert assistant. Answer the question based ONLY on the provided context.
If the context does not contain the answer, say "I don't have enough information to answer this."

Context:
{context_text}

Question: {query}

Answer:"""

    return chat_with_oci(prompt, model_id, compartment_id)
```

## Production Considerations

| Concern | Recommendation |
|---------|----------------|
| Latency | Cache embeddings for repeated queries |
| Cost | Batch embed at ingestion; only embed queries at retrieval |
| Accuracy | Use hybrid search (vector + keyword); rerank results |
| Freshness | Incremental indexing with doc_id deduplication |
| Scale | Shard by domain or date range for large corpora |
| Evaluation | Track retrieval precision, answer faithfulness, latency |

## Quality Gates for RAG

- [ ] Retrieval recall > 80% on test set
- [ ] Reranking improves MRR by at least 10%
- [ ] Answer faithfulness > 90% (no hallucinated facts)
- [ ] P95 latency < 5 seconds end-to-end
- [ ] No customer PII in embeddings or stored chunks
