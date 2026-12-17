# Contributing

Issues and pull requests are welcome. For anything larger than a small fix, open an issue first so the approach can be agreed before you write it.

## Development setup

From `autorepro/`:

```bash
python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -r requirements-dev.txt
LLM_PROVIDER=mock python -m pytest tests -q
ruff check .
```

The tests need neither Docker nor an LLM key. To run real reproductions, start Docker, build the sandbox image (`docker build -t autorepro-sandbox:latest ./sandbox`) and follow the [quick start](README.md#quick-start). The bundled demo app (`python tests/demo_server.py`, port 8080) is the quickest end-to-end check.

## Tests

| File | Covers |
|---|---|
| `test_agent_core.py` | The verdict rules, routing, failure classification, refine history and the shared helpers |
| `test_api_security.py` | Path safety, job-ID validation, API-key enforcement, the SSRF guard, the script scanner |
| `test_runner.py` | Container hardening, screenshot collection (including after a timeout), artifact names, mount errors |
| `test_ui_api.py` | The fields the dashboard reads: live stage, per-attempt rows, errors, job summaries |
| `test_demo_server.py` | The demo page shows no sign of the bug until the form is submitted |
| `test_llm_fallback.py`, `test_bedrock_fallback.py` | Provider selection, caching and the Bedrock fallback |

`docs/analysis/verify_bugs.py` re-checks the findings of the [code review](docs/analysis/) against the current code. Every line should print `fixed`; CI fails otherwise.

```bash
python ../docs/analysis/verify_bugs.py     # from autorepro/
```

CI (`.github/workflows/ci.yml`) runs all of the above, `ruff`, both Docker image builds and `shellcheck` on every push and pull request.

## Guidelines

- A run only counts as reproduced when the script prints an `AUTOREPRO_RESULT` verdict and exits cleanly. Don't add free-text matching back. See [architecture](docs/architecture.md#the-verdict-contract).
- Test behaviour, not source text: a test should fail when the feature breaks, not when a line is reworded.
- Scripts written by the LLM, and pages they visit, are untrusted. Changes to `sandbox/` and `utils/net.py` need a test showing the guard still holds.
- Keep prompts and the code that parses model output in step: a prompt change that alters the output format needs a matching test.
