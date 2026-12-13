# Contributing

> **This project is archived and no longer maintained.** The repository is read-only, so issues and pull requests can't be opened. You're welcome to fork it and continue the work there.

## Working on a fork

Setup, configuration and the full test instructions are in the [README](README.md). The short version, from `autorepro/`:

```bash
python -m venv venv
venv/Scripts/activate        # Windows; use `source venv/bin/activate` elsewhere
pip install -r requirements.txt -r requirements-dev.txt
LLM_PROVIDER=mock python -m pytest tests -q
ruff check .
```

The tests run without Docker or an LLM key. To run real reproductions you need Docker and the sandbox image (`autorepro/sandbox/Dockerfile`).

## Guidelines that kept the code healthy

- A run only counts as reproduced when the script prints an `AUTOREPRO_RESULT` verdict and exits cleanly. Don't add free-text matching back.
- Test behaviour, not source text: a test should fail when the feature breaks, not when a line is reworded.
- Scripts written by the LLM are untrusted. Changes to `sandbox/` and `utils/net.py` need a test showing the guard still holds.
