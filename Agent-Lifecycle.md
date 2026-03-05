# Agent Lifecycle

## 1. Overview

Agents are the core abstraction in AgentWeave. Every agent has cryptographic identity, policy-based authorization, and secure communication built-in.

## 2. Agent Classes

### BaseAgent (Abstract Base Class)

- Configuration loading and validation
- Identity provider setup
- Authorization provider setup
- Transport layer initialization
- Lifecycle management (start/stop)
- Capability registration and discovery

### SecureAgent (Concrete, extends BaseAgent)

- Auto-discovers capabilities via @capability decorator
- Provides `call_agent()` for agent-to-agent communication
- Manages A2A server lifecycle
- Handles graceful shutdown

## 3. Agent Configuration

Two config approaches:

**Simplified AgentConfig dataclass (agent.py):**

```python
@dataclass
class AgentConfig:
    name: str
    trust_domain: str
    description: Optional[str]
    identity_provider: str      # "spiffe" | "mtls-static"
    authz_provider: str         # "opa" | "allow-all"
    spiffe_endpoint: Optional[str]
    opa_endpoint: str
    server_host: str = "0.0.0.0"
    server_port: int = 8443

    @classmethod
    def from_file(cls, path: str) -> "AgentConfig": ...

    @classmethod
    def from_dict(cls, data: dict) -> "AgentConfig": ...
```

**Full Pydantic AgentConfig (config.py)** with all sub-configurations and validation rules.

## 4. Lifecycle

```
AgentConfig.from_file("config.yaml")
        |
        v
   Agent.__init__(config)
   +-- Validate configuration
   +-- Create identity provider
   +-- Create authorization provider
   +-- Discover capabilities
        |
        v
   await agent.start()
   +-- Initialize identity provider
   +-- Initialize authorization provider
   +-- Start A2A server (FastAPI + Uvicorn)
   +-- Register signal handlers
   +-- agent.running = True
        |
        v
   [Agent is serving requests]
   +-- Incoming: mTLS -> authz check -> capability execution
   +-- Outgoing: call_agent() -> SecureChannel -> mTLS
        |
        v
   await agent.stop()
   +-- Stop A2A server
   +-- Close connection pools
   +-- Shutdown identity provider
   +-- agent.running = False
```

## 5. Capabilities

Register methods as callable capabilities:

```python
from agentweave import SecureAgent, capability, requires_peer, audit_log

class MyAgent(SecureAgent):
    @capability("search")
    async def search(self, query: str) -> dict:
        return {"results": []}

    @capability("process")
    @requires_peer("spiffe://example.com/agent/admin")
    async def process(self, data: dict) -> dict:
        return {"processed": True}

    @capability("audit_action")
    @audit_log
    async def audit_action(self, params: dict) -> dict:
        return {"done": True}
```

**Decorators:**

- `@capability(name)` - Register method as agent capability
- `@requires_peer(spiffe_pattern)` - Restrict to specific caller SPIFFE IDs
- `@audit_log` - Enable detailed audit logging for capability

## 6. RequestContext

Per-request metadata available during capability execution:

```python
from agentweave import RequestContext, get_current_context

@capability("search")
async def search(self, query: str) -> dict:
    ctx = get_current_context()
    print(ctx.caller_id)    # SPIFFE ID of caller
    print(ctx.task_id)      # UUID of current task
    print(ctx.timestamp)    # Request timestamp
    return {"results": []}
```

## 7. Calling Other Agents

```python
class Orchestrator(SecureAgent):
    @capability("orchestrate")
    async def orchestrate(self, task: dict) -> dict:
        # Call another agent via A2A protocol
        result = await self.call_agent(
            target="spiffe://example.com/agent/search",
            task_type="search",
            payload={"query": task["query"]}
        )

        # Result contains task state, result data, etc.
        return {"orchestrated_result": result}
```

**The call_agent flow:**

1. Acquire SecureChannel from connection pool
2. Discover target's Agent Card
3. Send JSON-RPC 2.0 request over mTLS
4. Wait for task completion
5. Return result

## 8. Identity Provider Selection

```python
def _create_identity_provider(self, config):
    if config.identity_provider == "spiffe":
        return SPIFFEIdentityProvider(endpoint=config.spiffe_endpoint)
    elif config.identity_provider == "mtls-static":
        return EnvironmentMTLSProvider()
```

## 9. Authorization Provider Selection

```python
def _create_authz_provider(self, config):
    if config.authz_provider == "opa":
        return OPAAuthorizationProvider(endpoint=config.opa_endpoint)
    elif config.authz_provider == "allow-all":
        return AllowAllProvider()
```

## 10. Public API Exports

From `agentweave.__init__`:

```python
from agentweave import (
    BaseAgent,          # Abstract base
    SecureAgent,        # Concrete agent
    AgentConfig,        # Configuration
    capability,         # Decorator
    requires_peer,      # Decorator
    audit_log,          # Decorator
    RequestContext,     # Per-request context
    get_current_context # Context accessor
)
```
