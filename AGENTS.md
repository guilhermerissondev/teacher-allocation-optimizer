# AGENTS.md

Instructions for AI coding agents working on `teacher-allocation-optimizer`.

## Project Overview

Local production instructor-allocation optimizer (`v2.0`) combining FastAPI, SQLite, Google OR-Tools CP-SAT, and a React + TypeScript UI.

## Repository Map

- `backend/` — FastAPI application, SQLite storage, orchestration, and `backend/tests/`.
- `engines/primary/` — Preserved primary CP-SAT solver and `engines/primary/tests/`.
- `engines/scenarios/` — Isolated secondary scenario solver and `engines/scenarios/tests/`.
- `frontend/` — Vite + React + TypeScript UI (`frontend/dist` is gitignored and built locally).
- `scripts/` — Installers, e2e checks, contrast audit, release integrity verification, and `scripts/tests/`.
- `docs/` — Functional, architecture, security, and QA documentation (`docs/01_ARQUITETURA.md`, etc.).
- `exemplos/` — Anonymized Module 52 synthetic demonstration workbook.

## Verified Commands

```bash
# Install Python runtime dependencies
pip install -r requirements.txt

# Run all Python unit test suites
python -m unittest discover -s backend/tests -p "test_*.py" -v
python -m unittest discover -s engines/primary/tests -p "test_*.py" -v
python -m unittest discover -s engines/scenarios/tests -p "test_*.py" -v
python -m unittest discover -s scripts/tests -p "test_*.py" -v

# Accessibility & release integrity checks
python scripts/auditar_contraste.py
python scripts/integridade_release.py --verificar

# Frontend build & tests (requires Node.js 20.19+ / 22.12+)
cd frontend && npm ci && npm run build && npm test

# Windows full verification script
.\scripts\testar.ps1
```

## Non-Negotiable Invariants

1. **Solver isolation:** `engines/scenarios/` must NEVER modify or monkey-patch `engines/primary/`.
2. **Official publication boundary:** Only promoted scenario results or explicitly published baseline runs appear on Dashboard/Insights.
3. **Local-only security posture:** Default binding is `127.0.0.1` without TLS/auth; never commit real institutional spreadsheets or personal data into `data/` or `exemplos/`.
4. **Release manifest:** Do not modify tracked files without checking `scripts/integridade_release.py` expectations if shipping a release bundle.
