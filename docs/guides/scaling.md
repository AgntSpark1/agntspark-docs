# Scaling

Each agent runs as one or more **replicas**: containers with the CPU and
memory set in `deploy.resources`. Requests to the agent's URL go to a
random running replica.

## Set replicas and resources at deploy time

```json
{
  "deploy": {
    "image": "agntspark/template-customer-support:latest",
    "replicas": 2,
    "resources": {"cpu": 0.5, "memory_mb": 512}
  }
}
```

`cpu` is in vCPUs (0.1 or more) and `memory_mb` in megabytes (128 or
more). Each replica gets that CPU quota and a hard memory limit. Plan
caps also apply: Free allows 1 vCPU and 1024 MB per replica; Pro allows
2 vCPU and 4096 MB. See
[Plans, Quotas and Billing](../reference/plans-and-usage.md).

## Manual scale

Manual scaling is implemented.

```bash
curl -X POST https://agntapi.agntspark.com/v1/agents/agt_…/scale \
  -H "Authorization: Bearer $AGNTSPARK_API_KEY" -H 'content-type: application/json' \
  -d '{"direction": "up", "count": 1}'
```

New replicas copy the existing container's image, environment and
limits. In the CLI: `agntspark scale agt_… up --count 1`. The console
exposes only **+1 / −1**.

Scaling down stops at **1 replica**. There is no scale-to-zero. Delete
the agent to remove its containers.

A scale-up that would exceed the plan returns `403 QUOTA_EXCEEDED` and
does not change replica count.

## Auto-scaling

Auto-scaling is **partial**.

To opt in, set `auto_scale: true` in the deploy config. The console
cannot set this flag. The scheduler then evaluates the agent every 30
seconds, but only while the agent is `running` and the account still has
quota headroom.

The runtime uses **platform-wide** settings, not the agent's stored
`min_replicas` and `max_replicas`:

| Setting | Value used today |
|---|---|
| Minimum replicas | 1 |
| Maximum replicas | 10 |
| Scale-up threshold | Average CPU above 75% |
| Scale-down threshold | Average CPU below 22.5% |
| Cooldown | 60 seconds |
| Step | One replica per evaluation |

This is single-host CPU-threshold scaling. There is no request-rate
scaling and no multi-host scheduler.

`min_replicas` and `max_replicas` are accepted, stored and returned by
the API. The gateway does not pass them to the runtime.

Auto-scaling never takes an account past its plan limits.

## Conversations and replicas

The platform runtime keeps `session_id` history in memory, in the
replica that served the request. With more than one replica, a follow-up
request can land on a replica that hasn't seen the conversation. If your
agent relies on `session_id`, run one replica, or store history outside
the container. See [Memory and Context](../platform/memory.md).

## Quotas

Scaling counts against your plan: running replicas, total vCPU and
memory, and the most one replica may request. See
[Plans, Quotas and Billing](../reference/plans-and-usage.md).
