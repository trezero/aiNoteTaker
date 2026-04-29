# Development Plan – Phase 3: Speech‑to‑Text Pipeline

## Objective
Transcribe captured audio segments using FasterWhisper‑large‑v3 on GPU.

## Tasks
1. **CUDA check & model loader**  
   - Fallback to CPU with warning if GPU unavailable.
2. **Batch transcription service (FastAPI)**  
   - `/transcribe?file=path` returns JSON (`text`, `words`, `segments`).
3. **Speaker diarization (optional)**  
   - Use energy‑based channel separation when stereo input.
4. **Streaming transcription**  
   - Listen for new WAVs and push interim JSON to message queue (`sqlite+apscheduler` simple prototype).
5. **Tests**  
   - Fixture WAV with two sentences → assert transcript contains both with WER <15 %.
6. **Acceptance Criteria**  
   - 1‑minute mono WAV transcribed <10 s on A6000.

## Prompt Template
```
Implement STT per developmentPlanPhase3.md. Use Phase 2 outputs as inputs.
```
