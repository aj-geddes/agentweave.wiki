# Architecture

## System Overview

AgentWeave is a Python SDK (v1.0.0, Python >=3.11) for building secure, cross-cloud AI agents with cryptographic identity and automatic authorization. The core design principle is: **"The secure path is the only path."** Developers cannot bypass security -- it is enforced at every layer of the stack by default.

---

## Layered Architecture

AgentWeave is organized into six distinct layers. Each layer has a single responsibility and communicates only with its immediate neighbors.

```
┌─────────────────────────────────────────┐
│         Application Layer               │
│  (Your Agent Code + @capability)        │
├─────────────────────────────────────────┤
│         SDK Layer (AgentWeave)          │
│  BaseAgent → SecureAgent                │
│  AgentConfig, RequestContext            │
├─────────────────────────────────────────┤
│      Communication Layer (A2A)          │
│  AgentCard, TaskManager, JSON-RPC 2.0   │
├─────────────────────────────────────────┤
│      Authorization Layer (OPA)          │
│  AuthorizationProvider, PolicyEval      │
├─────────────────────────────────────────┤
│       Identity Layer (SPIFFE)           │
│  IdentityProvider, SVID, TrustBundle    │
├─────────────────────────────────────────┤
│       Transport Layer (mTLS)            │
│  SecureChannel, ConnectionPool,         │
│  CircuitBreaker, RetryPolicy            │
└─────────────────────────────────────────┘
```

**Application Layer** -- Your agent code. You subclass `SecureAgent`, decorate methods with `@capability`, and let the SDK handle everything below.

**SDK Layer** -- The `BaseAgent` and `SecureAgent` classes, Pydantic-based `AgentConfig`, and per-request `RequestContext`. This layer wires all lower layers together.

**Communication Layer (A2A)** -- Implements the Agent-to-Agent protocol over JSON-RPC 2.0. Handles Agent Card publishing, task lifecycle management, and message routing.

**Authorization Layer (OPA)** -- Evaluates every request against OPA policies written in Rego. Default deny in production.

**Identity Layer (SPIFFE)** -- Provides cryptographic workload identity via SPIFFE SVIDs (X.509 certificates). Manages SVID rotation and trust bundles.

**Transport Layer (mTLS)** -- All network communication flows through mTLS channels with connection pooling, circuit breaking, and retry policies.

---

## Component Overview

```
agentweave/
├── __init__.py          # Public API exports (SecureAgent, capability, etc.)
├── config.py            # Pydantic configuration with security validation
├── exceptions.py        # Structured exception hierarchy
├── agent.py             # BaseAgent and SecureAgent classes
├── decorators.py        # @capability, @requires_peer, @audit_log
├── context.py           # RequestContext per-request metadata
├── identity/            # SPIFFE identity layer
│   ├── base.py          # IdentityProvider ABC
│   ├── spiffe.py        # SPIFFEIdentityProvider (production)
│   └── mtls.py          # StaticMTLSProvider, EnvironmentMTLSProvider
├── authz/               # OPA authorization
│   ├── base.py          # AuthorizationProvider ABC, AllowAllProvider
│   └── opa.py           # OPAAuthorizationProvider with circuit breaker
├── transport/           # mTLS transport
│   ├── channel.py       # SecureChannel (httpx + mTLS)
│   ├── pool.py          # ConnectionPool with health checks
│   ├── circuit.py       # CircuitBreaker (closed/open/half-open)
│   └── retry.py         # RetryPolicy with exponential backoff
├── comms/a2a/           # A2A protocol
│   ├── card.py          # AgentCard (/.well-known/agent.json)
│   ├── task.py          # Task lifecycle and TaskManager
│   ├── server.py        # FastAPI A2A server
│   └── client.py        # A2A client with mTLS
├── observability/       # Monitoring
│   ├── metrics.py       # Prometheus metrics
│   ├── tracing.py       # OpenTelemetry tracing
│   └── logging.py       # Structured JSON logging
├── cli/                 # CLI tools
│   ├── main.py          # Click CLI commands
│   └── utils.py         # Output formatting
└── testing/             # Test utilities
    ├── mocks.py         # MockIdentityProvider, MockAuthorizationProvider
    ├── fixtures.py      # Pytest fixtures
    ├── transport.py     # MockTransport
    └── policy.py        # PolicySimulator
```

---

## Data Flow: Incoming Request

When an external agent sends a request to your agent, the following sequence executes:

```
External Agent
      │
      ▼
┌─────────────┐
│  Transport   │ 1. Request arrives over mTLS (TLS 1.3)
│  Layer       │ 2. Peer certificate extracted → SPIFFE ID
└──────┬──────┘
       ▼
┌─────────────┐
│  AuthZ      │ 3. OPA queried with caller SPIFFE ID,
│  Layer       │    target capability, and action
└──────┬──────┘
       ▼
┌─────────────┐
│  SDK        │ 4. RequestContext created with caller_id,
│  Layer       │    task_id, and timestamp
└──────┬──────┘
       ▼
┌─────────────┐
│  Application │ 5. @capability method invoked with context
│  Layer       │
└──────┬──────┘
       ▼
┌─────────────┐
│  Observ.     │ 6. Response returned over mTLS
│  Layer       │ 7. Metrics recorded, trace span closed,
└─────────────┘    audit log written
```

**Step-by-step:**

1. The request arrives over a mutually authenticated TLS 1.3 connection.
2. The transport layer extracts the peer certificate and resolves the caller's SPIFFE ID from the X.509 URI SAN.
3. The authorization layer queries OPA with the caller's SPIFFE ID, the target capability, and the requested action. If the policy decision is "deny," the request is rejected immediately.
4. If authorized, a `RequestContext` is created containing the caller ID, task ID, and timestamp.
5. The matching `@capability` method is invoked with the context and payload.
6. The response is serialized and returned over the same mTLS connection.
7. Prometheus metrics are recorded, the OpenTelemetry trace span is closed, and a structured audit log entry is written.

---

## Data Flow: Outgoing Call

When your agent needs to call another agent:

```
Your Agent Code
      │
      ▼
┌─────────────┐
│  SDK        │ 1. call_agent(target_spiffe_id, capability, payload)
│  Layer       │
└──────┬──────┘
       ▼
┌─────────────┐
│  Transport   │ 2. SecureChannel acquired from ConnectionPool
│  Layer       │
└──────┬──────┘
       ▼
┌─────────────┐
│  A2A        │ 3. Agent Card fetched from target's
│  Layer       │    /.well-known/agent.json
│              │ 4. JSON-RPC 2.0 request sent to
│              │    /.well-known/a2a/tasks/send
└──────┬──────┘
       ▼
┌─────────────┐
│  Resilience  │ 5. RetryPolicy wraps call (exponential backoff)
│  Layer       │ 6. CircuitBreaker monitors failures
└──────┬──────┘
       ▼
   Response parsed as Task with state machine
```

**Step-by-step:**

1. Your agent code calls `call_agent(target_spiffe_id, capability, payload)`.
2. A `SecureChannel` is acquired from the `ConnectionPool`, already configured with your agent's mTLS credentials.
3. The target agent's Agent Card is fetched from `/.well-known/agent.json` to discover available capabilities and endpoints.
4. A JSON-RPC 2.0 request is constructed and sent to `/.well-known/a2a/tasks/send`.
5. The `RetryPolicy` wraps the call with exponential backoff for transient failures.
6. The `CircuitBreaker` monitors failure rates and opens the circuit if the target is unhealthy.
7. The response is parsed as a `Task` object with a state machine tracking its lifecycle.

---

## Security Architecture

AgentWeave implements a zero-trust security model. There are no API keys, no shared secrets, and no passwords anywhere in the system.

### Four Pillars

| Pillar | Mechanism | Description |
|--------|-----------|-------------|
| **Identity** | SPIFFE SVIDs | Every workload receives a SPIFFE SVID -- an X.509 certificate encoding the workload's identity as a URI (e.g., `spiffe://example.org/agent/weather`). SVIDs are automatically rotated before expiry. |
| **Authentication** | Mutual TLS | Every connection is mutually authenticated. Both the client and server present and verify X.509 certificates. There is no unauthenticated path. |
| **Authorization** | OPA Policies | Every request is evaluated against Rego policies in OPA. The caller's SPIFFE ID, the target capability, and the action are inputs to the policy decision. Production requires default deny. |
| **Audit** | Structured Logging | Every authorization decision, every capability invocation, and every error is logged with correlation IDs linking the full request trace. |

### Trust Flow

```
SPIRE Server
     │
     ├── Issues SVIDs to workloads
     ├── Maintains trust bundles
     │
     ▼
Agent A ◄──── mTLS ────► Agent B
     │                        │
     ▼                        ▼
  OPA (local)             OPA (local)
  Policy eval             Policy eval
```

---

## Exception Hierarchy

All SDK exceptions inherit from a single base class, enabling structured error handling:

```
AgentWeaveError (base)
├── IdentityError
│   └── SVIDError
├── AuthorizationError
│   └── PolicyEvaluationError
├── TransportError
│   └── PeerVerificationError
├── ConfigurationError
└── A2AProtocolError
```

Each exception carries structured metadata (error codes, context) suitable for logging and programmatic handling.

---

## Configuration Architecture

AgentWeave uses Pydantic-based configuration with `frozen=True` (immutable after creation).

### Configuration Sources

Configuration can be provided via:
- **YAML file** -- passed to the CLI or loaded programmatically
- **Environment variables** -- prefixed with `AGENTWEAVE_` (e.g., `AGENTWEAVE_TRUST_DOMAIN`)

### Security Validation Rules

The following rules are enforced at startup and cannot be bypassed:

| Rule | Scope | Requirement |
|------|-------|-------------|
| Default deny | Production | `default_action` must be `"deny"` |
| No allow-all | Production | Authorization provider cannot be `"allow-all"` |
| Strict peer verification | Production | `peer_verification` must be `"strict"` |
| TLS minimum version | All environments | TLS min version must be 1.2 or 1.3 |
| Audit enabled | Production | Audit logging must be enabled |

A configuration that violates any of these rules will raise a `ConfigurationError` at startup, before any agent code runs.

---

## Deployment Architecture Patterns

### 1. Sidecar Model (Recommended)

Each pod runs the agent alongside a SPIRE Agent sidecar and an OPA sidecar. This provides the strongest isolation and is the recommended production pattern.

```
┌──────────────────────────────┐
│           Pod                │
│  ┌────────┐  ┌───────────┐  │
│  │  Your  │  │  SPIRE    │  │
│  │  Agent │  │  Agent    │  │
│  └────┬───┘  └─────┬─────┘  │
│       │             │        │
│  ┌────┴─────────────┴────┐   │
│  │        OPA Sidecar    │   │
│  └───────────────────────┘   │
└──────────────────────────────┘
```

- SPIRE Agent provides SVIDs via the Workload API (Unix domain socket)
- OPA evaluates policies locally with sub-millisecond latency
- No network calls required for identity or authorization

### 2. DaemonSet Model

A shared SPIRE Agent runs as a DaemonSet on each Kubernetes node, serving all pods on that node.

```
┌─────────── Node ──────────────┐
│  ┌────────┐    ┌────────┐     │
│  │ Agent  │    │ Agent  │     │
│  │ Pod A  │    │ Pod B  │     │
│  └───┬────┘    └───┬────┘     │
│      │             │          │
│  ┌───┴─────────────┴──────┐   │
│  │   SPIRE Agent (shared) │   │
│  └────────────────────────┘   │
└───────────────────────────────┘
```

- Lower resource overhead (one SPIRE Agent per node instead of per pod)
- Suitable for environments with many small agents on fewer nodes

### 3. Centralized OPA

A central OPA cluster serves policy decisions for all agents across the deployment.

```
┌────────┐    ┌────────┐    ┌────────┐
│ Agent  │    │ Agent  │    │ Agent  │
│ Pod A  │    │ Pod B  │    │ Pod C  │
└───┬────┘    └───┬────┘    └───┬────┘
    │             │             │
    └─────────────┼─────────────┘
                  ▼
         ┌───────────────┐
         │  OPA Cluster  │
         │  (centralized)│
         └───────────────┘
```

- Centralized policy management and updates
- Adds network latency to authorization decisions
- Requires high availability for the OPA cluster (it becomes a critical dependency)
