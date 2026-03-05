# Configuration Reference

## 1. Overview

AgentWeave uses YAML configuration with Pydantic validation. Configuration is immutable (frozen) after loading. Security rules are enforced at startup.

## 2. Loading Configuration

```python
# From YAML file
config = AgentConfig.from_file("config.yaml")

# From environment variables (AGENTWEAVE_ prefix)
config = AgentConfig.from_env()
```

## 3. Full Configuration Reference

```yaml
# === Agent Settings ===
agent:
  name: my-agent                      # Required. Lowercase, hyphens, underscores
  trust_domain: example.com           # Required. Valid DNS name
  description: "My secure agent"      # Optional
  version: "1.0.0"                    # Optional
  environment: development            # development | staging | production
  capabilities:
    - name: search                    # Snake_case, unique
      description: "Full-text search"
      input_modes:                    # Content types accepted
        - application/json
      output_modes:                   # Content types produced
        - application/json
      timeout_seconds: 30             # Per-capability timeout

# === Identity Configuration ===
identity:
  provider: spiffe                    # spiffe | mtls-static
  # SPIFFE provider settings:
  spiffe_endpoint: "unix:///run/spire/sockets/agent.sock"
  allowed_trust_domains:
    - example.com
    - partner.example.com
  # Static mTLS settings (dev only):
  # certificate_path: /path/to/cert.pem
  # private_key_path: /path/to/key.pem
  # ca_cert_path: /path/to/ca.pem

# === Authorization Configuration ===
authorization:
  provider: opa                       # opa | allow-all (dev only)
  opa_endpoint: "http://localhost:8181"
  policy_path: "agentweave/authz"
  default_action: deny                # deny | log-only (dev only)
  cache_ttl_seconds: 60
  audit:
    enabled: true                     # Required in production
    destinations:
      - stdout
      - "file:///var/log/agentweave/audit.log"
      - "syslog://localhost:514"
      - "http://audit-collector:8080"

# === Transport Configuration ===
transport:
  tls_min_version: "1.3"             # "1.2" | "1.3"
  peer_verification: strict           # strict | log-only (dev only)
  timeout_seconds: 30

  connection_pool:
    max_connections: 10
    idle_timeout_seconds: 60
    max_lifetime_seconds: 300

  circuit_breaker:
    failure_threshold: 5
    recovery_timeout_seconds: 30
    half_open_requests: 2

  retry:
    max_attempts: 3
    backoff_base_seconds: 1.0
    backoff_max_seconds: 30.0
    backoff_multiplier: 2.0
    retryable_status_codes: [502, 503, 504]

# === Server Configuration ===
server:
  host: "0.0.0.0"                    # Bind address
  port: 8443                         # Bind port
  protocol: a2a                      # a2a | grpc
  max_concurrent_requests: 1000
  request_timeout_seconds: 60
  graceful_shutdown_seconds: 30

# === Observability Configuration ===
observability:
  metrics:
    enabled: true
    port: 9090
    path: /metrics
    include_exemplars: false

  tracing:
    enabled: true
    exporter: otlp                   # otlp | jaeger | zipkin
    endpoint: "http://localhost:4318"
    service_name: my-agent
    sample_rate: 1.0
    headers: {}

  logging:
    level: INFO                      # DEBUG | INFO | WARN | ERROR
    format: json                     # json | text
    output: stdout                   # stdout | stderr | file://path
    include_caller: true
    include_trace_id: true
```

## 4. Environment Variable Overrides

| Variable | Config Path |
|----------|-------------|
| `AGENTWEAVE_AGENT_NAME` | agent.name |
| `AGENTWEAVE_TRUST_DOMAIN` | agent.trust_domain |
| `SPIFFE_ENDPOINT_SOCKET` | identity.spiffe_endpoint |
| `AGENTWEAVE_OPA_ENDPOINT` | authorization.opa_endpoint |
| `AGENTWEAVE_SERVER_HOST` | server.host |
| `AGENTWEAVE_SERVER_PORT` | server.port |
| `AGENTWEAVE_LOG_LEVEL` | observability.logging.level |
| `AGENTWEAVE_CONFIG_PATH` | Config file path |

## 5. Security Validation Rules

These rules are enforced at startup and cannot be bypassed:

| # | Rule | Environment | Error if Violated |
|---|------|-------------|-------------------|
| 1 | `default_action` must be `deny` | Production | Agent refuses to start |
| 2 | `provider` cannot be `allow-all` | Production | Agent refuses to start |
| 3 | `peer_verification` must be `strict` | Production | Agent refuses to start |
| 4 | `tls_min_version` must be `1.2` or `1.3` | All | Agent refuses to start |
| 5 | `audit.enabled` must be `true` | Production | Agent refuses to start |

## 6. Configuration Profiles

Support environment-specific overrides:

```
config.yaml                  # Base configuration
config.development.yaml      # Development overrides
config.staging.yaml          # Staging overrides
config.production.yaml       # Production overrides
```

## 7. Validation Command

```bash
agentweave validate config.yaml
```

Checks:

- YAML syntax
- Required sections present
- Agent name and trust domain format
- Identity provider connectivity (SPIFFE socket)
- Authorization provider connectivity (OPA HTTP)
- Security settings compliance
- Capability name uniqueness
