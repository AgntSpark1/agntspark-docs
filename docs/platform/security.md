# Security and Isolation

This page describes the security boundaries the platform actually
enforces, and the limits of those boundaries.

## Isolation model

Each agent replica runs in its own Docker container on a shared host.
**Docker container isolation is not virtual-machine isolation.** Tenants
share the host kernel.

On every agent container the runtime:

- drops all Linux capabilities, then adds back `CHOWN`, `DAC_OVERRIDE`,
  `FOWNER`, `FSETID`, `KILL`, `SETGID`, `SETUID` and `NET_BIND_SERVICE`;
- sets `no-new-privileges`;
- sets `pids_limit` to 512;
- applies the agent's CPU quota and memory limit.

The runtime does **not** enable a read-only root filesystem, a custom
seccomp profile, or a separate user namespace.

## Network isolation

Production layout:

- Gateway, Postgres, Redis and Caddy share the `platform` network.
- Agent containers join only `agntspark-net`.
- The gateway is not attached to the agent network in production.
- Host firewall rules drop traffic between agent containers, except
  traffic to and from Caddy.
- Traffic to the cloud metadata address `169.254.169.254` is dropped.
- Docker publishes agent ports on `127.0.0.1` by default; public access
  goes through Caddy.

Agents can reach the public internet. They can call other agents only
through those agents' public URLs, subject to access keys and rate
limits.

Local `docker-compose.yml` does not install the production isolation
units. Do not treat a laptop compose stack as the production boundary.

## Credentials

| Secret | Storage | Notes |
|---|---|---|
| Account password | bcrypt, default 12 rounds | Length 8–72 at registration |
| Console session | JWT HS256, default 60 minutes | No refresh token |
| Account API key | SHA-256 hash; prefix `agnt_` | Plaintext returned once at creation |
| Agent access key | SHA-256 hash; prefix `agk_` | Plaintext returned once at creation |
| BYOK and `secret: true` env | Fernet ciphertext in Postgres | Decrypted into container environment variables at start |

Decrypted keys are visible to anyone who can `docker inspect` the
container. Treat host Docker access as full compromise of tenant
secrets.

The gateway mounts `/var/run/docker.sock`. Possession of that socket is
control of the host.

Production refuses to start if the JWT secret or Fernet key is still the
built-in development value.

## Authentication and roles

`Authorization: Bearer` on the gateway accepts either a JWT or an
`agnt_` API key.

| Role | Gateway behaviour |
|---|---|
| `viewer` | Read agents, logs, metrics, usage. Cannot create or change agents. Can list and revoke that account's API keys. |
| `developer` | Default for new users. Can create, deploy, scale and delete agents, and manage access keys. |
| `admin` | Developer rights plus `/v1/admin/*` (invites, user roles and plans). Exempt from plan quotas and per-agent RPM caps. |

API key `scopes` are stored and returned. Authorization uses the user's
**current role**, not those scopes. `last_used_at` is never written.

Creating an API key requires a console session JWT. An API key cannot
mint further API keys.

The console stores the JWT in `localStorage`. There is no HttpOnly
cookie. Logout deletes the local token only; the gateway has no logout
endpoint, and an issued JWT remains valid until it expires. The console
does not hide write controls for `viewer`; the gateway rejects those
writes.

## Agent access keys and rate limits

New agents default to `private`. Private URLs require
`Authorization: Bearer agk_…`. Details:
[Access Keys and Rate Limits](../guides/access-and-rate-limits.md).

Ingress limits:

- Per caller IP: default 120 requests per minute, or the agent's
  `rate_limit_rpm`.
- Per agent: plan `max_agent_rpm` (Free 300, Pro 3,000).

These counters live in gateway process memory and reset on restart.
Login and registration limits use Redis (default 10 attempts per IP per
300 seconds) and **fail open** if Redis is unavailable.

The default runtime HTTP server does not check access keys. Protection
for hosted private agents is at the edge. A custom image that is reachable
by some other path would not inherit that check.

## Multi-tenant boundaries

- Agent records, keys and usage are scoped to the owning account. A
  request for another account's agent id returns `404`.
- Quota checks run before create, deploy and scale. They are not locked,
  so concurrent requests can slightly exceed a plan.
- Downgrading a plan does not stop agents that are already running. New
  operations that would exceed the lower plan are refused.

## Operational notes

- `/internal/ingress/tls-ask` does not require the internal token. In
  production that port is not published.
- `/internal/ingress/route` requires the internal token and returns
  container addresses. It is not a public API.
- Production registration defaults to invite-only.
- Agent hostnames issued with on-demand certificates appear in public
  certificate-transparency logs. Do not treat an unguessable URL as
  access control. Use private access keys.
