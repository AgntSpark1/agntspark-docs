# Architecture

How AgntSpark runs today. The hosted platform currently runs on a single
host. This page describes that deployment.

AgntSpark is a BYOK agent hosting SaaS. Six repositories make up the
product:

| Repository | Role |
|---|---|
| [`agntspark-gateway`](https://github.com/AgntSpark1/agntspark-gateway) | Control plane and public API: accounts, quotas, Stripe subscriptions, agent records, ingress routing, rate limits. |
| [`agntspark-core`](https://github.com/AgntSpark1/agntspark-core) | Agent runtime library and Docker `AgentRuntime`. Serves [runtime contract v1](../reference/runtime-contract.md). The gateway pins a specific core commit. |
| [`agntspark-sdk`](https://github.com/AgntSpark1/agntspark-sdk) | Python client and `agntspark` CLI for the gateway API and agent `/invoke`. |
| [`agntspark-console`](https://github.com/AgntSpark1/agntspark-console) | Browser UI. Calls the gateway `/v1` API. |
| [`agntspark-templates`](https://github.com/AgntSpark1/agntspark-templates) | Two official template images built on the runtime. |
| [`agntspark-docs`](https://github.com/AgntSpark1/agntspark-docs) | This documentation site. |

See the [capability matrix](capability-matrix.md) for Implemented /
Partial / Not implemented status across these repositories.

```
                          ┌──────────────────────────────────────────────┐
  console / API           │  Host                                        │
  agntapi.agntspark.com ─────▶ Caddy (TLS) ──▶ Gateway ──▶ Postgres       │
                          │     │    ▲           │    └──▶ Redis          │
  agent URLs              │     │    │ route?    │ Docker API             │
  *.run.agntspark.com ───────▶  │    └───────────┤                        │
                          │     ▼                ▼                        │
                          │  ┌────────┐ ┌────────┐ ┌────────┐             │
                          │  │agent A │ │agent A │ │agent B │  …          │
                          │  │replica │ │replica │ │replica │             │
                          │  └───┬────┘ └───┬────┘ └───┬────┘             │
                          └──────┼──────────┼──────────┼──────────────────┘
                                 ▼          ▼          ▼
                          model providers (OpenAI, Anthropic, Google) and your APIs
```

## Components

**Caddy** terminates HTTPS for the console, the API and every agent URL.
On the current production setup, agent certificates are issued on demand
the first time a hostname is visited, and only for hostnames that belong
to an agent. A wildcard certificate can be enabled when a Cloudflare DNS
token is configured.

**Gateway** (`agntspark-gateway`, FastAPI) is the API and the control
plane. It authenticates users and API keys, enforces roles and plan
quotas, stores agent configuration in Postgres, and starts, scales and
removes agent containers through Docker. A scheduler runs every 30
seconds: it syncs status and replica counts, meters usage, and applies
auto-scaling for agents that opted in.

**Agent containers** run your image or the platform runtime
(`agntspark/agent-runtime`, from `agntspark-core`), which serves the
[runtime contract](../reference/runtime-contract.md). Official templates
are images built on that runtime.

**Postgres** holds accounts, agents, keys, invites and hourly usage.
Production takes a nightly `pg_dump`. **Redis** is used only for login
and registration rate limiting. It is not used for agent conversation
memory, sessions, or a task queue. See [Memory and Context](../platform/memory.md).

## A request to an agent

1. A client calls `https://support-k3v9qa.run.agntspark.com/invoke`.
2. Caddy asks the gateway where to send it. The gateway looks up the agent
   by hostname, then:
    1. applies the per-caller rate limit,
    2. checks the access key if the agent is private,
    3. applies the plan's per-agent rate limit,
    4. picks a random running replica and counts the request.
3. If any check fails, Caddy returns the gateway's answer (`401`, `404`,
   `429` or `503`) to the client.
4. Otherwise Caddy proxies the request to the replica at
   `<container-ip>:<agent.port>`. The request body and the response do not
   pass through the gateway.

The default runtime listens on port `8080`. Ingress uses the agent's
stored `deploy.port` (also default `8080`). Custom images must listen on
that port. See [Deploy Your Own Image](../guides/custom-image.md).

## Isolation

Agents from different accounts share the host kernel. Between them:

- Each replica runs in its own container with CPU, memory and process
  limits, a reduced Linux capability set, and no privilege escalation.
- In production, agent containers join `agntspark-net`. The gateway,
  Postgres and Redis stay on a separate `platform` network. Firewall
  rules drop traffic between agent containers; agents reach each other
  only through their public URLs.
- The cloud metadata service (`169.254.169.254`) is blocked in production.
- Secret environment variables and model keys are encrypted at rest and
  decrypted when a container starts. They are then ordinary environment
  variables inside the container.

Container isolation is not virtual-machine isolation. See
[Security and Isolation](../platform/security.md).

## Current limits of this design

- One host: no redundancy, and capacity is that machine's.
- Images must already exist and be pullable; there is no build service
  (`build_path` returns `501 BUILD_NOT_SUPPORTED`).
- Conversation state lives in each replica's process memory.
- Logs are the containers' recent Docker output, not a searchable store.
- There is no stop or restart API. Deleting an agent stops and removes
  its containers.
- Redeploying a running agent can fail because the runtime creates
  containers named `agntspark-<agent_id>-<index>` without first removing
  the previous ones.
