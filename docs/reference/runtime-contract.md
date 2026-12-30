# Runtime Contract v1

The HTTP interface every hosted agent serves on its port (default
`8080`). The platform exposes it at `https://<slug>.run.agntspark.com`.
Official templates and the default runtime image implement it; your own
images should too.

Private agents require `Authorization: Bearer <access_key>` on every
path, including `/health`. The contract server itself does not check
keys; the platform edge does.

## `GET /health`

Ready:

```json
200
{"status": "ok", "contract": "v1", "agent_id": "agt_…"}
```

Running but unable to answer, e.g. no model API key:

```json
503
{
  "status": "unconfigured",
  "contract": "v1",
  "error": {
    "code": "LLM_PROVIDER_NOT_CONFIGURED",
    "message": "LLM provider 'openai' is not configured. Set the corresponding API key environment variable."
  }
}
```

`error` is an object with `code` and `message`, not a string. The exact
`code` depends on the configuration failure (missing key, missing
provider SDK, and similar).

## `POST /invoke`

Request:

```json
{"input": "How do I reset my password?", "session_id": "optional"}
```

| Field | Type | |
|---|---|---|
| `input` | string | Required. Length 1–100,000. The user's message. |
| `session_id` | string | Optional. Must match `[A-Za-z0-9_-]{1,128}`. Omit to start a conversation; send back the one you received to continue it. |

Response:

```json
200
{"output": "Go to Settings → Security …", "session_id": "5f0c…", "agent_id": "agt_…"}
```

If `session_id` is omitted, the runtime generates a 32-character hex id.

The agent may call its tools up to 5 times before answering; `/invoke`
returns only the final answer. There is no token stream.

## `GET /`

Describes the agent:

```json
{
  "agent_id": "agt_…",
  "name": "support",
  "provider": "openai",
  "model": "gpt-4o",
  "template": "customer-support",
  "tools": ["search_knowledge_base", "analyze_sentiment", "create_ticket"],
  "contract": "v1"
}
```

`template` is `null` when the image has no template directory.

## Errors

```json
{"error": {"code": "INVALID_REQUEST", "message": "…"}}
```

| Status | When |
|---|---|
| `400` | The body isn't valid, e.g. `input` is missing. |
| `502` | The model provider returned an error. |
| `503` | The agent isn't configured. |
| `500` | Anything else. |

The contract path makes one model attempt per `/invoke`. A failed turn
drops that user message from the recovered in-memory history. See
[Agent Runtime](../platform/agent-runtime.md).

Requests refused by the platform before reaching the agent (`401`,
`404`, `429`, `503` in plain text) are described in
[Access Keys and Rate Limits](../guides/access-and-rate-limits.md#responses-from-the-platform).

## Sessions

Conversation history is kept in memory, per replica, and is lost when
the agent restarts or is redeployed. Default limits are 50 messages and
200 sessions per replica. See [Memory and Context](../platform/memory.md)
and [Scaling](../guides/scaling.md#conversations-and-replicas).

## Configuration

The runtime reads, highest precedence first:

1. Environment set by the platform: `AGENT_ID`, `AGENT_NAME`,
   `SYSTEM_PROMPT` (when not empty), `LLM_MODEL`, `LLM_PROVIDER`, and the
   provider key `OPENAI_API_KEY`, `ANTHROPIC_API_KEY` or
   `GOOGLE_API_KEY`.
2. A template directory named by `AGNTSPARK_TEMPLATE_DIR`, containing
   `agent.yaml`.
3. Defaults: `gpt-4o` and a generic assistant prompt.

`LLM_MODEL` overrides a template's default model. The API default for
`model` is `gpt-4o`.
