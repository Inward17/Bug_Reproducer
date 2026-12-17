# Architecture

AutoRepro is a [LangGraph](https://langchain-ai.github.io/langgraph/) state machine behind a FastAPI app. A job is one run of the graph; each node reads and returns the shared `AgentState` (`autorepro/agent/state.py`).

```mermaid
flowchart TD
    analyze --> inspect --> generate --> execute --> evaluate
    evaluate -->|success| done([end: reproduced])
    evaluate -->|retryable failure,<br/>attempts left| refine
    evaluate -->|out of attempts, sandbox broken,<br/>or site unreachable twice| fail([end: not reproduced])
    refine -->|new script| execute
    refine -->|bug judged absent| absent([end: not reproduced])
```

## The nodes

| Node | File | LLM? | What it does |
|---|---|---|---|
| Analyze | `nodes/analyze.py` | yes | Turns the report into JSON: inferred steps, target elements, expected behaviour, the condition that proves the bug, alternative interpretations and risks |
| Inspect | `nodes/inspect.py` | no | Fetches the target through the SSRF guard and extracts up to 3,000 characters of interactive elements (links, buttons, inputs, forms, labels, headings) with their real attributes. If the HTML has none, the page is probably rendered by JavaScript, so it's loaded in the sandbox for 3 seconds and read again. An unreachable page doesn't stop the run |
| Generate | `nodes/generate.py` | yes | Writes the Selenium script from the analysis and the page elements. A reply that isn't valid Python is retried once |
| Execute | `nodes/execute.py` | no | Scans the script, runs it in a fresh sandbox container and records stdout, stderr, exit code and screenshots |
| Evaluate | `nodes/evaluate.py` | no | Decides the outcome from the verdict line and exit code, and classifies failures |
| Refine | `nodes/refine.py` | yes | Rewrites the script from the failure, the page elements and the attempt history |

A run makes 2 LLM calls when the first script works and at most 6 when all 5 attempts are used (analyze, generate, 4 refines), plus one extra call whenever a reply has to be re-asked for valid Python.

## The verdict contract

The script decides nothing by printing prose. It must print exactly one line:

```
AUTOREPRO_RESULT {"reproduced": true, "variant": "error text after submit", "evidence": "Invalid credentials"}
```

A run is **reproduced** only when that line says `"reproduced": true` **and** the script exits with code 0. Everything else the script prints is logged and ignored. This replaced free-text matching, which reported a script that crashed after logging "checking whether the bug is reproduced" as a success.

Two more rules guard against false positives:

- Right after the first page load, the script prints `PAGE_TEXT: <visible text>`. This is the page before any action, and it tells a network error page apart from a selector problem.
- If the report's steps involve an action (click, type, submit…) and the verdict's evidence already appears in that first `PAGE_TEXT`, the verdict is rejected as `EvidenceBeforeAction`. Text that was on the page before anything happened can't prove the action caused the bug.

## Failure types

| Type | Set by | Meaning | What happens next |
|---|---|---|---|
| `BugNotObserved` | evaluate | Script ran and reported `reproduced: false` | Refine picks a different check, guided by the page text |
| `WrongVerification` | evaluate | Clean exit but no verdict line | Refine adds the verdict line |
| `EvidenceBeforeAction` | evaluate | The evidence was on the page before any step | Refine checks for something the action causes |
| `Timeout` | runner | An element wait timed out, or the container hit `SANDBOX_TIMEOUT_SECONDS` | Refine tries other selectors |
| `ElementNotFound` | runner | A selector matched nothing | Refine uses selectors from the page elements |
| `AssertionError`, `Unknown` | runner | Other script errors | Refine reads the traceback |
| `NetworkError` | runner | Chrome showed a network error, or the connection failed | One refine; a second network error in a row ends the run |
| `SyntaxError` | execute | The script isn't valid Python | Refine; nothing was run |
| `SecurityViolation` | execute | The scanner rejected the script | Refine, using only allowed imports |
| `ContainerError`, `InternalError` | execute | The sandbox itself is broken (missing image, bad mount) | Run ends: a rewrite would fail the same way |
| `FalsePositive` | refine | After two genuinely different attempts, the model concluded the bug isn't present | Run ends |

The routing lives in `agent/graph.py` (`route_after_evaluate`, `route_after_refine`) and is covered by `tests/test_agent_core.py`.

## Refine's context

Refine gets the bug report, the failed script, the failure, the page elements and the attempt history. To keep the prompt inside small models' context windows, the last two attempts are included in full (with long output trimmed from the middle) and older ones as one-paragraph summaries. Ollama is asked for a 16k-token context (`OLLAMA_NUM_CTX`), since its own default silently drops the start of longer prompts.

## Prompts

| Template | Input | Key rules |
|---|---|---|
| `prompts/analyze.txt` | Bug report | The success condition proves the bug exists, not that the feature works. Includes worked examples |
| `prompts/generate.txt` | Analysis + page elements | Use real selectors, print `PAGE_TEXT` after the first load, print the verdict once on every path, screenshot every step |
| `prompts/refine.txt` | Failure + history | A diagnosis guide per failure type, never change the target URL, when it may conclude the bug is absent |

Page content is untrusted, so the prompts wrap it in delimiters and tell the model to ignore instructions found inside it.

## The sandbox

`sandbox/runner.py` starts one container per attempt from `autorepro-sandbox:latest` (Python 3.11, Debian Chromium and its matching chromedriver, Selenium 4.18). The script is mounted read-only and screenshots are written to a per-attempt folder, then moved into the job's artifacts with an `a<attempt>_` prefix so a script can't overwrite another attempt's files. Limits and hardening are listed in [SECURITY.md](../SECURITY.md).

## Storage

Jobs are JSON files in `DATA_DIR/jobs/<job_id>.json`, written atomically. Scripts, screenshots and the inspected DOM go in `DATA_DIR/artifacts/<job_id>/`. Jobs run as FastAPI background tasks in the API process, so a job that is running when the server stops is not resumed.

## The API process

`api/main.py` builds the app, checks the Docker daemon at startup, serves the dashboard from `static/` and exposes `/health`. `api/routes.py` holds the job endpoints; handlers are plain functions so FastAPI runs their blocking work in its thread pool instead of on the event loop.
