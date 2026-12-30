# Deploy Your Own Image

Any container image can run on AgntSpark if it serves HTTP on the port
the platform will proxy to. To work with the console and the rest of the
platform, serve the [runtime contract](../reference/runtime-contract.md):
`GET /health` and `POST /invoke`.

## Requirements

- **An existing image.** The image must be pullable by the platform
  host, for example from Docker Hub or a public GitHub Container
  Registry package. Building from source (`build_path`) is not
  supported (`501 BUILD_NOT_SUPPORTED`).
- **Listen on `deploy.port`** (default `8080`) on all interfaces
  (`0.0.0.0`). Ingress proxies to `<container-ip>:<deploy.port>`. The
  default runtime listens on `8080`.
- **Stateless between replicas.** Requests go to a random replica.
  Conversation history in the default runtime is per replica. Keep
  shared state outside the container, or run one replica.
- **Don't run as root if you can avoid it.** Containers run with a
  reduced capability set, cannot gain privileges, and are limited to
  512 processes.

Your container can reach the internet. In production it cannot reach
other agent containers, the platform database, Redis, or the cloud
metadata service.

`deploy.resources.gpu`, `gpu_type`, `disk_gb`, `command`, `args` and
`health_check_path` are stored if you send them. They are not applied
when the container starts.

## Option 1: Build on the runtime image

The platform runtime image is `agntspark/agent-runtime`. Official
templates start `FROM` that image. For your own image you can do the
same if the runtime image is available to your builder, or install
`agntspark-core` yourself:

```yaml
# agent.yaml
name: calculator
system_prompt: You add numbers. Use the add tool.
llm: {provider: anthropic, model: claude-sonnet-4-5, temperature: 0.2}
tools:
  - name: add
    description: Add two integers.
    handler: tools:add
    parameters: {a: first number, b: second number}
```

```python
# tools.py
def add(a: int, b: int) -> str:
    return str(int(a) + int(b))
```

```dockerfile
FROM python:3.12-slim
RUN pip install "agntspark-core[llm,server] @ git+https://github.com/AgntSpark1/agntspark-core.git"
COPY . /template
ENV AGNTSPARK_TEMPLATE_DIR=/template
EXPOSE 8080
CMD ["python", "-m", "agntspark_core", "serve", "--port", "8080"]
```

The contract server does not authenticate requests. Local testing can
omit an access key. On the hosted platform, private agents require
`Authorization: Bearer agk_…`.

Test locally before pushing:

```bash
docker build -t ghcr.io/you/calculator:1 .
docker run --rm -p 8080:8080 -e ANTHROPIC_API_KEY=… ghcr.io/you/calculator:1
curl -s localhost:8080/invoke -H 'content-type: application/json' -d '{"input": "2 + 3?"}'
```

When you deploy, pass `model` explicitly. The platform injects
`LLM_MODEL` and will override the template default.

## Option 2: Any framework

Serve the contract yourself. A minimal FastAPI example:

```python
from fastapi import FastAPI
from fastapi.responses import JSONResponse

app = FastAPI()

@app.get("/health")
def health():
    return {"status": "ok", "contract": "v1"}

@app.post("/invoke")
def invoke(body: dict):
    answer = run_my_agent(body["input"], body.get("session_id"))
    return {"output": answer, "session_id": body.get("session_id") or "new", "agent_id": "custom"}
```

Error bodies from the default runtime are
`{"error": {"code": "...", "message": "..."}}`. Match that shape if you
want clients written against the official contract.

## Deploy it

```bash
curl -X POST https://agntapi.agntspark.com/v1/agents \
  -H "Authorization: Bearer $AGNTSPARK_API_KEY" -H 'content-type: application/json' \
  -d '{
    "name": "calculator",
    "model": "claude-sonnet-4-5",
    "api_key": "'"$ANTHROPIC_API_KEY"'",
    "deploy": {
      "image": "ghcr.io/you/calculator:1",
      "port": 8080,
      "resources": {"cpu": 0.5, "memory_mb": 512}
    }
  }'
```

Stay within your plan's per-replica CPU and memory caps. Free allows
1 vCPU and 1024 MB per replica.

## Environment your container receives

| Variable | Value |
|---|---|
| `AGENT_ID` | The agent's id, `agt_…` |
| `AGENT_NAME` | The agent's name |
| `SYSTEM_PROMPT` | The prompt you set, or empty |
| `LLM_MODEL` | The agent's `model` |
| `LLM_PROVIDER` | `openai`, `anthropic` or `google`, from the model name |
| `OPENAI_API_KEY` / `ANTHROPIC_API_KEY` / `GOOGLE_API_KEY` | The `api_key` you passed, under the provider's name |
| Your `deploy.env` entries | As given; `secret: true` values are stored encrypted and shown masked |

The runtime does not copy unrelated host environment variables into the
container. Provider keys must be supplied as `api_key` or as secret
`deploy.env` entries.

## Ship a new version

Push a new tag and call deploy with it:

```bash
curl -X POST https://agntapi.agntspark.com/v1/agents/agt_…/deploy \
  -H "Authorization: Bearer $AGNTSPARK_API_KEY" -H 'content-type: application/json' \
  -d '{"image": "ghcr.io/you/calculator:2", "port": 8080}'
```

The runtime starts containers named `agntspark-<agent_id>-<index>` and
does not remove the previous set first. Redeploying while the old
containers still exist can fail on a name collision. See
[Agent Hosting](../platform/agent-hosting.md#redeploy). Your model key is
kept unless the new `env` replaces it.

The console cannot redeploy an existing agent.

## Troubleshooting

| Symptom | Check |
|---|---|
| URL returns plain-text `401` | The agent is private: send `Authorization: Bearer agk_…`. |
| Status `failed` | The agent's `error` field: usually the image couldn't be pulled, or a redeploy hit a container name collision. |
| URL returns `503 This agent is not running.` | No replica is up. Look at the logs. |
| URL returns `502` | Your process isn't listening on `deploy.port`, or crashed. |
| `/health` returns `503 unconfigured` | The model key is missing or for the wrong provider. |
