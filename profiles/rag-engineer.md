# Profile: RAG Engineer Mode

## Activate With
```
Use profile: rag-engineer
```

## Purpose
RAG pipeline design and implementation using OCI GenAI + Oracle AI Database 26ai.

---

## Active Workflows
- `workflows/15-oci-vector-search.md` — vector indexing and retrieval
- `workflows/20-oci-rag-pipeline.md` — full RAG pipeline
- `workflows/10-oci-genai-integration.md` — GenAI API integration

## Component Selection (Verify current model IDs before use)

| Stage | Component | Why |
|-------|-----------|-----|
| Embeddings | Cohere Embed 4 (multimodal) | Text + image, best accuracy |
| LLM | Cohere Command R (08-2024) | RAG-optimized, 128K context |
| Reranking | Cohere Rerank 3.5 | Relevance scoring |
| Vector store | Oracle AI Database 26ai (HNSW) | Native SQL + vector, no extra service |
| Hybrid search | Oracle AI DB 26ai Unified Hybrid | Vector + keyword in one query |

## RAG Pipeline Architecture
```
Ingest: Object Storage → Document Understanding → Chunker
Index:  Cohere Embed 4 → ADB HNSW Index
Query:  User → Embed Query → Hybrid Search → Rerank → LLM → Response
```

## Key Rules
- Use `SEARCH_DOCUMENT` input_type when indexing, `SEARCH_QUERY` at retrieval time
- Retrieve 3-5x more candidates than needed before reranking
- Optimal chunk size: 512-1024 tokens with 10-20% overlap
- Always measure: retrieval recall, MRR, answer faithfulness, latency

## Quality Gates
- [ ] Retrieval recall > 80% on test queries
- [ ] Reranking improves MRR by ≥ 10%
- [ ] Answer faithfulness > 90% (no hallucinated facts)
- [ ] P95 latency < 5 seconds end-to-end
- [ ] Embedding dimensions match between indexing and query time

## Cost Note
Cohere embeddings use **character-based billing** (1 transaction = 1 character).
Batch to 96 texts per API call (Cohere max batch). Always calculate chars, not tokens.
