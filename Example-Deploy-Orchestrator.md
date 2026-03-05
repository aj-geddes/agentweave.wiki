# CI/CD Deployment Orchestrator

> Production safety gates, automatic rollback, and deployment state machines with cryptographic enforcement

## Real-World Scenario

Consider a mid-sized fintech company -- call it ClearPay -- that processes merchant credit card transactions across North America. ClearPay runs 42 microservices across staging and production Kubernetes clusters hosted on AWS (us-east-1) and GCP (us-central1). Engineering ships 15 to 20 deployments per day. Last quarter, a junior platform engineer bypassed the team's informal "deploy to staging first" convention and pushed an untested schema migration for the `payments-api` service directly to production. The migration locked a critical Postgres table for 47 minutes, halting transaction processing for 12,000 merchants. The post-incident analysis estimated $2.3 million in lost transaction fees, plus $180,000 in SLA penalty credits issued to enterprise customers. The root cause was not the engineer's mistake -- it was the absence of any enforcement mechanism. The deployment pipeline relied on cultural norms, not cryptographic controls.

ClearPay's compliance team flagged additional gaps during the incident review. SOC 2 Type II auditors required demonstrable evidence that every production change follows an approved change management process. PCI-DSS Requirement 6.4 mandates separation of development/test and production environments, with documented approval before production deployment. The existing pipeline -- a Jenkins instance calling `kubectl apply` with a shared service account -- provided no audit trail linking a specific CI/CD run to a specific deployment, no proof of which identity authorized the change, and no mechanism to distinguish a legitimate orchestrator from a rogue process with cluster credentials.

The engineering team needed a system that (1) cryptographically enforces the staging-before-production gate so that no human, no CI runner, and no rogue agent can bypass it; (2) provides automatic rollback within 60 seconds when post-deploy health checks fail; (3) produces a tamper-evident audit trail that maps every deployment action to a verified SPIFFE identity; and (4) restricts deployment commands on environment agents so that only the orchestrator's cryptographic identity -- not a shared secret or API key -- can trigger deploys and rollbacks.

The Deploy Orchestrator example demonstrates exactly this architecture. The `DeployOrchestrator` agent acts as the single authorized coordinator. `EnvironmentAgent` instances representing staging and production accept deployment commands only from the orchestrator's SPIFFE ID (`spiffe://devops.example/agent/orchestrator`). The orchestrator maintains an internal ledger of staging successes and refuses to proceed with any production deployment unless the exact same service and version has already completed successfully in staging. Every state transition -- from `pending` through `deploying`, `verifying`, and `complete` or `rolled_back` -- is recorded with timestamps and audit-logged via the `@audit_log()` decorator, producing the evidence chain that SOC 2 and PCI-DSS auditors require.

## Architecture

```
                                       SPIFFE Trust Domain: devops.example
  ┌──────────────────────────────────────────────────────────────────────────────┐
  │                                                                              │
  │   ┌──────────────┐         mTLS (TLS 1.3)          ┌──────────────────────┐  │
  │   │  CI/CD        │ ──────────────────────────────> │  DeployOrchestrator  │  │
  │   │  Pipeline      │   spiffe://devops.example/     │                      │  │
  │   │  (Jenkins/GHA) │   ci/pipeline-main             │  :8443               │  │
  │   └──────────────┘                                  │  ┌────────────────┐  │  │
  │                                                      │  │ Safety Gate:   │  │  │
  │                                                      │  │ staging must   │  │  │
  │                                                      │  │ pass first     │  │  │
  │                                                      │  └────────────────┘  │  │
  │                                                      └──────────┬───────────┘  │
  │                                                                 │              │
  │                          ┌──────────────────────────────────────┤              │
  │                          │                                      │              │
  │                          │ @requires_peer(                      │ @requires_   │
  │                          │   ".../orchestrator")                │ peer(...)    │
  │                          v                                      v              │
  │               ┌─────────────────────┐            ┌─────────────────────────┐   │
  │               │  EnvironmentAgent   │            │  EnvironmentAgent       │   │
  │               │  (staging)          │            │  (production)           │   │
  │               │                     │            │                         │   │
  │               │  :8444              │            │  :8445                  │   │
  │               │  spiffe://devops.   │            │  spiffe://devops.       │   │
  │               │  example/agent/     │            │  example/agent/         │   │
  │               │  env-staging        │            │  env-production         │   │
  │               └─────────────────────┘            └─────────────────────────┘   │
  │                                                                                │
  └──────────────────────────────────────────────────────────────────────────────┘
```

**Key enforcement points:**

- The CI/CD pipeline can call the orchestrator to trigger deployments, but it cannot call environment agents directly. The OPA policy restricts `apply_deployment`, `verify_deployment`, and `rollback` actions to the orchestrator's SPIFFE ID only.
- Environment agents reject any deployment command that does not originate from `spiffe://devops.example/agent/orchestrator`, enforced at two layers: the `@requires_peer` decorator (in-process) and the OPA policy (external).
- All connections use mTLS with TLS 1.3 minimum. SPIFFE SVIDs provide the cryptographic identity -- there are no shared API keys or bearer tokens.

### Deployment State Machine

Every deployment tracked by the orchestrator moves through a well-defined state machine. Each transition is recorded with a timestamp and descriptive detail.

```
                    ┌─────────┐
                    │ PENDING │
                    └────┬────┘
                         │
                         v
                   ┌───────────┐
                   │ DEPLOYING │
                   └─────┬─────┘
                         │
                         v
                   ┌───────────┐
              ┌────│ VERIFYING │────┐
              │    └───────────┘    │
              │                     │
         (success)             (failure)
              │                     │
              v                     v
        ┌──────────┐       ┌──────────────┐
        │ COMPLETE │       │ ROLLING_BACK │
        └──────────┘       └──────┬───────┘
                                  │
                                  v
                           ┌─────────────┐
                           │ ROLLED_BACK │
                           └─────────────┘
```

The `DeployState` enum defines all valid states:

```python
class DeployState(str, Enum):
    PENDING = "pending"
    DEPLOYING = "deploying"
    VERIFYING = "verifying"
    COMPLETE = "complete"
    ROLLING_BACK = "rolling_back"
    ROLLED_BACK = "rolled_back"
    FAILED = "failed"
```

The `FAILED` state exists as a terminal state for cases where both deployment and rollback fail (for example, if the environment agent becomes unreachable during rollback). In the current example implementation, the primary paths are `COMPLETE` and `ROLLED_BACK`.

## How It Works

### Production Safety Gate

The orchestrator maintains an internal registry of which service+version combinations have completed successfully in staging:

```python
self._staging_successes: dict[str, str] = {}  # service -> version
```

When a deployment request targets production, the orchestrator checks this registry before proceeding:

```python
# Production safety gate
if environment == "production":
    staged_version = self._staging_successes.get(service)
    if staged_version != version:
        return {
            "error": "Production deployment blocked",
            "reason": f"Version {version} of {service} has not been "
                      f"successfully deployed to staging. "
                      f"Staged version: {staged_version}",
            "environment": environment,
        }
```

**Concrete example:** An engineer triggers a deploy of `web-app` version `2.0.0` to production. The orchestrator looks up `self._staging_successes.get("web-app")`. If the value is `None` (never staged) or `"1.9.0"` (different version staged), the deployment is immediately rejected with an error response that names both the requested version and the currently staged version. The deployment record is never created -- no state machine transitions occur, no environment agent is contacted.

Only after a staging deployment completes successfully does the orchestrator record the success:

```python
# Track staging successes for production gate
if environment == "staging":
    self._staging_successes[service] = version
```

This means that if staging was deployed but verification failed and triggered a rollback, the version is never recorded as a staging success, and production remains gated.

### Environment Agents

The `EnvironmentAgent` class represents a single deployment target -- a staging cluster, a production cluster, or any other named environment. Each instance tracks its own state independently.

**Internal state:**

```python
self.env_name = env_name                       # "staging" or "production"
self._current_version: Optional[str] = None    # What is deployed now
self._previous_version: Optional[str] = None   # What was deployed before (for rollback)
self._healthy = True                           # Environment health flag
self._deploy_history: list[dict] = []          # Ordered log of all operations
```

**Capability access control:**

| Capability | Who can call it | Enforcement |
|---|---|---|
| `health_check` | Any agent in `devops.example` | OPA policy only |
| `get_deploy_history` | Any agent in `devops.example` | OPA policy only |
| `apply_deployment` | Orchestrator only | `@requires_peer` + OPA policy |
| `verify_deployment` | Orchestrator only | `@requires_peer` + OPA policy |
| `rollback` | Orchestrator only | `@requires_peer` + OPA policy |

The `apply_deployment` method records the previous version before overwriting it, enabling single-step rollback:

```python
@capability("apply_deployment")
@requires_peer("spiffe://devops.example/agent/orchestrator")
@audit_log()
async def apply_deployment(self, service: str, version: str) -> dict:
    self._previous_version = self._current_version
    self._current_version = version
    # ... record history, return result
```

The `verify_deployment` method checks two conditions: that the currently deployed version matches the expected version, and that the environment reports itself as healthy:

```python
version_match = self._current_version == version
return {
    # ...
    "healthy": self._healthy and version_match,
    "version_match": version_match,
}
```

This two-condition check catches scenarios where the deployment succeeded at the container level but the application entered an unhealthy state (crash loop, failed readiness probe, dependency unavailable).

### Automatic Rollback

The `deploy_with_rollback` method implements the full deploy-verify-rollback lifecycle. Here is a step-by-step walkthrough of a failure scenario:

**Scenario:** Deploy `payments-api` version `3.1.0` to staging. The deployment applies successfully, but the post-deploy verification fails (simulated via `simulate_failure=True`; in production, this would be a failed health check or smoke test).

**Step 1 -- Create deployment record:**
The orchestrator creates a record with state `PENDING` and a unique `deploy_id` like `deploy-payments-api-3.1.0-staging-0`.

**Step 2 -- DEPLOYING:**
The orchestrator transitions to `DEPLOYING` and would call `apply_deployment` on the environment agent via A2A.

**Step 3 -- VERIFYING:**
The orchestrator transitions to `VERIFYING` and would call `verify_deployment` on the environment agent.

**Step 4 -- Verification fails -- ROLLING_BACK:**
The verification returns an unhealthy result. The orchestrator transitions to `ROLLING_BACK` and would call `rollback` on the environment agent.

**Step 5 -- ROLLED_BACK:**
The rollback completes. The orchestrator transitions to `ROLLED_BACK` and returns the full step history:

```python
if simulate_failure:
    self._update_state(deploy_id, DeployState.ROLLING_BACK,
                      "Verification failed, rolling back")
    self._update_state(deploy_id, DeployState.ROLLED_BACK,
                      "Rollback complete")
    return {
        "deploy_id": deploy_id,
        "state": DeployState.ROLLED_BACK.value,
        "reason": "Post-deploy verification failed",
        "steps": record["steps"],
    }
```

The returned `steps` array contains the complete audit trail:

```json
[
  {"state": "deploying", "detail": "Deploying payments-api v3.1.0", "timestamp": "..."},
  {"state": "verifying", "detail": "Verifying...", "timestamp": "..."},
  {"state": "rolling_back", "detail": "Verification failed, rolling back", "timestamp": "..."},
  {"state": "rolled_back", "detail": "Rollback complete", "timestamp": "..."}
]
```

Critically, because the deployment failed, `_staging_successes` is never updated for this service+version. This means a subsequent production deployment of `payments-api` version `3.1.0` will still be blocked by the safety gate.

On the environment agent side, the rollback restores the previous version:

```python
@capability("rollback")
@requires_peer("spiffe://devops.example/agent/orchestrator")
@audit_log()
async def rollback(self, service: str, reason: str) -> dict:
    rolled_back_from = self._current_version
    self._current_version = self._previous_version
    self._previous_version = None
    # ... record in deploy_history
```

### SPIFFE-Based Deployment Authorization

The `@requires_peer` decorator is the first line of defense on environment agents. It inspects the `RequestContext` to verify the caller's SPIFFE ID before the capability handler executes:

```python
@capability("apply_deployment")
@requires_peer("spiffe://devops.example/agent/orchestrator")
@audit_log()
async def apply_deployment(self, service: str, version: str) -> dict:
```

When the decorator stack executes, `@requires_peer` extracts the caller's SPIFFE ID from the current request context and compares it against the pattern using `fnmatch`:

```python
caller_id = context.caller_id

if not fnmatch.fnmatch(caller_id, spiffe_pattern):
    raise PermissionError(
        f"Caller {caller_id} does not match required peer pattern {spiffe_pattern}"
    )
```

**What happens when a rogue CI runner tries to deploy directly?**

Suppose a compromised Jenkins worker -- or a developer's laptop running a hand-crafted script -- attempts to call `apply_deployment` on the staging environment agent. Even if the attacker can establish a TLS connection, the mTLS handshake extracts the caller's SPIFFE ID from its X.509 SVID certificate. If the caller presents `spiffe://devops.example/ci/jenkins-worker-7` (or any ID that is not `spiffe://devops.example/agent/orchestrator`), two things happen:

1. The `@requires_peer` decorator raises `PermissionError` before the method body executes.
2. The OPA policy independently denies the request because the `caller_spiffe_id` does not match the rule requiring exactly `spiffe://devops.example/agent/orchestrator`.

Both checks must pass. This defense-in-depth approach means that even a misconfiguration in one layer (for example, an overly permissive OPA rule) does not compromise the system, because the decorator provides a second, independent check.

### OPA Policy Breakdown

The OPA policy in `policies/deploy.rego` implements three authorization rules using a default-deny posture:

```rego
package agentweave.authz

import rego.v1

default allow := false
```

The `default allow := false` line establishes that any request not explicitly permitted is denied. There is no "allow unless denied" -- this is zero-trust by default.

**Rule 1 -- CI/CD pipeline can trigger the orchestrator:**

```rego
allow if {
    input.action in ["deploy", "deploy_with_rollback", "list_deployments", "get_deployment"]
    startswith(input.caller_spiffe_id, "spiffe://devops.example/")
}
```

Any agent within the `devops.example` trust domain can call the orchestrator's top-level capabilities. This permits the CI/CD pipeline, monitoring dashboards, and other authorized DevOps tools to trigger and query deployments. The use of `startswith` rather than an exact match provides flexibility for multiple authorized callers while keeping them within the trust boundary.

**Rule 2 -- Only the orchestrator can mutate environments:**

```rego
allow if {
    input.action in ["apply_deployment", "verify_deployment", "rollback"]
    input.caller_spiffe_id == "spiffe://devops.example/agent/orchestrator"
}
```

This is the critical rule. The three mutating operations on environment agents -- applying a deployment, verifying it, and rolling it back -- require an exact SPIFFE ID match. No wildcard, no prefix match. Only the orchestrator's cryptographic identity can trigger these actions. This is what prevents direct-to-production deployments.

**Rule 3 -- Read-only operations are broadly accessible:**

```rego
allow if {
    input.action in ["health_check", "get_deploy_history"]
    startswith(input.caller_spiffe_id, "spiffe://devops.example/")
}
```

Health checks and deployment history are informational and carry no mutation risk. Any agent in the trust domain can call them. This permits monitoring agents, alerting systems, and dashboards to observe environment state without requiring orchestrator-level privileges.

## Running the Example

### Prerequisites

- Python 3.11 or later
- AgentWeave SDK installed from the repository root:
  ```bash
  cd /path/to/agentweave
  python3 -m venv .venv
  source .venv/bin/activate
  pip install -e ".[dev]"
  ```
- For production use: a SPIRE agent running with workload registration entries for each agent
- For development/testing: the `mtls-static` identity provider and `allow-all` authz provider (as shown in the test fixtures)

### Running the Demo

```bash
# From the repository root
python examples/deploy_orchestrator/orchestrator.py
```

This prints a summary of the deployment state machine and safety rules. It does not start a server -- it serves as a quick orientation.

### Running the Tests

```bash
# From the repository root
pytest examples/deploy_orchestrator/test_orchestrator.py -v
```

Expected output (all tests pass):

```
test_orchestrator.py::TestDeployOrchestrator::test_staging_deployment_succeeds PASSED
test_orchestrator.py::TestDeployOrchestrator::test_production_blocked_without_staging PASSED
test_orchestrator.py::TestDeployOrchestrator::test_production_succeeds_after_staging PASSED
test_orchestrator.py::TestDeployOrchestrator::test_production_blocked_version_mismatch PASSED
test_orchestrator.py::TestDeployOrchestrator::test_rollback_on_failure PASSED
test_orchestrator.py::TestDeployOrchestrator::test_deployment_state_tracking PASSED
test_orchestrator.py::TestDeployOrchestrator::test_list_deployments PASSED
test_orchestrator.py::TestDeployOrchestrator::test_get_deployment_not_found PASSED
test_orchestrator.py::TestEnvironmentAgent::test_health_check PASSED
test_orchestrator.py::TestEnvironmentAgent::test_apply_deployment PASSED
test_orchestrator.py::TestEnvironmentAgent::test_verify_deployment PASSED
test_orchestrator.py::TestEnvironmentAgent::test_rollback PASSED
test_orchestrator.py::TestEnvironmentAgent::test_deploy_history PASSED
```

### Loading the OPA Policy (Production)

If running OPA as a sidecar or standalone service:

```bash
# Upload the deploy policy to OPA
curl -X PUT http://localhost:8181/v1/policies/deploy \
  --data-binary @examples/deploy_orchestrator/policies/deploy.rego
```

Verify the policy is loaded:

```bash
curl http://localhost:8181/v1/policies/deploy | jq .result.raw
```

## Testing Walkthrough

The test suite uses `MockIdentityProvider` and `MockAuthorizationProvider` from `agentweave.testing` to run without SPIRE or OPA infrastructure. Each test class targets a different component.

### TestDeployOrchestrator

This class validates the orchestrator's coordination logic and safety gates.

| Test | What it validates |
|---|---|
| `test_staging_deployment_succeeds` | A deployment to staging completes without prerequisites. The result contains a `deploy_id`, the correct service/version/environment, and state `"complete"`. |
| `test_production_blocked_without_staging` | A deployment to production is rejected when the service has never been deployed to staging. The response includes an `"error"` key and a reason mentioning the staging requirement. |
| `test_production_succeeds_after_staging` | After deploying `web-app v2.0.0` to staging (which succeeds), deploying the same version to production also succeeds. This is the happy-path end-to-end flow. |
| `test_production_blocked_version_mismatch` | After staging `v1.0.0`, attempting to deploy `v2.0.0` to production is rejected. The error message references the staged version `1.0.0`, helping operators understand the mismatch. |
| `test_rollback_on_failure` | Calling `deploy_with_rollback` with `simulate_failure=True` produces a `"rolled_back"` state. The step history contains the full progression: `deploying -> verifying -> rolling_back -> rolled_back`. |
| `test_deployment_state_tracking` | A successful staging deployment records exactly three state transitions: `["deploying", "verifying", "complete"]`. |
| `test_list_deployments` | After two staging deployments, `list_deployments()` returns count 2. Filtering by `environment="production"` returns count 0. |
| `test_get_deployment_not_found` | Querying a nonexistent `deploy_id` returns an error dict rather than raising an exception, enabling graceful error handling in A2A responses. |

### TestEnvironmentAgent

This class validates the environment agent's capability implementations, including SPIFFE-based access control via `RequestContext`.

| Test | What it validates |
|---|---|
| `test_health_check` | Returns the environment name, health status (`True`), and current version (`None` before any deployment). No `RequestContext` is required -- health checks are publicly accessible. |
| `test_apply_deployment` | Sets a `RequestContext` with the orchestrator's SPIFFE ID, then calls `apply_deployment`. Verifies the version is set, `previous_version` is `None` on first deploy, and `"2.0.0"` on second deploy. |
| `test_verify_deployment` | After applying `v2.0.0`, verifying the same version returns `healthy: True` and `version_match: True`. Verifying a different version (`v1.0.0`) returns `healthy: False` and `version_match: False`. |
| `test_rollback` | After deploying `v1.0.0` then `v2.0.0`, rolling back restores `v1.0.0` as the current version. The response includes `rolled_back_from: "2.0.0"` and `current_version: "1.0.0"`. |
| `test_deploy_history` | After two deploys and one rollback, the history contains 3 entries. The first entry has `action: "deploy"` and the last has `action: "rollback"`. |

Note how the environment agent tests explicitly set and clear the `RequestContext` to simulate the orchestrator's SPIFFE ID:

```python
ctx = RequestContext.create(
    caller_id="spiffe://devops.example/agent/orchestrator",
    metadata={"task_type": "apply_deployment"},
)
set_current_context(ctx)
try:
    result = await staging_agent.apply_deployment(service="web-app", version="2.0.0")
    # ... assertions
finally:
    set_current_context(None)
```

This pattern mirrors what happens in production when an A2A request arrives: the server extracts the caller's SPIFFE ID from the mTLS peer certificate and sets it in the `RequestContext` before dispatching to the capability handler.

## Production Deployment Considerations

The example demonstrates the core patterns. A production implementation would extend them in several directions.

### Real Kubernetes Integration

Replace the in-memory version tracking with actual Kubernetes operations:

```python
@capability("apply_deployment")
@requires_peer("spiffe://devops.example/agent/orchestrator")
@audit_log()
async def apply_deployment(self, service: str, version: str) -> dict:
    # Helm upgrade or ArgoCD sync
    result = await helm_upgrade(
        release=service,
        chart=f"charts/{service}",
        set_values={"image.tag": version},
        namespace=self.env_name,
        wait=True,
        timeout="120s",
    )
    # ...
```

For ArgoCD-managed environments, the agent could trigger an ArgoCD Application sync and poll for health:

```python
await argocd_client.sync(app_name=f"{service}-{self.env_name}")
await argocd_client.wait_for_health(app_name=f"{service}-{self.env_name}", timeout=180)
```

### Health Check Probes

Extend `verify_deployment` to run actual HTTP health checks, Kubernetes readiness probe queries, or smoke test suites:

```python
async def verify_deployment(self, service: str, version: str) -> dict:
    # Check Kubernetes rollout status
    rollout_ok = await k8s_check_rollout(service, self.env_name)

    # Run HTTP health check against the service endpoint
    health_ok = await http_health_check(
        url=f"https://{service}.{self.env_name}.internal/healthz",
        expected_status=200,
        timeout=10,
    )

    # Run smoke tests
    smoke_ok = await run_smoke_tests(service, self.env_name)

    return {
        "healthy": rollout_ok and health_ok and smoke_ok,
        # ...
    }
```

### Canary and Progressive Rollout

For large-scale production deployments, the state machine can be extended with intermediate states:

```
pending -> deploying -> canary_routing (5%) -> verifying_canary
       -> scaling (25%) -> verifying_scale -> scaling (100%) -> complete
```

Each transition checkpoint runs verification, and any failure triggers rollback to the last known-good state.

### Notification and Approval Workflows

Integrate Slack or PagerDuty notifications at key state transitions:

- `DEPLOYING` -- Notify the `#deployments` channel with service, version, environment, and the deploy initiator's identity.
- `ROLLING_BACK` -- Page the on-call engineer and post to `#incidents`.
- `COMPLETE` -- Post a summary with timing metrics and the audit trail link.

For high-risk production deployments, add a manual approval gate between staging success and production deploy. The orchestrator can hold the deployment in a `PENDING_APPROVAL` state until an authorized approver (identified by SPIFFE ID) confirms.

### Persistent State

The example uses in-memory dictionaries. Production deployments should persist state to a durable store (PostgreSQL, DynamoDB, etcd) so that orchestrator restarts do not lose deployment records or staging success mappings. The deployment records themselves serve as the audit log -- store them immutably.

### Circuit Breaker and Retry Configuration

The orchestrator's YAML configuration already defines circuit breaker and retry policies:

```yaml
transport:
  circuit_breaker:
    failure_threshold: 3
    recovery_timeout: 30
  retry:
    max_retries: 3
    backoff_base: 1.0
```

In production, these protect against cascading failures when an environment agent is unreachable. If the staging environment agent fails 3 consecutive health checks, the circuit breaker opens and all deployment attempts to staging fail fast for 30 seconds rather than timing out repeatedly.

### Multi-Region and Blue-Green

For blue-green deployments, run two `EnvironmentAgent` instances per environment (blue and green). The orchestrator deploys to the inactive instance, verifies it, then switches traffic at the load balancer. Rollback is instant -- switch traffic back to the previously active instance.

## File Reference

```
examples/deploy_orchestrator/
  orchestrator.py              # DeployOrchestrator and EnvironmentAgent classes
  test_orchestrator.py         # Full test suite (13 tests)
  config/
    orchestrator.yaml          # Orchestrator configuration (OPA, SPIFFE, TLS 1.3)
    environment.yaml           # Environment agent configuration template
  policies/
    deploy.rego                # OPA authorization policy (3 rules, default deny)
```

## Key Takeaways

**1. The secure path is the only path.** The orchestrator does not offer an "emergency bypass" flag for production deployments. If a version has not passed staging, it cannot reach production. Period. This is not a warning or a soft gate -- it is a hard enforcement built into the orchestrator's logic and the OPA policy.

**2. Defense in depth through layered enforcement.** Environment agents are protected by both `@requires_peer` (in-process SPIFFE ID check) and OPA policy (external policy engine). Compromising one layer does not compromise the system.

**3. Cryptographic identity replaces shared secrets.** Traditional CI/CD pipelines authenticate with API keys, tokens, or shared service account credentials. In this architecture, every agent has a unique SPIFFE identity backed by an X.509 certificate. The identity is verifiable, rotatable, and auditable. A leaked API key grants access until revoked; a SPIFFE SVID is short-lived and automatically rotated.

**4. State machines make deployments auditable.** Every deployment passes through a defined sequence of states. Each transition is timestamped and logged. Auditors can reconstruct the complete lifecycle of any deployment from the step history -- what happened, when, and which cryptographic identity authorized each transition.

**5. Rollback is a first-class operation.** Rollback is not an afterthought or a manual `kubectl rollout undo`. It is a defined state machine path (`verifying -> rolling_back -> rolled_back`) that the orchestrator triggers automatically on verification failure. The environment agent retains the previous version specifically to enable single-step rollback.

**6. Testing without infrastructure.** The test suite runs without SPIRE, OPA, or Kubernetes. `MockIdentityProvider` and `MockAuthorizationProvider` substitute for real infrastructure, while `RequestContext` simulates the SPIFFE ID that would be extracted from an mTLS peer certificate in production. This enables fast, reliable CI testing of security-critical logic.
