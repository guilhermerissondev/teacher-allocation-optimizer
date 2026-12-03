# CLAUDE.md

Read [AGENTS.md](AGENTS.md) before making any changes.

Quick verification:

```bash
python -m unittest discover -s backend/tests -p "test_*.py" -v
python -m unittest discover -s engines/primary/tests -p "test_*.py" -v
python -m unittest discover -s engines/scenarios/tests -p "test_*.py" -v
python scripts/auditar_contraste.py
```
