# aiNoteTaker – Product Requirements Document (PRD)

## Document Control
- **Owner:** Jason Perr (CTO, Media & Entertainment Solutions)
- **Author:** ChatGPT (April 17 2025, v0.1)
- **Status:** Draft – for review
- **Next review:** TBD

---

## 1. Purpose & Vision
aiNoteTaker is a Windows‑native desktop assistant that passively monitors the user’s PC, automatically captures meeting audio (Teams, Zoom, local mic), transcribes, summarizes, and deposits actionable notes into Notion – all while storing the full knowledge base locally in a vector database that can be queried through chat or automation tools such as n8n. **100 % of processing runs on‑prem on a high‑end NVIDIA GPU, guaranteeing privacy and low latency.**

## 2. Problem Statement
Professionals with ADHD or memory challenges struggle to retain the torrent of information from daily meetings. Existing SaaS note‑takers raise privacy concerns, require subscriptions, and cannot operate when internet access is restricted. Users need a fully local, friction‑free tool that captures, organizes, and surfaces knowledge from every conversation.

## 3. Goals & Success Metrics
| Goal | Metric |
|------|--------|
|Zero‑click capture of every meeting| ≥95 % of scheduled meetings auto‑detected |
|Accurate transcripts| Word‑error‑rate ≤10 % on multi‑speaker calls |
|Useful summaries| ≥80 % of users rate summaries “helpful” in in‑app survey |
|Action‑item extraction| F‑score ≥0.8 vs manual ground truth |
|Instant retrieval| ≤200 ms average response for most queries on 1 M‑chunk KB |
|Privacy assurance| No outbound network calls except optional Notion MCP |
|GPU utilization efficiency| ≤12 GB VRAM sustained for STT + LLM on A6000 |

## 4. Target Users
- Knowledge workers with ADHD / memory issues
- Security‑conscious enterprises forbidding cloud SaaS
- Developers who want local RAG data accessible in n8n

## 5. User Stories
| ID | User Story | Priority |
|----|------------|----------|
| US‑1 | **Passive capture** – As a user, I want the app to automatically start recording and transcribing when it detects that a Teams or Zoom call (or other microphone‑active meeting) begins, so I never miss important information. | Must |
| US‑2 | **Smart silence handling** – As a user, I want the app to ignore periods where no one is speaking (or I’m just typing), so irrelevant noise doesn’t clutter my transcript. | Must |
| US‑3 | **Manual control** – As a user, I want a hot‑key to manually start or pause recording for ad‑hoc conversations or private moments. | Must |
| US‑4 | **Live note preview** – As a user, I want to see real‑time, auto‑updating notes during the meeting so I can stay oriented. | Should |
| US‑5 | **Flag important moments** – As a user, I want to press a shortcut to mark “important moment” so I can quickly jump back later. | Should |
| US‑6 | **Post‑call summary to Notion** – As a user, I want a concise summary, action items, and decisions automatically appended to a Notion page dedicated to the meeting. | Must |
| US‑7 | **Action‑item extraction** – As a user, I want action items attributed to meeting participants so I know who owns each follow‑up. | Must |
| US‑8 | **Knowledge search via chat** – As a user, I want to ask natural‑language questions in a local chat UI and receive answers with citations to past meetings. | Must |
| US‑9 | **Automation API** – As a power user, I want n8n workflows to query the vector database so I can build custom automations. | Must |
| US‑10 | **Multi‑language support** – As a user, I want the app to handle meetings in multiple languages and translate summaries into my preferred language. | Could |
| US‑11 | **Data privacy control** – As a user, I want to store all data locally with encryption and be able to permanently delete selected meetings. | Must |
| US‑12 | **Resource management** – As a user, I want to choose between GPU‑accelerated mode and lower‑resource CPU mode so I can balance performance and battery life. | Should |
| US‑13 | **Storage housekeeping** – As a user, I want automatic policies (e.g., keep only last 12 months) so my disk doesn’t fill up. | Could |
| US‑14 | **Calendar integration** – As a user, I want the app to label transcripts with meeting titles and participants pulled from my Outlook calendar. | Should |
| US‑15 | **Slack/Google Meet support** – As a user, I want capture to work in Slack Huddles and Google Meet calls too, not just Teams/Zoom. | Could |

## 6. Functional Requirements
### 6.1 Meeting Detection
- Detect active audio sessions for Teams/Zoom using Windows Audio Session API (WASAPI) or optional calendar integration.
- Voice Activity Detection (VAD) to ignore keyboard clicks & silent periods.

### 6.2 Speech‑to‑Text
- Use FasterWhisper‑large‑v3 in GPU mode.
- Multi‑channel diarization where possible (channel mapping from virtual audio cable).

### 6.3 NLP Post‑Processing
- **Primary model:** `Mistral‑Small‑3.1‑Instruct` (24 B params, up to 128 k context) for high‑quality summarization and action‑item extraction on GPUs with ≥24 GB VRAM.
- **Fallback model:** Quantized `Mistral‑7B‑Instruct‑v0.2` (Q4_K_M, 6–8 GB VRAM) automatically selected on lower‑memory devices or in low‑resource mode.
- **Model selection logic:** Detect available VRAM at launch → choose best fitting model; user can override in settings.
- Prompt templates remain user‑configurable and shared between models.
- Future option: leverage vision modality of Small 3.1 for slide recognition.

### 6.4 Knowledge Storage
- Embed each utterance with `sentence‑transformers/all‑minilm‑l6-v2` (GPU).
- Store text + metadata in self‑hosted Supabase/Postgres with pgvector.

### 6.5 Notion Integration
- Deliver formatted markdown via Notion MCP server webhook.
- Create/append pages under **aiNoteTaker ▸ Meeting Notes ▸ YYYY/MM/DD**.

### 6.6 Retrieval Interfaces
- **Chat UI** – Electron front‑end calls local RAG micro‑service (FastAPI) that runs a retrieval‑augmented LLM.
- **Automation API** – REST/GraphQL endpoints for n8n to ask Q&A with optional JSON output.

### 6.7 Settings & Privacy
- Toggle auto‑recording, GPU model presets, storage limits, encryption keys.

### 6.8 Packaging & Updates
- Distributed as signed MSI; auto‑update via Squirrel.Windows; no external telemetry.
- **Environment isolation:** Ship a self‑contained micromamba (or pixi) env pinned to Python 3.11 with a lock‑file; users can still `pip install` inside that env when needed.
- **Conda‑pip interoperability:** Document workflow to add extra wheels via `pip` while keeping conda package metadata in sync.

## 7. Non‑Functional Requirements
- **Performance:** <3 s latency to show first draft summary after call ends.
- **Security:** AES‑256 encryption at rest; no raw mic data persisted.
- **Reliability:** Graceful fallback to CPU if GPU busy.
- **Accessibility:** UI keyboard‑navigable; adjustable font sizes.
- **Compliance:** GDPR‑friendly; all data local.

## 8. Technical Architecture
```
┌──────────┐  audio   ┌────────────┐  text   ┌────────────┐
│ Audio In │─────────▶│ STT Engine │────────▶│ NLP Engine │
└──────────┘          └────────────┘         └────────────┘
      ▲                     │ embeddings           │ summary
      │ WASAPI              ▼                      ▼
┌────────────┐       ┌────────────┐         ┌────────────┐
│ Meeting/VAD│       │ pgvector DB│◄────────│ RAG Service│
└────────────┘       └────────────┘         └────────────┘
      │                                       │  REST
      ▼                                       ▼
┌────────────┐                         ┌──────────────┐
│ Electron UI│◄────────────────────────│ n8n/Webhooks │
└────────────┘                         └──────────────┘
```

## 9. Tech Stack
| Layer | Choice | Rationale |
|-------|--------|-----------|
| Desktop Shell | Electron + React | Native‑like, easy bundling |
| Backend | Python 3.11 (LTS) + FastAPI **(conda/micromamba managed)** | Proven compatibility with PyTorch ≥2.2, FasterWhisper, and sentence‑transformers; conda ecosystem simplifies GPU builds |
| STT | FasterWhisper | Accurate & GPU‑efficient |
| LLM | Ollama‑managed **Mistral‑Small‑3.1‑Instruct** (primary) / Mistral‑7B‑Instruct‑Q4 (fallback) | Small 3.1 offers 128 k context + faster MoE throughput; 7B quant runs on 8 GB VRAM |
| Embeddings | Sentence‑Transformers | Fast on GPU |
| DB | Supabase/Postgres/pgvector | Local vector search |
| IPC | gRPC / REST | Consistent between UI & n8n |
| Packaging | Docker Compose (dev) + MSI (prod) | Isolates runtime deps |

## 10. Milestones
| Phase | Deliverables | Duration |
|-------|--------------|----------|
|0. POC| CLI pipeline recording → STT → summary | 2 weeks |
|1. MVP| Auto meeting detection, Notion export, chat UI | 6 weeks |
|2. Beta| n8n API, settings UI, encryption | 4 weeks |
|3. GA | Performance optimizations, signed installer, docs | 4 weeks |

## 11. Risks & Mitigations
- **High GPU VRAM requirement** → Automatic downgrade to quantized Mistral‑7B or CPU mode if <24 GB free.
- **Teams/Zoom API changes** → Maintain plugin‑free audio sniff fallback using virtual audio cable.
- **Model size impact on latency** → Stream partial summaries during inference; tweak batch size.
- **User privacy concerns** → No outbound network; open‑source code audit for transparency.

## 12. Open Questions
1. Preferred embedding dimension & model? (Current default 384‑d MiniLM.)
2. How to handle multi‑language meetings? (Optional language‑auto‑detect pipeline.)
3. Should we support Slack Huddles & Google Meet in v1?



> **Next Steps**
> 1. Review goals & scope – confirm must‑have vs nice‑to‑have.
> 2. Detail UX wireframes for recording controls & chat pane.
> 3. Finalize model selection & GPU memory budget.
> 4. Answer open questions and iterate PRD to v0.2.
