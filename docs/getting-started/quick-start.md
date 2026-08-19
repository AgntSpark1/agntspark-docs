# Quick Start

Get your first AI agent running on AgntSpark in under 5 minutes.

## Prerequisites

- Python 3.11+
- An AgntSpark account ([request early access](mailto:hello@agntspark.com))
- An LLM API key (OpenAI or Anthropic)

## Step 1: Install the SDK

```bash
pip install agntspark
```

## Step 2: Configure

```bash
agntspark init
# This creates ~/.agntspark/config.yaml
# Add your API key and AgntSpark credentials
```

Edit `~/.agntspark/config.yaml`:

```yaml
api_key: "your-agntspark-api-key"
region: "us-east-1"
llm:
  openai_api_key: "sk-..."
  anthropic_api_key: "sk-ant-..."
```

## Step 3: Create an Agent

```python
from agntspark import Client

client = Client()

agent = client.agents.create(
    name="my-first-agent",
    model="gpt-4o",
    system_prompt="You are a helpful assistant.",
    tools=["web_search", "code_execution"],
)

# Deploy to the cloud
client.agents.deploy(agent.id)
```

## Step 4: Interact

```python
response = agent.run("What's the weather in Tokyo?")
print(response.content)
```

## Next Steps

- [Multi-Agent Pipelines](../guides/multi-agent.md)
- [Custom Tools](../guides/custom-tools.md)
- [Auto-Scaling](../guides/auto-scaling.md)
