# Agent Runtime

The default hosted runtime is `agntspark-core`, packaged as
`agntspark/agent-runtime`. It serves
[runtime contract v1](../reference/runtime-contract.md) on port 8080
unless `PORT` is set. Official templates add `agent.yaml` and tool
modules on top of that image.

Custom images may implement the same contract with any framework.

## Execution of one `/invoke`

1. The runtime validates `input` (1–100,000 characters) and optional
   `session_id` (`[A-Za-z0-9_-]{1,128}`).
2. If `session_id` is omitted, the runtime generates a 32-character hex
   id.
3. The replica looks up or creates an in-process agent for that session.
4. The agent sends the conversation to the configured model.
5. If the model reply is a JSON tool call, the runtime executes the tool
   and calls the model again, up to **5 tool rounds**.
6. The HTTP response contains only the final `output`, plus `session_id`
   and `agent_id`. Intermediate tool calls are not streamed.

This loop is JSON tool calling inside one request. It is not a workflow
engine, a job queue, or a multi-agent planner. See
[Tools and Automation](tools-and-automation.md).

## Sessions

Each replica keeps an LRU map of sessions. Defaults:

| Setting | Default | Override |
|---|---|---|
| Messages retained per session | 50 | `AGNTSPARK_MAX_HISTORY` |
| Sessions retained per replica | 200 | `AGNTSPARK_MAX_SESSIONS` |

When the session cap is exceeded, the least recently used session is
dropped. Concurrent requests for the same session on the same replica
are serialised.

Sessions are not shared across replicas, processes or hosts. See
[Memory and Context](memory.md).

## Models

The runtime builds an OpenAI, Anthropic or Google client from
`LLM_PROVIDER`, `LLM_MODEL` and the matching API key environment
variable. The hosted platform injects those values at deploy time. See
[Models and BYOK](models-and-byok.md).

On the contract server path, template `temperature` and `max_tokens` are
passed through to the model call. Defaults are `0.7` and `4096` when the
template does not set them.

## Errors and retries

Contract `/invoke` behaviour:

| Condition | Result |
|---|---|
| Invalid body | `400` with `{"error": {"code", "message"}}` |
| Missing model key or provider SDK | `503` |
| Model provider failure | `502` |
| Other agent errors | `500` |

The contract server calls the agent with **one attempt** per `/invoke`.
If that turn fails, the runtime rebuilds the session agent from the
conversation so far **minus the failed user message**, then returns the
error. The caller decides whether to retry.

`Agent.run` in the library is decorated to retry `LLMResponseError` up to
3 times. On the first model failure the agent state becomes `ERROR`, so a
retry re-enters a non-running agent and raises `AgentNotRunningError`
instead of repeating the original model error. The hosted contract path
avoids that loop by forcing a single attempt.

The platform edge does not retry `/invoke` for you. The Python SDK's
`invoke` also does not use the client's gateway retry loop.

## Health

`GET /health` returns `200` when the runtime can construct a model
client. If the key or SDK is missing, it returns `503` with
`status: unconfigured`, `contract: v1`, and
`error: {code, message}`.

The default runtime image also defines a Docker `HEALTHCHECK` against
`/health`. The gateway scheduler, however, treats a replica as healthy
when Docker reports container status `running` or `healthy`. It does not
call the agent's `/health` URL as part of that loop.

## Configuration the runtime reads

Highest precedence first:

1. Platform environment: `AGENT_ID`, `AGENT_NAME`, `SYSTEM_PROMPT` (when
   non-empty), `LLM_MODEL`, `LLM_PROVIDER`, and `OPENAI_API_KEY`,
   `ANTHROPIC_API_KEY` or `GOOGLE_API_KEY`.
2. Template directory from `AGNTSPARK_TEMPLATE_DIR`, containing
   `agent.yaml`.
3. Defaults: model `gpt-4o` and the prompt `You are a helpful AI assistant.`

If `LLM_MODEL` is set and `LLM_PROVIDER` is not, the provider is inferred
from the model name rather than taken from the template.

## What the runtime is not

- It does not authenticate callers. Private-agent access keys are
  enforced by the platform edge before the request reaches the container.
- It does not persist memory to Redis or disk.
- It does not expose a Prometheus HTTP endpoint on the agent. Core can
  export metrics text; the contract server does not mount `/metrics`.
- Core's `AgentOrchestrator` is a library for sequential, parallel or
  conversational pipelines. The hosted contract server does not run it.
