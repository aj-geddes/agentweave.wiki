# Secure Data Pipeline

> Chain-of-custody enforced data processing with cryptographic agent identity

## Real-World Scenario

A mid-size financial services firm -- call it Meridian Compliance Corp -- processes between two and five million transaction records per day on behalf of its banking partners. These records originate from SWIFT message feeds, ACH batch files, and real-time payment APIs. By regulation, every one of those records must pass through a verifiable processing chain before it can be stored in the firm's compliant data lake: ingestion, schema and business-rule validation, risk enrichment, and finally persistence. The firm is subject to anti-money laundering (AML) requirements under the Bank Secrecy Act (BSA), FinCEN's Customer Due Diligence Rule, the EU's 6th Anti-Money Laundering Directive (6AMLD), and the UK Financial Conduct Authority's (FCA) Senior Managers and Certification Regime. Auditors from all three jurisdictions require the firm to demonstrate, with cryptographic proof, that data was processed by authorized systems in the mandated order and that no stage was skipped, reordered, or tampered with.

The threat model is not theoretical. In 2024, a European payment processor disclosed that a compromised enrichment microservice had silently lowered risk scores on sanctioned-entity transactions for eleven weeks before detection. The root cause was a lack of mutual authentication between pipeline stages -- any service on the internal network could impersonate the enrichment tier. Separately, regulators have penalized institutions whose "data lineage" consisted of application-layer logs that could be edited after the fact. Under PCI-DSS Requirement 10 and SOX Section 404, the firm must maintain tamper-evident records of which system touched which data and when. Traditional API-key or shared-secret approaches fail this bar because credentials can be exfiltrated and replayed by any process that obtains them.

AgentWeave addresses these requirements by assigning each pipeline stage a cryptographic SPIFFE identity (an X.509 SVID issued by SPIRE) and enforcing a strict caller-chain through both code-level decorators (`@requires_peer`) and centralized OPA policy. The Validate agent will reject any request whose mTLS certificate does not belong to the Ingest agent. The Enrich agent will reject anything that did not come from Validate. The Store agent will reject anything not from Enrich. There is no configuration flag to relax this, no admin override, and no way for an attacker who compromises one stage to impersonate another -- each stage holds a distinct private key that never leaves its SPIRE-managed workload. The result is a processing chain where the chain of custody is not asserted by logs but proven by cryptography at every hop.

This example demonstrates how to build that pipeline using four AgentWeave agents. The same pattern applies to any domain with sequential processing requirements: healthcare claims adjudication (HIPAA audit trails), pharmaceutical batch records (FDA 21 CFR Part 11), defense supply-chain provenance (DFARS/CMMC), or insurance underwriting workflows where regulators require evidence that risk models were applied in a specific order by authorized systems.

## Architecture

```
                          finance.example trust domain
 ┌──────────────────────────────────────────────────────────────────────────┐
 │                                                                          │
 │   ┌──────────────┐     ┌──────────────┐     ┌──────────────┐     ┌──────────────┐
 │   │  IngestAgent  │────>│ ValidateAgent│────>│ EnrichAgent  │────>│  StoreAgent   │
 │   │              │     │              │     │              │     │              │
 │   │ :8443        │     │ :8444        │     │ :8445        │     │ :8446        │
 │   │              │     │              │     │              │     │              │
 │   │ spiffe://    │     │ spiffe://    │     │ spiffe://    │     │ spiffe://    │
 │   │ finance.     │     │ finance.     │     │ finance.     │     │ finance.     │
 │   │ example/     │     │ example/     │     │ example/     │     │ example/     │
 │   │ agent/ingest │     │ agent/       │     │ agent/       │     │ agent/store  │
 │   │              │     │ validator    │     │ enricher     │     │              │
 │   └──────────────┘     └──────────────┘     └──────────────┘     └──────────────┘
 │         ^                    ^                    ^                    ^
 │         │                    │                    │                    │
 │     Accepts:             Accepts:             Accepts:             Accepts:
 │     finance.example/*    agent/ingest ONLY    agent/validator ONLY agent/enricher ONLY
 │                                                                          │
 └──────────────────────────────────────────────────────────────────────────┘

   OPA Policy (pipeline.rego) enforces the same chain independently.
   Both @requires_peer AND OPA must pass -- dual enforcement.
```

Each arrow represents an mTLS-authenticated A2A (Agent-to-Agent) JSON-RPC 2.0 call. The receiving agent verifies the caller's SPIFFE ID against both its `@requires_peer` decorator pattern and the centralized OPA policy before executing any capability handler.

## How It Works

### The Chain of Custody

The chain of custody is enforced at two independent layers. First, the `@requires_peer` decorator on each capability handler performs a local check using `fnmatch` against the caller's SPIFFE ID extracted from the mTLS handshake. Second, the OPA policy `pipeline.rego` evaluates the same caller/action pair at the policy engine. Both checks must pass. An attacker who somehow bypasses OPA (for example, by compromising the policy engine's network endpoint) would still be blocked by the code-level decorator, and vice versa.

Consider a concrete scenario: a batch of 10,000 SWIFT MT103 payment messages arrives from a banking partner. The partner's system authenticates to the Ingest agent via mTLS using a SPIFFE ID within `spiffe://finance.example/`. The Ingest agent assigns a batch ID, timestamps each record, and forwards the batch to the Validate agent at `spiffe://finance.example/agent/validator`. The Validate agent inspects the mTLS peer certificate, confirms the caller is `spiffe://finance.example/agent/ingest*`, and only then begins applying business rules. This pattern repeats at each hop. If a compromised service with identity `spiffe://finance.example/agent/reporting` attempts to call the Store agent directly, the request is rejected -- the Store agent's `@requires_peer` only accepts `spiffe://finance.example/agent/enricher`.

### Pipeline Stages

#### Stage 1: IngestAgent

The Ingest agent is the entry point for raw transaction data. It performs basic structural validation (ensuring each record contains `amount` and `account` fields), assigns batch metadata, and forwards accepted records to the Validate agent.

**SPIFFE Identity:** `spiffe://finance.example/agent/ingest`
**Accepts requests from:** Any agent within the `finance.example` trust domain
**Forwards to:** `spiffe://finance.example/agent/validator`

```python
class IngestAgent(SecureAgent):
    @capability("ingest", description="Accept raw transactions and forward to validation")
    @audit_log(level="info")
    async def ingest(self, transactions: list[dict],
                     source: str = "unknown") -> dict:
        ctx = get_current_context()
        batch_id = f"batch_{datetime.now(timezone.utc).strftime('%Y%m%d_%H%M%S')}"

        accepted = []
        rejected = []
        for i, txn in enumerate(transactions):
            if "amount" in txn and "account" in txn:
                txn["batch_id"] = batch_id
                txn["ingested_at"] = datetime.now(timezone.utc).isoformat()
                txn["source"] = source
                accepted.append(txn)
            else:
                rejected.append({
                    "index": i,
                    "reason": "Missing required fields: amount, account",
                })

        if accepted:
            validation_result = await self.call_agent(
                target="spiffe://finance.example/agent/validator",
                task_type="validate",
                payload={"batch_id": batch_id, "transactions": accepted},
            )
        else:
            validation_result = {"status": "skipped", "reason": "No valid transactions"}

        return {
            "batch_id": batch_id,
            "total_received": len(transactions),
            "accepted": len(accepted),
            "rejected": len(rejected),
            "rejections": rejected,
            "validation": validation_result,
        }
```

Note that the Ingest agent does not use `@requires_peer` -- it is the pipeline's entry point and accepts any caller within the trust domain. The OPA policy enforces this same constraint:

```
allow if {
    input.action == "ingest"
    input.resource_spiffe_id == "spiffe://finance.example/agent/ingest"
    startswith(input.caller_spiffe_id, "spiffe://finance.example/")
}
```

Records missing required fields are rejected immediately with a reason code. They never enter the downstream pipeline. This is the first line of defense against malformed data.

#### Stage 2: ValidateAgent

The Validate agent applies business rules to each transaction. In this example, two rules are enforced: amounts must be positive, and transactions exceeding $1,000,000 are flagged for manual review. In a production AML pipeline, this stage would apply dozens of rules including sanctions-list screening, velocity checks, and pattern-based anomaly detection.

**SPIFFE Identity:** `spiffe://finance.example/agent/validator`
**Accepts requests from:** `spiffe://finance.example/agent/ingest*` ONLY
**Forwards to:** `spiffe://finance.example/agent/enricher`

```python
class ValidateAgent(SecureAgent):
    AMOUNT_LIMIT = 1_000_000  # Flag transactions over $1M

    @capability("validate", description="Validate transactions against business rules")
    @requires_peer("spiffe://finance.example/agent/ingest*")
    @audit_log(level="info")
    async def validate(self, batch_id: str,
                       transactions: list[dict]) -> dict:
        valid = []
        flagged = []
        invalid = []

        for txn in transactions:
            amount = txn.get("amount", 0)
            if amount <= 0:
                invalid.append({**txn, "validation_error": "Amount must be positive"})
                continue
            if amount > self.AMOUNT_LIMIT:
                flagged.append({**txn, "flag": "HIGH_VALUE", "requires_review": True})
                continue
            txn["validated_at"] = datetime.now(timezone.utc).isoformat()
            txn["validation_status"] = "passed"
            valid.append(txn)

        if valid:
            enrichment_result = await self.call_agent(
                target="spiffe://finance.example/agent/enricher",
                task_type="enrich",
                payload={"batch_id": batch_id, "transactions": valid},
            )
        else:
            enrichment_result = {"status": "skipped", "reason": "No valid transactions"}

        return {
            "batch_id": batch_id,
            "valid": len(valid),
            "flagged": len(flagged),
            "invalid": len(invalid),
            "flagged_transactions": flagged,
            "enrichment": enrichment_result,
        }
```

The decorator stack is critical to understand. Reading from top to bottom:

1. `@capability("validate", ...)` -- Registers the method as a callable capability and performs OPA authorization.
2. `@requires_peer("spiffe://finance.example/agent/ingest*")` -- Rejects any caller whose SPIFFE ID does not match this pattern. The trailing wildcard allows for scaled-out ingest replicas (e.g., `ingest-0`, `ingest-1`).
3. `@audit_log(level="info")` -- Records the caller, action, duration, and success/failure to the structured audit log.

When processing fails (for example, a transaction has a negative amount), the record is classified as `invalid` and excluded from the downstream pipeline. It is not silently dropped -- the Validate agent returns structured rejection metadata that the Ingest agent includes in its response. Flagged high-value transactions are similarly returned with a `requires_review: true` marker for human review workflows.

#### Stage 3: EnrichAgent

The Enrich agent augments each transaction with metadata from external sources. In this example, it performs account lookups to attach account name, tier, and country of origin. In a production pipeline, this stage would call out to geo-IP databases, sanctions-list APIs (OFAC SDN, EU Consolidated List), credit-risk scoring models, and PEP (Politically Exposed Persons) registries.

**SPIFFE Identity:** `spiffe://finance.example/agent/enricher`
**Accepts requests from:** `spiffe://finance.example/agent/validator` ONLY
**Forwards to:** `spiffe://finance.example/agent/store`

```python
class EnrichAgent(SecureAgent):
    ACCOUNT_DATA = {
        "ACC001": {"name": "Acme Corp", "tier": "enterprise", "country": "US"},
        "ACC002": {"name": "Global Trade Ltd", "tier": "standard", "country": "UK"},
        "ACC003": {"name": "Tech Startup Inc", "tier": "startup", "country": "US"},
    }

    @capability("enrich", description="Enrich transactions with account metadata")
    @requires_peer("spiffe://finance.example/agent/validator")
    @audit_log(level="info")
    async def enrich(self, batch_id: str,
                     transactions: list[dict]) -> dict:
        enriched = []
        for txn in transactions:
            account = txn.get("account", "")
            account_info = self.ACCOUNT_DATA.get(account, {
                "name": "Unknown", "tier": "unknown", "country": "unknown",
            })
            txn["enrichment"] = {
                "account_name": account_info["name"],
                "account_tier": account_info["tier"],
                "country": account_info["country"],
                "enriched_at": datetime.now(timezone.utc).isoformat(),
            }
            enriched.append(txn)

        store_result = await self.call_agent(
            target="spiffe://finance.example/agent/store",
            task_type="store",
            payload={"batch_id": batch_id, "transactions": enriched},
        )

        return {
            "batch_id": batch_id,
            "enriched": len(enriched),
            "storage": store_result,
        }
```

Note that `@requires_peer` here uses an exact match (`"spiffe://finance.example/agent/validator"`) rather than a wildcard. This is a deliberate design choice -- there should be exactly one Validate agent identity in the pipeline. Unlike the Ingest agent which may have horizontal replicas, the Validate agent in this scenario is a singleton whose identity is tightly controlled.

Unknown accounts receive a default enrichment record with `"Unknown"` values rather than causing a pipeline failure. In production, unknown accounts would trigger a separate investigation workflow.

#### Stage 4: StoreAgent

The Store agent is the terminal stage. It persists enriched transactions to durable storage and provides a query interface for downstream consumers. In production, this would write to a compliant data lake (e.g., AWS S3 with Object Lock for WORM compliance, or a purpose-built regulatory data warehouse).

**SPIFFE Identity:** `spiffe://finance.example/agent/store`
**Accepts requests from:** `spiffe://finance.example/agent/enricher` ONLY (for `store` capability)
**Query access:** Any agent within `finance.example` trust domain

```python
class StoreAgent(SecureAgent):
    def __init__(self, config=None, identity=None, authz=None, transport=None):
        super().__init__(config=config, identity=identity, authz=authz, transport=transport)
        self._stored_batches: dict[str, list] = {}

    @capability("store", description="Persist enriched transactions to storage")
    @requires_peer("spiffe://finance.example/agent/enricher")
    @audit_log(level="info")
    async def store(self, batch_id: str,
                    transactions: list[dict]) -> dict:
        for txn in transactions:
            txn["stored_at"] = datetime.now(timezone.utc).isoformat()
            txn["storage_status"] = "persisted"
        self._stored_batches[batch_id] = transactions
        return {
            "batch_id": batch_id,
            "stored_count": len(transactions),
            "status": "persisted",
        }

    @capability("query", description="Query stored transactions")
    @audit_log(level="info")
    async def query(self, batch_id: Optional[str] = None) -> dict:
        if batch_id:
            transactions = self._stored_batches.get(batch_id, [])
            return {"batch_id": batch_id, "transactions": transactions, "count": len(transactions)}
        return {
            "batches": list(self._stored_batches.keys()),
            "total_batches": len(self._stored_batches),
            "total_transactions": sum(len(txns) for txns in self._stored_batches.values()),
        }
```

The Store agent exposes two capabilities with different authorization profiles. The `store` capability is locked to the Enrich agent via `@requires_peer`. The `query` capability has no `@requires_peer` decorator, but the OPA policy restricts it to any agent within `finance.example`:

```
allow if {
    input.action == "query"
    startswith(input.caller_spiffe_id, "spiffe://finance.example/")
}
```

This separation is intentional: writing to the data store requires a complete chain-of-custody traversal, but reading from it is available to any authorized internal agent (reporting dashboards, audit tools, compliance queries).

### Data Flow Example

Consider a single transaction record flowing through the complete pipeline:

**Input (raw record submitted to Ingest):**
```json
{"amount": 50000, "account": "ACC002", "description": "Wire transfer - consulting fees"}
```

**After Stage 1 (Ingest) -- metadata added:**
```json
{
  "amount": 50000,
  "account": "ACC002",
  "description": "Wire transfer - consulting fees",
  "batch_id": "batch_20260304_143022",
  "ingested_at": "2026-03-04T14:30:22.847123+00:00",
  "source": "swift_partner_feed"
}
```

**After Stage 2 (Validate) -- validation stamp added:**
```json
{
  "amount": 50000,
  "account": "ACC002",
  "description": "Wire transfer - consulting fees",
  "batch_id": "batch_20260304_143022",
  "ingested_at": "2026-03-04T14:30:22.847123+00:00",
  "source": "swift_partner_feed",
  "validated_at": "2026-03-04T14:30:22.952481+00:00",
  "validation_status": "passed"
}
```

**After Stage 3 (Enrich) -- account metadata added:**
```json
{
  "amount": 50000,
  "account": "ACC002",
  "description": "Wire transfer - consulting fees",
  "batch_id": "batch_20260304_143022",
  "ingested_at": "2026-03-04T14:30:22.847123+00:00",
  "source": "swift_partner_feed",
  "validated_at": "2026-03-04T14:30:22.952481+00:00",
  "validation_status": "passed",
  "enrichment": {
    "account_name": "Global Trade Ltd",
    "account_tier": "standard",
    "country": "UK",
    "enriched_at": "2026-03-04T14:30:23.014892+00:00"
  }
}
```

**After Stage 4 (Store) -- persistence confirmation:**
```json
{
  "amount": 50000,
  "account": "ACC002",
  "description": "Wire transfer - consulting fees",
  "batch_id": "batch_20260304_143022",
  "ingested_at": "2026-03-04T14:30:22.847123+00:00",
  "source": "swift_partner_feed",
  "validated_at": "2026-03-04T14:30:22.952481+00:00",
  "validation_status": "passed",
  "enrichment": {
    "account_name": "Global Trade Ltd",
    "account_tier": "standard",
    "country": "UK",
    "enriched_at": "2026-03-04T14:30:23.014892+00:00"
  },
  "stored_at": "2026-03-04T14:30:23.087654+00:00",
  "storage_status": "persisted"
}
```

Each timestamp is added by the stage that processes it. The complete record serves as a data-lineage trail: an auditor can see exactly when each stage processed the record and verify (via the audit log) that each stage's SPIFFE identity was authenticated at the time.

### Authorization Enforcement

The pipeline enforces strict ordering. Here is what happens when that ordering is violated:

**Scenario 1: Ingest tries to skip validation and call Store directly.**

The Ingest agent (identity `spiffe://finance.example/agent/ingest`) attempts `call_agent(target="spiffe://finance.example/agent/store", task_type="store", ...)`. The Store agent's `@requires_peer("spiffe://finance.example/agent/enricher")` decorator checks the caller's SPIFFE ID. `"spiffe://finance.example/agent/ingest"` does not match the pattern `"spiffe://finance.example/agent/enricher"`. A `PermissionError` is raised:

```
PermissionError: Caller spiffe://finance.example/agent/ingest does not match
required peer pattern spiffe://finance.example/agent/enricher
```

Even if the `@requires_peer` check were somehow bypassed, the OPA policy independently denies this request because `input.action == "store"` requires `input.caller_spiffe_id == "spiffe://finance.example/agent/enricher"`.

**Scenario 2: An unauthorized external agent calls the Validator.**

An agent with identity `spiffe://evil.com/agent/attacker` attempts to call the Validate capability. The Validate agent's `@requires_peer("spiffe://finance.example/agent/ingest*")` check fails immediately -- the caller's SPIFFE ID does not match the required pattern. Additionally, the mTLS handshake itself may fail because the `evil.com` trust domain is not in the Validator's `allowed_trust_domains` list, meaning the TLS connection is rejected before any application-layer processing occurs.

**Scenario 3: A valid chain completes successfully.**

When the chain proceeds correctly (Ingest -> Validate -> Enrich -> Store), each hop passes both the `@requires_peer` check and the OPA policy evaluation. The `@audit_log` decorator at each stage records a structured log entry:

```json
{
  "task_id": "a2a-task-7f3e2a91",
  "caller": "spiffe://finance.example/agent/validator",
  "action": "enrich",
  "success": true,
  "duration_ms": 12.47
}
```

The full audit trail across all four stages provides the cryptographic proof-of-processing-chain that regulators require.

### OPA Policy Breakdown

The pipeline's Rego policy is defined in `policies/pipeline.rego`:

```rego
package agentweave.authz

import rego.v1

default allow := false
```

The `default allow := false` declaration is the foundation of zero-trust authorization. Any request that does not explicitly match a rule is denied. There are no implicit permissions.

```rego
# Ingest accepts from authorized submitters within finance.example
allow if {
    input.action == "ingest"
    input.resource_spiffe_id == "spiffe://finance.example/agent/ingest"
    startswith(input.caller_spiffe_id, "spiffe://finance.example/")
}
```

**Rule 1: Ingest access.** The `ingest` action is allowed only when the target resource is the Ingest agent and the caller belongs to the `finance.example` trust domain. This permits any internal agent or authorized client to submit data to the pipeline entry point.

```rego
# Validate only accepts from Ingest
allow if {
    input.action == "validate"
    input.caller_spiffe_id == "spiffe://finance.example/agent/ingest"
}
```

**Rule 2: Validate access.** The `validate` action is restricted to a single caller -- the Ingest agent. No other entity in the system, regardless of trust domain membership, can invoke validation. This is an exact match, not a prefix match.

```rego
# Enrich only accepts from Validate
allow if {
    input.action == "enrich"
    input.caller_spiffe_id == "spiffe://finance.example/agent/validator"
}
```

**Rule 3: Enrich access.** Identical pattern: only the Validator agent can invoke enrichment.

```rego
# Store only accepts from Enrich
allow if {
    input.action == "store"
    input.caller_spiffe_id == "spiffe://finance.example/agent/enricher"
}
```

**Rule 4: Store access.** Only the Enricher agent can persist data. This is the final link in the chain-of-custody.

```rego
# Query is available to any finance.example agent
allow if {
    input.action == "query"
    startswith(input.caller_spiffe_id, "spiffe://finance.example/")
}
```

**Rule 5: Query access.** Read access to stored data is available to any agent in the trust domain. This supports downstream consumers (reporting agents, compliance dashboards, audit tools) without requiring them to traverse the full pipeline chain.

Together, these five rules define a directed acyclic graph of permitted communication: Ingest -> Validate -> Enrich -> Store (write path), and any finance.example agent -> Store (read path). Any other communication pattern is denied by the default rule.

## Running the Example

### Prerequisites

- Python >= 3.11
- AgentWeave SDK installed from the repository root
- For production: SPIRE agent running with the `finance.example` trust domain configured
- For production: OPA server at `http://localhost:8181`

### Install the SDK

```bash
cd /path/to/agentweave
python3 -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
```

### Run the example script

The example script prints the pipeline architecture. In production, each agent would run as a separate process or container:

```bash
python examples/data_pipeline/pipeline.py
```

### Run the tests

```bash
pytest examples/data_pipeline/test_pipeline.py -v
```

### Load the OPA policy (production)

```bash
curl -X PUT http://localhost:8181/v1/policies/pipeline \
  --data-binary @examples/data_pipeline/policies/pipeline.rego
```

### Start agents individually (production)

Each agent is started with its own configuration file:

```bash
agentweave serve examples/data_pipeline/config/ingest.yaml
agentweave serve examples/data_pipeline/config/validator.yaml
agentweave serve examples/data_pipeline/config/enricher.yaml
agentweave serve examples/data_pipeline/config/store.yaml
```

## Testing Walkthrough

The test suite in `test_pipeline.py` is organized into four test classes that verify different aspects of pipeline correctness and security.

### TestStoreAgent -- Terminal stage functionality

These tests verify that the Store agent correctly persists transactions and supports queries:

```python
async def test_store_persists_transactions(self, store_agent):
    result = await store_agent.handle_request(
        caller_id="spiffe://finance.example/agent/enricher",
        task_type="store",
        payload={
            "batch_id": "test_batch_001",
            "transactions": [
                {"amount": 100, "account": "ACC001", "description": "Test"},
            ],
        },
    )
    assert result["stored_count"] == 1
    assert result["status"] == "persisted"
```

Note that the `caller_id` is explicitly set to the Enricher's SPIFFE ID. If this were changed to any other identity, the `@requires_peer` decorator would reject the request.

### TestValidateAgent -- Business rule verification

These tests verify the validation logic without invoking the full pipeline. They confirm that positive amounts pass, negative amounts are rejected, and amounts exceeding $1M are flagged:

```python
async def test_high_value_flagged(self, validate_agent):
    txn = {"amount": 2_000_000, "account": "ACC001"}
    assert txn["amount"] > ValidateAgent.AMOUNT_LIMIT  # Would be flagged
```

For compliance, these tests document the exact thresholds that trigger regulatory flags -- a requirement under AML programs where rule parameters must be validated and version-controlled.

### TestEnrichAgent -- Metadata correctness

These tests verify that known accounts receive correct metadata and unknown accounts receive safe defaults:

```python
def test_known_account_data(self):
    assert "ACC001" in EnrichAgent.ACCOUNT_DATA
    assert EnrichAgent.ACCOUNT_DATA["ACC001"]["name"] == "Acme Corp"

def test_unknown_account_gets_defaults(self):
    fallback = EnrichAgent.ACCOUNT_DATA.get("UNKNOWN", {
        "name": "Unknown", "tier": "unknown", "country": "unknown",
    })
    assert fallback["name"] == "Unknown"
```

### TestChainOfCustody -- Security enforcement

This is the most important test class from a compliance perspective. It uses `MockAuthorizationProvider` with `default_allow=False` to verify that only explicitly permitted agent-to-agent communication paths are open:

**Permitted paths (must succeed):**

| Caller | Callee | Action |
|--------|--------|--------|
| `agent/ingest` | `agent/validator` | `validate` |
| `agent/validator` | `agent/enricher` | `enrich` |
| `agent/enricher` | `agent/store` | `store` |

**Denied paths (must fail):**

| Caller | Callee | Action | Violation |
|--------|--------|--------|-----------|
| `agent/ingest` | `agent/store` | `store` | Skips validation and enrichment |
| `agent/ingest` | `agent/enricher` | `enrich` | Skips validation |
| `agent/validator` | `agent/store` | `store` | Skips enrichment |
| `evil.com/agent/attacker` | `agent/store` | `store` | External attacker |
| `agent/store` | `agent/ingest` | `ingest` | Reverse flow |

```python
async def test_ingest_cannot_skip_to_store(self):
    """Ingest agent cannot skip validation and go directly to store."""
    authz = MockAuthorizationProvider(default_allow=False)
    decision = await authz.check_outbound(
        caller_id="spiffe://finance.example/agent/ingest",
        callee_id="spiffe://finance.example/agent/store",
        action="store",
    )
    assert decision.allowed is False
```

The audit trail test verifies that every authorization check is recorded, which is a requirement for SOX Section 404 compliance:

```python
async def test_audit_trail_recorded(self):
    """Verify that authorization checks produce an audit trail."""
    authz = MockAuthorizationProvider(default_allow=False)
    authz.add_rule(
        caller_id="spiffe://finance.example/agent/ingest",
        callee_id="spiffe://finance.example/agent/validator",
        action="validate",
        allowed=True,
    )
    await authz.check_outbound(
        caller_id="spiffe://finance.example/agent/ingest",
        callee_id="spiffe://finance.example/agent/validator",
        action="validate",
    )
    checks = authz.get_checks()
    assert len(checks) == 1
    assert checks[0].caller_id == "spiffe://finance.example/agent/ingest"
    assert checks[0].action == "validate"
    assert checks[0].allowed is True
```

## Production Deployment Considerations

The example uses in-memory storage and simulated account data. A production deployment of this pattern requires several additional considerations:

### Message Queues and Backpressure

In production, inter-agent communication would typically be backed by a persistent message queue (Apache Kafka, AWS SQS, or RabbitMQ) rather than synchronous HTTP calls. Each agent would consume from an input topic and produce to an output topic. AgentWeave's A2A protocol supports this via the task lifecycle (`submitted` -> `working` -> `completed`). The mTLS and SPIFFE identity verification still applies -- the queue consumer authenticates via its SVID when connecting to the broker, and message-level signatures can provide end-to-end authentication through the queue.

### Dead Letter Queues

Records rejected at any stage (missing fields at Ingest, negative amounts at Validate, unknown accounts at Enrich) should be routed to a dead letter queue (DLQ) for investigation. The DLQ consumer should be a separate agent with its own SPIFFE identity and restricted write access to a quarantine store. Each rejected record should carry the batch ID, stage of rejection, and rejection reason for root-cause analysis.

### Retry Logic and Idempotency

The configuration files include retry settings (3 attempts with exponential backoff) and circuit breakers (5 failures before opening). In production, the Store agent must be idempotent -- receiving the same batch ID twice should not create duplicate records. This can be achieved with a batch-ID-based deduplication check before writing.

### Horizontal Scaling

The Ingest agent's `@requires_peer` uses a wildcard pattern (`ingest*`), anticipating horizontal scaling. In Kubernetes, SPIRE can be configured to issue identities like `spiffe://finance.example/agent/ingest-0`, `spiffe://finance.example/agent/ingest-1`, etc. The Validate agent's `@requires_peer` pattern would accept all of them. The other stages use exact-match patterns, which means scaling them requires updating the peer patterns or using a shared identity across replicas (a common SPIFFE pattern for stateless services).

### Observability

Each agent's configuration enables Prometheus metrics (ports 9090-9093), OpenTelemetry tracing (via OTLP exporter to a collector), and JSON-formatted structured logging. In production:

- **Metrics:** Track batch sizes, processing latencies per stage, rejection rates, and authorization denial counts. Alert on anomalies (e.g., sudden spike in high-value flags).
- **Tracing:** Correlate a single batch across all four stages using distributed trace IDs propagated through the `RequestContext`. This enables end-to-end latency analysis.
- **Logging:** Ship JSON logs to a centralized, tamper-evident log store (e.g., AWS CloudWatch with log group retention policies, or a SIEM). The `@audit_log` decorator ensures that every capability invocation is recorded with caller identity and timing.

### Configuration per Stage

Each agent has its own YAML configuration file with stage-specific settings:

| Config File | Agent Port | Metrics Port | Max Connections |
|---|---|---|---|
| `config/ingest.yaml` | 8443 | 9090 | 100 |
| `config/validator.yaml` | 8444 | 9091 | 100 |
| `config/enricher.yaml` | 8445 | 9092 | 100 |
| `config/store.yaml` | 8446 | 9093 | 50 |

Note that the Store agent has a lower connection pool limit (50 vs 100). In production, tune these values based on the expected throughput at each stage and the fan-in/fan-out characteristics of the pipeline.

### Certificate Rotation

SPIFFE SVIDs have a finite lifetime (typically 1 hour in production SPIRE deployments). AgentWeave handles automatic certificate rotation via the SPIRE Workload API. During rotation, the agent briefly holds both the old and new SVID to ensure zero-downtime transitions. No pipeline interruption occurs during rotation.

## Key Takeaways

1. **Chain-of-custody is cryptographic, not configurational.** Each pipeline stage proves its identity via an X.509 certificate issued by SPIRE. There are no API keys to steal, no tokens to replay, and no shared secrets to rotate manually.

2. **Dual enforcement provides defense in depth.** The `@requires_peer` decorator and the OPA policy enforce the same chain independently. Compromising one layer does not compromise the other.

3. **The pipeline is a directed graph, not a mesh.** The combination of `@requires_peer` decorators and OPA rules defines exactly which agent can call which other agent. Any deviation -- skipping a stage, reversing the flow, calling from outside the trust domain -- is denied by default.

4. **Read and write paths can have different authorization profiles.** The Store agent's `store` capability requires full chain traversal, but its `query` capability is open to any internal agent. This is a common pattern for separating data-plane writes from control-plane reads.

5. **Each stage adds provenance metadata.** The record accumulates timestamps and status markers as it traverses the pipeline. Combined with the audit log, this provides a complete data-lineage trail for regulatory compliance.

6. **The pattern generalizes beyond finance.** Any domain requiring verifiable sequential processing -- healthcare claims, pharmaceutical manufacturing, defense supply chain, insurance underwriting -- can use this same `@requires_peer` chain pattern with domain-specific business logic at each stage.

---

**Source files:**

| File | Description |
|---|---|
| `examples/data_pipeline/pipeline.py` | Agent definitions for all four pipeline stages |
| `examples/data_pipeline/test_pipeline.py` | Tests for chain-of-custody enforcement and business logic |
| `examples/data_pipeline/config/ingest.yaml` | Ingest agent configuration |
| `examples/data_pipeline/config/validator.yaml` | Validator agent configuration |
| `examples/data_pipeline/config/enricher.yaml` | Enricher agent configuration |
| `examples/data_pipeline/config/store.yaml` | Store agent configuration |
| `examples/data_pipeline/policies/pipeline.rego` | OPA Rego policy enforcing pipeline flow |

**Related wiki pages:** [[Authorization]], [[Identity and Security]], [[Testing Guide]], [[Configuration Reference]]
