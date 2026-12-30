# Tools and Automation

The hosted runtime can call tools during a single `/invoke`. That
mechanism is JSON tool calling with a hard limit of **5 tool rounds**.
It is not a workflow engine.

## How tool calling works

On the default runtime:

1. Template tools are loaded from `agent.yaml` (`handler: module:function`).
2. The runtime appends tool names, parameters and a JSON convention to
   the system prompt.
3. To call a tool, the model must reply with only a JSON object of the
   form `{"tool": "<name>", "args": {…}}`, optionally in a fenced code
   block.
4. The runtime executes the matching Python function, feeds the result
   back to the model, and repeats until the model answers or 5 rounds
   have completed.
5. After the fifth tool round, the model's next reply is returned as-is,
   even if it is another tool call.

Tools run **in the same container process** as the agent. There is no
separate sandbox.

`AgentConfig.tools` in the core library is not loaded automatically.
Tools must be passed when constructing `Agent`, registered with
`register_tool`, or declared in a template manifest that the contract
server loads.

## Platform-native vs template vs user-built

| Capability | Where it lives | Status |
|---|---|---|
| JSON tool loop, max 5 rounds | `agntspark-core` runtime | Implemented |
| Official template tools | `agntspark-templates` | Implemented as examples on the runtime |
| Outbound HTTP from a tool | Template or your image | User-supplied URLs and credentials |
| File upload and document processing | — | Not implemented |
| Code execution sandbox | — | Not implemented. The code-reviewer template scans text with regular expressions and does not run the code. |
| Multi-agent collaboration | Core library `AgentOrchestrator` | Not a hosted platform feature |
| Workflow scheduling, retries across steps, human approval | — | Not implemented |
| Ticket database / helpdesk | Customer-support template | Not implemented. Optional webhook only. |
| GitHub review write-back | Code-reviewer template | Not implemented |

## External APIs

A tool may call an external HTTP API if you put the URL and credentials
in `deploy.env` (or bake them into your own image). The platform does not
provide a connector catalogue, OAuth broker, or secret manager beyond
encrypted environment variables.

Official templates illustrate this pattern:

- Customer support can `POST` to `KNOWLEDGE_BASE_URL/search` and
  `TICKET_WEBHOOK_URL`.
- Code reviewer calls the public GitHub REST API, optionally with
  `GITHUB_TOKEN`.

Those integrations are template code, not gateway features. If the
environment variables are absent, the templates fall back to local
sample data or skip delivery. See [Official Templates](../guides/templates.md).

Template `agent.yaml` `env` entries are documentation. The platform does
not inject them automatically.

## Custom tools

To ship your own tools, build an image on the runtime and declare the
tools in `agent.yaml`. See [Deploy Your Own Image](../guides/custom-image.md).

Your tool code has the container's network access. In production, agent
containers can reach the public internet. They cannot reach the platform
database or Redis, and they cannot open connections to other agent
containers. They can call other agents through public HTTPS URLs.

## What not to assume

- Tool calling does not persist a workflow state machine.
- A successful `/invoke` does not mean every tool side effect was stored
  by AgntSpark. Side effects exist only if your tool code performs them.
- The 5-round limit is per `/invoke`, not a daily quota.
- Core examples that call `eval` on restricted expressions are library
  samples. They are not a hosted code-execution product.
