# Quick Start

Deploy the customer support template and call it over HTTPS.

You need:

- an **invite code** (production registration is invite-only during the
  alpha), and
- an **API key for a model provider**: OpenAI, Anthropic or Google.

AgntSpark does not sell model tokens. The key you paste is your own
provider key (BYOK).

## 1. Create your account

Open [agntapi.agntspark.com](https://agntapi.agntspark.com), choose
**Create account**, and enter your name, email, a password (8–72
characters) and your invite code. An invite link (`…?invite=inv_…`) fills
the code in for you.

## 2. Create an agent from a template

1. Go to **Agents** and click **New Agent**.
2. Pick **Customer Support**.
3. Give it a name, e.g. `support`.
4. Keep the suggested model (`gpt-4o`) or choose another, and paste that
   provider's API key into **Model API key**.
5. Leave **Access** on **Private**.
6. Click **Create & deploy**.

The console shows the agent's **access key** (`agk_…`) and a ready-to-run
`curl` command. **Copy the key now**: it isn't shown again. You can
create another one later.

!!! tip "Your model key"
    The model key is stored encrypted and given only to this agent's
    containers. It is never shown again, in the console or the API.
    Model usage is billed by your provider.

The agent starts within a few seconds; its status turns **running**, and
its panel shows its URL, for example `https://support-k3v9qa.run.agntspark.com`.

Without extra environment variables, this template searches five built-in
sample articles. Tickets are not stored in a helpdesk unless you set
`TICKET_WEBHOOK_URL` in `deploy.env`. See
[Official Templates](../guides/templates.md).

## 3. Call it

```bash
export AGENT_KEY=agk_…

curl -X POST https://support-k3v9qa.run.agntspark.com/invoke \
  -H "Authorization: Bearer $AGENT_KEY" \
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

To continue the conversation, send the `session_id` back. History lives
in that replica's memory only:

```bash
curl -X POST https://support-k3v9qa.run.agntspark.com/invoke \
  -H "Authorization: Bearer $AGENT_KEY" \
  -H 'content-type: application/json' \
  -d '{"input": "My email is sam@example.com", "session_id": "5f0c…"}'
```

Check that the agent is ready:

```bash
curl -H "Authorization: Bearer $AGENT_KEY" https://support-k3v9qa.run.agntspark.com/health
```

A `503` with `"status": "unconfigured"` means the agent has no working
model key. A plain-text `401` means the access key is missing or wrong.
See [Runtime Contract v1](../reference/runtime-contract.md).

## 4. Keys and access

In the agent's panel, under **Access**, you can create more keys (one per
app, so you can revoke them separately), revoke keys, limit requests per
caller, or make the agent public. See
[Access Keys and Rate Limits](../guides/access-and-rate-limits.md).

## Next steps

- [Use the console](console.md)
- [Automate this with an API key, the SDK or the CLI](api-keys-and-sdk.md)
- [Run your own agent code](../guides/custom-image.md)
- [Add replicas](../guides/scaling.md)
- [Read the capability matrix](../architecture/capability-matrix.md)
