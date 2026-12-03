<p align="center"><img src="docs/assets/banner.png" alt="teacher-allocation-optimizer — Auditable instructor scheduling engine with OR-Tools CP-SAT &amp; React dashboard." width="100%"></p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.12%2B-123F8F?style=flat-square&labelColor=1B2632" alt="Python 3.12+"/>
  <img src="https://img.shields.io/badge/Backend-FastAPI-009688?style=flat-square&labelColor=1B2632" alt="FastAPI"/>
  <img src="https://img.shields.io/badge/Solver-OR--Tools%20CP--SAT-2563EB?style=flat-square&labelColor=1B2632" alt="OR-Tools CP-SAT"/>
  <img src="https://img.shields.io/badge/Frontend-React%20%2B%20TypeScript-3B82F6?style=flat-square&labelColor=1B2632" alt="React + TypeScript"/>
  <img src="https://img.shields.io/badge/License-MIT-475569?style=flat-square&labelColor=1B2632" alt="MIT License"/>
</p>

<p align="center">Leia em <a href="README.pt-BR.md">Português</a></p>

Production local scheduling engine that validates module spreadsheets, runs an auditable **OR-Tools CP-SAT** optimization solver via **FastAPI**, and isolates "what-if" scenario simulations from the primary solver. Cuts academic instructor allocation from weeks in spreadsheets to minutes (~200 instructors across 350+ classes per module).

Live synthetic demo: [guilhermerissondev.github.io/demo/teacher-allocation](https://guilhermerissondev.github.io/demo/teacher-allocation/#/dashboard) · Sample workbook: [`exemplos/BASE_DEMONSTRACAO_ANONIMIZADA_M52.xlsx`](exemplos/BASE_DEMONSTRACAO_ANONIMIZADA_M52.xlsx)

<p align="center"><img src="docs/assets/hld-light.png" alt="High-level architecture" width="100%"></p>

## Run locally

```bash
# 1. Install Python dependencies (Python 3.12 or 3.13)
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt

# 2. Build the React/TypeScript frontend (requires Node.js 20.19+ / 22.12+)
cd frontend && npm ci && npm run build && cd ..

# 3. Launch the local production server (opens http://127.0.0.1:8000)
python executar.py
# Windows quickstart: OPTIMAL.bat (or .\iniciar.ps1)
```

Verify all backend, solver, and contrast QA checks:

```bash
python -m unittest discover -s backend/tests -p "test_*.py" -v
python -m unittest discover -s engines/primary/tests -p "test_*.py" -v
python -m unittest discover -s engines/scenarios/tests -p "test_*.py" -v
python -m unittest discover -s scripts/tests -p "test_*.py" -v
python scripts/auditar_contraste.py
python scripts/integridade_release.py --verificar
```

Or paste this into your AI coding agent:

```text
Read AGENTS.md and set up teacher-allocation-optimizer locally on my machine. Verify the backend and engine unittest suites pass, build frontend/dist if needed, and verify release integrity.
```

## Key capabilities & workflow

| Stage | What happens | Output |
|---|---|---|
| **1. Upload & Validation** | FastAPI validates workbook schema, blocking errors, and eligibility criterion (`discipline profile`, `cluster with preference`, or `pure cluster`) | Validated module snapshot in SQLite |
| **2. Primary CP-SAT Solve** | `engines/primary/` matches instructors, shifts, and workload limits using Google OR-Tools CP-SAT | Auditable baseline run |
| **3. Conflict & Load Audit** | Verifies zero overlapping shift conflicts, checks workload bounds, and flags offers needing manual review | Published **Dashboard** & **Insights** |
| **4. Isolated Scenarios** | `engines/scenarios/` clones a snapshot to test premise changes and guardrails without mutating the primary solver | Official module reference upon promotion |

## Architecture

| Concern | How | Decision |
|---|---|---|
| Solver isolation | Separate `engines/primary/` and `engines/scenarios/` packages | Scenario experiments can never regress or mutate the primary production solver |
| Persistence & locking | Local SQLite + OS-level file lock (`scripts/bloqueio_dados.py`) | Prevents concurrent writes to operational data while staying zero-ops |
| Eligibility flexibility | User-selectable criterion at import time (v2.0) | Keeps discipline-profile default parity with v1.0 while enabling cluster modes |
| Supply-chain integrity | `MANIFESTO_RELEASE.json`, SHA checks, and CycloneDX SBOMs | Guarantees local release packages match verified QA artifacts |
| UI accessibility | Automated contrast audit (`scripts/auditar_contraste.py`) | Fails verification if any light/dark surface pair drops below `4.5:1` |

### Repository

```text
teacher-allocation-optimizer/
├── backend/              FastAPI app, SQLite persistence & orchestration
├── engines/
│   ├── primary/          Preserved primary OR-Tools CP-SAT solver
│   └── scenarios/        Isolated secondary scenario simulation solver
├── frontend/             React + TypeScript dashboard & scenario UI
├── docs/                 Executive, architecture, business rules, QA & assets
├── scripts/              Installers, e2e API checks, contrast audit & release integrity
├── exemplos/             Anonymized Module 52 synthetic demonstration workbook
├── executar.py           Local production launcher (127.0.0.1:8000)
├── OPTIMAL.bat           Windows zero-setup launcher
└── MANIFESTO_RELEASE.json  Verified release integrity manifest & SBOM metadata
```

## Links

[Architecture](ARCHITECTURE.md) · [Executive docs (PT-BR)](docs/00_VISAO_EXECUTIVA.md) · [Changelog](CHANGELOG.md) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md) · [MIT License](LICENSE) · [Português](README.pt-BR.md)
