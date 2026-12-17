# AutoRepro

**Turn a bug report into a verified Selenium reproduction script.**

Describe a bug in plain English and give AutoRepro the page it happens on. An LLM agent reads the report, inspects the page, writes a Selenium script, runs it in a locked-down Docker sandbox and checks the result. If the script doesn't prove the bug, the agent reads what went wrong and tries again. You get the working script, the screenshots it took, and a clear verdict.

[![CI](https://github.com/Inward17/Bug_Reproducer/actions/workflows/ci.yml/badge.svg)](https://github.com/Inward17/Bug_Reproducer/actions/workflows/ci.yml)
[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
![Python 3.11](https://img.shields.io/badge/python-3.11-blue.svg)

![A reproduced run in the AutoRepro dashboard](docs/ui-preview/run-reproduced.png)

## How it works

```mermaid
flowchart LR
    R([Bug report + URL]) --> A[Analyze<br/><sub>LLM</sub>]
    A --> I[Inspect<br/><sub>read the page</sub>]
    I --> G[Generate<br/><sub>LLM writes script</sub>]
    G --> X[Execute<br/><sub>Docker sandbox</sub>]
    X --> E{Evaluate<br/><sub>no LLM</sub>}
    E -- reproduced --> S([Verified script<br/>+ screenshots])
    E -- not yet --> F[Refine<br/><sub>LLM fixes script</sub>]
    F --> X
    E -- out of attempts,<br/>site unreachable --> N([Not reproduced])
    F -- bug looks absent --> N
```

1. **Analyze** turns the report into steps, target elements and a condition that proves the bug.
2. **Inspect** reads the real page so the script uses selectors that exist, not guesses. A page whose HTML has no interactive elements, typically a JavaScript app, is rendered in the sandbox first.
3. **Generate** writes the Selenium script.
4. **Execute** runs it in a fresh, hardened container with headless Chromium, capturing output and screenshots.
5. **Evaluate** decides the outcome without an LLM. A run counts as reproduced only when the script prints a structured `AUTOREPRO_RESULT` verdict saying so **and** exits cleanly. Evidence that was already on the page before any step ran is rejected.
6. **Refine** reads the failure and the attempt history and rewrites the script, up to `MAX_ATTEMPTS` (5) in total.

The full design, including the verdict contract and every failure type, is in [docs/architecture.md](docs/architecture.md).

## Features

- **Verified results, not guesses.** One machine-readable verdict line plus a clean exit decides every run, so a script that crashed halfway can't be reported as a success.
- **Self-correcting.** Failures are classified (wrong selector, timeout, bug not observed, unreachable site…) and fed back to the model with the page text it actually saw.
- **Sandboxed execution.** Each attempt runs in its own container: non-root, all capabilities dropped, memory, CPU and process limits, and an import allow-list checked before anything runs.
- **Evidence.** Step-by-step screenshots, stdout and stderr for every attempt.
- **Dashboard.** Live pipeline progress, per-attempt drill-down, script, logs and screenshot timeline, run history with search and filters, dark and light themes.
- **Any LLM.** Google Gemini, AWS Bedrock, Anthropic, OpenAI or local Ollama, plus a mock provider for trying it out with no API key.
- **REST API** for submitting reports and fetching results from your own tools.

## Quick start

You need **Python 3.11+** and **Docker** (Docker Desktop on Windows and macOS) running.

```bash
git clone https://github.com/Inward17/Bug_Reproducer.git
cd Bug_Reproducer/autorepro

python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -r requirements-dev.txt

docker build -t autorepro-sandbox:latest ./sandbox
```

### Try it with no API key

The mock provider returns canned scripts, so you can see the whole pipeline run against the bundled demo app before choosing an LLM.

```bash
# Terminal 1: a login page with a deliberate bug
python tests/demo_server.py

# Terminal 2: AutoRepro
LLM_PROVIDER=mock python -m uvicorn api.main:app --port 8000
# Windows PowerShell: $env:LLM_PROVIDER="mock"; python -m uvicorn api.main:app --port 8000
```

Open **http://localhost:8000**, click **Use bundled demo**, then **Start reproduction**. The run should reproduce the bug on the first attempt in a few seconds, with four screenshots. The sidebar badge reads "API online · mock LLM" so you know the script wasn't written by a real model.

### Use a real LLM

Create `autorepro/.env` with one provider. Google Gemini has a free tier:

```env
LLM_PROVIDER=google
LLM_MODEL=gemini-2.5-flash-lite
GOOGLE_API_KEY=your-key
```

Then start the server without `LLM_PROVIDER=mock`:

```bash
python -m uvicorn api.main:app --port 8000
```

Every provider, and every other setting, is in [docs/configuration.md](docs/configuration.md).

> **Testing a site on your own machine?** The sandbox runs in a container, so use `http://host.docker.internal:PORT` instead of `localhost`.

## API

```bash
curl -X POST http://localhost:8000/reproduce \
  -H "Content-Type: application/json" \
  -d '{"bug_report": "Login always shows Invalid credentials even with the correct password",
       "target_url": "http://host.docker.internal:8080/login"}'
# {"job_id": "1f2e8c74-...", "status": "processing"}

curl http://localhost:8000/result/1f2e8c74-...
```

| Method | Endpoint | Returns |
|---|---|---|
| `POST` | `/reproduce` | Starts a job. Body: `bug_report` (20+ characters), `target_url` |
| `GET` | `/result/{job_id}` | Status, live stage, analysis, every attempt, final script and screenshot URLs |
| `GET` | `/result/{job_id}/script` | The final script as a `.py` download |
| `GET` | `/result/{job_id}/screenshot/{file}` | One screenshot |
| `GET` | `/jobs` | All jobs, newest first. `?summary=true&limit=50&offset=0` for light rows |
| `GET` | `/health` | `200` when Docker is reachable, `503` with `docker_error` when not |

When `API_KEY` is set, every request needs a matching `X-API-Key` header.

## Documentation

| Document | What's in it |
|---|---|
| [Architecture](docs/architecture.md) | Pipeline, routing rules, the verdict contract, failure types, prompts, storage |
| [Configuration](docs/configuration.md) | LLM providers, every environment variable, troubleshooting |
| [Deployment](docs/deployment.md) | Docker Compose, the one-command EC2 setup, production checklist |
| [Security](SECURITY.md) | Threat model: sandbox, script scanning, SSRF guard, artifact access |
| [Contributing](CONTRIBUTING.md) | Development setup, tests, conventions |
| [Profiling](docs/profiling.md) | Flame graphs of the API on macOS |
| [Accessibility](ACCESSIBILITY.md) | What the dashboard supports and known gaps |
| [Analysis reports](docs/analysis/) | The independent code review that drove the current design |

## Project layout

```
autorepro/
├── agent/          LangGraph pipeline: graph.py wires the nodes in nodes/
├── api/            FastAPI app, routes and request models
├── prompts/        analyze, generate and refine prompt templates
├── sandbox/        Sandbox image, container runner, script scanner, output classifier
├── static/         The dashboard (plain HTML, CSS and JavaScript, no build step)
├── storage/        Job records and artifacts on disk
├── utils/          Config, LLM providers, SSRF guard, logging, mock LLM
└── tests/          pytest suite and the buggy demo app
docs/               Architecture, configuration, deployment, analysis, UI previews
Dockerfile, docker-compose.prod.yml, setup.sh    Production deployment
```

## Development

```bash
cd autorepro
LLM_PROVIDER=mock python -m pytest tests -q     # no Docker or API key needed
ruff check .
```

CI runs the tests, the analysis regression checks, `ruff`, both Docker image builds and `shellcheck` on every push. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Security

AutoRepro runs code written by an LLM and visits URLs chosen by whoever calls it. The defaults suit a developer machine. Before anyone else can reach it, set `API_KEY`, set `ALLOW_PRIVATE_TARGETS=false` and put it behind TLS; the [production checklist](docs/deployment.md#production-checklist) has the rest. Report vulnerabilities as described in [SECURITY.md](SECURITY.md).

## License

[Apache License 2.0](LICENSE)
