# AgntSpark

AgntSpark hosts AI agents. Deploy an official template or your own container
image, and each agent gets its own HTTPS endpoint:

```bash
curl -X POST https://support-k3v9qa.run.agntspark.com/invoke \
  -H "Authorization: Bearer agk_…" \
  -H 'content-type: application/json' \
  -d '{"input": "How do I reset my password?"}'
```

!!! note "Private alpha"
    AgntSpark is in an invite-only alpha. You need an invite code to create an
    account. Plan limits and features may change before general availability.

## What you get

- **An HTTPS URL per agent**: `https://<name>-<random>.run.agntspark.com`,
  with a certificate issued automatically.
- **Templates that work out of the box**: a
  [customer support agent](guides/templates.md#customer-support) and a
  [code reviewer](guides/templates.md#code-reviewer), running on the
  platform's agent runtime.
- **Bring your own model key**: OpenAI, Anthropic or Google. Your key is
  stored encrypted and passed only to your agent.
- **Your own images**: anything that serves the
  [runtime contract](reference/runtime-contract.md) on its port.
- **Private by default**: an agent only answers callers with one of its
  [access keys](guides/access-and-rate-limits.md), and you choose how fast
  one caller may call it.
- **Replicas and auto-scaling** within your plan's
  [quotas](reference/plans-and-usage.md).
- **Logs and live CPU/memory** in the console and over the API.

## Where to start

| I want to… | Read |
|---|---|
| Deploy my first agent in the console | [Quick Start](getting-started/quick-start.md) |
| Automate deploys from code or CI | [API Keys, SDK and CLI](getting-started/api-keys-and-sdk.md) |
| Run my own agent code | [Deploy Your Own Image](guides/custom-image.md) |
| Stop strangers from using my agent | [Access Keys and Rate Limits](guides/access-and-rate-limits.md) |
| Look up an endpoint | [REST API](reference/rest-api.md) |

## Links

- Console: [agntapi.agntspark.com](https://agntapi.agntspark.com)
- API base URL: `https://agntapi.agntspark.com/v1`
- Source: [github.com/AgntSpark1](https://github.com/AgntSpark1)
