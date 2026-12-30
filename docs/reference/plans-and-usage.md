# Plans, Quotas and Billing

Every account is on a plan. The plan sets hard limits. AgntSpark meters
usage for display. Model usage is billed by your model provider under
BYOK, not by AgntSpark.

AgntSpark does **not** sell prepaid API tokens, maintain a token
balance, or charge per model token. Historical token-pack language is
not part of the current platform.

!!! note "Alpha"
    These are the limits during the invite-only alpha. They, and the
    plans themselves, may change before general availability.

## Limits

Values below are from the gateway plan table.

| | Free | Pro |
|---|---|---|
| **Price** | $0 | $29 per month (see note) |
| Agents | 3 | 20 |
| Running replicas, all agents | 3 | 20 |
| vCPU across running replicas | 3 | 16 |
| Memory across running replicas | 1.5 GB (1536 MB) | 8 GB (8192 MB) |
| vCPU per replica | 1 | 2 |
| Memory per replica | 1 GB (1024 MB) | 4 GB (4096 MB) |
| Requests per minute per agent URL | 300 | 3,000 |

The gateway plan table does not store a currency amount. `$29` is the
documented alpha Pro price; the amount charged is the Stripe Price
configured as `STRIPE_PRICE_PRO`. If Stripe is not configured, paid
checkout is unavailable and billing endpoints return `503`.

CPU limits cap how much CPU a replica may use. Memory limits are hard.

Your current plan, limits and usage are on the console dashboard and at
[`GET /v1/account/usage`](rest-api.md#get-accountusage).

## Two bills

| Charge | Who bills it | What it covers |
|---|---|---|
| AgntSpark Free / Pro | AgntSpark, via Stripe when configured | Platform hosting quotas |
| Model provider usage | OpenAI, Anthropic or Google | Tokens consumed with **your** API key |

The gateway does not call model providers and does not debit a platform
token balance.

## How quotas are enforced

Resource quotas are checked **before** anything happens. Creating,
deploying or scaling an agent past a limit returns `403 QUOTA_EXCEEDED`,
with `details` naming the `resource`, your `limit`, what's `current` and
what was `requested`, and nothing changes. Auto-scaling stops at your
limits.

Quota checks are not locked. Concurrent requests can slightly exceed a
plan.

Running agents keep running if you change to a plan with lower limits;
you just can't add more until you're back under them.

Admin accounts are exempt from plan quotas.

The per-agent request limit is enforced per minute at the agent's URL;
see [Access Keys and Rate Limits](../guides/access-and-rate-limits.md#rate-limits).

## What's metered

Usage is recorded per agent, per hour:

| Measure | How it's counted |
|---|---|
| Replica-hours | Running replicas × time running |
| vCPU-hours | Running replicas × vCPU requested per replica × time |
| Memory GB-hours | Running replicas × memory requested per replica × time |
| Requests | Requests the platform passed to the agent |

Resources are metered on what you **reserve**, the `cpu` and
`memory_mb` in your deploy config, not what your process happens to use.

Requests refused by the platform aren't counted: no valid access key
(`401`), rate limited (`429`), or no running replica (`503`). Everything
else that the edge forwards is counted, including automated traffic on
public agent URLs. A private agent only counts requests that carry one
of its keys.

Metered usage is **not** used to create invoices. There is no
usage-based platform bill on top of the subscription.

## Changing plans

Upgrade under **Settings → Plan & Billing**. Payment is handled by
Stripe Checkout (`POST /v1/billing/checkout`). Manage the card,
invoices, plan changes and cancellation in the Stripe customer portal
(`POST /v1/billing/portal`). Checkout and the portal require a console
session; an API key is not enough.

Stripe webhooks update the account plan:

- `active`, `trialing` and `past_due` keep **Pro**.
- Any other status, including cancellation after Stripe ends the
  subscription, returns the account to **Free**.
- `past_due` keeps Pro while Stripe retries payment. The gateway has no
  separate grace-period timer.

If you cancel, Stripe controls whether access continues until the end of
the paid period. When the subscription is no longer in a paid status,
the account returns to Free limits. Running agents are not stopped
automatically.

`GET /v1/billing` reports whether billing is enabled, the current plan,
the Stripe subscription status, and whether a billing customer exists.
