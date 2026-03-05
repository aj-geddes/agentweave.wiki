# A2A Protocol

## 1. Overview

AgentWeave implements the A2A (Agent-to-Agent) Protocol v1.0 for standardized agent communication. Built on JSON-RPC 2.0 over HTTPS with mTLS.

## 2. Agent Card

Served at `/.well-known/agent.json`. Advertises agent capabilities, authentication, and metadata.

Structure:

```json
{
  "name": "Search Agent",
  "description": "AI-powered search agent",
  "url": "https://search.example.com:8443",
  "version": "1.0.0",
  "capabilities": [
    {
      "name": "search",
      "description": "Full-text search",
      "input_modes": ["application/json"],
      "output_modes": ["application/json"],
      "parameters": {}
    }
  ],
  "authentication": {
    "schemes": [
      {
        "type": "spiffe",
        "metadata": {"spiffe_id": "spiffe://example.com/agent/search"}
      }
    ]
  },
  "extensions": {
    "spiffe_id": "spiffe://example.com/agent/search"
  }
}
```

Generate via CLI: `agentweave card generate config.yaml`

Key classes:

- `Capability`: name, description, input_modes, output_modes, parameters
- `AuthScheme`: type, description, metadata
- `AgentCard`: name, description, url, version, capabilities, authentication, extensions
  - `from_config()`, `to_json()`, `from_json()`, `to_dict()`, `from_dict()`
  - `get_spiffe_id()`, `has_capability(name)`, `get_capability(name)`

## 3. Task Lifecycle

State machine:

```
PENDING -> RUNNING -> COMPLETED
                   -> FAILED
          -> CANCELLED
```

Task structure:

- `id`: UUID (auto-generated)
- `type`: Capability name
- `state`: TaskState enum
- `payload`: Input data
- `messages`: Conversation history
- `result`: Output data
- `artifacts`: Output artifacts
- `error`: Error message
- `created_at`, `updated_at`: ISO timestamps
- `metadata`: Custom data

Methods: `mark_running()`, `mark_completed()`, `mark_failed()`, `mark_cancelled()`, `add_message()`, `add_artifact()`, `is_terminal()`

TaskManager: `create_task()`, `get_task()`, `update_task()`, `delete_task()`, `list_tasks()`, `wait_for_completion()`, `cleanup_completed_tasks()`

## 4. Message Format

Message has role ("user", "assistant", "system") and parts list.

MessagePart types: text, data, file, tool_use, tool_result

## 5. A2A Endpoints

| Method | Path | Purpose |
|--------|------|---------|
| GET | `/.well-known/agent.json` | Agent Card discovery |
| POST | `/.well-known/a2a/tasks/send` | Submit task (JSON-RPC 2.0) |
| GET | `/.well-known/a2a/tasks/{id}` | Get task status |
| GET | `/.well-known/a2a/tasks/{id}/stream` | Stream updates (SSE) |

## 6. JSON-RPC 2.0 Format

Request:

```json
{
  "jsonrpc": "2.0",
  "method": "tasks/send",
  "id": "req-123",
  "params": {
    "type": "search",
    "payload": {"query": "example"},
    "messages": [
      {"role": "user", "parts": [{"type": "text", "content": "Search for example"}]}
    ]
  }
}
```

Response:

```json
{
  "jsonrpc": "2.0",
  "id": "req-123",
  "result": {
    "id": "task-uuid",
    "state": "completed",
    "result": {"results": ["..."]}
  }
}
```

## 7. A2A Server (FastAPI)

Built on FastAPI with:

- CORS disabled by default, configurable `allowed_origins`
- Live authorization check on every request
- SPIFFE ID extraction from peer certificate
- Health endpoint at `/health`

## 8. A2A Client

```python
# Client usage
result = await agent.call_agent(
    target="spiffe://example.com/agent/search",
    task_type="search",
    payload={"query": "find me something"}
)
```

Client features:

- mTLS SSL context from identity provider
- Agent Card discovery and caching
- Streaming support via SSE
- Automatic retry with backoff

## 9. Streaming Support

For long-running tasks, use Server-Sent Events (SSE):

- Task submitted normally
- Client connects to stream endpoint
- Server sends progress updates as SSE events
- Client receives real-time updates

## 10. Interoperability

AgentWeave agents can communicate with:

- Other AgentWeave agents (full mTLS + SPIFFE)
- Non-AgentWeave A2A-compliant agents (with appropriate auth)
- External services via OAuth2 as an alternative auth scheme
