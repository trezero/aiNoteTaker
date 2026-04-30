# Development Plan – Phase 1: Environment & Repository Bootstrap

## Objective
Create a reproducible development environment and project skeleton that all subsequent phases will build upon.

## Tasks
1. **Environment manager – micromamba**  
   - Add `environment.yml` pinned to Python 3.11 and core libs (`fastapi`, `pydantic`, `numpy`, `pytest`).
   - Document activation in `README.md`.
2. **Dev containers / VS Code Remote**  
   - Provide `.devcontainer` folder referencing the micromamba environment for seamless onboarding.
3. **Pre‑commit hooks**  
   - Configure `ruff` + `black` + `isort` to enforce style.
4. **Continuous Integration**  
   - Add GitHub Actions workflow that sets up micromamba, installs deps, and runs `pytest -q`.
5. **Basic folder layout**  
   ```
   src/
     ainotetaker/
       __init__.py
   tests/
   ```
7. **Acceptance Criteria**  
   - `micromamba activate ainotetaker-dev` succeeds on Windows 10/11.
   - `pytest` runs zero tests successfully in CI workflow.

## Prompt Template for Coding AI
```
You are implementing Phase 1 of aiNoteTaker (see developmentPlanPhase1.md). Follow the tasks and emit code + docs necessary to complete this phase. Do not move on to later phases.
```
