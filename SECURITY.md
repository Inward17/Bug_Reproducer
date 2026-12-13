# Security Policy

> **This project is archived and no longer maintained. No security fixes will be released.** Don't deploy it where untrusted people can reach it.

## Known risk areas

AutoRepro runs LLM-written Selenium scripts in Docker. If you run a fork, keep these in mind:

- **Sandbox escape.** Scripts are checked against an import allow-list and run as a non-root user with all capabilities dropped, `no-new-privileges` and a process limit. That reduces risk but is not a security boundary you should rely on for hostile input.
- **SSRF.** Target URLs are resolved and checked before every request and redirect, and link-local and cloud metadata addresses are always refused. `ALLOW_PRIVATE_TARGETS` defaults to true for local development; set it to false on any reachable deployment.
- **Open API.** With `API_KEY` empty the API accepts anyone. Set `API_KEY` and a concrete `CORS_ORIGINS` list before exposing it.

## Reporting

If you find a vulnerability that matters to forks, contact the maintainer privately through their GitHub profile ([Inward17](https://github.com/Inward17)) rather than posting details publicly.
