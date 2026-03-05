# Getting Started

## Prerequisites

- **Python >=3.11**
- **pip** or a virtual environment manager
- **For production**: SPIFFE/SPIRE infrastructure, OPA server
- **For development**: none required (SDK provides dev-mode providers)

## Installation

```bash
# Create virtual environment
python3 -m venv .venv
source .venv/bin/activate

# Install AgentWeave
pip install agentweave

# Or install from source
git clone https://github.com/aj-geddes/agentweave.git
cd agentweave
pip install -e ".[dev]"
```

Core dependencies (automatically installed):

- `spiffe>=0.2.4`, `spiffe-tls>=0.3.0`
- `httpx>=0.28`, `httpx-sse>=0.4`
- `pydantic>=2.10`
- `fastapi>=0.115`, `uvicorn[standard]>=0.34`
- `opentelemetry-api/sdk/exporter-otlp>=1.30`
- `prometheus-client>=0.21`
- `pyyaml>=6.0`, `click>=8.1`, `rich>=13.9`
- `cryptography>=44.0`

## Quick Start - Your First Agent

### Step 1: Create configuration file

Create a file called `config.yaml`:

```yaml
agent:
  name: my-first-agent
  trust_domain: example.local
  description: "My first AgentWeave agent"
  capabilities:
    - name: greet
      description: "Generate a greeting"
      input_modes: ["application/json"]
      output_modes: ["application/json"]

identity:
  provider: mtls-static  # Use static certs for development

authorization:
  provider: allow-all    # Development only!
  default_action: log-only

transport:
  tls_min_version: "1.3"
  peer_verification: log-only  # Dev only

server:
  host: "0.0.0.0"
  port: 8443
```

### Step 2: Create agent code

Create a file called `my_agent.py`:

```python
from agentweave import SecureAgent, capability, AgentConfig

class GreetingAgent(SecureAgent):
    @capability("greet")
    async def greet(self, name: str) -> dict:
        return {"message": f"Hello, {name}! I'm a secure agent."}

async def main():
    config = AgentConfig.from_file("config.yaml")
    agent = GreetingAgent(config)
    await agent.start()

if __name__ == "__main__":
    import asyncio
    asyncio.run(main())
```

### Step 3: Validate configuration

```bash
agentweave validate config.yaml
```

### Step 4: Generate Agent Card

```bash
agentweave card generate config.yaml
```

### Step 5: Start the agent

```bash
agentweave serve config.yaml
```

## Development Mode vs Production Mode

| Feature | Development | Production |
|---------|-------------|------------|
| Identity Provider | `mtls-static` | `spiffe` |
| Authorization | `allow-all` | `opa` |
| Default Action | `log-only` | `deny` (required) |
| Peer Verification | `log-only` | `strict` (required) |
| Audit Logging | Optional | Required |

**Important**: Production mode enforces security rules at startup. An agent with insecure configuration will refuse to start in production.

## Adding Capabilities

Use the `@capability` decorator:

```python
class MyAgent(SecureAgent):
    @capability("search")
    async def search(self, query: str, limit: int = 10) -> dict:
        # Your search logic here
        return {"results": [], "total": 0}

    @capability("process")
    @requires_peer("spiffe://example.com/agent/orchestrator")
    async def process(self, data: list) -> dict:
        # Only callable by the orchestrator agent
        return {"processed": len(data)}

    @capability("sensitive_op")
    @audit_log
    async def sensitive_op(self, params: dict) -> dict:
        # All invocations are audit-logged
        return {"status": "done"}
```

## Calling Other Agents

```python
class OrchestratorAgent(SecureAgent):
    @capability("orchestrate")
    async def orchestrate(self, task: dict) -> dict:
        # Call another agent
        result = await self.call_agent(
            target="spiffe://example.com/agent/search",
            task_type="search",
            payload={"query": task["query"]}
        )
        return {"orchestrated": result}
```

## Running Tests

```bash
# Run all unit tests
pytest

# With coverage
pytest --cov=agentweave

# Integration tests (requires Docker)
pytest --run-integration
```

## Next Steps

- [[Architecture]] - Understand the system design
- [[Configuration Reference]] - Full configuration options
- [[Identity and Security]] - Set up SPIFFE/SPIRE
- [[Authorization]] - Configure OPA policies
- [[Deployment]] - Deploy to production
