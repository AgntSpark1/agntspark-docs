# Console

The web console is a React application that calls the gateway `/v1` API.
It does not implement hosting, quotas or billing itself.

Open [agntapi.agntspark.com](https://agntapi.agntspark.com).

## Sign in

- Registration mode comes from `GET /v1/auth/registration`: `open`,
  `invite` or `closed`. Production defaults to `invite`.
- Login and register return a JWT stored in the browser as
  `agntspark_token`.
- The token lasts 60 minutes. There is no refresh token. After expiry,
  the next API `401` returns you to the login page.
- Sign-out deletes the local token. The gateway has no logout endpoint.

## What the console can do

| Task | Behaviour |
|---|---|
| Create an agent | Create and deploy in one request. Sources: Customer Support, Code Reviewer, blank default runtime, or a custom image. |
| Access | Defaults to private. The first `agk_` key is shown once, with a `curl` example for `{url}/invoke`. |
| List and inspect | Agent list, detail panel, URL, status. |
| Scale | Manual **+1 / −1** replica. |
| Delete | Deletes the agent and its containers. |
| Logs | `GET /v1/agents/{id}/logs?limit=200`, refreshed every **5 seconds**. |
| Metrics | `GET /v1/agents/{id}/metrics`, refreshed every **10 seconds**. Shows replicas, CPU %, memory MB and memory versus limit. |
| Access keys | Create, list and revoke keys for one agent. Change public/private and per-caller RPM. |
| Account API keys | Settings → API Keys. Plaintext shown once. |
| Usage and plan | Dashboard and billing read `GET /v1/account/usage` every 30 seconds. |
| Upgrade | Settings or `/upgrade` starts Stripe Checkout when billing is configured. Manage or cancel in the Stripe customer portal. |

Logs and metrics in the console are **polling**, not server-sent events.
The gateway exposes `/logs/stream` and `/metrics/stream`; the console
does not use them.

The console create form sends the selected template's suggested model
(`gpt-4o` or `claude-sonnet-4-5`) and your model API key.

## What the console cannot do

- Redeploy an existing agent.
- Stop, start or restart an agent.
- Turn auto-scaling on or off.
- Edit environment variables or rotate the BYOK key after create.
- Show request counts, latency percentiles, token usage or cost
  estimates. Gateway metrics leave those fields at `0`.
- Stream chat tokens.
- Manage billing with an API key; checkout and the portal require a
  signed-in session.

Viewers can still see write buttons. The gateway enforces roles.

## Billing in the console

The dashboard shows the current plan limits returned by the API. It does
not hard-code Free/Pro numbers. The `/upgrade` page shows a static Pro
summary (`$29/month` and the current Pro quotas). The amount charged is
whatever Stripe Price is configured on the server.

There is no token-balance or prepaid-credit purchase flow in the signed-in
console. Model usage is BYOK and billed by your provider.

If Stripe is not configured, billing endpoints return `503` and the
upgrade page reports that paid plans are not open.
