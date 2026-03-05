# Testing Guide

## 1. Overview

AgentWeave provides comprehensive testing utilities that let developers test agents without external infrastructure (SPIRE, OPA, Docker).

## 2. Running Tests

```bash
# Unit tests
pytest

# With coverage
pytest --cov=agentweave

# Integration tests (requires Docker)
pytest --run-integration

# Slow tests
pytest --run-slow
```

Test markers:
- `@pytest.mark.asyncio` - Auto-applied to async tests
- `@pytest.mark.integration` - Docker-based tests (skipped by default)
- `@pytest.mark.slow` - Long-running tests (skipped by default)
- `@pytest.mark.unit` - Fast unit tests

Test suite: 99 tests pass, 15 skipped (Docker/OPA integration tests)

## 3. Mock Providers

### MockIdentityProvider

Provides self-signed certificates without SPIRE:

```python
from agentweave.testing import MockIdentityProvider

provider = MockIdentityProvider(
    spiffe_id="spiffe://test.local/agent/test",
    trust_domain="test.local"
)
await provider.initialize()

# Get identity
identity = await provider.get_identity()
# Returns: "spiffe://test.local/agent/test"

# Get SVID (self-signed X.509 certificate)
svid = await provider.get_svid()
assert svid.spiffe_id == "spiffe://test.local/agent/test"
assert svid.cert_chain is not None
assert svid.private_key is not None

# Manual rotation
await provider.rotate_svid()
new_svid = await provider.get_svid()
# new_svid has different certificate

# Auto rotation
await provider.start_auto_rotation()
await provider.stop_auto_rotation()

# Trust bundle
bundle = await provider.get_trust_bundle("test.local")

# TLS context
ctx = await provider.create_tls_context(server=False)
```

Features:
- Self-signed certificate generation via `cryptography` library
- SPIFFE ID in SAN (Subject Alternative Name) URI
- Configurable expiry and rotation interval
- `_rotation_explicitly_stopped` flag controls behavior
- Trust bundle per domain

### MockAuthorizationProvider

Test authorization without OPA:

```python
from agentweave.testing import MockAuthorizationProvider

# Default deny (security-first)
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
assert decision.audit_id  # UUID for audit trail

# Remove rules
authz.remove_rule(
    caller_id="spiffe://test.local/agent/orchestrator",
    callee_id="spiffe://test.local/agent/search",
    action="search"
)

# Default allow mode (permissive testing)
authz_permissive = MockAuthorizationProvider(default_allow=True)
```

Check types:
- `check_inbound(caller_id, action)` - Server-side: who can call me?
- `check_outbound(callee_id, action)` - Client-side: can I call this agent?
- `check(caller_id, resource, action, context)` - Generic check

### MockTransport

Mock HTTP transport for testing without network:

```python
from agentweave.testing import MockTransport

transport = MockTransport()

# Add expected responses
transport.add_response(
    url="https://agent:8443/.well-known/agent.json",
    status_code=200,
    body=b'{"name": "test-agent", ...}'
)

transport.add_response(
    url="https://agent:8443/.well-known/a2a/tasks/send",
    status_code=200,
    body=b'{"jsonrpc": "2.0", "result": {...}}'
)

# Use in agent tests
# Transport intercepts HTTP calls and returns mocked responses
```

## 4. PolicySimulator

Test OPA policies locally without running OPA server:

```python
from agentweave.testing import PolicySimulator

simulator = PolicySimulator("./policies/")

# Evaluate policy
result = await simulator.evaluate(
    caller="spiffe://test.local/agent/orchestrator",
    resource="spiffe://test.local/agent/search",
    action="search"
)
assert result.allowed is True

# Test deny cases
result = await simulator.evaluate(
    caller="spiffe://untrusted.com/agent/evil",
    resource="spiffe://test.local/agent/search",
    action="admin"
)
assert result.allowed is False
```

Note: Requires OPA CLI installed locally. Tests skip automatically if OPA is not available (lazy check in `check()` method, not `__init__`).

## 5. Pytest Fixtures

Available fixtures (auto-imported via conftest.py):

```python
# SPIFFE IDs for testing
def mock_spiffe_ids():
    return {
        "orchestrator": "spiffe://test.local/agent/orchestrator",
        "search": "spiffe://test.local/agent/search",
        "process": "spiffe://test.local/agent/process",
    }

# Sample A2A task
def sample_a2a_task():
    return {
        "type": "search",
        "payload": {"query": "test"},
        "messages": [...]
    }

# Sample authorization input
def sample_authz_input():
    return {
        "caller": "spiffe://test.local/agent/orchestrator",
        "resource": "spiffe://test.local/agent/search",
        "action": "search"
    }

# Temporary config file
def temp_config_file():
    # Returns path to temporary YAML config
    ...
```

## 6. Test File Structure

```
tests/
├── conftest.py          # Fixtures, markers, event loop
├── test_config.py       # Configuration validation (9 test classes)
├── test_agent.py        # Agent lifecycle and integration (11 test classes)
├── test_identity.py     # Identity providers and SVIDs (6 test classes)
└── test_authz.py        # Authorization and policies (6 test classes)
```

## 7. Writing Your Own Tests

```python
import pytest
from agentweave.testing import MockIdentityProvider, MockAuthorizationProvider

@pytest.mark.asyncio
async def test_my_agent_search():
    # Setup mock providers
    identity = MockIdentityProvider(
        spiffe_id="spiffe://test.local/agent/my-agent"
    )
    authz = MockAuthorizationProvider(default_allow=True)

    # Create agent with mocks
    config = AgentConfig.from_dict({
        "name": "my-agent",
        "trust_domain": "test.local",
        "identity_provider": "mtls-static",
        "authz_provider": "allow-all",
    })
    agent = MyAgent(config)

    # Test capability directly
    result = await agent.search(query="test")
    assert "results" in result
```
