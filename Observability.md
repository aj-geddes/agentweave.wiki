# Observability

## Overview

AgentWeave provides built-in observability through three pillars: Prometheus metrics, OpenTelemetry distributed tracing, and structured logging with audit trails.

## Metrics (Prometheus)

Class: `MetricsCollector`

```python
MetricsCollector(agent_name, registry=None, enabled=True)
```

### Counters

| Metric | Labels | Description |
|--------|--------|-------------|
| `agentweave_requests_total` | agent_name, capability, status | Total requests received |
| `agentweave_auth_decisions_total` | agent_name, peer_id, capability, decision | Authorization decisions |
| `agentweave_errors_total` | agent_name, error_type, capability | Total errors |

### Histograms

| Metric | Labels | Buckets | Description |
|--------|--------|---------|-------------|
| `agentweave_request_duration_seconds` | agent_name, capability, status | 5ms-10s | Request processing time |
| `agentweave_auth_check_duration_seconds` | agent_name, peer_id, capability | 1ms-1s | Auth check time |

### Gauges

| Metric | Labels | Description |
|--------|--------|-------------|
| `agentweave_active_connections` | agent_name, peer_id | Active connections count |
| `agentweave_circuit_breaker_state` | agent_name, peer_id | CB state (0=closed, 1=open, 2=half-open) |

### Recording Methods

```python
metrics.record_request(capability="search", status="success")
metrics.record_auth_decision(peer_id="spiffe://...", capability="search", decision="allow")
metrics.record_error(error_type="transport_error", capability="search")

# Timing context managers
with metrics.time_request(capability="search", status="success"):
    # process request
    pass

with metrics.time_auth_check(peer_id="spiffe://...", capability="search"):
    # check authorization
    pass

# Connection tracking
metrics.increment_active_connections(peer_id="spiffe://...")
metrics.decrement_active_connections(peer_id="spiffe://...")
metrics.set_circuit_breaker_state(peer_id="spiffe://...", state="open")
```

### Exposition

```python
metrics.start_exposition_endpoint(port=9090, addr="0.0.0.0")
```

Configuration:

```yaml
observability:
  metrics:
    enabled: true
    port: 9090
    path: /metrics
```

## Tracing (OpenTelemetry)

Class: `TracingProvider`

```python
TracingProvider(agent_name, service_version="1.0.0", otlp_endpoint=None, enabled=True)
```

### Span Types

**Incoming Request Spans** (SERVER kind):

```python
with tracer.trace_incoming_request(capability="search", caller_id="spiffe://...", context={}):
    # handle request
    pass
```

Span name: `handle_{capability}`, attributes: agent.name, agent.capability, agent.caller.spiffe_id

**Outgoing Call Spans** (CLIENT kind):

```python
with tracer.trace_outgoing_call(target_agent="spiffe://...", capability="search") as (span, carrier):
    # carrier dict used as request headers for trace propagation
    response = await client.call(target, headers=carrier)
```

Span name: `call_{capability}`, includes W3C Trace Context injection

**Authorization Check Spans** (INTERNAL kind):

```python
with tracer.trace_auth_check(peer_id="spiffe://...", capability="search", direction="inbound") as span:
    decision = await authz.check(...)
    span.set_attribute("auth.decision", str(decision.allowed))
```

### W3C Trace Context

Automatic propagation of `traceparent` and `tracestate` headers across agent calls.

Configuration:

```yaml
observability:
  tracing:
    enabled: true
    exporter: otlp              # otlp | jaeger | zipkin
    endpoint: "http://localhost:4318"
    service_name: my-agent
    sample_rate: 1.0
```

## Structured Logging

Class: `StructuredLogger`

Features:
- JSON or text format
- Correlation with trace IDs
- Caller information (file, line, function)
- Configurable log levels

Log fields:

```json
{
  "timestamp": "2024-01-15T10:30:00Z",
  "level": "INFO",
  "logger": "agentweave.agent",
  "message": "Request processed",
  "agent_name": "search-agent",
  "trace_id": "abc123...",
  "span_id": "def456...",
  "caller": "agent.py:142",
  "extra": {}
}
```

Configuration:

```yaml
observability:
  logging:
    level: INFO                # DEBUG | INFO | WARN | ERROR
    format: json               # json | text
    output: stdout             # stdout | stderr | file://path
    include_caller: true
    include_trace_id: true
```

## Audit Trail

Specialized audit logging for security-critical events.

Events logged:
- Authorization decisions (allow/deny)
- Identity operations (SVID rotation, trust bundle fetch)
- Connection events (peer verification, TLS handshake)
- Capability invocations (with @audit_log decorator)

Audit entry:

```json
{
  "timestamp": "2024-01-15T10:30:00Z",
  "audit_id": "uuid",
  "event_type": "authorization_decision",
  "caller_id": "spiffe://...",
  "resource": "spiffe://...",
  "action": "search",
  "decision": "allow",
  "policy_id": "agentweave.authz",
  "duration_ms": 2.5
}
```

Destinations: stdout, file, syslog, HTTP endpoint

## Dashboard Integration

Recommended stack:
- **Prometheus** - Metrics collection and alerting
- **Grafana** - Dashboards and visualization
- **Jaeger/Tempo** - Distributed trace viewing
- **ELK/Loki** - Log aggregation and search
