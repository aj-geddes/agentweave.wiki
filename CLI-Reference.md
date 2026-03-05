# CLI Reference

## Overview

AgentWeave provides a CLI built with Click and Rich for agent management, configuration validation, and debugging.

Entry point: `agentweave` (installed via pip)

## Commands

### `agentweave validate <config_file>`

Validate agent configuration YAML.

Checks performed:
- YAML syntax validation
- Required sections: agent, identity, authorization, transport, server
- Agent name and trust_domain present
- Identity provider connectivity (SPIFFE socket path for Unix sockets)
- Authorization provider connectivity (OPA endpoint HTTP health)
- Security: peer_verification not "none", TLS min version 1.2+

Output: Configuration summary table with agent details, providers, port, security settings.

```bash
$ agentweave validate config.yaml
# Outputs configuration summary or errors
```

### `agentweave card generate <config_file>`

Generate Agent Card JSON per A2A protocol.

Options:
- `--output, -o <file>` - Write to file (default: stdout)

Output: JSON with agent metadata, capabilities, authentication schemes, extensions.

```bash
$ agentweave card generate config.yaml -o agent-card.json
```

### `agentweave serve <config_file>`

Start the agent server.

Options:
- `--host <addr>` - Override bind address from config
- `--port <port>` - Override bind port from config

Steps:
1. Load and validate configuration
2. Initialize SPIFFE identity provider
3. Initialize OPA policy enforcer
4. Initialize transport layer
5. Start A2A server (FastAPI + Uvicorn)
6. Register signal handlers for graceful shutdown

```bash
$ agentweave serve config.yaml --port 9443
```

### `agentweave ping <spiffe_id>`

Verify connectivity to target agent.

Options:
- `--config, -c <file>` - Agent configuration for identity
- `--timeout, -t <seconds>` - Timeout (default: 5.0)

Features:
- SPIFFE ID format validation
- SVID fetching from SPIRE
- mTLS connection to target
- Agent Card retrieval
- Latency measurement

```bash
$ agentweave ping spiffe://example.com/agent/search -c config.yaml
```

### `agentweave authz check`

Query OPA for authorization decisions.

Required options:
- `--caller <spiffe_id>` - Caller SPIFFE ID
- `--callee <spiffe_id>` - Callee SPIFFE ID
- `--action <name>` - Capability being invoked

Optional:
- `--opa-endpoint <url>` - OPA server (default: http://localhost:8181)
- `--policy-path <path>` - Policy location (default: agentweave/authz)

```bash
$ agentweave authz check \
    --caller spiffe://example.com/agent/orchestrator \
    --callee spiffe://example.com/agent/search \
    --action search
# Output: ALLOWED or DENIED with reason and full OPA response
```

### `agentweave health <url>`

Check agent health endpoint.

Options:
- `--timeout, -t <seconds>` - Timeout (default: 5.0)

```bash
$ agentweave health https://localhost:8443
# Output: Health JSON with uptime and diagnostics
```

## CLI Utilities

### Output Formatting (via Rich)

- `success(msg)` - Green checkmark
- `error(msg)` - Red X (stderr)
- `warning(msg)` - Yellow triangle
- `info(msg)` - Blue info icon
- `print_json(data, title)` - Syntax-highlighted JSON panel
- `print_table(data, columns, title)` - Rich table
- `print_key_value(data, title)` - Key-value pairs

### Helper Functions

- `validate_spiffe_id(id)` - Validates `spiffe://trust-domain/path` format
- `format_duration(seconds)` - Human-readable time (us, ms, s, m:s)
- `format_bytes(count)` - Human-readable size (B, KB, MB, GB)
- `load_config(path)` - Load YAML with error handling
- `confirm(msg, default)` - Interactive confirmation
