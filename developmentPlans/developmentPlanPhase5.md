# Development Plan – Phase 5: Data Storage & Retrieval API

## Objective
Persist transcripts, summaries, vectors in pgvector and expose retrieval‑augmented chat API.

## Tasks
1. **Supabase/Postgres local instance** (Docker Compose).
2. **SQLAlchemy models**: `Meetings`, `Utterances`, `Embeddings`.
3. **Vector insert & similarity search (cosine)**.
4. **FastAPI `/chat` endpoint**  
   - Accept `question`, return answer + cited segments using RAG.
5. **Unit tests**: insert sample data, ask Q, expect citation ids.
6. **Acceptance Criteria**  
   - Query latency <200 ms on 10k embeddings.

## Prompt Template
```
Implement storage and RAG API per developmentPlanPhase5.md.
```
