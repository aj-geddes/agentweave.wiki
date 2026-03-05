# Authorization

## Overview

AgentWeave uses Open Policy Agent (OPA) for policy-based authorization. Every request is checked against OPA policies before execution. The authorization model is: **caller SPIFFE ID + resource + action = allow/deny**.

## Authorization Architecture

Abstract base class:

```python
class AuthorizationProvider(ABC):
    async def check(
        self,
        caller_id: str,        # SPIFFE ID of caller
        resource: str,         # Resource (target SPIFFE ID)
        action: str,           # Action/capability name
        context: dict = None   # Additional context
    ) -> AuthzDecision:
        ...

    async def health_check(self) -> bool: ...
```

AuthzDecision dataclass:

```python
@dataclass
class AuthzDecision:
    allowed: bool               # Whether action is permitted
    reason: str                 # Human-readable explanation
    policy_id: Optional[str]    # Policy that made decision
    audit_id: str               # UUID for audit trail correlation
```

## Provider Implementations

### OPAAuthorizationProvider (Production)

- Connects to OPA server via HTTP
- Sends authorization queries as JSON
- Includes circuit breaker for fault tolerance
- Configurable cache TTL for decisions
- Full audit logging

Configuration:

```yaml
authorization:
  provider: opa
  opa_endpoint: "http://localhost:8181"
  policy_path: "agentweave/authz"
  default_action: deny
  cache_ttl_seconds: 60
  audit:
    enabled: true
    destinations:
      - stdout
      - "file:///var/log/agentweave/audit.log"
```

OPA query format:

```json
{
  "input": {
    "caller": "spiffe://domain.com/agent/orchestrator",
    "resource": "spiffe://domain.com/agent/search",
    "action": "search",
    "context": {}
  }
}
```

### AllowAllProvider (Development Only)

- Permits all requests with reason "allow-all policy (development only)"
- Cannot be used in production (startup validation rejects it)
- Logs warnings on every decision

```yaml
authorization:
  provider: allow-all
  default_action: log-only  # Only works in non-production
```

## Writing OPA Policies (Rego)

Basic policy structure:

```rego
package agentweave.authz

import rego.v1

# Default deny
default allow := false

# Allow orchestrator to call any agent in same trust domain
allow if {
    input.caller == "spiffe://example.com/agent/orchestrator"
    startswith(input.resource, "spiffe://example.com/")
}

# Allow search agent to be called by anyone in trust domain
allow if {
    input.action == "search"
    startswith(input.caller, "spiffe://example.com/")
}

# Deny cross-domain access by default
deny if {
    caller_domain := split(input.caller, "/")[2]
    resource_domain := split(input.resource, "/")[2]
    caller_domain != resource_domain
}

# Allow specific cross-domain federation
allow if {
    input.caller == "spiffe://partner.com/agent/data-sync"
    input.resource == "spiffe://example.com/agent/data-api"
    input.action == "sync"
}
```

## Authorization Flow

1. Request arrives with peer certificate (mTLS)
2. SPIFFE ID extracted from certificate SAN
3. Authorization provider's `check()` called with:
   - `caller_id`: Extracted SPIFFE ID
   - `resource`: This agent's SPIFFE ID
   - `action`: Requested capability name
   - `context`: Additional metadata
4. OPA evaluates policy and returns decision
5. If denied: `AuthorizationError` raised, request rejected
6. If allowed: Request proceeds, decision audit-logged
7. Metrics recorded (agentweave_auth_decisions_total)

## Circuit Breaker

The OPA provider includes a circuit breaker to handle OPA server failures:

States:
- **CLOSED**: Normal operation, requests pass through
- **OPEN**: After failure_threshold consecutive failures, all requests fail fast with `CircuitBreakerError`
- **HALF_OPEN**: After timeout, allows test requests to check recovery

Configuration:

```yaml
transport:
  circuit_breaker:
    failure_threshold: 5
    recovery_timeout_seconds: 30
    half_open_requests: 2
```

## Audit Logging

All authorization decisions are logged for compliance:

```json
{
  "timestamp": "2024-01-15T10:30:00Z",
  "audit_id": "550e8400-e29b-41d4-a716-446655440000",
  "caller_id": "spiffe://example.com/agent/orchestrator",
  "resource": "spiffe://example.com/agent/search",
  "action": "search",
  "allowed": true,
  "reason": "Policy agentweave.authz allows orchestrator",
  "policy_id": "agentweave.authz"
}
```

Audit destinations:
- `stdout` / `stderr`
- `file:///path/to/audit.log`
- `syslog://host:port`
- `http://audit-collector:8080`

## Security Rules

| Rule | Condition | Environment |
|------|-----------|-------------|
| Default Action | Must be "deny" | Production |
| Provider | Cannot be "allow-all" | Production |
| Audit | Must be enabled | Production |

## CLI Tools

Test authorization decisions:

```bash
agentweave authz check \
  --caller spiffe://example.com/agent/orchestrator \
  --callee spiffe://example.com/agent/search \
  --action search \
  --opa-endpoint http://localhost:8181
```

## Testing Authorization

Mock provider for tests:

```python
from agentweave.testing import MockAuthorizationProvider

authz = MockAuthorizationProvider(default_allow=False)

# Add specific rules
authz.add_rule(
    caller_id="spiffe://test.local/agent/orchestrator",
    callee_id="spiffe://test.local/agent/search",
    action="search",
    allowed=True
)

# Check authorization
decision = await authz.check(
    caller_id="spiffe://test.local/agent/orchestrator",
    resource="spiffe://test.local/agent/search",
    action="search"
)
assert decision.allowed is True
```

Policy Simulator for local Rego testing:

```python
from agentweave.testing import PolicySimulator

simulator = PolicySimulator("./policies/")
result = await simulator.evaluate(
    caller="spiffe://test.local/agent/a",
    resource="spiffe://test.local/agent/b",
    action="search"
)
assert result.allowed is True
```

## Decorator-Based Access Control

```python
class MyAgent(SecureAgent):
    @capability("admin_task")
    @requires_peer("spiffe://example.com/agent/admin")
    async def admin_task(self, params: dict) -> dict:
        # Only the admin agent can call this
        return {"status": "done"}
```
