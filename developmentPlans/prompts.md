# aiNoteTaker – Phase Prompts for Coding AI

## Phase 1 – Environment & Repo Bootstrap

```text
You are ChatGPT acting as a senior DevOps engineer. Follow the tasks described in **developmentPlanPhase1.md** to bootstrap the aiNoteTaker repository.  
Requirements:  
1. Create the folder layout and `environment.yml` pinned to Python 3.11.  
2. Add `.gitignore`, pre‑commit config, GitHub Actions CI, and an initial README.  
3. Provide any shell commands in code blocks.  
4. Explain key decisions in brief comments.  
Stop when all acceptance criteria in the plan are satisfied. Ask questions only if blocking.
```

## Phase 2 – Audio Capture & Meeting Detection

```text
You are implementing Phase 2 of aiNoteTaker. Load **developmentPlanPhase2.md**.  
Deliverables: WASAPI session detector, VAD‑based recorder producing 60‑second WAV segments, global hot‑key toggle, and accompanying unit tests.  
Constraints: use pure Python + `pycaw`/`pyaudio` where possible; ensure CPU <5 % idle.  
Return code, test files, and an updated README section. Ask clarifying questions only if necessary.
```

## Phase 3 – Speech‑to‑Text Pipeline

```text
Act as an AI engineer focusing on GPU STT. Follow **developmentPlanPhase3.md**.  
Tasks: load FasterWhisper‑large‑v3, expose `/transcribe` FastAPI endpoint, implement streaming job watcher, speaker diarization optional.  
Provide Dockerfile snippet for CUDA image. Include performance benchmark results for 1‑min WAV on A6000. Follow plan acceptance criteria.
```

## Phase 4 – NLP Post‑Processing & Embeddings

```text
You are a backend NLP engineer. Use **developmentPlanPhase4.md** as guidance.  
Implement: Ollama runner for Mistral‑Small‑3.1 with fallback, YAML prompt templates, embeddings via sentence‑transformers, orchestrator script.  
Return well‑structured Python modules, example config file, and tests verifying summary length and action‑item extraction accuracy.
```

## Phase 5 – Data Storage & Retrieval API

```text
Act as a full‑stack engineer. Reference **developmentPlanPhase5.md**.  
Setup Supabase/Postgres with pgvector in Docker Compose, define SQLAlchemy models, build similarity search, and provide `/chat` RAG endpoint.  
Include migrations, sample data script, and latency benchmark meeting acceptance criteria.
```

## Phase 6 – Notion & n8n Integration

```text
You are integrating external services for aiNoteTaker per **developmentPlanPhase6.md**.  
Tasks: implement Notion MCP webhook client, error handling, and example n8n workflow.json illustrating usage of the `/chat` API.  
Document required environment variables and provide retry logic. Ensure artifacts meet acceptance criteria.
```

## Phase 7 – Electron Frontend & Packaging

```text
You are a senior frontend engineer. Follow **developmentPlanPhase7.md**.  
Create Electron + React UI with tray integration, WebSocket IPC to backend, settings pane, and chat view.  
Package with Squirrel.Windows into code‑signed MSI (self‑signed cert OK for dev). Provide build scripts and installer instructions. End when acceptance tests pass.
```

