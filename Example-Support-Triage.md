# Customer Support Triage System

> Intelligent ticket routing with specialist agents and security-scoped access

---

## Real-World Scenario

Consider a mid-size SaaS company -- a cloud infrastructure monitoring provider along the lines of Datadog or PagerDuty -- processing roughly 50,000 customer support tickets per month. Tickets fall into three broad domains: billing (invoice disputes, refund requests, subscription changes), technical (API errors, performance degradation, certificate failures), and account management (lockouts, permission changes, MFA resets). Before automation, Level-1 support agents manually read each ticket, decided which specialist queue it belonged to, and forwarded it. This manual triage introduced an average 4-hour routing delay and a 15% misrouting rate: billing disputes were regularly sent to engineering, and account lockouts ended up in the billing queue, where they sat unattended until someone noticed.

The consequences were measurable. Median time-to-resolution (MTTR) hovered around 18 hours. Customer satisfaction (CSAT) scores dropped 12 points over two quarters. Worse, the manual process created compliance exposure. Under SOC 2 Type II, the company must demonstrate that access to customer financial data is restricted to personnel (and systems) with a legitimate business need. Under PCI-DSS requirements for handling payment card data, billing operations must be isolated from engineering systems. Manual routing offered no cryptographic proof that a ticket containing credit card details was never visible to an engineer with production-log access.

AgentWeave solves both the efficiency and the compliance problem. The triage system in this example deploys four agents, each with a unique SPIFFE identity and narrowly scoped authorization policy. The TriageAgent classifies incoming tickets using keyword analysis with confidence scoring and routes them to the correct specialist via `call_agent()`. Each specialist -- BillingAgent, TechnicalAgent, AccountAgent -- can only be invoked by the TriageAgent, enforced by OPA policy evaluated against SPIFFE IDs at every call boundary. A BillingAgent cannot read production error logs. A TechnicalAgent cannot initiate refunds. An AccountAgent cannot look up invoice history. These boundaries are not conventions or role labels -- they are cryptographic facts verified by mTLS on every request.

Deploying this system reduces average routing time from 4 hours to under 200 milliseconds, eliminates misrouting for tickets with clear keyword signals, and produces a complete audit trail mapping every ticket to the exact agent identity that handled it. For the compliance team, the OPA policy file becomes a machine-readable access control matrix that auditors can review directly, and the SPIFFE trust domain ensures that no agent outside `support.example` can submit or handle tickets.

---

## Architecture

```
                         +-----------------------------------------+
                         |          support.example trust domain    |
                         |                                         |
                         |         +---------------------+         |
    [Customer Ticket] -------->    |   TriageAgent       |         |
    via submit_ticket    |         |   spiffe://support.  |         |
                         |         |   example/agent/     |         |
                         |         |   triage             |         |
                         |         +----+------+-----+---+         |
                         |              |      |     |             |
                         |     classify & route via call_agent()   |
                         |              |      |     |             |
                         |   +----------+  +---+---+ +-----------+ |
                         |   v             v       v             | |
                         | +------------+ +--------+ +----------+| |
                         | |  Billing   | |Technical| | Account  || |
                         | |  Agent     | |  Agent  | |  Agent   || |
                         | |  spiffe:// | | spiffe: | | spiffe://|| |
                         | |  .../agent/| | //.../  | | .../agent|| |
                         | |  billing   | | agent/  | | /account || |
                         | |            | |technical| |          || |
                         | +-----+------+ +----+----+ +----+-----+| |
                         |       |             |            |      |
                         |  refund_review  error_logs  account_unlock
                         |  invoice_lookup performance  access_review
                         |  general_billing certificates mfa_reset
                         |                                         |
                         +-----------------------------------------+

    OPA Policy enforces:
    - Only TriageAgent can call specialists (handle_ticket)
    - Specialists CANNOT call each other
    - Only agents in support.example can submit tickets
    - External agents are denied by default
```

Each agent runs as an independent workload with its own SPIFFE SVID (X.509 certificate). Communication between agents uses mTLS -- the transport layer verifies the peer certificate against the trust bundle before any application-level authorization check occurs.

---

## How It Works

### Ticket Classification

The TriageAgent classifies tickets using a keyword-matching algorithm. Three keyword lists define the categories:

```python
CLASSIFICATION_RULES = {
    "billing": [
        "invoice", "payment", "charge", "refund", "subscription",
        "pricing", "bill", "credit", "cost", "fee",
    ],
    "technical": [
        "error", "bug", "crash", "slow", "api", "integration",
        "timeout", "500", "connection", "deploy", "certificate",
    ],
    "account": [
        "password", "login", "access", "permission", "role",
        "user", "profile", "settings", "mfa", "locked",
    ],
}
```

The `_classify` method concatenates the ticket subject and description, converts to lowercase, then counts how many keywords from each category appear in the text. The category with the most matches wins. Confidence is computed as:

```
confidence = matches_in_best_category / total_matches_across_all_categories
```

This produces a value between 0.0 and 1.0. A confidence of 1.0 means every matched keyword belongs to a single category. A confidence of 0.5 means the ticket's keywords are split evenly between two categories.

**Worked examples:**

| Ticket Subject | Description | Matches | Category | Confidence |
|----------------|-------------|---------|----------|------------|
| "Invoice discrepancy" | "I was charged twice on my last invoice for the premium plan" | billing: 2 (`invoice`, `charge`), technical: 0, account: 0 | billing | 1.0 |
| "Refund and error" | "I need a refund because of an error" | billing: 1 (`refund`), technical: 1 (`error`), account: 0 | billing | 0.5 |
| "General inquiry" | "What features does the enterprise plan include?" | billing: 0, technical: 0, account: 0 | general | 0.0 |
| "API returning 500 errors" | "Our integration is getting 500 errors on the /api/v2/agents endpoint" | billing: 0, technical: 4 (`error`, `500`, `api`, `integration`), account: 0 | technical | 1.0 |

When no keywords match any category, the ticket is classified as `general` with confidence 0.0 and placed in the general queue without specialist routing. This is a deliberate design choice: uncertain tickets are not force-routed to a random specialist.

### Agent Routing

After classification, the TriageAgent maps the category to a SPIFFE ID using the `SPECIALIST_ROUTES` dictionary:

```python
SPECIALIST_ROUTES = {
    "billing":   "spiffe://support.example/agent/billing",
    "technical": "spiffe://support.example/agent/technical",
    "account":   "spiffe://support.example/agent/account",
}
```

Routing uses `self.call_agent()`, an inherited method from `SecureAgent` that performs the following sequence:

1. **Authorization check** -- OPA evaluates whether the caller SPIFFE ID (`spiffe://support.example/agent/triage`) is permitted to invoke `handle_ticket` on the target SPIFFE ID.
2. **mTLS connection** -- The transport layer establishes (or reuses from the connection pool) a mutual TLS connection to the target agent, using the caller's SVID as the client certificate.
3. **A2A task dispatch** -- The task payload is sent as a JSON-RPC 2.0 request conforming to the A2A protocol.
4. **Response** -- The specialist's response is returned to the TriageAgent, which bundles it into the ticket submission result.

```python
specialist_result = await self.call_agent(
    target=SPECIALIST_ROUTES[category],
    task_type="handle_ticket",
    payload={
        "ticket_id": ticket_id,
        "subject": subject,
        "description": description,
        "customer_id": customer_id,
        "priority": priority,
        "category": category,
    },
)
```

The key security property: routing targets are SPIFFE IDs, not hostnames or IP addresses. Even if network topology changes (agents move between clouds, pods reschedule), the identity-based routing remains valid as long as each workload holds a valid SVID for its assigned SPIFFE ID.

### Specialist Agents

Each specialist agent extends `SecureAgent` and exposes a single `handle_ticket` capability decorated with `@capability("handle_ticket")` and `@audit_log()`.

**BillingAgent** (`spiffe://support.example/agent/billing`)

- **Actions**: `refund_review` (initiates refund review workflow), `invoice_lookup` (retrieves invoice history for the customer), `general_billing` (fallback assignment to billing team).
- **Data access**: Customer billing records, invoice history, subscription details.
- **Security boundary**: Cannot access production error logs, cannot unlock accounts, cannot reset MFA. The OPA policy does not grant the billing agent permission to call any other specialist or any capability outside `handle_ticket`.
- **Example**: A customer submits "Please refund my last invoice -- I was double-charged." The BillingAgent detects both `refund` and `invoice` in the description, queues a `refund_review` action and completes an `invoice_lookup`, then returns an estimated resolution time of 24 hours (or 4 hours for urgent priority).

```python
# BillingAgent response for a refund + invoice ticket
{
    "ticket_id": "TKT-00001",
    "handler": "billing_agent",
    "status": "processing",
    "actions": [
        {"type": "refund_review", "status": "initiated",
         "note": "Refund request queued for review"},
        {"type": "invoice_lookup", "status": "completed",
         "note": "Retrieved invoice history for customer CUST001"},
    ],
    "estimated_resolution": "24 hours",
}
```

**TechnicalAgent** (`spiffe://support.example/agent/technical`)

- **Actions**: `error_logs` (reviews recent error logs), `performance` (runs performance diagnostics), `certificates` (checks certificate validity and chain), `general` (fallback assignment to engineering).
- **Data access**: Application logs, performance metrics, TLS certificate metadata.
- **Security boundary**: Cannot issue refunds, cannot access billing data, cannot modify account credentials. The agent has no pathway to invoke billing or account capabilities.
- **Example**: A customer reports "The API is slow and requests are hitting a timeout." The TechnicalAgent detects `slow` and `timeout`, runs performance diagnostics, and assigns medium severity (or high if the ticket priority is `urgent`).

```python
# TechnicalAgent response for a performance issue
{
    "ticket_id": "TKT-00006",
    "handler": "technical_agent",
    "status": "investigating",
    "diagnostics": [
        {"check": "performance",
         "result": "Running performance diagnostics"},
    ],
    "severity": "medium",
}
```

**AccountAgent** (`spiffe://support.example/agent/account`)

- **Actions**: `account_unlock` (pending identity verification), `access_review` (reviews permission grants), `mfa_reset` (pending manager approval), `general_account` (fallback assignment to account management).
- **Data access**: User profiles, access control lists, MFA configuration.
- **Security boundary**: Cannot access billing data, cannot read production logs, cannot issue refunds. The agent sets a `security_review_required` flag when sensitive keywords (`password`, `mfa`, `locked`, `access`) are detected, ensuring that high-risk account operations are flagged for human review.
- **Example**: A customer reports "I lost my phone and need to reset MFA." The AccountAgent detects `mfa`, creates an `mfa_reset` action with status `pending_verification`, and marks `security_review_required: true`. The MFA reset requires manager approval before execution.

```python
# AccountAgent response for an MFA reset
{
    "ticket_id": "TKT-00009",
    "handler": "account_agent",
    "status": "processing",
    "actions": [
        {"type": "mfa_reset", "status": "pending_verification",
         "note": "MFA reset requires manager approval"},
    ],
    "security_review_required": True,
}
```

### Error Handling and Fallback

The system handles failure at multiple levels:

**No category match.** When the classifier finds zero keyword matches across all categories, the ticket is assigned category `general` with confidence 0.0. Since `general` is not in `SPECIALIST_ROUTES`, the ticket status is set to `unrouted` and placed in `general_queue` for manual handling:

```python
else:
    ticket["status"] = "unrouted"
    ticket["routed_to"] = "general_queue"
```

**Specialist routing failure.** If `call_agent()` raises an exception -- network failure, specialist unavailable, authorization denied -- the ticket status is set to `routing_failed` and the error is recorded:

```python
except Exception as e:
    ticket["status"] = "routing_failed"
    ticket["routing_error"] = str(e)
    specialist_result = {"error": f"Failed to route: {e}"}
```

The ticket is not lost. It remains in the TriageAgent's `_tickets` dictionary and can be retrieved via `get_ticket_status`. This enables retry workflows: a monitoring system can poll for `routing_failed` tickets and resubmit them.

**Transport-level resilience.** The `config.yaml` configures circuit breaking and retry at the transport layer:

```yaml
transport:
  circuit_breaker:
    failure_threshold: 3
    recovery_timeout_seconds: 15
  retry:
    max_attempts: 3
    backoff_base_seconds: 1.0
    backoff_max_seconds: 10.0
```

If a specialist agent fails three consecutive times, the circuit breaker opens for 15 seconds, preventing a flood of requests to an unhealthy service. Individual requests are retried up to 3 times with exponential backoff (1s, 2s, 4s, capped at 10s).

### Observability and Metrics

The TriageAgent tracks internal metrics exposed via the `get_metrics` capability:

```python
self._metrics = {
    "total_tickets": 0,
    "by_category": {"billing": 0, "technical": 0, "account": 0, "general": 0},
    "avg_classification_confidence": 0.0,
}
```

Every `submit_ticket` call increments `total_tickets` and the appropriate `by_category` counter. These counters enable operational dashboards showing ticket volume distribution and trends over time.

The `config.yaml` also configures full observability infrastructure:

```yaml
observability:
  metrics:
    enabled: true
    port: 9090           # Prometheus scrape endpoint
  tracing:
    enabled: true
    exporter: otlp
    endpoint: "http://localhost:4317"  # OpenTelemetry collector
  logging:
    level: INFO
    format: json          # Structured JSON logs for aggregation
```

The `@audit_log()` decorator on `submit_ticket` and each specialist's `handle_ticket` method ensures that every ticket submission and every specialist action is recorded in the audit trail with the caller's SPIFFE ID, timestamp, and action parameters. This is essential for SOC 2 audit evidence.

The `RequestContext` (accessed via `get_current_context()`) carries the caller's identity across agent boundaries, enabling end-to-end tracing of a ticket from initial submission through specialist handling.

### OPA Policy Breakdown

The authorization policy at `policies/triage.rego` implements five rules under a default-deny posture:

```rego
package agentweave.authz

import rego.v1

# Default deny - secure by default
default allow := false
```

**Rule 1: Triage can route to specialists.** Only the TriageAgent's SPIFFE ID is permitted to invoke `handle_ticket` on specialist agents. The set `specialist_agents` enumerates the three valid targets.

```rego
allow if {
    input.action == "handle_ticket"
    input.caller_spiffe_id == "spiffe://support.example/agent/triage"
    specialist_agents[input.resource_spiffe_id]
}

specialist_agents contains agent if {
    some agent in {
        "spiffe://support.example/agent/billing",
        "spiffe://support.example/agent/technical",
        "spiffe://support.example/agent/account",
    }
}
```

**Rule 2: Explicit deny for non-triage callers on specialists.** Even though the default is deny, an explicit deny rule ensures that no future rule addition could inadvertently grant a specialist the ability to call another specialist:

```rego
deny if {
    input.action == "handle_ticket"
    specialist_agents[input.resource_spiffe_id]
    input.caller_spiffe_id != "spiffe://support.example/agent/triage"
}
```

This is defense in depth. The explicit deny is a safety net against policy drift as the rule set grows.

**Rule 3: Trust-domain agents can submit tickets.** Any agent whose SPIFFE ID starts with `spiffe://support.example/` can call `submit_ticket` on the TriageAgent. This allows frontend agents, webhook receivers, or chatbot agents within the trust domain to submit tickets without needing individual rules:

```rego
allow if {
    input.action == "submit_ticket"
    startswith(input.caller_spiffe_id, "spiffe://support.example/")
}
```

**Rule 4: Trust-domain agents can query status and metrics.** Read-only operations (`get_ticket_status`, `get_metrics`) are open to all agents in the trust domain:

```rego
allow if {
    input.action in ["get_ticket_status", "get_metrics"]
    startswith(input.caller_spiffe_id, "spiffe://support.example/")
}
```

**Rule 5: Cross-domain deny.** Agents outside the `support.example` trust domain are explicitly denied. This prevents an agent from `external.com` from submitting tickets or reaching specialists:

```rego
deny if {
    caller_domain := split(input.caller_spiffe_id, "/")[2]
    caller_domain != "support.example"
}
```

The complete policy is auditable by compliance teams. Each rule maps to a specific access control requirement that can be traced back to SOC 2 CC6.1 (logical access controls) and PCI-DSS Requirement 7 (restrict access to cardholder data by business need-to-know).

---

## Running the Example

### Prerequisites

- Python >=3.11
- AgentWeave installed (`pip install -e ".[dev]"` from the repository root)

### Run the demo

The demo runs with mock providers (no SPIFFE/SPIRE or OPA infrastructure required):

```bash
cd examples/support_triage
python triage.py
```

Expected output:

```
Customer Support Triage System
==================================================

  Ticket: Invoice discrepancy
  -> Category: billing (confidence: 1.0) [CORRECT]

  Ticket: API returning 500 errors
  -> Category: technical (confidence: 1.0) [CORRECT]

  Ticket: Account locked out
  -> Category: account (confidence: 1.0) [CORRECT]

  Ticket: General inquiry
  -> Category: general (confidence: 0.0) [CORRECT]
```

### Run the tests

```bash
cd examples/support_triage
pytest test_triage.py -v
```

### Validate the configuration

```bash
agentweave validate examples/support_triage/config.yaml
```

### Run with production infrastructure

For a production deployment with real SPIFFE/SPIRE and OPA:

1. Deploy a SPIRE server and register entries for each agent SPIFFE ID.
2. Deploy an OPA server and load `policies/triage.rego`.
3. Update `config.yaml` to point to the real SPIFFE socket and OPA endpoint.
4. Start each agent as a separate workload (container, VM, or pod).

---

## Testing Walkthrough

The test suite in `test_triage.py` is organized into four test classes covering distinct concerns.

### TestClassification (6 tests)

Validates the keyword-based classification algorithm in isolation. No async calls, no agent routing -- pure unit tests of the `_classify` method.

- `test_billing_classification` -- Verifies that "Invoice issue / I need a refund for my last payment" routes to billing with positive confidence.
- `test_technical_classification` -- Verifies that "API errors / Getting timeout errors on the API endpoint" routes to technical.
- `test_account_classification` -- Verifies that "Can't login / My account is locked after failed password attempts" routes to account.
- `test_general_classification` -- Verifies that "Question / What time does the office open?" produces category `general` with confidence 0.0.
- `test_mixed_keywords_highest_wins` -- When a ticket matches multiple categories, the category with the most keyword hits wins. Verifies billing wins when billing keywords dominate.
- `test_confidence_reflects_dominance` -- A ticket with all billing keywords should produce higher confidence than a ticket split between billing and technical.

### TestSpecialistAgents (9 tests)

Validates each specialist agent's `handle_ticket` behavior in isolation. These are async tests using `pytest-asyncio`.

- **BillingAgent** (4 tests): refund detection, invoice detection, general billing fallback, and urgent priority resolution time (4 hours vs. 24 hours).
- **TechnicalAgent** (3 tests): error/500 detection, slow/timeout detection, certificate/TLS detection.
- **AccountAgent** (3 tests): locked/password detection (with `security_review_required: true`), MFA reset detection (with `security_review_required: true`), permission/access review detection.

### TestTriageRouting (5 tests)

Validates the end-to-end submit-classify-route pipeline.

- `test_submit_ticket_classifies_correctly` -- Submits a billing ticket and verifies the returned category and ticket ID format.
- `test_submit_ticket_routes_to_specialist` -- Verifies that a technical ticket achieves `status: "routed"` with a non-null specialist response.
- `test_general_ticket_goes_to_queue` -- Verifies that an unclassifiable ticket gets `status: "unrouted"` and `category: "general"`.
- `test_get_ticket_status` -- Submits a ticket, then retrieves it by ID and verifies the customer ID is preserved.
- `test_get_ticket_status_not_found` -- Requests a nonexistent ticket and verifies an error response.
- `test_metrics_increment` -- Submits two tickets (one billing, one technical) and verifies both counters increment.

### TestTriageAuthorization (6 tests)

Validates the authorization model using `MockAuthorizationProvider` with `default_allow=False`. These tests verify the logical access control matrix without requiring a running OPA server.

- `test_triage_can_route_to_billing` / `test_triage_can_route_to_technical` / `test_triage_can_route_to_account` -- The TriageAgent is authorized to call `handle_ticket` on each specialist.
- `test_billing_cannot_route_to_technical` -- Specialists cannot call each other. With no rule granting billing-to-technical access and `default_allow=False`, the request is denied.
- `test_external_cannot_access_specialists` -- An agent from `spiffe://external.com/agent/unknown` is denied access to billing.
- `test_internal_agent_can_submit_ticket` -- A frontend agent within the trust domain can submit tickets.
- `test_external_cannot_submit_ticket` -- An agent from `spiffe://external.com/agent/attacker` cannot submit tickets.

---

## Production Deployment Considerations

### Replace keyword classification with ML

The keyword-based classifier is intentionally simple for demonstration purposes. In production, replace `_classify` with a trained model (fine-tuned BERT, an LLM-based classifier, or a service like a cloud NLP API). The interface remains the same -- return `(category, confidence)` -- so the routing logic does not change. Consider adding a confidence threshold (e.g., 0.6) below which tickets are routed to human review rather than auto-assigned.

### Webhook and email ingestion

The `submit_ticket` capability accepts structured JSON. In production, add an ingestion layer that parses emails (via IMAP or a provider webhook), chat messages (Slack, Teams), and web form submissions into the `(subject, description, customer_id, priority)` format before calling `submit_ticket`.

### SLA tracking and escalation

Extend the ticket record with SLA deadlines based on priority and category. Add a background task that monitors open tickets and triggers escalation when SLA thresholds are approaching. The `get_ticket_status` and `get_metrics` capabilities already provide the foundation for this.

### Human escalation paths

Not every ticket can be resolved by automation. Add an `escalate` capability that routes tickets to a human queue when: (a) classification confidence is below threshold, (b) the specialist agent's automated action fails, or (c) the customer explicitly requests a human. The OPA policy can be extended to authorize escalation agents within the trust domain.

### Multi-region and cross-cloud

Each specialist agent can run in a different cloud or region. Because routing uses SPIFFE IDs rather than network addresses, agents can be deployed behind Tailscale mesh networking or any service mesh that supports SPIFFE identity. The `config.yaml` connection pool and circuit breaker settings should be tuned for cross-region latency.

### Audit and compliance

The `@audit_log()` decorator and structured JSON logging already produce SOC 2-ready audit trails. For PCI-DSS compliance, ensure that the BillingAgent's logs are shipped to a dedicated, access-controlled log store. The OPA policy should be version-controlled alongside the application code, with changes reviewed through pull requests.

### Scaling

The TriageAgent is stateless except for its in-memory `_tickets` dictionary. In production, replace this with a durable store (PostgreSQL, Redis, or a ticket management system like Jira or Zendesk via API). Each specialist agent is independently scalable -- deploy multiple replicas behind a load balancer, and `call_agent()` will route to any healthy instance holding the correct SPIFFE ID.

---

## Key Takeaways

1. **SPIFFE IDs as routing targets.** Agents are addressed by cryptographic identity, not by hostname or IP. This decouples routing from infrastructure topology and enables cross-cloud deployments.

2. **Hub-and-spoke authorization.** The TriageAgent is the only agent authorized to invoke specialists. Specialists cannot call each other. This pattern enforces least-privilege access and prevents lateral movement between agent domains.

3. **Default deny with explicit allow.** The OPA policy starts from `default allow := false` and adds narrow allow rules. Combined with an explicit deny for non-triage callers, this creates a defense-in-depth posture that is resilient to accidental policy expansion.

4. **Graceful degradation.** Unclassifiable tickets go to a general queue. Routing failures are recorded but do not crash the system. Circuit breakers prevent cascading failures when a specialist is unhealthy.

5. **Audit by design.** The `@audit_log()` decorator, `RequestContext` propagation, and structured logging mean that every ticket's journey -- from submission through classification to specialist handling -- is fully traceable. This is not an afterthought; it is built into the agent class hierarchy.

6. **Testable authorization model.** The `MockAuthorizationProvider` enables testing the full access control matrix without deploying OPA. Authorization logic is verified by the same CI pipeline that tests business logic.

---

## See Also

- [[Architecture]] -- System design and layered architecture
- [[Authorization]] -- OPA policy authoring guide
- [[Identity and Security]] -- SPIFFE/SPIRE setup
- [[A2A Protocol]] -- Agent-to-agent communication details
- [[Testing Guide]] -- Testing patterns and mock providers
- [[Observability]] -- Metrics, tracing, and logging configuration
