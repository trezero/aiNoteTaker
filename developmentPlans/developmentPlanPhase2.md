# Development Plan – Phase 2: Audio Capture & Meeting Detection

## Objective
Detect when a meeting starts (Teams, Zoom, mic activity) and capture audio to WAV chunks for downstream STT.

## Tasks
1. **Windows Audio Session API (WASAPI) wrapper**  
   - Enumerate active audio sessions; flag those with `Teams.exe`, `zoom.exe`, or default mic device.
2. **Voice Activity Detection (VAD)**  
   - Integrate `webrtcvad` in real‑time to ignore silence / typing.
3. **Recording pipeline**  
   - Stream raw PCM into rotating `.wav` files (60‑second segments).
   - Metadata: UTC start time, speaker hint if channel info available.
4. **Hot‑key listener**  
   - Global `Ctrl+Shift+F12` to toggle manual record/pause.
5. **Unit tests** for VAD cutoff, session matching.
6. **Acceptance Criteria**  
   - Start a Teams call → recorder auto‑creates WAV segments.
   - CPU usage <5 % idle.

## Prompt Template
```
Follow developmentPlanPhase2.md to implement WASAPI capture, VAD, and recording with tests. Assume Phase 1 repo exists.
```
