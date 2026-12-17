# Security Policy

## Reporting a vulnerability

Please don't report vulnerabilities in public issues. Contact the maintainer privately through their GitHub profile ([Inward17](https://github.com/Inward17)) with a description and, if you can, steps to reproduce.

## Threat model

AutoRepro runs Python written by an LLM, and the LLM's input includes text from web pages the caller chooses. Treat every generated script as untrusted code and every target page as hostile. With the default settings AutoRepro is a tool for a developer's own machine; the [production checklist](docs/deployment.md#production-checklist) covers what to change before anyone else can reach it.

### The sandbox is the boundary

Each attempt runs in a fresh container that is removed afterwards:

- Non-root user (UID 1000), all Linux capabilities dropped, `no-new-privileges`
- 512 MB memory, 1 CPU, 256 processes (`SANDBOX_MEMORY_MB`, `SANDBOX_PIDS_LIMIT`)
- The script mounted read-only; only a per-attempt screenshot folder is writable
- Optional read-only root filesystem with tmpfs (`SANDBOX_READ_ONLY=true`)
- At most `MAX_CONCURRENT_SANDBOXES` running at once

Sandboxes have outbound network access, because they have to reach the target site.

### Script scanning is a lint, not a boundary

Before execution, the script's syntax tree is checked against an allow-list:

- **Imports:** `selenium.*`, `json`, `time`, `re`, `datetime`, `math`, `random`, `string` and a short list of other pure-stdlib modules
- **Blocked builtins:** `eval`, `exec`, `compile`, `__import__`, `getattr`, `setattr`, `globals`, `locals`, `vars`, `input`, `breakpoint` and similar
- **Blocked dunder access:** `__class__`, `__subclasses__`, `__globals__` and the rest of the usual routes back to the interpreter
- **Files:** `open()` only on a literal path under `/screenshots/`

This catches mistakes and casual abuse. A determined attacker controlling the model's output should be assumed to get past it, which is why the container is the boundary.

### Server-side requests (SSRF)

The inspect step fetches the target from the API process. Before every request and every redirect hop, the host is resolved and checked:

- Link-local and cloud metadata addresses (`169.254.0.0/16`, `fd00:ec2::254`, IPv4-mapped forms) are always refused, so `http://169.254.169.254/...` is rejected with `400 TARGET_NOT_ALLOWED` instead of being fetched.
- With `ALLOW_PRIVATE_TARGETS=false`, private and loopback ranges are refused too. The default is `true` so local development and the demo app work.

### The API

- With `API_KEY` empty, the API accepts anyone. Set it before exposing the service; requests then need a matching `X-API-Key` header (the dashboard also sends it as a same-origin cookie so screenshots load).
- `CORS_ORIGINS` is empty by default, so no other site can call the API from a browser.
- Job IDs must be a single safe path segment. Read endpoints never create folders, and the screenshot route serves only plain `*.png` names inside the job's own folder, so `dom.html` and attempt scripts can't be downloaded through it.

### The Docker socket

In the Compose deployment the API container mounts the host's Docker socket so it can start sandboxes. That socket is root-equivalent on the host: run AutoRepro on a host dedicated to it. Replacing the mount with a socket proxy limited to container create, start, wait and remove is the recommended next step.
