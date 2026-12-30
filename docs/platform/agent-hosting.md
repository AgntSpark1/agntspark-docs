# Agent Hosting

AgntSpark hosts each agent as one or more Docker containers on the
platform host and publishes a dedicated HTTPS URL for that agent.

## Create and deploy

`POST /v1/agents` creates the agent record. If the request includes a
`deploy` object, the gateway deploys immediately. The console always
creates and deploys in one step.

Without `deploy`, the agent stays `pending` until
`POST /v1/agents/{id}/deploy`.

If `deploy.image` is omitted, the platform runs the default runtime image
(`agntspark/agent-runtime`). Official template images are
`agntspark/template-customer-support:latest` and
`agntspark/template-code-reviewer:latest`. Those images are built on the
production host; they are not published to a public registry by the
templates repository.

`deploy.build_path` is not supported. The API returns
`501 BUILD_NOT_SUPPORTED`.

New agents default to `access: private`. Creating a private agent returns
its first access key once. See
[Access Keys and Rate Limits](../guides/access-and-rate-limits.md).

## HTTPS endpoint

Each agent receives a slug of the form `<name>-<6 chars>` and a URL:

```text
https://<slug>.run.agntspark.com
```

Caddy terminates TLS and proxies to a running replica. Certificates are
issued only for hostnames that belong to an existing agent.

Callers use the [runtime contract](../reference/runtime-contract.md):
`GET /health`, `POST /invoke`, and `GET /`. Private agents require
`Authorization: Bearer <access_key>` on those requests.

## Replicas and isolation

`deploy.replicas` defaults to 1. Each replica is a separate container
named `agntspark-<agent_id>-<index>`, attached to the agent Docker
network, with the CPU and memory from `deploy.resources`.

Requests to the agent URL are sent to a randomly chosen running replica.
Conversation memory is not shared across replicas. See
[Memory and Context](memory.md) and [Scaling](../guides/scaling.md).

Container isolation is not a virtual machine per tenant. See
[Security and Isolation](security.md).

## CPU and memory

The gateway passes `deploy.resources.cpu` and `deploy.resources.memory_mb`
to the runtime. Each replica receives:

- a memory hard limit (`mem_limit` and `memswap_limit`);
- a CPU quota proportional to the requested vCPU count.

A replica that exceeds its memory limit is subject to the container
runtime's out-of-memory behaviour. Plan quotas also cap per-replica CPU
and memory. See [Plans, Quotas and Billing](../reference/plans-and-usage.md).

These fields are stored and returned by the API, and are **not** applied
when the container starts:

- `runtime`, `framework`
- `command`, `args`
- `health_check_path`
- `gpu`, `gpu_type`
- `disk_gb`, `ephemeral_storage_gb`

`framework` values such as `langchain` are labels only. The default
runtime does not load those frameworks.

## Scaling

Manual scaling is implemented: `POST /v1/agents/{id}/scale` with
`direction` `up` or `down`. Scaling down stops at 1 replica. There is no
API to scale an agent to zero without deleting it.

Auto-scaling is partial. Set `auto_scale: true` on deploy if you want the
scheduler to adjust replicas from average CPU. The runtime uses
platform-wide bounds (minimum 1, maximum 10) and a 75% CPU target. The
agent's stored `min_replicas` and `max_replicas` are not passed to the
runtime. The console cannot turn auto-scaling on or off. Details:
[Scaling](../guides/scaling.md).

## Lifecycle

| Operation | Status |
|---|---|
| Create | Implemented |
| Deploy | Partial — see redeploy note below |
| Manual scale | Implemented; floor is 1 replica |
| Delete | Implemented; stops and removes containers |
| Stop / start / restart | Not implemented as API operations |
| Automatic restart after crash | Not implemented |

The scheduler checks agents in `running`, `scaling` or `starting` every
30 seconds. A replica is treated as healthy when Docker reports status
`running` or `healthy`. After 3 consecutive failed checks the agent
status becomes `crashed`. The platform does not start a replacement
container.

### Redeploy

`POST /v1/agents/{id}/deploy` starts a new set of containers for the
agent. The runtime does not stop the previous containers first. If those
containers still exist, the new start can fail because the container
names are already taken. The console has no redeploy control; it deploys
only when the agent is created.

To replace a running agent today, delete it and create it again, or
ensure the previous containers are gone before calling deploy.

## Status values

The API can report `pending`, `building`, `starting`, `running`,
`scaling`, `stopping`, `stopped`, `failed` or `crashed`. On the current
hosted path, `building` is unused because source builds are not
supported. `failed` usually means the image could not be pulled or the
container could not start; the `error` field holds the runtime message.

## What hosting does not include

- A workflow engine, job scheduler, or multi-agent coordinator.
- Persistent conversation storage.
- A searchable log archive.
- Per-tenant virtual machines.
- Automatic model routing.

Those boundaries are described on the
[capability matrix](../architecture/capability-matrix.md).
