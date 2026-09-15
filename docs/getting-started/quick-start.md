# Quick Start

Deploy the customer support template and call it over HTTPS. It takes about
five minutes.

You need:

- an **invite code** (AgntSpark is invite-only during the alpha), and
- an **API key for a model provider**: OpenAI, Anthropic or Google.

## 1. Create your account

Open [agntapi.agntspark.com](https://agntapi.agntspark.com), choose
**Create account**, and enter your name, email, a password and your invite
code. An invite link (`…?invite=inv_…`) fills the code in for you.

## 2. Create an agent from a template

1. Go to **Agents** and click **New Agent**.
2. Pick **Customer Support**.
3. Give it a name, e.g. `support`.
4. Keep the suggested model (`gpt-4o`) or choose another, and paste that
   provider's API key into **Model API key**.
5. Click **Create**.

The agent starts within a few seconds. Its status turns **running** and the
agent's panel shows its URL, for example
`https://support-k3v9qa.run.agntspark.com`.

!!! tip "Your model key"
    The key is stored encrypted and only given to this agent's containers. It
    is never shown again, in the console or the API.

## 3. Call it

```bash
curl -X POST https://support-k3v9qa.run.agntspark.com/invoke \
  -H 'content-type: application/json' \
  -d '{"input": "I was charged twice this month."}'
```

```json
{
  "output": "I'm sorry about the double charge, that's frustrating. …",
  "session_id": "5f0c…",
  "agent_id": "agt_…"
}
```

To continue the conversation, send the `session_id` back:

```bash
curl -X POST https://support-k3v9qa.run.agntspark.com/invoke \
  -H 'content-type: application/json' \
  -d '{"input": "My email is sam@example.com", "session_id": "5f0c…"}'
```

Check that the agent is ready at any time:

```bash
curl https://support-k3v9qa.run.agntspark.com/health
```

A `503` with `"status": "unconfigured"` means the agent has no working model
key. See [Runtime Contract v1](../reference/runtime-contract.md).

## 4. Keep it to yourself

Right now anyone with the URL can call your agent, using your model key. To
restrict it, open the agent's panel, switch **Access** to **Private**, and
create an access key. Callers then send:

```bash
curl -X POST https://support-k3v9qa.run.agntspark.com/invoke \
  -H "Authorization: Bearer agk_…" \
  -H 'content-type: application/json' \
  -d '{"input": "Hello"}'
```

See [Access Keys and Rate Limits](../guides/access-and-rate-limits.md).

## Next steps

- [Automate this with an API key, the SDK or the CLI](api-keys-and-sdk.md)
- [Run your own agent code](../guides/custom-image.md)
- [Add replicas](../guides/scaling.md)
