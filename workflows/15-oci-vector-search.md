# Workflow: OCI Vector Search with Oracle AI Database 26ai

## Purpose
Implement AI Vector Search using Oracle AI Database 26ai (Select AI + HNSW index).

## Key Fact
Oracle AI Database 26ai includes native vector search as a core feature — no separate license needed.
Docs: `https://docs.oracle.com/en/database/oracle/oracle-database/26/`

## Step 1: Create Vector Table

```sql
-- Create table with vector column (VECTOR type is native in 26ai)
CREATE TABLE document_chunks (
    id          NUMBER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    doc_id      VARCHAR2(255)   NOT NULL,
    chunk_text  CLOB,
    embedding   VECTOR(1024, FLOAT32),  -- dimension matches your embedding model
    metadata    JSON,
    created_at  TIMESTAMP DEFAULT SYSTIMESTAMP
);

-- Create HNSW vector index (recommended for most workloads)
CREATE VECTOR INDEX doc_chunks_hnsw_idx
    ON document_chunks(embedding)
    ORGANIZATION INMEMORY NEIGHBOR GRAPH
    DISTANCE COSINE
    WITH TARGET ACCURACY 95;
```

## Step 2: Generate and Store Embeddings

```python
import oracledb
import oci
from oci.generative_ai_inference import models as genai_models

def store_document_with_embedding(
    connection,
    doc_id: str,
    chunk_text: str,
    compartment_id: str,
    embed_model_id: str  # Verify at: docs.oracle.com/en-us/iaas/Content/generative-ai/pretrained-models.htm
):
    # Generate embedding via OCI GenAI
    signer = oci.auth.signers.InstancePrincipalsSecurityTokenSigner()
    client = oci.generative_ai_inference.GenerativeAiInferenceClient(
        config={}, signer=signer,
        service_endpoint="https://inference.generativeai.us-chicago-1.oci.oraclecloud.com"
    )

    embed_detail = genai_models.EmbedTextDetails(
        inputs=[chunk_text],
        serving_mode=genai_models.OnDemandServingMode(model_id=embed_model_id),
        compartment_id=compartment_id,
        input_type="SEARCH_DOCUMENT"
    )
    response = client.embed_text(embed_detail)
    embedding = response.data.embeddings[0]

    # Store in Oracle AI Database 26ai
    cursor = connection.cursor()
    cursor.execute("""
        INSERT INTO document_chunks (doc_id, chunk_text, embedding, metadata)
        VALUES (:doc_id, :chunk_text, :embedding, :metadata)
    """, {
        "doc_id": doc_id,
        "chunk_text": chunk_text,
        "embedding": embedding,
        "metadata": '{"source": "uploaded_doc"}'
    })
    connection.commit()
```

## Step 3: Similarity Search

```python
def search_similar(
    connection,
    query_text: str,
    top_k: int,
    compartment_id: str,
    embed_model_id: str
) -> list[dict]:
    # Embed the query
    signer = oci.auth.signers.InstancePrincipalsSecurityTokenSigner()
    client = oci.generative_ai_inference.GenerativeAiInferenceClient(
        config={}, signer=signer,
        service_endpoint="https://inference.generativeai.us-chicago-1.oci.oraclecloud.com"
    )

    embed_detail = genai_models.EmbedTextDetails(
        inputs=[query_text],
        serving_mode=genai_models.OnDemandServingMode(model_id=embed_model_id),
        compartment_id=compartment_id,
        input_type="SEARCH_QUERY"  # Important: SEARCH_QUERY for retrieval time
    )
    response = client.embed_text(embed_detail)
    query_embedding = response.data.embeddings[0]

    # Vector similarity search using VECTOR_DISTANCE function
    cursor = connection.cursor()
    cursor.execute("""
        SELECT
            doc_id,
            chunk_text,
            VECTOR_DISTANCE(embedding, :query_vec, COSINE) AS distance
        FROM document_chunks
        ORDER BY VECTOR_DISTANCE(embedding, :query_vec, COSINE)
        FETCH FIRST :top_k ROWS ONLY
    """, {"query_vec": query_embedding, "top_k": top_k})

    results = []
    for row in cursor:
        results.append({
            "doc_id": row[0],
            "chunk_text": row[1],
            "distance": float(row[2])
        })
    return results
```

## Step 4: Hybrid Search (Vector + Keyword)

```sql
-- Hybrid search: combine vector similarity with keyword relevance
-- Available in Oracle AI Database 26ai as Unified Hybrid Vector Search
SELECT
    doc_id,
    chunk_text,
    VECTOR_DISTANCE(embedding, :query_vec, COSINE) AS vec_score,
    SCORE(1) AS keyword_score,
    (0.7 * (1 - VECTOR_DISTANCE(embedding, :query_vec, COSINE)) + 0.3 * (SCORE(1)/10)) AS combined_score
FROM document_chunks
WHERE CONTAINS(chunk_text, :keyword_query, 1) > 0
   OR VECTOR_DISTANCE(embedding, :query_vec, COSINE) < 0.3
ORDER BY combined_score DESC
FETCH FIRST 10 ROWS ONLY;
```

## Step 5: Select AI Agent Integration

Oracle AI Database 26ai includes Select AI Agent (in-DB agents with MCP):

```sql
-- Configure Select AI for natural language queries
EXEC DBMS_CLOUD_AI.CREATE_PROFILE(
    profile_name => 'OCI_GENAI',
    attributes => '{
        "provider": "oci",
        "credential_name": "OCI_CRED",
        "region": "us-chicago-1",
        "model": "cohere.command-a-03-2025"
    }'
);

-- Use natural language to query your data
SELECT AI narrate 'What are the top 5 documents about vector databases?'
USING OCI_GENAI;
```

## Performance Tuning

| Setting | Recommendation | Why |
|---------|---------------|-----|
| HNSW `TARGET ACCURACY` | 95 | Balance speed vs recall |
| Index `DISTANCE` | COSINE | Standard for normalized embeddings |
| Chunk size | 512-1024 tokens | Optimal for most embedding models |
| Overlap | 10-20% | Prevents context loss at boundaries |
| Batch embed size | 96 (Cohere limit) | Max batch for Cohere Embed |
