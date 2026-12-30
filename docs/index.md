# AgntSpark

AgntSpark is a **bring-your-own-key (BYOK) agent hosting** platform. You
create an agent, supply your own OpenAI, Anthropic or Google API key, and
the platform runs that agent in Docker containers behind a dedicated HTTPS
URL:

```bash
curl -X POST https://support-k3v9qa.run.agntspark.com/invoke \
  -H "Authorization: Bearer agk_…" \
  -H 'content-type: application/json' \
  -d '{"input": "How do I reset my password?"}'
```

AgntSpark bills a platform subscription (Free or Pro). Model usage is
billed by your model provider, not by AgntSpark. There is no prepaid
API-token balance and no per-token platform charge.

!!! note "Private alpha"
    Production registration is invite-only. Plan limits and features may
    change before general availability.

## What the platform does today

- **An HTTPS URL per agent**: `https://<name>-<random>.run.agntspark.com`,
  with a certificate issued for that hostname.
- **Docker containers per replica**, with CPU, memory and process limits.
  Isolation is container-level, not a virtual machine per tenant. See
  [Security and Isolation](platform/security.md).
- **Two official templates**:
  [customer support](guides/templates.md#customer-support) and
  [code reviewer](guides/templates.md#code-reviewer).
- **Bring your own model key**: OpenAI, Anthropic or Google. The key is
  stored encrypted and injected into that agent's containers. See
  [Models and BYOK](platform/models-and-byok.md).
- **Your own images**: anything that serves the
  [runtime contract](reference/runtime-contract.md).
- **Private by default**: a new agent answers only callers that present one
  of its [access keys](guides/access-and-rate-limits.md).
- **Manual replica scaling**, and optional CPU-threshold auto-scaling with
  platform-wide replica bounds. See [Scaling](guides/scaling.md).
- **Logs and live CPU/memory** in the console (polled) and over the API.

The [capability matrix](architecture/capability-matrix.md) lists what is
implemented, partially implemented, and not implemented.

## Where to start

| I want to… | Read |
|---|---|
| Deploy my first agent in the console | [Quick Start](getting-started/quick-start.md) |
| Automate deploys from code or CI | [API Keys, SDK and CLI](getting-started/api-keys-and-sdk.md) |
| Use the web console | [Console](getting-started/console.md) |
| Understand hosting, replicas and lifecycle | [Agent Hosting](platform/agent-hosting.md) |
| Run my own agent code | [Deploy Your Own Image](guides/custom-image.md) |
| Stop strangers from using my agent | [Access Keys and Rate Limits](guides/access-and-rate-limits.md) |
| Check plan limits and billing | [Plans, Quotas and Billing](reference/plans-and-usage.md) |
| Look up an endpoint | [REST API](reference/rest-api.md) |

## Links

- Console: [agntapi.agntspark.com](https://agntapi.agntspark.com)
- API base URL: `https://agntapi.agntspark.com/v1`
- Source: [github.com/AgntSpark1](https://github.com/AgntSpark1)
