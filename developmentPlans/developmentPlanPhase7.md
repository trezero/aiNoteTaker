# Development Plan – Phase 7: Electron Frontend & Packaging

## Objective
Deliver a user‑friendly desktop app with chat interface, settings pane, and auto‑update MSI.

## Tasks
1. **Electron + React scaffold** (`vite` template).  
2. **IPC bridge** connecting UI to FastAPI backend via WebSockets.
3. **Screens**  
   - Dashboard (live transcript view)  
   - Chat (RAG Q&A)  
   - Settings (model toggle, storage limits)
4. **Tray icon & hot‑key registration**.
5. **Squirrel.Windows installer** with code‑signed MSI.
6. **Acceptance Criteria**  
   - Install package; start app → tray icon; chat returns answer.

## Prompt Template
```
Build UI and installer guided by developmentPlanPhase7.md.
```
