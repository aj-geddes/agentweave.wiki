# RAG Knowledge Base

> A secure, role-based knowledge retrieval system for enterprise AI research teams

## Real-World Scenario

Consider a mid-size biotechnology firm -- Helix Therapeutics -- with roughly 200 researchers distributed across three departments: genomics, drug discovery, and clinical trials. Each department generates thousands of internal documents per year: experiment reports, protein structure analyses, regulatory filings, and partner collaboration notes. Leadership wants to give every researcher the ability to search and summarize this collective knowledge through an AI-powered retrieval system, but the compliance and security constraints are severe. FDA 21 CFR Part 11 and EMA Annex 11 require that every data access event be attributable to a specific identity, that document ingestion be restricted to authorized personnel, and that a tamper-evident audit trail exist for every query and mutation. A general-purpose search tool with API keys and role strings in HTTP headers does not meet these requirements.

The immediate pain points are threefold. First, unauthorized data ingestion: without cryptographic identity verification, any service with the right API key could push documents into the knowledge base -- including a compromised CI pipeline or a misconfigured partner integration. A leaked key would be indistinguishable from a legitimate admin. Second, uncontrolled access to proprietary research: external collaborators from partner universities need to search published findings but must never see internal annotations, patent-pending formulations, or pre-submission regulatory notes. Network-level controls (VPNs, IP allowlists) are brittle and do not express the fine-grained intent of "Dr. Martinez at Stanford can search genomics papers but cannot see clinical trial adverse-event reports." Third, the absence of a compliance-grade audit trail: when an FDA auditor asks "who accessed document X and when," the answer must come from cryptographically verified identities, not from application-layer username fields that any caller can spoof.

This example builds exactly that system using AgentWeave. The `KnowledgeBaseAgent` acts as the central document repository, exposing four capabilities -- search, index, summarize, and stats -- each protected by layered security. SPIFFE provides every agent with a cryptographic X.509 identity (an SVID) that is verified at the TLS handshake level, not in application code. OPA evaluates Rego policies on every request, enforcing that only agents within the `research.example` trust domain can search and that only admin-pattern SPIFFE IDs can index new documents. The `@audit_log()` decorator ensures that every access event -- including the caller's verified SPIFFE ID, the action performed, and the wall-clock duration -- is recorded in a structured, machine-readable format suitable for regulatory submission.

A separate `ResearchAssistantAgent` demonstrates the agent-to-agent collaboration pattern: it receives a natural-language question, calls the knowledge base agent's `search` capability to find relevant documents, then calls `summarize` on each result to build a synthesized answer. Both calls traverse the full security stack -- mTLS connection establishment, OPA policy evaluation, audit logging -- with zero additional code from the developer. The secure path is the only path.

## Architecture

```
 +---------------------------------+                     +---------------------------------+
 |   ResearchAssistantAgent        |     A2A (mTLS)      |   KnowledgeBaseAgent            |
 |                                 | ------------------> |                                 |
 |  SPIFFE ID:                     |  search, summarize   |  SPIFFE ID:                     |
 |  spiffe://research.example/     |                     |  spiffe://research.example/     |
 |         agent/researcher        |                     |         agent/knowledge-base    |
 +---------------------------------+                     |                                 |
                                                         |  Capabilities:                  |
 +---------------------------------+     A2A (mTLS)      |    search    (any peer)         |
 |   AdminAgent                    | ------------------> |    summarize (any peer)         |
 |                                 |  index               |    index     (admin only)       |
 |  SPIFFE ID:                     |                     |    stats     (any peer)         |
 |  spiffe://research.example/     |                     +---------+-----------------------+
 |         agent/admin             |                               |
 +---------------------------------+                               |
                                                                   v
 +---------------------------------+     A2A (mTLS)      +---------------------------------+
 |   ExternalCollaboratorAgent     | ------------------> |   OPA Policy Engine             |
 |                                 |  search (allowed)    |   (policies/authz.rego)         |
 |  SPIFFE ID:                     |  index  (denied)     |                                 |
 |  spiffe://partner.university/   | ----X (denied by     |   - default deny                |
 |         agent/collab            |    cross-domain rule) |   - domain-scoped search        |
 +---------------------------------+                     |   - admin-only indexing          |
                                                         |   - cross-domain deny            |
                                                         +---------------------------------+
```

**Request flow for a search operation:**

1. The `ResearchAssistantAgent` calls `self.call_agent()` targeting `spiffe://research.example/agent/knowledge-base` with `task_type="search"`.
2. AgentWeave performs an **outbound authorization check** on the caller side: "Is this agent allowed to call the knowledge base's search capability?"
3. An mTLS connection is established. Both agents present their SPIFFE X.509 SVIDs. The TLS handshake itself verifies that both identities are issued by trust roots within the `research.example` domain.
4. The request arrives at the `KnowledgeBaseAgent`. The `@capability("search")` decorator triggers an **inbound authorization check**: the agent's authorization provider (OPA in production, `MockAuthorizationProvider` in tests) evaluates whether the caller's SPIFFE ID is permitted to invoke `search`.
5. The `@audit_log()` decorator records the caller, action, success/failure, and duration.
6. Inside the handler, `get_current_context()` provides the caller's verified SPIFFE ID for per-caller behavior (logging, filtering, etc.).
7. The result is returned over the authenticated mTLS channel.

**Request flow for an index operation (additional layer):**

Steps 1-4 are the same, but after the `@capability("index")` inbound authorization check passes, the `@requires_peer("spiffe://*/agent/admin*")` decorator performs an additional SPIFFE ID pattern match using `fnmatch`. Even if OPA policy is misconfigured to allow a non-admin caller, this code-level constraint rejects the call. Defense in depth.

## How It Works

### Agent Capabilities

The `KnowledgeBaseAgent` exposes four capabilities, each registered via the `@capability` decorator. When the agent starts, `SecureAgent.register_capabilities()` scans the instance for methods bearing `_capability_metadata` and registers them as A2A-callable endpoints.

#### search

**What it does:** Accepts a query string, an optional `max_results` limit, and optional metadata `filters`. Performs keyword matching against document titles and content, then returns matching documents with snippets and metadata.

**Who can call it:** Any agent whose SPIFFE ID starts with `spiffe://research.example/`. This includes researchers, admins, and any internal service within the trust domain. External collaborators from a different trust domain are blocked by the OPA cross-domain deny rule.

**Decorator stack:**

```python
@capability("search")
@audit_log()
async def search(
    self,
    query: str,
    max_results: int = 5,
    filters: Optional[dict] = None,
) -> dict:
```

The `@capability("search")` decorator registers the method and wraps it with an inbound authorization check. The `@audit_log()` decorator (applied inside `@capability`) records the caller identity, action name, success/failure, and execution time for every invocation.

#### index

**What it does:** Adds a new document to the knowledge base with a title, content body, and optional metadata dictionary. Returns the assigned document ID.

**Who can call it:** Only agents whose SPIFFE ID matches the pattern `spiffe://*/agent/admin*`. This is enforced at two independent layers: OPA policy requires the caller SPIFFE ID to start with `spiffe://research.example/agent/admin`, and the `@requires_peer` decorator performs an `fnmatch` pattern check against `spiffe://*/agent/admin*`.

**Decorator stack:**

```python
@capability("index")
@requires_peer("spiffe://*/agent/admin*")
@audit_log()
async def index(
    self,
    title: str,
    content: str,
    metadata: Optional[dict] = None,
) -> dict:
```

The execution order matters. `@capability("index")` is the outermost decorator and fires first, performing the OPA inbound authorization check. If that passes, `@requires_peer("spiffe://*/agent/admin*")` fires next, checking the caller's SPIFFE ID against the glob pattern. Finally, `@audit_log()` wraps the innermost function, logging the operation. If either security check fails, a `PermissionError` is raised before the handler body executes.

#### summarize

**What it does:** Given a `document_id`, returns the document's title, a summary (truncated content in this example; an LLM call in production), and a word count. Returns an error structure if the document does not exist.

**Who can call it:** Any agent in the `research.example` trust domain (same as search).

**Decorator stack:**

```python
@capability("summarize")
@audit_log()
async def summarize(self, document_id: str) -> dict:
```

#### stats

**What it does:** Returns the total document count, total query count, and the ten most recent access log entries. Useful for dashboards and operational monitoring.

**Who can call it:** Any agent in the `research.example` trust domain. Note that `stats` does not carry `@audit_log()` -- it is a read-only operational endpoint where per-call audit logging was deemed unnecessary.

**Decorator stack:**

```python
@capability("stats")
async def stats(self) -> dict:
```

### The ResearchAssistantAgent

The `ResearchAssistantAgent` demonstrates agent-to-agent orchestration. Its single capability, `research`, implements a three-step RAG workflow:

```python
@capability("research")
async def research(self, question: str) -> dict:
    # Step 1: Search the knowledge base agent
    search_results = await self.call_agent(
        target="spiffe://research.example/agent/knowledge-base",
        task_type="search",
        payload={"query": question, "max_results": 3},
    )

    # Step 2: Get summaries of top results
    summaries = []
    for result in search_results.get("results", []):
        summary = await self.call_agent(
            target="spiffe://research.example/agent/knowledge-base",
            task_type="summarize",
            payload={"document_id": result["id"]},
        )
        summaries.append(summary)

    # Step 3: Synthesize answer
    return {
        "question": question,
        "sources": search_results.get("results", []),
        "summaries": summaries,
        "answer": f"Based on {len(summaries)} sources, ...",
    }
```

Each `call_agent()` invocation traverses the full security stack: outbound authorization check on the caller side, mTLS handshake, inbound authorization check on the knowledge base side, and audit logging. The developer writes `await self.call_agent(...)` and AgentWeave handles the rest.

### Identity and Access Control

The example uses the `research.example` SPIFFE trust domain. In a production deployment, SPIRE (the SPIFFE Runtime Environment) would issue short-lived X.509 SVIDs to each agent workload, automatically rotated before expiry. The trust domain defines the boundary of mutual trust: agents within `research.example` can verify each other's certificates because they share a common trust root.

The identity model assigns SPIFFE IDs based on organizational role:

| Role | SPIFFE ID | Permissions |
|------|-----------|-------------|
| Knowledge Base Agent | `spiffe://research.example/agent/knowledge-base` | Serves all four capabilities |
| Researcher | `spiffe://research.example/agent/researcher` | search, summarize, stats |
| Admin | `spiffe://research.example/agent/admin` | search, summarize, stats, index |
| External Collaborator | `spiffe://partner.university/agent/collab` | Denied (cross-domain) |

When Dr. Chen from the genomics team searches for "CRISPR delivery mechanisms," the following happens: her research assistant agent presents its SVID (`spiffe://research.example/agent/researcher`) during the mTLS handshake. The knowledge base agent extracts the caller's SPIFFE ID from the peer certificate. The `@capability("search")` decorator passes this ID to OPA, which evaluates `startswith(input.caller_spiffe_id, "spiffe://research.example/")` and returns `allow`. The audit log records that `spiffe://research.example/agent/researcher` searched for "CRISPR delivery mechanisms" at 14:23:07 UTC, returning 3 results in 12ms.

When the same researcher's agent attempts to call `index` -- perhaps due to a bug or a compromised downstream dependency -- two independent checks reject the call. First, OPA evaluates the index rule and finds that the caller's SPIFFE ID does not start with `spiffe://research.example/agent/admin`. Second, even if OPA were bypassed, the `@requires_peer("spiffe://*/agent/admin*")` decorator performs a local pattern match and raises `PermissionError`. The audit log records the denied attempt.

### OPA Policy Breakdown

The Rego policy in `policies/authz.rego` implements the authorization logic:

```rego
package agentweave.authz

import rego.v1

# Default deny - secure by default
default allow := false
```

**Line 1-2:** The policy lives in the `agentweave.authz` package, matching the `policy_path` in `config.yaml`. The `import rego.v1` enables modern Rego syntax.

**Line 5:** The default decision is `false`. If no rule explicitly grants access, the request is denied. This is the foundational security principle: fail closed, not open.

```rego
# Allow any agent in research.example domain to search and summarize
allow if {
    input.action in ["search", "summarize", "stats"]
    startswith(input.caller_spiffe_id, "spiffe://research.example/")
}
```

**Lines 8-11:** This rule grants access to the read-only capabilities (`search`, `summarize`, `stats`) for any caller whose SPIFFE ID begins with `spiffe://research.example/`. In business terms: any agent that belongs to Helix Therapeutics' internal trust domain can query the knowledge base. The check is against the cryptographically verified SPIFFE ID, not a user-supplied header or token.

```rego
# Only admin agents can index documents
allow if {
    input.action == "index"
    startswith(input.caller_spiffe_id, "spiffe://research.example/agent/admin")
}
```

**Lines 14-17:** This rule grants access to the `index` capability only when the caller's SPIFFE ID starts with `spiffe://research.example/agent/admin`. In business terms: only the designated admin service -- operated by the data engineering team -- can ingest new documents. A researcher's agent, a CI pipeline, or a partner integration cannot modify the knowledge base, even if they possess valid credentials for the trust domain.

```rego
# Deny cross-domain access by default
deny if {
    caller_domain := split(input.caller_spiffe_id, "/")[2]
    resource_domain := split(input.resource_spiffe_id, "/")[2]
    caller_domain != resource_domain
}
```

**Lines 20-24:** This explicit deny rule extracts the trust domain from both the caller and resource SPIFFE IDs and rejects requests where they differ. In business terms: a collaborator from `partner.university` cannot access resources in `research.example`, and vice versa. This enforces zero-trust boundaries at the policy level, complementing the mTLS trust root separation at the transport level. Even if two organizations federate their SPIFFE trust bundles (allowing mTLS connections to succeed), this policy rule still prevents cross-domain data access unless explicitly overridden.

## Running the Example

### Prerequisites

```bash
# Clone the repository and install AgentWeave in development mode
cd /home/aj-geddes/dev/claude-projects/agentweave
python3 -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
```

### Run the Agent (Standalone)

The `main()` function starts the `KnowledgeBaseAgent` with an in-memory document store pre-loaded with three sample documents. In a real deployment, SPIFFE/SPIRE and OPA would be running as sidecar or daemon processes alongside the agent.

```bash
cd examples/rag_knowledge_base
python knowledge_agent.py
```

Without a running SPIRE agent and OPA server, the agent falls back to the `mtls-static` identity provider and `allow-all` authorization provider configured in the `AgentConfig`, making it suitable for local development and demonstration.

### Run the Tests

The tests use `MockIdentityProvider` and `MockAuthorizationProvider`, so they require no external infrastructure:

```bash
# From the repository root
pytest examples/rag_knowledge_base/test_knowledge_agent.py -v
```

Expected output:

```
test_knowledge_agent.py::TestKnowledgeBaseSearch::test_search_returns_matching_documents PASSED
test_knowledge_agent.py::TestKnowledgeBaseSearch::test_search_with_no_results PASSED
test_knowledge_agent.py::TestKnowledgeBaseSearch::test_search_respects_max_results PASSED
test_knowledge_agent.py::TestKnowledgeBaseSearch::test_search_with_filters PASSED
test_knowledge_agent.py::TestKnowledgeBaseIndex::test_index_creates_document PASSED
test_knowledge_agent.py::TestKnowledgeBaseIndex::test_index_denied_for_non_admin PASSED
test_knowledge_agent.py::TestKnowledgeBaseSummarize::test_summarize_existing_document PASSED
test_knowledge_agent.py::TestKnowledgeBaseSummarize::test_summarize_missing_document PASSED
test_knowledge_agent.py::TestKnowledgeBaseStats::test_stats_returns_counts PASSED
test_knowledge_agent.py::TestAuthorizationRules::test_researcher_can_search PASSED
test_knowledge_agent.py::TestAuthorizationRules::test_admin_can_index PASSED
test_knowledge_agent.py::TestAuthorizationRules::test_researcher_cannot_index PASSED
```

### Test the OPA Policy Directly

If you have OPA installed, you can evaluate the Rego policy independently:

```bash
# Start OPA with the policy
opa run --server policies/

# Test a search request (should return {"result": true})
curl -X POST http://localhost:8181/v1/data/agentweave/authz/allow \
  -d '{
    "input": {
      "caller_spiffe_id": "spiffe://research.example/agent/researcher",
      "resource_spiffe_id": "spiffe://research.example/agent/knowledge-base",
      "action": "search"
    }
  }'

# Test an index request from a researcher (should return {"result": false})
curl -X POST http://localhost:8181/v1/data/agentweave/authz/allow \
  -d '{
    "input": {
      "caller_spiffe_id": "spiffe://research.example/agent/researcher",
      "resource_spiffe_id": "spiffe://research.example/agent/knowledge-base",
      "action": "index"
    }
  }'
```

## Testing Walkthrough

The test suite is organized into five classes, each targeting a different aspect of the system. All tests use dependency-injected mock providers, demonstrating AgentWeave's testability story.

### Test Fixtures

Three fixtures wire up the test environment:

- **`identity`** -- A `MockIdentityProvider` that returns `spiffe://research.example/agent/knowledge-base` as the agent's own SPIFFE ID. No real certificates or SPIRE daemon required.
- **`authz`** -- A `MockAuthorizationProvider` with `default_allow=False` (matching production's default-deny posture). Explicit rules grant search to researchers, index to admins, and deny index to researchers -- at both the outbound (caller-side) and inbound (callee-side) levels.
- **`agent`** -- A fully constructed `KnowledgeBaseAgent` with the mock providers injected and two test documents pre-loaded.

### Search Tests (TestKnowledgeBaseSearch)

| Test | What it verifies | Why it matters |
|------|-----------------|----------------|
| `test_search_returns_matching_documents` | A query for "security" returns the security document | Confirms the core retrieval path works and returns correct results |
| `test_search_with_no_results` | A query for a nonexistent topic returns zero results | Ensures the agent handles empty result sets gracefully rather than raising exceptions |
| `test_search_respects_max_results` | Setting `max_results=1` limits output to one result | Validates that pagination/limiting works, which is critical when a production vector DB returns thousands of matches |
| `test_search_with_filters` | Filtering by `category: protocol` returns only protocol documents | Confirms metadata-based filtering, which maps to the real-world need for department-scoped or classification-scoped queries |

### Index Tests (TestKnowledgeBaseIndex)

| Test | What it verifies | Why it matters |
|------|-----------------|----------------|
| `test_index_creates_document` | An admin-context caller can index a new document | Confirms the happy path: authorized admins can ingest documents, and the document appears in the store with the correct ID and metadata |
| `test_index_denied_for_non_admin` | A researcher-context caller receives `PermissionError` | This is the critical security test. It proves that the `@requires_peer` decorator and the mock authorization rules work together to block unauthorized ingestion. In the biotech scenario, this prevents a compromised researcher agent from poisoning the knowledge base. |

Both index tests explicitly set up a `RequestContext` with the appropriate caller SPIFFE ID and clean it up in a `finally` block, demonstrating the pattern for testing context-dependent capabilities.

### Summarize Tests (TestKnowledgeBaseSummarize)

| Test | What it verifies | Why it matters |
|------|-----------------|----------------|
| `test_summarize_existing_document` | Summarizing `doc_0001` returns its title and word count | Confirms the summarization path produces the expected output structure |
| `test_summarize_missing_document` | Summarizing a nonexistent ID returns an error dict, not an exception | Validates graceful degradation: the agent returns a structured error rather than crashing, which is essential when the `ResearchAssistantAgent` iterates over search results that may include stale document IDs |

### Stats Test (TestKnowledgeBaseStats)

| Test | What it verifies | Why it matters |
|------|-----------------|----------------|
| `test_stats_returns_counts` | Stats reports `total_documents: 2` for the pre-loaded fixture | Confirms the operational monitoring endpoint reflects the actual state of the document store |

### Authorization Rule Tests (TestAuthorizationRules)

These tests operate directly on the `MockAuthorizationProvider`, bypassing the agent entirely. They verify that the authorization policy configuration is correct in isolation.

| Test | What it verifies | Why it matters |
|------|-----------------|----------------|
| `test_researcher_can_search` | Outbound check allows researcher to call search on the knowledge base | Confirms the policy grants read access to the expected role |
| `test_admin_can_index` | Outbound check allows admin to call index on the knowledge base | Confirms the policy grants write access to the expected role |
| `test_researcher_cannot_index` | Outbound check denies researcher from calling index on the knowledge base | Confirms the policy correctly blocks write access for non-admin roles. This test catches policy regressions: if someone accidentally broadens the index rule, this test fails. |

## Production Deployment Considerations

- **Replace mock providers with real SPIFFE/SPIRE.** Deploy a SPIRE server and register workload entries for each agent. The `config.yaml` already points to `unix:///run/spire/sockets/agent.sock` -- in Kubernetes, this is typically mounted from a SPIRE agent DaemonSet. SVIDs will be automatically issued and rotated.

- **Deploy OPA as a sidecar or centralized service.** The `config.yaml` configures `opa_endpoint: "http://localhost:8181"` with `default_action: deny`. In production, bundle the Rego policies into an OPA deployment, enable decision logging for the audit trail, and consider OPA's bundle API for policy distribution across a fleet of agents.

- **Replace the in-memory document store with a vector database.** The example uses a Python dictionary with keyword matching. Production deployments should use a vector database (ChromaDB, Pinecone, Weaviate, pgvector) for semantic similarity search. The `search` method's interface (query string in, ranked results out) remains the same; only the implementation changes.

- **Implement real document chunking and embedding.** The `index` capability currently stores documents as-is. Production RAG systems must chunk documents into passages, compute embeddings via a model (e.g., via another AgentWeave agent wrapping an embedding API), and store the vectors alongside metadata.

- **Extend OPA policies for document-level access control.** The current policy checks caller identity and action type. In a regulated environment, you would extend the policy to inspect document metadata (classification level, department, regulatory status) and cross-reference it with caller attributes (clearance level, department membership) stored in the policy's external data.

- **Enable observability.** The `config.yaml` already configures metrics on port 9090 and OTLP tracing to `localhost:4318`. In production, wire these to Prometheus/Grafana and Jaeger/Tempo to get full visibility into request latency, authorization decision rates, and cross-agent call traces.

## Key Takeaways

- **Security is declarative, not procedural.** The `@capability`, `@requires_peer`, and `@audit_log` decorators express security intent directly on the method definition. Developers do not write authorization checks in handler bodies; the framework enforces them automatically.

- **Defense in depth is built into the decorator stack.** The `index` capability is protected by three independent mechanisms: OPA policy evaluation (via `@capability`), SPIFFE ID pattern matching (via `@requires_peer`), and cryptographic identity verification (via mTLS at the transport layer). Compromising any single layer is insufficient.

- **Testing without infrastructure is a first-class concern.** `MockIdentityProvider` and `MockAuthorizationProvider` allow the full security model to be tested with `pytest` in milliseconds, with no SPIRE daemon, OPA server, or TLS certificates. The mock authorization provider mirrors the production default-deny posture, so tests that pass with mocks will not silently fail in production due to a more restrictive policy.

- **Agent-to-agent orchestration is transparent.** The `ResearchAssistantAgent` calls `self.call_agent()` with a SPIFFE ID target and a task type. The SDK handles outbound authorization, mTLS connection establishment, A2A protocol serialization, and inbound authorization on the receiving side. The developer's code expresses only the business logic: search, then summarize, then synthesize.
