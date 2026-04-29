# Development Plan – Phase 4: NLP Post‑Processing & Embeddings

## Objective
Generate meeting summaries, action items, and embed utterances for vector search.

## Tasks
1. **LLM runner service**  
   - Load Mistral‑Small‑3.1 via Ollama; fallback logic for 7B‑Q4.
2. **Prompt templates**  
   - YAML‑based configurable templates for summary, action items.
3. **Embedding generator**  
   - Use `sentence-transformers/all-minilm-l6-v2` to create 384‑d vectors.
4. **Pipeline orchestrator**  
   - For each transcript JSON → run prompts → store results & vectors.
5. **Acceptance Criteria**  
   - Given transcript, service returns Markdown summary ≤500 chars and ≥1 action item.

## Prompt Template
```
Follow developmentPlanPhase4.md to build NLP service using transcripts from Phase 3.
```
