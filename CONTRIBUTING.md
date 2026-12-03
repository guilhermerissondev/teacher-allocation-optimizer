# Contributing

Thank you for your interest in `teacher-allocation-optimizer`.

## Development Workflow

1. Fork the repository and create a topic branch from `main`.
2. Read [AGENTS.md](AGENTS.md) and [docs/01_ARQUITETURA.md](docs/01_ARQUITETURA.md) to keep primary and scenario solvers strictly isolated.
3. Run the verification suite before opening a pull request:
   - `python -m unittest discover -s backend/tests -p "test_*.py" -v`
   - `python -m unittest discover -s engines/primary/tests -p "test_*.py" -v`
   - `python -m unittest discover -s engines/scenarios/tests -p "test_*.py" -v`
   - `python scripts/auditar_contraste.py`
4. Never commit real institutional data, spreadsheets with PII, or build artifacts (`frontend/dist/`).
