# API Keys, SDK and CLI

Everything the console does is available over the REST API at
`https://agntapi.agntspark.com/v1`.

## Create an API key

In the console, open **Settings → API Keys**, enter a label and click
**Generate key**. The
key (`agnt_…`) is shown once; store it somewhere safe, such as your CI's
secret store.

Send it as a bearer token:

```bash
export AGNTSPARK_API_KEY=agnt_…

curl https://agntapi.agntspark.com/v1/agents \
  -H "Authorization: Bearer $AGNTSPARK_API_KEY"
```

An API key acts as your account: it can create, deploy, scale and delete
your agents. It can't create further API keys; that needs a signed-in
console session.

!!! warning "API keys are not access keys"
    Don't put an API key in an app that calls your agent. Give the app one of
    the agent's **access keys** instead, which can only call that one agent.
    See [Access Keys and Rate Limits](../guides/access-and-rate-limits.md).

## Deploy with curl

```bash
curl -X POST https://agntapi.agntspark.com/v1/agents \
  -H "Authorization: Bearer $AGNTSPARK_API_KEY" \
  -H 'content-type: application/json' \
  -d '{
    "name": "support",
    "model": "gpt-4o",
    "api_key": "'"$OPENAI_API_KEY"'",
    "access": "private",
    "deploy": {"image": "agntspark/template-customer-support:latest"}
  }'
```

The response is the agent, including its `id` and `url`. See the
[REST API reference](../reference/rest-api.md) for every endpoint.

## Python SDK

The SDK isn't on PyPI yet. Install it from GitHub:

```bash
pip install "git+https://github.com/AgntSpark1/agntspark-sdk.git"
```

```python
from agntspark import Client, DeployConfig, EnvVar

with Client() as client:  # reads AGNTSPARK_API_KEY
    agent = client.agents.create(
        name="support",
        model="gpt-4o",
        deploy=DeployConfig(
            image="agntspark/template-customer-support:latest",
            env=[EnvVar(key="OPENAI_API_KEY", value="sk-…", secret=True)],
        ),
    )
    print(agent.url)

    for line in client.agents.logs(agent.id, limit=20):
        print(line.timestamp, line.message)
```

Every method has an `_async` variant (`create_async`, `list_async`, …).

The SDK covers creating, deploying, listing, scaling and deleting agents,
plus logs and metrics. Access keys and `PATCH /v1/agents/{id}` aren't in the
SDK yet; call the REST API for those.

## CLI

The SDK installs an `agntspark` command.

```bash
agntspark init                     # saves your API key to ~/.agntspark/config.yaml
agntspark deploy agent.yaml --wait
agntspark list --status running
agntspark logs agt_… --follow
agntspark metrics agt_…
agntspark scale agt_… up --count 1
agntspark delete agt_…
```

`agent.yaml` uses the same fields as `POST /v1/agents`:

```yaml
name: support
model: gpt-4o
deploy:
  image: agntspark/template-customer-support:latest
  replicas: 1
  env:
    - key: OPENAI_API_KEY
      value: sk-…
      secret: true
```

!!! tip
    Keep real keys out of files you commit. Generate `agent.yaml` in CI from
    your secret store, or set the model key once in the console.

## Configuration

The SDK and CLI read, in increasing precedence: `~/.agntspark/config.yaml`,
then `AGNTSPARK_*` environment variables, then arguments to `Client(...)`.

| Variable | Default |
|---|---|
| `AGNTSPARK_API_KEY` | — |
| `AGNTSPARK_BASE_URL` | `https://agntapi.agntspark.com/v1` |
| `AGNTSPARK_TIMEOUT` | `30` seconds |
| `AGNTSPARK_MAX_RETRIES` | `3` |
