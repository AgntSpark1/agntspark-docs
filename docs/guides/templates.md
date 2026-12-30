# Official Templates

The templates repository currently contains **two** agents. Each is a
system prompt, a default model and a set of Python tools, packaged on
the platform runtime. They are examples of runtime-contract images, not
separate products.

Deploy one from **Agents → New Agent** in the console, or with its image
name:

| Template | Image | Manifest model |
|---|---|---|
| Customer Support | `agntspark/template-customer-support:latest` | `gpt-4o` |
| Code Reviewer | `agntspark/template-code-reviewer:latest` | `claude-sonnet-4-5` |

These images are built on the production host. The templates repository
does not publish them to a public registry.

!!! warning "Pass `model` on API deploys"
    `POST /v1/agents` defaults `model` to `gpt-4o`, and the platform
    writes that value to `LLM_MODEL`. The runtime prefers `LLM_MODEL`
    over the template manifest. A code-reviewer agent created without
    `model` therefore runs `gpt-4o`, not `claude-sonnet-4-5`. The console
    sends the template's suggested model. See
    [Models and BYOK](../platform/models-and-byok.md).

The provider is inferred from the model name: `claude*` is Anthropic,
`gemini*` or `models/gemini*` is Google, anything else is treated as
OpenAI. Pass that provider's key as `api_key`. There is no automatic
model routing.

Every template serves the [runtime contract](../reference/runtime-contract.md):
`POST /invoke`, `GET /health`, and `GET /`, which lists the agent's tools.

New agents are private: the create response includes `access_key`. Send
it as `Authorization: Bearer agk_…` when calling the agent.

Template `agent.yaml` `env` entries are not injected by the platform.
Put required values in `deploy.env`.

## Customer Support

Answers using a knowledge-base search tool, a local sentiment heuristic,
and a ticket helper.

Tools: `search_knowledge_base`, `analyze_sentiment`, `create_ticket`.

| Tool | What it actually does |
|---|---|
| `search_knowledge_base` | If `KNOWLEDGE_BASE_URL` is set, `POST`s `{"query", "max_results"}` to `<url>/search`. Otherwise scores five built-in sample articles by keyword overlap. |
| `analyze_sentiment` | Keyword lists, uppercase ratio and `!` count. Not a model classifier. |
| `create_ticket` | Builds a ticket id in process. If `TICKET_WEBHOOK_URL` is set, `POST`s the ticket JSON there. Otherwise returns `delivered: false`. Nothing is stored in a helpdesk or database. |

Optional environment variables (pass them in `deploy.env`):

| Variable | What it does |
|---|---|
| `KNOWLEDGE_BASE_URL` | Your search endpoint. Expects `{"results": [{"article_id", "title", "content"}]}`. |
| `KNOWLEDGE_BASE_API_KEY` | Bearer token sent to `KNOWLEDGE_BASE_URL`. Mark it secret. |
| `TICKET_WEBHOOK_URL` | Receives each new ticket as a JSON POST. Mark it secret. |

```bash
curl -X POST https://agntapi.agntspark.com/v1/agents \
  -H "Authorization: Bearer $AGNTSPARK_API_KEY" -H 'content-type: application/json' \
  -d '{
    "name": "support",
    "model": "gpt-4o",
    "api_key": "'"$OPENAI_API_KEY"'",
    "deploy": {
      "image": "agntspark/template-customer-support:latest",
      "env": [
        {"key": "TICKET_WEBHOOK_URL", "value": "https://hooks.example.com/…", "secret": true}
      ]
    }
  }'
```

Call the agent with its access key:

```bash
curl -X POST https://support-k3v9qa.run.agntspark.com/invoke \
  -H "Authorization: Bearer agk_…" \
  -H 'content-type: application/json' \
  -d '{"input": "How do I reset my password?"}'
```

## Code Reviewer

Fetches a GitHub pull request diff, runs local regular-expression checks,
and asks the model to write a review. Pasted code is scanned the same
way. The template does **not** execute the code, and it does **not**
comment on, approve, or request changes on the pull request.

Tools include `review_pull_request` and `scan_code`. Checks are 16
heuristic rules (`SEC001`–`SEC010`, `BUG001`–`BUG004`, `QLT001`–`QLT002`).
Only added lines are scanned. `untested_source_files` looks at file
names, not coverage.

`repo` must be `owner/name`. A full URL such as
`https://github.com/owner/repo/pull/123` is not accepted by the tool; the
prompt asks the model to extract owner, repository and number.

Set `GITHUB_TOKEN` in `deploy.env` (secret) to review private
repositories or to raise GitHub's anonymous rate limit.

```bash
curl -X POST https://agntapi.agntspark.com/v1/agents \
  -H "Authorization: Bearer $AGNTSPARK_API_KEY" -H 'content-type: application/json' \
  -d '{
    "name": "reviewer",
    "model": "claude-sonnet-4-5",
    "api_key": "'"$ANTHROPIC_API_KEY"'",
    "deploy": {"image": "agntspark/template-code-reviewer:latest"}
  }'
```

## Change a template's prompt

Pass `system_prompt` when you create the agent to replace the template's
prompt. The tools stay available.

## Build your own template

Templates live in
[AgntSpark1/agntspark-templates](https://github.com/AgntSpark1/agntspark-templates):
an `agent.yaml` manifest, a `tools.py` with plain Python functions, and a
README. There is no upload API for custom templates. Package yours as an
image built on the runtime image; see
[Deploy Your Own Image](custom-image.md).

Historical templates (`data-analyst`, `content-generator`,
`research-assistant`) are not in the current tree.
