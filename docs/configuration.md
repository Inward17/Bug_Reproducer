# Configuration

AutoRepro reads `autorepro/.env` at startup (that exact file, never one further up the tree). Environment variables set in the shell override it.

## LLM providers

Pick one with `LLM_PROVIDER`. Model IDs below are examples; use any model your account can call.

### Google Gemini (free tier)

```env
LLM_PROVIDER=google
LLM_MODEL=gemini-2.5-flash-lite
GOOGLE_API_KEY=your-key
```

Get a key at [aistudio.google.com](https://aistudio.google.com) under **Get API key**. No card needed.

### AWS Bedrock

```env
LLM_PROVIDER=bedrock
LLM_MODEL=anthropic.claude-3-5-haiku-20241022-v1:0
AWS_ACCESS_KEY_ID=AKIA...
AWS_SECRET_ACCESS_KEY=...
AWS_DEFAULT_REGION=us-east-1
```

Enable access to the model in the Bedrock console for your region first. Anthropic models on Bedrock also need a one-time use-case submission and a model agreement; the console walks you through both, and the account needs a payment method for AWS Marketplace. If you prefer to script it:

```python
# Run once, from autorepro/ with .env filled in. Replace the details with your own.
from dotenv import load_dotenv; load_dotenv()
import json, os, boto3

client = boto3.client("bedrock", region_name=os.getenv("AWS_DEFAULT_REGION", "us-east-1"))
client.put_use_case_for_model_access(formData=json.dumps({
    "companyName": "Your Company", "companyWebsite": "https://your-site.com",
    "intendedUsers": "0", "industryOption": "Technology", "otherIndustryOption": "",
    "useCases": "Automated bug reproduction testing tool",
}))

model_id = os.environ["LLM_MODEL"]
offer = client.list_foundation_model_agreement_offers(modelId=model_id)["offers"][0]
client.create_foundation_model_agreement(modelId=model_id, offerToken=offer["offerToken"])
```

### Anthropic

```env
LLM_PROVIDER=anthropic
LLM_MODEL=claude-haiku-5-5
ANTHROPIC_API_KEY=sk-ant-...
```

### OpenAI

```env
LLM_PROVIDER=openai
LLM_MODEL=gpt-4o
OPENAI_API_KEY=sk-...
```

### Ollama (local, no key)

```env
LLM_PROVIDER=ollama
LLM_MODEL=qwen2.5-coder:3b
```

Install [Ollama](https://ollama.com), run `ollama pull qwen2.5-coder:3b`, and keep it running. Small local models handle simple pages but often forget imports or the verdict line on real sites; a cloud model is far more reliable.

### Automatic fallback and mock

- `LLM_PROVIDER=auto` tries Bedrock, then Anthropic, then Google, then Ollama, and uses the first that answers. Set `BEDROCK_MODEL`, `ANTHROPIC_MODEL`, `GOOGLE_MODEL` and `OLLAMA_MODEL` to give each its own model.
- `LLM_PROVIDER=mock` returns canned scripts that reproduce the bundled demo bug. Use it for tests and to try the pipeline; the dashboard labels it "mock LLM".

## Environment variables

### LLM

| Variable | Default | Description |
|---|---|---|
| `LLM_PROVIDER` | `ollama` | `google`, `bedrock`, `anthropic`, `openai`, `ollama`, `auto` or `mock` |
| `LLM_MODEL` | `qwen2.5-coder:3b` | Model for the chosen provider |
| `BEDROCK_MODEL`, `ANTHROPIC_MODEL`, `GOOGLE_MODEL`, `OLLAMA_MODEL` | `LLM_MODEL` | Per-provider model, used by `auto` |
| `OLLAMA_NUM_CTX` | `16384` | Context window requested from Ollama |
| `GOOGLE_API_KEY`, `ANTHROPIC_API_KEY`, `OPENAI_API_KEY` | | Provider keys |
| `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_DEFAULT_REGION` | region `us-east-1` | Bedrock credentials |

### Pipeline and sandbox

| Variable | Default | Description |
|---|---|---|
| `MAX_ATTEMPTS` | `5` | Script executions per job, including the first |
| `SANDBOX_IMAGE` | `autorepro-sandbox:latest` | Image built from `autorepro/sandbox/` |
| `SANDBOX_TIMEOUT_SECONDS` | `60` | Time limit for one script run |
| `SANDBOX_MEMORY_MB` | `512` | Memory limit per container |
| `SANDBOX_PIDS_LIMIT` | `256` | Process limit per container |
| `SANDBOX_READ_ONLY` | `false` | Read-only root filesystem with tmpfs scratch space. Works with the bundled image; recheck if you change the Chromium build |
| `MAX_CONCURRENT_SANDBOXES` | `4` | Containers allowed to run at once; further jobs wait |
| `DEMO_MODE` | `false` | Skip Docker and the browser and simulate execution. Marked as simulated in the API and UI; never real evidence |

### Server and storage

| Variable | Default | Description |
|---|---|---|
| `DATA_DIR` | `./data` | Job records and artifacts |
| `HOST_DATA_DIR` | | Host path of `DATA_DIR`. Required when the API itself runs in a container (see [deployment](deployment.md)) |
| `LOG_LEVEL` | `INFO` | structlog level |

### Access control

| Variable | Default | Description |
|---|---|---|
| `API_KEY` | | When set, every request needs a matching `X-API-Key` header |
| `CORS_ORIGINS` | | Comma-separated origins allowed to call the API from a browser. Leave empty for the bundled dashboard, which is same-origin |
| `ALLOW_PRIVATE_TARGETS` | `true` | Allow targets on private and loopback addresses. Set `false` on anything reachable by others. Link-local and cloud metadata addresses are always refused |

With `API_KEY` set, give the dashboard the key once from the browser console:

```js
localStorage.setItem('autorepro_api_key', '<the key>'); location.reload();
```

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `/health` returns 503 with `docker_error` | Docker isn't running, or the socket isn't readable | Start Docker Desktop; on Linux, check you're in the `docker` group |
| "Sandbox image … is missing" | The sandbox image wasn't built | `docker build -t autorepro-sandbox:latest ./sandbox` from `autorepro/` |
| Every attempt fails with `NetworkError` on a local site | The sandbox can't reach `localhost` on your machine | Use `http://host.docker.internal:PORT` |
| `400 TARGET_NOT_ALLOWED` | The target resolves to a metadata address, or a private one with `ALLOW_PRIVATE_TARGETS=false` | Use a reachable target, or allow private targets for local testing |
| `401` from every endpoint | `API_KEY` is set | Send the `X-API-Key` header, or give the dashboard the key as above |
| `WrongVerification` or `NameError` on every attempt | A small local model isn't following the script rules | Switch to a cloud provider |
| Ollama output ignores the instructions | The prompt was truncated | Keep `OLLAMA_NUM_CTX` at 16384 or more |
| `ResourceNotFoundException` or `INVALID_PAYMENT_INSTRUMENT` on Bedrock | Model access, use-case form or payment method missing | Complete the Bedrock setup above |
| `authentication_error: invalid x-api-key` from the provider | Wrong provider key | Check `.env` for quotes or spaces around the key |
| No screenshots, only under Docker Compose | `HOST_DATA_DIR` is wrong | Set it to the absolute host path of `./data` |
| No screenshots on one attempt | The script crashed before its first screenshot | Read that attempt's stderr in the **Attempts** tab |
