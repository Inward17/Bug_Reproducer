# Security Policy

## Known risk areas

AutoRepro runs LLM-written Selenium scripts in Docker. Keep these in mind when deploying it:

- **Sandbox escape.** Scripts are checked against an import allow-list and run as a non-root user with all capabilities dropped, `no-new-privileges` and a process limit. That reduces risk but is not a security boundary you should rely on for hostile input.
- **SSRF.** Target URLs are resolved and checked before every request and redirect, and link-local and cloud metadata addresses are always refused. `ALLOW_PRIVATE_TARGETS` defaults to true for local development; set it to false on any reachable deployment.
- **Open API.** With `API_KEY` empty the API accepts anyone. Set `API_KEY` and a concrete `CORS_ORIGINS` list before exposing it.

## Reporting

Please don't report vulnerabilities in public issues. Contact the maintainer privately through their GitHub profile ([Inward17](https://github.com/Inward17)) rather than posting details publicly.
