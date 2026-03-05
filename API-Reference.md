# API Reference

Complete public API reference for the AgentWeave SDK v1.0.0.

---

## Table of Contents

- [Core Module](#core-module-agentweave)
- [Agent Classes](#agent-classes)
- [Decorators](#decorators)
- [Context](#context)
- [Identity Layer](#identity-layer-agentweaveidentity)
- [Authorization Layer](#authorization-layer-agentweaveauthz)
- [Transport Layer](#transport-layer-agentweave transport)
- [A2A Protocol](#a2a-protocol-agentweavecommsa2a)
- [Observability](#observability-agentweaveobservability)
- [Exceptions](#exceptions-agentweaveexceptions)
- [Testing Utilities](#testing-utilities-agentweave testing)

---

## Core Module (`agentweave`)

### Public Exports

```python
from agentweave import (
    # Agent Classes
    BaseAgent,              # Abstract base for all agents
    SecureAgent,            # Concrete agent with auto-capability discovery
    AgentConfig,            # Agent configuration dataclass

    # Decorators
    capability,             # Register method as agent capability
    requires_peer,          # Restrict capability to specific SPIFFE patterns
    audit_log,              # Enable audit logging on capability

    # Context
    RequestContext,         # Per-request metadata
    get_current_context,    # Access current request context
)
```

---

## Agent Classes

### `BaseAgent` (ABC)

Abstract base class for all AgentWeave agents. Provides lifecycle management, identity bootstrapping, and authorization setup.

```python
class BaseAgent(ABC):
    def __init__(self, config: AgentConfig): ...
    async def start(self) -> None: ...
    async def stop(self) -> None: ...

    # Properties
    @property
    def name(self) -> str: ...
    @property
    def running(self) -> bool: ...

    # Internal
    def _create_identity_provider(self, config) -> IdentityProvider: ...
    def _create_authz_provider(self, config) -> AuthorizationProvider: ...
```

| Method / Property | Description |
|---|---|
| `__init__(config)` | Initialize agent with an `AgentConfig` instance. |
| `start()` | Start the agent, initializing identity and authorization providers. |
| `stop()` | Gracefully shut down the agent and release resources. |
| `name` | The agent's configured name (read-only). |
| `running` | Whether the agent is currently running (read-only). |
| `_create_identity_provider(config)` | Factory method that creates the appropriate identity provider based on configuration. |
| `_create_authz_provider(config)` | Factory method that creates the appropriate authorization provider based on configuration. |

---

### `SecureAgent` (extends `BaseAgent`)

Concrete agent implementation with automatic capability discovery from decorated methods and built-in agent-to-agent communication.

```python
class SecureAgent(BaseAgent):
    async def start(self) -> None: ...
    async def stop(self) -> None: ...

    async def call_agent(
        self,
        target: str,          # Target SPIFFE ID
        task_type: str,       # Capability name
        payload: dict,        # Task payload
    ) -> dict: ...
```

| Method | Description |
|---|---|
| `start()` | Start the agent, discover capabilities, and begin serving. |
| `stop()` | Stop the agent and close all connections. |
| `call_agent(target, task_type, payload)` | Invoke a capability on a remote agent identified by its SPIFFE ID. Communication is secured via mTLS automatically. |

---

### `AgentConfig`

Configuration dataclass for agent initialization. Can be constructed directly, from a dictionary, or from a YAML file.

```python
@dataclass
class AgentConfig:
    name: str
    trust_domain: str
    description: Optional[str] = None
    identity_provider: str = "spiffe"
    authz_provider: str = "opa"
    spiffe_endpoint: Optional[str] = None
    opa_endpoint: str = "http://localhost:8181"
    server_host: str = "0.0.0.0"
    server_port: int = 8443

    @classmethod
    def from_file(cls, path: str) -> "AgentConfig": ...
    @classmethod
    def from_dict(cls, data: dict) -> "AgentConfig": ...
```

| Field | Type | Default | Description |
|---|---|---|---|
| `name` | `str` | *(required)* | Unique name for this agent. |
| `trust_domain` | `str` | *(required)* | SPIFFE trust domain (e.g., `example.com`). |
| `description` | `Optional[str]` | `None` | Human-readable description of the agent. |
| `identity_provider` | `str` | `"spiffe"` | Identity provider type (`"spiffe"`, `"static"`, `"environment"`). |
| `authz_provider` | `str` | `"opa"` | Authorization provider type (`"opa"`, `"allow_all"`). |
| `spiffe_endpoint` | `Optional[str]` | `None` | SPIFFE Workload API endpoint socket path. |
| `opa_endpoint` | `str` | `"http://localhost:8181"` | OPA server endpoint URL. |
| `server_host` | `str` | `"0.0.0.0"` | Host address for the agent's A2A server. |
| `server_port` | `int` | `8443` | Port for the agent's A2A server. |

| Class Method | Description |
|---|---|
| `from_file(path)` | Load configuration from a YAML file. |
| `from_dict(data)` | Construct configuration from a dictionary. |

---

## Decorators

### `@capability(name: str)`

Register an async method as an agent capability. The capability name is used in A2A protocol task routing. Capabilities are automatically discovered by `SecureAgent` at startup.

```python
@capability("search")
async def search(self, query: str, limit: int = 10) -> dict:
    return {"results": []}
```

---

### `@requires_peer(spiffe_pattern: str)`

Restrict a capability to callers whose SPIFFE ID matches the given pattern. Must be applied after `@capability`. If the caller's identity does not match, the request is denied before the method executes.

```python
@capability("admin")
@requires_peer("spiffe://example.com/agent/admin")
async def admin_op(self, params: dict) -> dict:
    return {}
```

---

### `@audit_log`

Enable detailed audit logging for all invocations of a capability. Logs caller identity, parameters, result status, and timing. Must be applied after `@capability`.

```python
@capability("sensitive")
@audit_log
async def sensitive_op(self, data: dict) -> dict:
    return {}
```

---

## Context

### `RequestContext`

Per-request metadata available within capability methods. Contains information about the caller and the current task.

```python
@dataclass
class RequestContext:
    caller_id: str      # SPIFFE ID of caller
    task_id: str         # UUID of current task
    timestamp: datetime  # Request timestamp
```

| Field | Type | Description |
|---|---|---|
| `caller_id` | `str` | The SPIFFE ID of the calling agent. |
| `task_id` | `str` | UUID identifying the current task. |
| `timestamp` | `datetime` | When the request was received. |

---

### `get_current_context() -> RequestContext`

Access the current request context within a capability method. Returns the `RequestContext` for the in-flight request. Should only be called from within a capability handler.

```python
@capability("whoami")
async def whoami(self) -> dict:
    ctx = get_current_context()
    return {"caller": ctx.caller_id, "task": ctx.task_id}
```

---

## Identity Layer (`agentweave.identity`)

### `IdentityProvider` (ABC)

Abstract base class for all identity providers. All providers must implement cryptographic identity and TLS context creation.

```python
class IdentityProvider(ABC):
    async def initialize(self) -> None: ...
    async def shutdown(self) -> None: ...
    async def get_identity(self) -> str: ...
    async def get_svid(self) -> X509Svid: ...
    async def get_trust_bundle(self, trust_domain: str = None) -> X509Bundle: ...
    async def create_tls_context(self, server: bool = False) -> ssl.SSLContext: ...
    async def health_check(self) -> bool: ...
```

| Method | Description |
|---|---|
| `initialize()` | Initialize the provider and establish identity. |
| `shutdown()` | Release resources and clean up. |
| `get_identity()` | Return the SPIFFE ID string for this workload. |
| `get_svid()` | Return the current X.509 SVID. |
| `get_trust_bundle(trust_domain)` | Return the trust bundle for the given (or default) trust domain. |
| `create_tls_context(server)` | Create an `ssl.SSLContext` configured for mTLS. Set `server=True` for server-side contexts. |
| `health_check()` | Return `True` if the provider is healthy and identity is valid. |

---

### `SPIFFEIdentityProvider`

Production identity provider that connects to a SPIFFE Workload API (SPIRE Agent) for automatic SVID issuance and rotation.

```python
class SPIFFEIdentityProvider(IdentityProvider):
    def __init__(self, endpoint: str, tls_min_version=TLSv1_3): ...
    async def initialize(self) -> None: ...
    async def shutdown(self) -> None: ...
    def register_rotation_callback(self, callback: Callable) -> None: ...
```

| Parameter | Type | Default | Description |
|---|---|---|---|
| `endpoint` | `str` | *(required)* | SPIFFE Workload API endpoint (e.g., `unix:///tmp/spire-agent/public/api.sock`). |
| `tls_min_version` | | `TLSv1_3` | Minimum TLS version for created contexts. |

| Method | Description |
|---|---|
| `register_rotation_callback(callback)` | Register a callback to be invoked when the SVID is rotated. |

---

### `StaticMTLSProvider`

Identity provider using pre-provisioned certificate files. Suitable for environments where certificates are managed externally.

```python
class StaticMTLSProvider(IdentityProvider):
    def __init__(self, cert_path, key_path, ca_bundle_path, spiffe_id, tls_min_version=TLSv1_3): ...
```

| Parameter | Type | Description |
|---|---|---|
| `cert_path` | `str` | Path to the X.509 certificate file (PEM). |
| `key_path` | `str` | Path to the private key file (PEM). |
| `ca_bundle_path` | `str` | Path to the CA trust bundle file (PEM). |
| `spiffe_id` | `str` | The SPIFFE ID embedded in the certificate. |
| `tls_min_version` | | Minimum TLS version (default: `TLSv1_3`). |

---

### `EnvironmentMTLSProvider`

Identity provider that reads certificate paths from environment variables. Extends `StaticMTLSProvider`.

```python
class EnvironmentMTLSProvider(StaticMTLSProvider):
    def __init__(self): ...  # Reads from AGENTWEAVE_* env vars
```

**Environment Variables:**

| Variable | Description |
|---|---|
| `AGENTWEAVE_CERT_PATH` | Path to the X.509 certificate file. |
| `AGENTWEAVE_KEY_PATH` | Path to the private key file. |
| `AGENTWEAVE_CA_BUNDLE_PATH` | Path to the CA trust bundle. |
| `AGENTWEAVE_SPIFFE_ID` | The SPIFFE ID for this workload. |

---

## Authorization Layer (`agentweave.authz`)

### `AuthzDecision`

Result of an authorization check. Contains the decision, reasoning, and audit information.

```python
@dataclass
class AuthzDecision:
    allowed: bool
    reason: str
    policy_id: Optional[str] = None
    audit_id: str = ""  # Auto-generated UUID
```

| Field | Type | Description |
|---|---|---|
| `allowed` | `bool` | Whether the request is authorized. |
| `reason` | `str` | Human-readable explanation of the decision. |
| `policy_id` | `Optional[str]` | Identifier of the policy that produced the decision. |
| `audit_id` | `str` | Auto-generated UUID for audit trail correlation. |

---

### `AuthorizationProvider` (ABC)

Abstract base class for authorization providers.

```python
class AuthorizationProvider(ABC):
    async def check(
        self,
        caller_id: str,
        resource: str,
        action: str,
        context: Optional[dict] = None
    ) -> AuthzDecision: ...
    async def health_check(self) -> bool: ...
```

| Method | Description |
|---|---|
| `check(caller_id, resource, action, context)` | Evaluate an authorization request. Returns an `AuthzDecision`. |
| `health_check()` | Return `True` if the provider is healthy and reachable. |

---

### `OPAAuthorizationProvider`

Production authorization provider that delegates policy decisions to an Open Policy Agent server.

```python
class OPAAuthorizationProvider(AuthorizationProvider):
    def __init__(self, endpoint: str, policy_path: str = "agentweave/authz"): ...
```

| Parameter | Type | Default | Description |
|---|---|---|---|
| `endpoint` | `str` | *(required)* | OPA server URL (e.g., `http://localhost:8181`). |
| `policy_path` | `str` | `"agentweave/authz"` | OPA policy path for evaluation. |

---

### `AllowAllProvider`

Development-only authorization provider that allows all requests. **Do not use in production.**

```python
class AllowAllProvider(AuthorizationProvider):
    # Development only - allows all requests
```

---

## Transport Layer (`agentweave.transport`)

### `SecureChannel`

mTLS-secured HTTP client for agent-to-agent communication. Automatically configures TLS from the identity provider.

```python
class SecureChannel:
    def __init__(self, identity_provider, transport_config=None): ...
    async def request(self, method, url, **kwargs) -> Response: ...
    async def get(self, url, **kwargs) -> Response: ...
    async def post(self, url, **kwargs) -> Response: ...
    async def put(self, url, **kwargs) -> Response: ...
    async def delete(self, url, **kwargs) -> Response: ...

    @property
    def peer_spiffe_id(self) -> str: ...
    @property
    def my_spiffe_id(self) -> str: ...
```

| Method / Property | Description |
|---|---|
| `request(method, url, **kwargs)` | Send an HTTP request with mTLS. |
| `get(url, **kwargs)` | Send an mTLS-secured GET request. |
| `post(url, **kwargs)` | Send an mTLS-secured POST request. |
| `put(url, **kwargs)` | Send an mTLS-secured PUT request. |
| `delete(url, **kwargs)` | Send an mTLS-secured DELETE request. |
| `peer_spiffe_id` | SPIFFE ID of the connected peer (read-only). |
| `my_spiffe_id` | This agent's SPIFFE ID (read-only). |

---

### `ConnectionPool`

Manages a pool of `SecureChannel` connections for efficient reuse across multiple agent-to-agent calls.

```python
class ConnectionPool:
    def __init__(self, identity_provider, pool_config=None): ...
    async def acquire(self, target_id: str) -> AsyncContextManager[SecureChannel]: ...
    async def release(self, connection) -> None: ...
    async def close_all(self) -> None: ...
    def get_stats(self) -> dict: ...
```

| Method | Description |
|---|---|
| `acquire(target_id)` | Acquire a connection to the target agent. Returns an async context manager yielding a `SecureChannel`. |
| `release(connection)` | Return a connection to the pool. |
| `close_all()` | Close all pooled connections. |
| `get_stats()` | Return pool statistics (active, idle, total connections). |

---

### `CircuitBreaker`

Circuit breaker pattern implementation for resilient agent-to-agent communication. Prevents cascading failures by short-circuiting requests to unhealthy targets.

```python
class CircuitBreaker:
    def __init__(self, config: CircuitBreakerConfig): ...
    async def call(self, func, *args, **kwargs): ...
    @property
    def state(self) -> str: ...  # "closed", "open", "half_open"
    def get_metrics(self) -> CircuitBreakerMetrics: ...
    def reset(self) -> None: ...
```

| Method / Property | Description |
|---|---|
| `call(func, *args, **kwargs)` | Execute a function through the circuit breaker. Raises `CircuitBreakerError` if the circuit is open. |
| `state` | Current circuit state: `"closed"` (normal), `"open"` (failing), or `"half_open"` (testing recovery). |
| `get_metrics()` | Return circuit breaker metrics (success/failure counts, state transitions). |
| `reset()` | Manually reset the circuit breaker to closed state. |

---

### `RetryPolicy`

Configurable retry logic with exponential backoff for transient failures.

```python
class RetryPolicy:
    def __init__(self, config: RetryConfig): ...
    async def execute(self, func, *args, **kwargs): ...
    def get_stats(self) -> dict: ...
```

| Method | Description |
|---|---|
| `execute(func, *args, **kwargs)` | Execute a function with automatic retries on failure. |
| `get_stats()` | Return retry statistics (attempts, successes, failures). |

---

## A2A Protocol (`agentweave.comms.a2a`)

Implementation of the Agent-to-Agent (A2A) protocol using JSON-RPC 2.0.

### `AgentCard`

Describes an agent's capabilities, authentication requirements, and endpoint information. Served at `/.well-known/agent.json`.

```python
class AgentCard:
    name: str
    description: str
    url: str
    version: str
    capabilities: list[Capability]
    authentication: dict
    extensions: dict

    @classmethod
    def from_config(cls, config) -> "AgentCard": ...
    def to_json(self) -> str: ...
    @classmethod
    def from_json(cls, json_str) -> "AgentCard": ...
    def to_dict(self) -> dict: ...
    @classmethod
    def from_dict(cls, data) -> "AgentCard": ...
    def get_spiffe_id(self) -> Optional[str]: ...
    def has_capability(self, name: str) -> bool: ...
    def get_capability(self, name: str) -> Optional[Capability]: ...
```

| Method | Description |
|---|---|
| `from_config(config)` | Generate an agent card from an `AgentConfig`. |
| `to_json()` / `from_json(json_str)` | Serialize/deserialize to/from JSON string. |
| `to_dict()` / `from_dict(data)` | Convert to/from dictionary. |
| `get_spiffe_id()` | Extract the SPIFFE ID from the authentication section. |
| `has_capability(name)` | Check if the agent has a named capability. |
| `get_capability(name)` | Retrieve a specific capability by name, or `None`. |

---

### `Task`

Represents a unit of work in the A2A protocol. Tasks progress through a state machine from creation to completion.

```python
class Task:
    id: str                    # UUID
    type: str                  # Capability name
    state: TaskState           # PENDING, RUNNING, COMPLETED, FAILED, CANCELLED
    payload: dict
    messages: list[Message]
    result: Optional[dict]
    artifacts: list[Artifact]
    error: Optional[str]
    created_at: str
    updated_at: str
    metadata: dict

    def update_state(self, new_state, error=None) -> None: ...
    def add_message(self, role, parts) -> None: ...
    def add_artifact(self, type, data, metadata=None) -> None: ...
    def mark_running(self) -> None: ...
    def mark_completed(self, result=None) -> None: ...
    def mark_failed(self, error=None) -> None: ...
    def mark_cancelled(self) -> None: ...
    def is_terminal(self) -> bool: ...
    def to_dict(self) -> dict: ...
```

**Task States (`TaskState`):**

| State | Description |
|---|---|
| `PENDING` | Task has been created but not yet started. |
| `RUNNING` | Task is currently being executed. |
| `COMPLETED` | Task finished successfully. |
| `FAILED` | Task encountered an error. |
| `CANCELLED` | Task was cancelled before completion. |

| Method | Description |
|---|---|
| `update_state(new_state, error)` | Transition the task to a new state. |
| `add_message(role, parts)` | Append a message to the task's message history. |
| `add_artifact(type, data, metadata)` | Attach an artifact to the task. |
| `mark_running()` | Transition to `RUNNING` state. |
| `mark_completed(result)` | Transition to `COMPLETED` state with optional result. |
| `mark_failed(error)` | Transition to `FAILED` state with error description. |
| `mark_cancelled()` | Transition to `CANCELLED` state. |
| `is_terminal()` | Return `True` if the task is in a terminal state (`COMPLETED`, `FAILED`, or `CANCELLED`). |
| `to_dict()` | Serialize the task to a dictionary. |

---

### `TaskManager`

Manages the lifecycle of tasks, including creation, retrieval, updates, and cleanup.

```python
class TaskManager:
    async def create_task(self, type, payload, metadata=None) -> Task: ...
    async def get_task(self, task_id) -> Optional[Task]: ...
    async def update_task(self, task_id, **kwargs) -> Task: ...
    async def delete_task(self, task_id) -> None: ...
    async def list_tasks(self, state=None, task_type=None) -> list[Task]: ...
    async def wait_for_completion(self, task_id, timeout=None) -> Task: ...
    async def cleanup_completed_tasks(self, max_age_seconds=3600) -> int: ...
```

| Method | Description |
|---|---|
| `create_task(type, payload, metadata)` | Create a new task and return it in `PENDING` state. |
| `get_task(task_id)` | Retrieve a task by ID, or `None` if not found. |
| `update_task(task_id, **kwargs)` | Update task fields. |
| `delete_task(task_id)` | Remove a task. |
| `list_tasks(state, task_type)` | List tasks, optionally filtered by state or type. |
| `wait_for_completion(task_id, timeout)` | Block until a task reaches a terminal state. Raises on timeout. |
| `cleanup_completed_tasks(max_age_seconds)` | Remove completed tasks older than the specified age. Returns the number of tasks removed. |

---

## Observability (`agentweave.observability`)

### `MetricsCollector`

Prometheus-compatible metrics collection for agent operations.

```python
class MetricsCollector:
    def __init__(self, agent_name, registry=None, enabled=True): ...
    def record_request(self, capability, status) -> None: ...
    def record_auth_decision(self, peer_id, capability, decision) -> None: ...
    def record_error(self, error_type, capability) -> None: ...
    def time_request(self, capability, status) -> ContextManager: ...
    def time_auth_check(self, peer_id, capability) -> ContextManager: ...
    def increment_active_connections(self, peer_id) -> None: ...
    def decrement_active_connections(self, peer_id) -> None: ...
    def set_circuit_breaker_state(self, peer_id, state) -> None: ...
    def start_exposition_endpoint(self, port=9090, addr="0.0.0.0") -> None: ...
```

| Method | Description |
|---|---|
| `record_request(capability, status)` | Record a request counter increment with capability and status labels. |
| `record_auth_decision(peer_id, capability, decision)` | Record an authorization decision. |
| `record_error(error_type, capability)` | Record an error counter increment. |
| `time_request(capability, status)` | Context manager that records request duration. |
| `time_auth_check(peer_id, capability)` | Context manager that records authorization check duration. |
| `increment_active_connections(peer_id)` | Increment the active connections gauge for a peer. |
| `decrement_active_connections(peer_id)` | Decrement the active connections gauge for a peer. |
| `set_circuit_breaker_state(peer_id, state)` | Set the circuit breaker state gauge for a peer. |
| `start_exposition_endpoint(port, addr)` | Start a Prometheus metrics exposition HTTP endpoint. |

---

### `TracingProvider`

OpenTelemetry-compatible distributed tracing for agent operations.

```python
class TracingProvider:
    def __init__(self, agent_name, service_version="1.0.0", otlp_endpoint=None, enabled=True): ...
    def trace_incoming_request(self, capability, caller_id, context=None) -> ContextManager: ...
    def trace_outgoing_call(self, target_agent, capability) -> ContextManager: ...
    def trace_auth_check(self, peer_id, capability, direction) -> ContextManager: ...
```

| Parameter | Type | Default | Description |
|---|---|---|---|
| `agent_name` | `str` | *(required)* | Name of the agent for trace identification. |
| `service_version` | `str` | `"1.0.0"` | Version string for the service. |
| `otlp_endpoint` | `Optional[str]` | `None` | OTLP collector endpoint. If `None`, traces are not exported. |
| `enabled` | `bool` | `True` | Whether tracing is enabled. |

| Method | Description |
|---|---|
| `trace_incoming_request(capability, caller_id, context)` | Context manager that creates a span for an incoming request. |
| `trace_outgoing_call(target_agent, capability)` | Context manager that creates a span for an outgoing agent call. |
| `trace_auth_check(peer_id, capability, direction)` | Context manager that creates a span for an authorization check. |

---

## Exceptions (`agentweave.exceptions`)

All AgentWeave exceptions inherit from `AgentWeaveError` and carry structured details for programmatic error handling.

```python
class AgentWeaveError(Exception):
    def __init__(self, message: str, details: dict = None): ...
    message: str
    details: dict
```

### Exception Hierarchy

| Exception | Parent | Description |
|---|---|---|
| `AgentWeaveError` | `Exception` | Base exception for all SDK errors. |
| `IdentityError` | `AgentWeaveError` | Identity provider failures. |
| `SVIDError` | `IdentityError` | SVID-specific errors (expired, invalid, unavailable). |
| `AuthorizationError` | `AgentWeaveError` | Authorization check failures. |
| `PolicyEvaluationError` | `AuthorizationError` | OPA policy evaluation errors. |
| `TransportError` | `AgentWeaveError` | Transport and connectivity errors. |
| `PeerVerificationError` | `TransportError` | mTLS peer certificate verification failures. |
| `ConfigurationError` | `AgentWeaveError` | Invalid or missing configuration. |
| `A2AProtocolError` | `AgentWeaveError` | A2A protocol-level errors (malformed messages, unknown methods). |

### Usage

All exceptions carry a structured `details` dict for programmatic inspection:

```python
try:
    await agent.start()
except ConfigurationError as e:
    print(e.message)   # Human-readable
    print(e.details)   # {"environment": "production", "rule": "default_action"}
```

---

## Testing Utilities (`agentweave.testing`)

Mock implementations for local development and testing without external infrastructure (SPIRE, OPA, network).

```python
from agentweave.testing import (
    MockIdentityProvider,       # Self-signed certs, no SPIRE needed
    MockAuthorizationProvider,  # Rule-based auth, no OPA needed
    MockTransport,              # Mock HTTP, no network needed
    PolicySimulator,            # Local Rego evaluation (needs OPA CLI)
)
```

| Class | Description |
|---|---|
| `MockIdentityProvider` | Generates self-signed certificates and SPIFFE IDs for testing. No SPIRE agent required. |
| `MockAuthorizationProvider` | In-memory rule-based authorization. No OPA server required. |
| `MockTransport` | Mock HTTP transport that simulates agent-to-agent communication without network access. |
| `PolicySimulator` | Evaluates Rego policies locally using the OPA CLI. Requires the `opa` binary to be installed. |
