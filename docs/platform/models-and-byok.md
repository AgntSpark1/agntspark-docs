# Models and BYOK

AgntSpark uses **bring your own key**. You supply an API key from OpenAI,
Anthropic or Google. The platform stores that key, injects it into the
agent's containers, and does not call the model provider on your behalf
from the gateway.

Model charges appear on your provider account. AgntSpark subscription
fees are separate. See [Plans, Quotas and Billing](../reference/plans-and-usage.md).

## Supported providers

The runtime supports three providers:

| Provider | Key environment variable | Model-name rule |
|---|---|---|
| OpenAI | `OPENAI_API_KEY` | Any name that does not match the rules below |
| Anthropic | `ANTHROPIC_API_KEY` | Name starts with `claude` |
| Google | `GOOGLE_API_KEY` | Name starts with `gemini` or `models/gemini` |

Matching is case-insensitive on the model name. Unrecognised names are
treated as OpenAI. Whether a specific model id works depends on your
provider account and the SDK installed in the image.

There is **no automatic or intelligent model routing**. The platform does
not choose a model from the prompt, cost, latency or availability. To
change models, create or redeploy the agent with a different `model` and
the matching provider key.

## How a key is stored and injected

On create, pass `api_key` together with `model`:

```json
{
  "name": "support",
  "model": "gpt-4o",
  "api_key": "sk-…",
  "deploy": {"image": "agntspark/template-customer-support:latest"}
}
```

The gateway:

1. Infers the provider from `model`.
2. Writes the key into the agent's environment as `OPENAI_API_KEY`,
   `ANTHROPIC_API_KEY` or `GOOGLE_API_KEY`.
3. Encrypts that value at rest with Fernet.
4. Decrypts it when a container starts and injects it as a normal
   environment variable.

The key is never returned by the API. Secret environment values are
masked as `***`. A later deploy keeps the provider key unless the new
`env` list replaces it.

The console create form sends `api_key` the same way and does not show
the key again after submit.

## `LLM_MODEL` overrides the template default

`POST /v1/agents` defaults `model` to `gpt-4o`. The gateway writes that
value into the container as `LLM_MODEL` (and `LLM_PROVIDER`). The runtime
prefers those environment variables over the template manifest.

Consequences:

- The customer-support template's default model is `gpt-4o`, which matches
  the API default.
- The code-reviewer template's manifest default is `claude-sonnet-4-5`.
  If you create that agent **without** sending `model`, the platform still
  sets `LLM_MODEL=gpt-4o`, and the agent runs `gpt-4o` with an OpenAI key.
- The console create form fills in the template's suggested model
  (`gpt-4o` or `claude-sonnet-4-5`), so a console deploy of code-reviewer
  sends `claude-sonnet-4-5` unless you change it.

Always pass `model` explicitly in API and SDK calls when you want a
template's suggested model.

## Switching models

There is no in-place "switch model" operation that keeps the same
containers. `PATCH /v1/agents/{id}` can change only `access` and
`rate_limit_rpm`. To use another model you must deploy again with the new
`model` and a key for that provider — and see the
[redeploy limitation](agent-hosting.md#redeploy).

The console cannot change model or rotate the BYOK key after create.

## What BYOK is not

- AgntSpark does not sell model tokens or maintain a prepaid token
  balance.
- The gateway does not proxy model requests and does not meter tokens.
- Provider selection from the model name is a naming rule, not a router
  that picks among models for a request.
