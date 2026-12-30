# Capability Matrix

Status of platform capabilities as implemented in the six AgntSpark
repositories. **Implemented** means the behaviour is present and used on
the hosted path. **Partial** means some of the surface exists, with
documented gaps. **Not implemented** means the platform does not provide
the capability; you must build it yourself if you need it.

This matrix is the source of truth for product claims in these docs.

## Hosting and lifecycle

| Capability | Status | Notes |
|---|---|---|
| Create an agent | Implemented | `POST /v1/agents`. Optional `deploy` starts containers immediately. |
| Deploy / redeploy | Partial | `POST /v1/agents/{id}/deploy` starts containers. Redeploying a running agent can fail on container name collision. The console deploys only at create time. |
| Delete an agent | Implemented | Stops and removes containers, then deletes the record and access keys. |
| Stop / start / restart API | Not implemented | Core can stop and restart containers. The gateway does not expose those operations. |
| Independent HTTPS endpoint | Implemented | `https://<slug>.<agent_base_domain>`. |
| Multiple replicas | Implemented | `deploy.replicas`, default 1. |
| Load balancing | Partial | Random choice among running replica container IPs. |
| Manual scale | Implemented | `POST /v1/agents/{id}/scale`. Cannot scale below 1 replica. |
| Auto-scale | Partial | Optional, CPU-threshold, single host. Per-agent `min_replicas` / `max_replicas` are stored and not applied. Console has no auto-scale control. |
| CPU and memory limits | Implemented | Applied as Docker `cpu_quota` and `mem_limit` / `memswap_limit`. |
| GPU, disk, custom command, health-check path | Partial | Accepted and stored. Not passed to Docker on deploy. |
| Build from source (`build_path`) | Not implemented | Returns `501 BUILD_NOT_SUPPORTED`. |
| Health monitoring | Partial | Scheduler treats Docker status `running` or `healthy` as healthy. After 3 consecutive failures the agent is marked `crashed`. Containers are not restarted automatically. |
| Logs | Partial | Recent Docker stdout/stderr. Every line is labelled `INFO`. No persistent log store. |
| Metrics | Partial | Live Docker CPU, memory and replica count. Request, error and latency fields are always `0`. |

## Runtime

| Capability | Status | Notes |
|---|---|---|
| Runtime contract v1 (`/`, `/health`, `/invoke`) | Implemented | Default runtime and official templates. |
| Multi-turn LLM calls | Implemented | One `/invoke` may include several model calls when tools are used. |
| JSON tool calling | Implemented | At most 5 tool rounds per `/invoke`. |
| Conversation memory | Partial | In-process `ConversationMemory` per session, per replica. Default 50 messages, 200 sessions. |
| Long-term / cross-session / cross-replica memory | Not implemented | Lost on restart, redeploy, eviction or replica change. |
| Redis-backed agent memory | Not implemented | `MemoryConfig.backend` defaults to `"redis"` in core config. Nothing reads it. Gateway Redis is login rate limiting only. |
| Streaming chat tokens | Not implemented | `/invoke` returns the final `output` only. |
| Workflow engine | Not implemented | Tool calling is not a workflow engine. |
| Multi-agent orchestration (hosted) | Not implemented | Core contains an `AgentOrchestrator` library. The hosted runtime does not run it. |
| File upload / code execution sandbox | Not implemented | Templates do not provide these. |
| Contract-server authentication | Not implemented | The runtime HTTP server has no auth. The platform edge enforces `agk_` keys for private agents. |

## Models and BYOK

| Capability | Status | Notes |
|---|---|---|
| OpenAI, Anthropic, Google Gemini | Implemented | Provider inferred from the model name. |
| BYOK | Implemented | User key stored encrypted and injected as the provider environment variable. |
| `LLM_MODEL` override | Implemented | Platform `model` is written to `LLM_MODEL` and overrides a template's default model. API default is `gpt-4o`. |
| Automatic / intelligent model routing | Not implemented | Changing models means deploying with a different `model` and matching key. |
| Platform-billed model tokens | Not implemented | Providers bill the user's own account. |

## Tools and templates

| Capability | Status | Notes |
|---|---|---|
| Official templates | Implemented | Only `customer-support` and `code-reviewer`. |
| Customer-support knowledge search | Partial | Optional HTTP search, otherwise five built-in sample articles. |
| Customer-support tickets | Partial | Generates a ticket id. Delivers only if `TICKET_WEBHOOK_URL` is set. No ticket database. |
| Code-reviewer GitHub fetch | Implemented | Reads PR metadata and diff. |
| Code-reviewer checks | Partial | Local regular-expression heuristics. Does not execute code. |
| Write review back to GitHub | Not implemented | No comments, approve, or request-changes. |
| Template `env` auto-injection | Not implemented | Manifest `env` is documentation. Values must be passed in `deploy.env`. |

## Security

| Capability | Status | Notes |
|---|---|---|
| Account passwords, JWT, API keys | Implemented | JWT lasts 60 minutes. No refresh token. |
| Roles | Implemented | `viewer`, `developer`, `admin`. Enforced by the gateway. |
| Private agents and `agk_` access keys | Implemented | New agents default to `private`. |
| Ingress rate limits | Implemented | Per-IP and per-agent, in process memory. |
| Login / register rate limits | Partial | Redis fixed window. Fails open if Redis is unavailable. |
| Docker container isolation | Implemented | Shared host kernel. Not VM isolation. |
| Production network isolation | Implemented | Production compose and host firewall units. Local compose is weaker. |
| Encrypted secret storage | Implemented | Fernet at rest. Injected as plaintext environment variables. |
| API key scopes | Partial | Stored and returned. Authorization uses the user's current role. |

## Plans, usage and billing

| Capability | Status | Notes |
|---|---|---|
| Free and Pro quotas | Implemented | See [Plans, Quotas and Billing](../reference/plans-and-usage.md). |
| Stripe subscription checkout and portal | Implemented | Optional until Stripe keys are configured. Checkout and portal require a console session. |
| Subscription status sync | Implemented | Webhook updates `users.plan`. `active`, `trialing` and `past_due` keep Pro. |
| Usage metering | Partial | Replica-hours, reserved vCPU-hours, reserved memory-GB-hours, request counts. Display only. |
| Usage-based invoices | Not implemented | Metered usage is not billed. |
| Prepaid API tokens / token packs | Not implemented | No balance, top-up or token-sale API. |

## SDK, CLI and console

| Capability | Status | Notes |
|---|---|---|
| Python SDK agent lifecycle | Implemented | Create, list, get, update access, deploy, scale, delete, logs, metrics, access keys, invoke. |
| SDK install from PyPI | Not implemented | Install from GitHub. |
| SDK login, account API keys, billing, usage | Not implemented | Use the console or REST API. |
| SDK client-side rate limit | Partial | Applied to async gateway calls only. |
| CLI | Implemented | `init`, `deploy`, `list`, `logs`, `metrics`, `scale`, `delete`, `invoke`, `access`, `keys`. No `login` or billing commands. |
| Console auth, agents, keys, billing UI | Implemented | Logs every 5s and metrics every 10s by polling. |
| Console SSE logs/metrics | Not implemented | Gateway SSE endpoints exist; the console does not call them. |
| Console auto-scale, stop/restart, env editor | Not implemented | |

## Six-repository summary

| Area | Implemented | Partial | Not implemented |
|---|---|---|---|
| Gateway | Accounts, API keys, agent CRUD, HTTPS ingress, access keys, quotas, Stripe subscription, usage display | Redeploy, auto-scale, metrics, logs, stored-but-unused deploy fields, login rate-limit fail-open | Stop/restart API, source builds, usage invoicing, token prepaid billing |
| Core | Contract server, tool loop (max 5), in-process memory, Docker runtime, CPU/memory limits | Retry after LLM failure, unused config fields (`MemoryConfig.backend`, Kubernetes settings, contract auth flags) | Redis memory, hosted orchestrator, contract-server auth |
| SDK | Gateway agent API wrapper, invoke, CLI | Async-only streams, error mapping, unused gateway query params | PyPI, auth/billing/usage APIs, streaming chat |
| Console | Login, create-and-deploy, scale ±1, delete, keys, billing redirects, polled logs/metrics | Pagination, role-aware UI, static Pro marketing line | SSE, auto-scale UI, redeploy, stop/restart, env editor |
| Templates | Two runtime-contract images | Sample KB, keyword sentiment, optional webhooks, regex review | Ticket persistence, PR write-back, extra historical templates |
| Docs | This site | — | — |
