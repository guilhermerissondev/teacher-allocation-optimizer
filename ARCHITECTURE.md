# Architecture Overview

![High-level architecture](docs/assets/hld-light.png)

## System Boundaries

1. **FastAPI & SQLite Orchestration (`backend/`):** Validates uploaded workbooks, enforces OS-level data directory locks (`scripts/bloqueio_dados.py`), stores module state in SQLite, and exposes REST endpoints to the React frontend.
2. **Primary Solver (`engines/primary/`):** Preserved OR-Tools CP-SAT optimization engine handling eligibility criteria (`discipline profile`, `cluster with preference`, `pure cluster`), shift availability, and teaching workload constraints, followed by automated post-solve conflict and load auditing.
3. **Isolated Scenario Solver (`engines/scenarios/`):** Operates exclusively on cloned baseline snapshots so premise adjustments and scenario simulations never affect or mutate the primary solver. Scenarios only become the official module reference after explicit promotion passing guardrails.
4. **Frontend (`frontend/`):** React + TypeScript interface serving Processing, Dashboard, Insights, and Scenarios views exclusively from published results.

For detailed architectural, business-rule, and API specs (in Portuguese), see:
- [`docs/01_ARQUITETURA.md`](docs/01_ARQUITETURA.md)
- [`docs/02_REGRAS_DE_NEGOCIO.md`](docs/02_REGRAS_DE_NEGOCIO.md)
- [`docs/03_SOLVERS_E_OTIMIZACAO.md`](docs/03_SOLVERS_E_OTIMIZACAO.md)
- [`docs/05_API_E_DADOS.md`](docs/05_API_E_DADOS.md)
