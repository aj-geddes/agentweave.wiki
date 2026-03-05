# HIPAA-Compliant Healthcare Records Gateway

> Field-level access control and audit trails for cross-organization health data exchange

**Source code:** [`examples/healthcare_gateway/`](https://github.com/aj-geddes/agentweave/tree/main/examples/healthcare_gateway)

---

## Real-World Scenario

Springfield General Hospital is a 400-bed regional medical center that serves approximately 50,000 patients per year across central Illinois. Its electronic health record (EHR) system holds decades of patient data -- demographics, diagnoses coded in ICD-10-CM, medication lists referencing NDC drug codes, laboratory results, clinical notes, and social history. The hospital's IT department has been tasked with building a gateway that allows authorized external organizations to request patient data electronically, without granting blanket access to the EHR.

Three categories of consumers need access to patient records. First, internal clinical staff -- physicians, nurses, lab technicians -- require full access to every field in a patient's chart so they can deliver treatment. Second, insurance companies such as Acme Health and Midwest Mutual need claim-relevant data (diagnosis codes, medication lists, dates of service) to adjudicate reimbursement claims. They do not need -- and must not receive -- the patient's home address, phone number, Social Security number, or clinical notes. Third, the hospital's compliance officers need the ability to audit every data access event: who accessed what, when, and for what stated purpose. These three access patterns must coexist on the same gateway, with the access control boundary enforced cryptographically rather than by application-layer convention.

The legal framework governing this exchange is the Health Insurance Portability and Accountability Act (HIPAA). The HIPAA Privacy Rule (45 CFR 164.502) establishes the principle that covered entities may use or disclose protected health information (PHI) only for treatment, payment, or health care operations -- and even then, the Minimum Necessary Standard (45 CFR 164.502(b)) requires that disclosures be limited to the minimum amount of PHI reasonably necessary to accomplish the purpose. The HIPAA Security Rule (45 CFR 164.312) mandates technical safeguards including access controls (164.312(a)), audit controls (164.312(b)), integrity controls (164.312(c)), and transmission security (164.312(e)). The HITECH Act of 2009 strengthened enforcement by introducing breach notification requirements and increasing civil penalties to $100--$50,000 per incident, with an annual cap of $1.5 million per violation category. The Office for Civil Rights (OCR) actively investigates complaints; the largest HIPAA settlement to date exceeded $16 million.

Consider a concrete scenario that this example implements. Jane Smith (patient ID P001) is a 40-year-old patient at Springfield General. She has been diagnosed with Type 2 diabetes mellitus (ICD-10: E11.9) and essential hypertension (ICD-10: I10). She takes Metformin 500mg twice daily and Lisinopril 10mg once daily. Her most recent HbA1c result was 7.2% (above normal), and her blood pressure reading was 138/88 mmHg (elevated). Her clinical notes indicate she is managing her conditions well with a follow-up in three months. She also receives mental health counseling -- a fact recorded in clinical notes that is afforded additional protection under 42 CFR Part 2. Her insurance company, Acme Health (insurance ID INS-A-789456), has submitted claim CLM-001 for her ongoing diabetes treatment. The gateway must provide Acme Health with her diagnosis codes and medication list so it can adjudicate the claim, but it must withhold her address (123 Main St, Springfield, IL), phone number (555-0101), masked SSN (***-**-1234), lab results, and all clinical notes. If the gateway discloses any of those fields to the insurance company, it constitutes a HIPAA violation.

This example demonstrates how AgentWeave enforces these requirements at the infrastructure level. Rather than relying on application developers to remember which fields to filter, the SDK uses SPIFFE-based cryptographic identity to determine the caller's trust domain, OPA policies to authorize the action, and a declarative field-level access control map to strip unauthorized fields before the response leaves the gateway. Every access -- granted or denied -- is recorded in an immutable audit trail that compliance officers can query at any time. The result is a system where the secure path is the only path: there is no API call that an insurance agent can make to retrieve a patient's SSN, because the filtering layer operates below the capability handler.

---

## Architecture

```
  Hospital Trust Domain                         Insurance Trust Domain
  (hospital.health)                             (insurance.health)
 ┌─────────────────────────────────────┐       ┌────────────────────────────┐
 │                                     │       │                            │
 │  ┌──────────────────────┐           │       │  ┌──────────────────────┐  │
 │  │ EHR Agent            │           │       │  │ Claims Agent         │  │
 │  │ spiffe://hospital.   │           │       │  │ spiffe://insurance.  │  │
 │  │ health/agent/ehr     │           │       │  │ health/agent/claims  │  │
 │  └──────────┬───────────┘           │       │  └──────────┬───────────┘  │
 │             │ lookup_patient        │       │             │ process_claim │
 │             │ get_records           │       │             │ verify_coverage│
 │             │ (full access)         │       │             │              │
 │             ▼                       │       │             │              │
 │  ┌──────────────────────────────┐   │  mTLS │             │              │
 │  │     RecordsAgent             │◄──┼───────┼─────────────┘              │
 │  │ spiffe://hospital.health/   │   │ A2A   │   get_claim_data           │
 │  │ agent/records                │   │ JSON- │   (filtered access only)   │
 │  │                              │   │ RPC   │                            │
 │  │  ┌─────────────────────────┐ │   │       │                            │
 │  │  │ Field-Level Filter      │ │   │       │                            │
 │  │  │ ┌─────────────────────┐ │ │   │       │                            │
 │  │  │ │ ACCESS_LEVELS map   │ │ │   │       │                            │
 │  │  │ │ hospital_internal → │ │ │   │       │                            │
 │  │  │ │   ALL fields        │ │ │   │       │                            │
 │  │  │ │ insurance_claim  →  │ │ │   │       │                            │
 │  │  │ │   6 fields only     │ │ │   │       │                            │
 │  │  │ │ insurance_verify →  │ │ │   │       │                            │
 │  │  │ │   4 fields only     │ │ │   │       │                            │
 │  │  │ └─────────────────────┘ │ │   │       │                            │
 │  │  └─────────────────────────┘ │   │       │                            │
 │  │                              │   │       │                            │
 │  │  ┌─────────────────────────┐ │   │       │                            │
 │  │  │ Audit Trail             │ │   │       │                            │
 │  │  │ caller, action, patient │ │   │       │                            │
 │  │  │ fields, justification   │ │   │       │                            │
 │  │  │ timestamp, granted/deny │ │   │       │                            │
 │  │  └─────────────────────────┘ │   │       │                            │
 │  └──────────────────────────────┘   │       │                            │
 │             ▲                       │       │                            │
 │             │ audit_report          │       │                            │
 │  ┌──────────┴───────────┐           │       │                            │
 │  │ Compliance Agent     │           │       │                            │
 │  │ spiffe://hospital.   │           │       │                            │
 │  │ health/agent/        │           │       │                            │
 │  │ compliance-officer   │           │       │                            │
 │  └──────────────────────┘           │       │                            │
 │                                     │       │                            │
 │  ┌──────────────────────────────┐   │       │                            │
 │  │ OPA Policy Engine            │   │       │                            │
 │  │ hospital.rego                │   │       │                            │
 │  │ default: DENY                │   │       │                            │
 │  └──────────────────────────────┘   │       │                            │
 └─────────────────────────────────────┘       └────────────────────────────┘
         ▲                 ▲
         │ SPIFFE SVIDs    │ SPIFFE SVIDs
    ┌────┴─────────────────┴────┐
    │      SPIRE Server(s)      │
    │  Trust bundle federation  │
    │  hospital.health <─────>  │
    │  insurance.health         │
    └───────────────────────────┘
```

**Key components:**

- **RecordsAgent** -- The gateway itself, running in the `hospital.health` trust domain. Exposes four capabilities: `lookup_patient`, `get_records`, `get_claim_data`, and `audit_report`.
- **ClaimsAgent** -- An insurance company agent running in the `insurance.health` trust domain. Calls `get_claim_data` on the RecordsAgent via cross-domain mTLS federation.
- **Field-Level Filter** -- A dictionary-driven filter (`ACCESS_LEVELS`) that strips unauthorized fields from patient records before they leave the gateway.
- **Audit Trail** -- An append-only log of every access event, queryable by compliance officers.
- **OPA Policy Engine** -- Rego policies that determine which SPIFFE identities can invoke which capabilities. Default action: deny.

---

## How It Works

### Field-Level Access Control

The core of the Minimum Necessary Standard implementation is the `ACCESS_LEVELS` dictionary, defined at module level in `gateway.py`:

```python
ACCESS_LEVELS = {
    "hospital_internal": [
        "patient_id", "name", "dob", "ssn", "address", "phone",
        "insurance_id", "diagnoses", "medications", "lab_results", "notes",
    ],
    "insurance_claim": [
        "patient_id", "name", "dob", "insurance_id",
        "diagnoses", "medications",
    ],
    "insurance_verify": [
        "patient_id", "name", "dob", "insurance_id",
    ],
}
```

This map defines three access tiers. The following table shows exactly which fields each tier can see:

| Field | Hospital Internal | Insurance Claim | Insurance Verify |
|-------|:-----------------:|:---------------:|:----------------:|
| `patient_id` | Yes | Yes | Yes |
| `name` | Yes | Yes | Yes |
| `dob` | Yes | Yes | Yes |
| `ssn` | Yes | **NO** | **NO** |
| `address` | Yes | **NO** | **NO** |
| `phone` | Yes | **NO** | **NO** |
| `insurance_id` | Yes | Yes | Yes |
| `diagnoses` | Yes | Yes | **NO** |
| `medications` | Yes | Yes | **NO** |
| `lab_results` | Yes | **NO** | **NO** |
| `notes` | Yes | **NO** | **NO** |

The `insurance_claim` tier provides the minimum data needed for claim adjudication: the patient's identity (name, DOB, insurance ID), diagnosis codes (needed to determine medical necessity), and medication list (needed to verify formulary coverage). The `insurance_verify` tier is even more restrictive, providing only enough data to confirm a patient's insurance enrollment. Neither tier includes the SSN, home address, phone number, lab results, or clinical notes.

The rationale for each exclusion:

- **SSN** -- Never needed for claim processing; its disclosure would create identity theft risk.
- **Address and phone** -- Not required for claim adjudication; disclosure violates the Minimum Necessary Standard.
- **Lab results** -- Clinical detail beyond what payers need; including them could influence coverage decisions based on clinical status rather than medical necessity.
- **Notes** -- May contain sensitive information (mental health, substance abuse, HIV status) protected under additional federal and state regulations (42 CFR Part 2, state mental health parity laws).

### Patient Lookup (Hospital Internal)

When a hospital internal agent (e.g., the EHR system at `spiffe://hospital.health/agent/ehr`) needs to look up a patient, it calls the `lookup_patient` capability:

```python
@capability("lookup_patient")
@requires_peer("spiffe://hospital.health/agent/*")
@audit_log()
async def lookup_patient(self, patient_id: str,
                         reason: str = "clinical") -> dict:
```

Three decorators enforce the security contract:

1. `@capability("lookup_patient")` -- Registers this method as a named capability in the A2A Agent Card.
2. `@requires_peer("spiffe://hospital.health/agent/*")` -- Rejects the call at the transport layer if the caller's SPIFFE ID does not match the `hospital.health` trust domain. This is enforced via mTLS certificate validation, not application logic.
3. `@audit_log()` -- Generates a structured audit event for every invocation.

The method retrieves the patient from the database, selects the `hospital_internal` access level (all 11 fields), logs the access, and returns the full record:

```python
fields = ACCESS_LEVELS["hospital_internal"]
self._log_access(caller, patient_id, "lookup_patient", fields, reason)
return self._filter_fields(patient, fields)
```

A successful hospital internal lookup for patient P001 returns:

```json
{
  "patient_id": "P001",
  "name": "Jane Smith",
  "dob": "1985-03-15",
  "ssn": "***-**-1234",
  "address": "123 Main St, Springfield, IL",
  "phone": "555-0101",
  "insurance_id": "INS-A-789456",
  "diagnoses": [
    {"code": "E11.9", "description": "Type 2 diabetes", "date": "2023-01-15"},
    {"code": "I10", "description": "Essential hypertension", "date": "2023-06-01"}
  ],
  "medications": [
    {"name": "Metformin", "dosage": "500mg", "frequency": "2x daily"},
    {"name": "Lisinopril", "dosage": "10mg", "frequency": "1x daily"}
  ],
  "lab_results": [
    {"test": "HbA1c", "value": "7.2%", "date": "2024-01-10", "status": "above_normal"},
    {"test": "Blood Pressure", "value": "138/88", "date": "2024-01-10", "status": "elevated"}
  ],
  "notes": "Patient managing conditions well. Follow-up in 3 months."
}
```

### Claim Data Access (Insurance)

When an insurance agent (e.g., `spiffe://insurance.health/agent/claims`) needs patient data to process a claim, it calls `get_claim_data`. This method implements a three-step validation pipeline before any data is returned:

```python
@capability("get_claim_data")
@requires_peer("spiffe://insurance.health/agent/*")
@audit_log()
async def get_claim_data(self, patient_id: str, claim_id: str,
                         justification: str) -> dict:
```

**Step 1: Claim existence.** The method verifies that the referenced claim ID exists in the active claims registry. If the claim does not exist, the request is denied and the denial is logged:

```python
claim = ACTIVE_CLAIMS.get(claim_id)
if not claim:
    self._log_access(caller, patient_id, "get_claim_data:denied",
                     [], f"Claim {claim_id} not found")
    return {"error": "Claim not found", "claim_id": claim_id}
```

**Step 2: Patient-claim matching.** The method verifies that the claim actually belongs to the requested patient. This prevents an insurance agent from using a valid claim ID to access a different patient's records:

```python
if claim["patient_id"] != patient_id:
    self._log_access(caller, patient_id, "get_claim_data:denied",
                     [], f"Claim {claim_id} does not match patient")
    return {"error": "Claim does not match patient"}
```

**Step 3: Claim status.** The method verifies that the claim is active. Closed or expired claims do not justify continued data access:

```python
if claim["status"] != "active":
    self._log_access(caller, patient_id, "get_claim_data:denied",
                     [], f"Claim {claim_id} is not active")
    return {"error": "Claim is not active"}
```

Only after all three checks pass does the method apply the `insurance_claim` field filter and return the data. The response includes metadata about data classification and retention obligations:

```json
{
  "claim_id": "CLM-001",
  "patient_data": {
    "patient_id": "P001",
    "name": "Jane Smith",
    "dob": "1985-03-15",
    "insurance_id": "INS-A-789456",
    "diagnoses": [
      {"code": "E11.9", "description": "Type 2 diabetes", "date": "2023-01-15"},
      {"code": "I10", "description": "Essential hypertension", "date": "2023-06-01"}
    ],
    "medications": [
      {"name": "Metformin", "dosage": "500mg", "frequency": "2x daily"},
      {"name": "Lisinopril", "dosage": "10mg", "frequency": "1x daily"}
    ]
  },
  "data_classification": "PHI - Insurance Claim Access",
  "retention_notice": "Data must be deleted after claim resolution"
}
```

Notice what is absent: no `ssn`, no `address`, no `phone`, no `lab_results`, no `notes`. The insurance agent has no API path to request these fields -- they are stripped before the response is constructed.

### Audit Trail System

Every data access event -- whether granted or denied -- is recorded by the `_log_access` method:

```python
def _log_access(self, caller: str, patient_id: str, action: str,
                fields_accessed: list[str], justification: str):
    entry = {
        "timestamp": datetime.now(timezone.utc).isoformat(),
        "caller": caller,
        "patient_id": patient_id,
        "action": action,
        "fields_accessed": fields_accessed,
        "justification": justification,
        "access_granted": True,
    }
    self._audit_trail.append(entry)
```

Each audit entry records six pieces of information:

| Audit Field | Description | HIPAA Requirement |
|-------------|-------------|-------------------|
| `timestamp` | UTC ISO-8601 timestamp of the access | 45 CFR 164.312(b) -- audit controls |
| `caller` | SPIFFE ID of the requesting agent | 45 CFR 164.312(a) -- unique user identification |
| `patient_id` | Which patient's data was accessed | 45 CFR 164.528 -- accounting of disclosures |
| `action` | The capability invoked (or `action:denied`) | 45 CFR 164.312(b) -- activity review |
| `fields_accessed` | Exact list of fields returned | 45 CFR 164.502(b) -- minimum necessary documentation |
| `justification` | Caller-provided reason for the access | 45 CFR 164.508 -- purpose of disclosure |

Denied access attempts are logged with an `action` suffix of `:denied` and an empty `fields_accessed` list. This ensures that even failed attempts to access patient data are visible to compliance auditors.

Compliance officers query the audit trail through the `audit_report` capability:

```python
@capability("audit_report")
@requires_peer("spiffe://hospital.health/agent/compliance*")
@audit_log()
async def audit_report(self, patient_id: Optional[str] = None,
                       start_date: Optional[str] = None) -> dict:
```

This capability is restricted to agents whose SPIFFE ID matches `spiffe://hospital.health/agent/compliance*`. It supports filtering by patient ID and start date, enabling targeted investigations. An example audit report:

```json
{
  "total_access_events": 3,
  "entries": [
    {
      "timestamp": "2026-03-04T14:22:01.000000+00:00",
      "caller": "spiffe://hospital.health/agent/ehr",
      "patient_id": "P001",
      "action": "lookup_patient",
      "fields_accessed": ["patient_id", "name", "dob", "ssn", "address", "phone",
                          "insurance_id", "diagnoses", "medications", "lab_results", "notes"],
      "justification": "clinical",
      "access_granted": true
    },
    {
      "timestamp": "2026-03-04T14:22:05.000000+00:00",
      "caller": "spiffe://insurance.health/agent/claims",
      "patient_id": "P001",
      "action": "get_claim_data",
      "fields_accessed": ["patient_id", "name", "dob", "insurance_id", "diagnoses", "medications"],
      "justification": "Processing claim CLM-001",
      "access_granted": true
    },
    {
      "timestamp": "2026-03-04T14:22:08.000000+00:00",
      "caller": "spiffe://insurance.health/agent/claims",
      "patient_id": "P001",
      "action": "get_claim_data:denied",
      "fields_accessed": [],
      "justification": "Claim CLM-999 not found",
      "access_granted": true
    }
  ],
  "generated_at": "2026-03-04T14:23:00.000000+00:00"
}
```

### Cross-Domain Federation

The hospital and insurance company operate in separate SPIFFE trust domains: `hospital.health` and `insurance.health`. In SPIFFE terminology, a trust domain is an administrative boundary that issues its own set of X.509 SVIDs (SPIFFE Verifiable Identity Documents). Cross-domain communication requires explicit federation -- each trust domain must import the other's trust bundle so that mTLS handshakes succeed.

The hospital configuration (`config/hospital.yaml`) declares which trust domains it will federate with:

```yaml
identity:
  provider: spiffe
  spiffe_endpoint: "unix:///run/spire/sockets/agent.sock"
  allowed_trust_domains:
    - hospital.health
    - insurance.health  # Federation with insurance domain
```

The insurance configuration (`config/insurance.yaml`) mirrors this:

```yaml
identity:
  provider: spiffe
  spiffe_endpoint: "unix:///run/spire/sockets/agent.sock"
  allowed_trust_domains:
    - insurance.health
    - hospital.health  # Federation with hospital domain
```

When the Claims Agent at `spiffe://insurance.health/agent/claims` makes an A2A call to the Records Agent, the following chain of verification occurs:

1. The TLS handshake validates that the caller's X.509 certificate was issued by the `insurance.health` SPIRE server.
2. The SPIFFE ID (`spiffe://insurance.health/agent/claims`) is extracted from the certificate's SAN (Subject Alternative Name) field.
3. The `@requires_peer` decorator on `get_claim_data` verifies that the SPIFFE ID matches `spiffe://insurance.health/agent/*`.
4. The OPA policy engine evaluates whether `insurance.health` agents are allowed to invoke `get_claim_data`.
5. Only then does the capability handler execute.

This means that even if an attacker compromises an insurance agent's application code, they cannot call `lookup_patient` or `get_records` -- those capabilities require a SPIFFE ID in the `hospital.health` trust domain, and the attacker cannot forge certificates issued by a different SPIRE server.

### OPA Policy Breakdown

The OPA policy in `policies/hospital.rego` encodes the authorization rules in Rego, a declarative policy language:

```rego
package agentweave.authz

import rego.v1

default allow := false
```

**Line 1:** The policy belongs to the `agentweave.authz` package, which is the standard policy path configured in both YAML files.

**Line 3:** Imports Rego v1 syntax.

**Line 5:** The default decision is `deny`. This is critical: if no rule matches, the request is rejected. This implements the zero-trust principle and ensures that new capabilities are secure by default.

```rego
# Hospital internal agents can lookup and get full records
allow if {
    input.action in ["lookup_patient", "get_records"]
    startswith(input.caller_spiffe_id, "spiffe://hospital.health/")
}
```

**Rule 1:** Agents in the `hospital.health` trust domain may invoke `lookup_patient` and `get_records`. The `startswith` check matches any agent path within the hospital trust domain (e.g., `spiffe://hospital.health/agent/ehr`, `spiffe://hospital.health/agent/lab`).

```rego
# Insurance agents can ONLY get filtered claim data
allow if {
    input.action == "get_claim_data"
    startswith(input.caller_spiffe_id, "spiffe://insurance.health/agent/claims")
}
```

**Rule 2:** Only the claims agent within the `insurance.health` trust domain may invoke `get_claim_data`. Note the narrower match: this does not use a wildcard path. Only agents whose SPIFFE ID starts with `spiffe://insurance.health/agent/claims` are authorized. An `insurance.health` agent with a different path (e.g., `spiffe://insurance.health/agent/marketing`) would be denied.

```rego
# Compliance officers can access audit reports
allow if {
    input.action == "audit_report"
    startswith(input.caller_spiffe_id, "spiffe://hospital.health/agent/compliance")
}
```

**Rule 3:** Only compliance-designated agents within the hospital trust domain may access audit reports. The path prefix `compliance` provides an additional layer of role-based restriction beyond the trust domain.

```rego
# Explicitly deny insurance agents from full records
deny if {
    input.action in ["lookup_patient", "get_records"]
    startswith(input.caller_spiffe_id, "spiffe://insurance.health/")
}
```

**Rule 4:** An explicit deny rule that prevents insurance agents from ever invoking `lookup_patient` or `get_records`, even if a future rule were accidentally added that might grant broader access. This is a defense-in-depth measure: even without this rule, the `default allow := false` would block unauthorized access, but the explicit deny makes the intent clear to policy auditors and prevents accidental overrides.

### The `_filter_fields` Utility

The `_filter_fields` method is the last line of defense in the data flow:

```python
def _filter_fields(self, record: dict, allowed_fields: list[str]) -> dict:
    """Return only the allowed fields from a patient record."""
    return {k: v for k, v in record.items() if k in allowed_fields}
```

This is a allowlist-based filter, not a denylist-based one. The distinction is critical:

- **Denylist approach** (insecure): "Return everything except SSN and address." If a new sensitive field is added to the patient record (e.g., `genetic_markers`), it would be disclosed by default until someone remembers to add it to the deny list.
- **Allowlist approach** (secure): "Return only these specific fields." If a new field is added to the patient record, it is automatically excluded from all access levels until it is explicitly added to the appropriate access list.

The allowlist approach aligns with the HIPAA Minimum Necessary Standard: new data elements default to non-disclosure. The method also handles missing fields gracefully -- if the allowed list includes a field that does not exist in the record, it is silently skipped rather than raising an error.

---

## Running the Example

**Prerequisites:**
- Python 3.11 or later
- AgentWeave SDK installed (`pip install -e ".[dev]"` from the repository root)

**Print the architecture overview:**

```bash
cd examples/healthcare_gateway
python gateway.py
```

**Run the test suite:**

```bash
# From the repository root
cd examples/healthcare_gateway
pytest test_gateway.py -v
```

**Run with full infrastructure** (requires SPIRE and OPA):

```bash
# 1. Start SPIRE servers for both trust domains
#    (See AgentWeave deployment docs for SPIRE configuration)

# 2. Configure federation between hospital.health and insurance.health
#    Each SPIRE server must import the other's trust bundle

# 3. Start OPA with the hospital policy loaded
opa run --server --bundle policies/

# 4. Start the hospital records agent
agentweave serve config/hospital.yaml

# 5. Start the insurance claims agent
agentweave serve config/insurance.yaml
```

---

## Testing Walkthrough

The test suite in `test_gateway.py` contains six test classes, each targeting a specific compliance requirement. The tests use `MockIdentityProvider` and `MockAuthorizationProvider` from `agentweave.testing` to simulate SPIFFE identities and authorization decisions without requiring live SPIRE and OPA infrastructure.

### Helper Functions

Three helper functions set the request context to simulate different caller identities:

```python
def _set_hospital_context():
    ctx = RequestContext.create(
        caller_id="spiffe://hospital.health/agent/ehr",
        metadata={"task_type": "lookup_patient"},
    )
    set_current_context(ctx)
    return ctx

def _set_insurance_context():
    ctx = RequestContext.create(
        caller_id="spiffe://insurance.health/agent/claims",
        metadata={"task_type": "get_claim_data"},
    )
    set_current_context(ctx)
    return ctx

def _set_compliance_context():
    ctx = RequestContext.create(
        caller_id="spiffe://hospital.health/agent/compliance-officer",
        metadata={"task_type": "audit_report"},
    )
    set_current_context(ctx)
    return ctx
```

Each helper creates a `RequestContext` with a SPIFFE ID that represents a specific organizational role, then installs it as the current context for the test.

### TestHospitalInternalLookup

**Validates:** Treatment access -- HIPAA Privacy Rule 45 CFR 164.506(c)(2).

| Test | What It Verifies |
|------|-----------------|
| `test_lookup_patient_returns_all_fields` | Hospital agents receive all 11 fields including SSN, address, phone, lab results, and clinical notes. Verifies nested data structures (diagnoses, medications, lab results) are fully intact. |
| `test_lookup_patient_not_found` | A nonexistent patient ID returns a structured error rather than an exception or empty record. |

### TestInsuranceClaimDataFiltering

**Validates:** Minimum Necessary Standard -- 45 CFR 164.502(b).

| Test | What It Verifies |
|------|-----------------|
| `test_claim_data_returns_only_insurance_fields` | Insurance agents receive only the 6 insurance-level fields. Explicitly asserts that `ssn`, `address`, `phone`, `notes`, and `lab_results` are absent from the response. Verifies data classification label and retention notice are present. |
| `test_claim_data_field_count` | The exact set of fields in the response matches `ACCESS_LEVELS["insurance_claim"]` -- no more, no fewer. This is a strict set equality check. |

### TestInvalidClaimRejected

**Validates:** Purpose limitation -- data access must be tied to a legitimate business purpose (active claim).

| Test | What It Verifies |
|------|-----------------|
| `test_invalid_claim_rejected` | A nonexistent claim ID (CLM-999) is rejected with an error. No patient data is returned. |

### TestClaimPatientMismatch

**Validates:** Cross-patient data protection -- an insurance agent cannot use one patient's claim to access another patient's records.

| Test | What It Verifies |
|------|-----------------|
| `test_claim_patient_mismatch_rejected` | Using CLM-001 (which belongs to P001) to request P002's data is rejected. |
| `test_valid_claim_for_correct_patient` | As a positive control, CLM-002 correctly returns P002's filtered data, confirming the validation logic works bidirectionally. |

### TestAuditTrail

**Validates:** HIPAA audit requirements -- 45 CFR 164.312(b), 45 CFR 164.528.

| Test | What It Verifies |
|------|-----------------|
| `test_audit_entries_logged` | Three sequential operations (hospital lookup, insurance claim access, hospital lookup) produce exactly three audit entries. |
| `test_audit_entry_has_correct_fields` | Each audit entry contains `caller`, `action`, `patient_id`, `justification`, `access_granted`, and `timestamp`. |
| `test_audit_filter_by_patient` | The audit report supports filtering by patient ID, enabling per-patient disclosure accounting. |
| `test_audit_denied_access_logged` | Denied access attempts (invalid claim) are logged with `action: "get_claim_data:denied"` and empty `fields_accessed`. |
| `test_audit_report_has_generated_timestamp` | The audit report itself includes a `generated_at` timestamp for provenance. |

### TestFieldFiltering

**Validates:** The correctness of the `_filter_fields` utility itself, independent of any specific capability.

| Test | What It Verifies |
|------|-----------------|
| `test_filter_fields_basic` | Filtering a 4-field record down to 2 fields works correctly. |
| `test_filter_fields_empty_allowed` | An empty allowed list returns an empty dict (maximum restriction). |
| `test_filter_fields_all_allowed` | Allowing all fields returns the full record (no data loss for authorized access). |
| `test_filter_fields_nonexistent_allowed` | Allowed fields that do not exist in the record are silently skipped (no KeyError). |
| `test_filter_fields_preserves_nested_structures` | Nested lists and dicts (e.g., diagnosis objects) pass through the filter intact. |
| `test_filter_fields_with_hospital_internal_level` | Using the `hospital_internal` access level against a full patient record returns exactly all 11 fields. |
| `test_filter_fields_with_insurance_claim_level` | Using the `insurance_claim` access level correctly excludes `ssn`, `address`, `phone`, `notes`, and `lab_results`. |

---

## HIPAA Compliance Mapping

The following table maps specific AgentWeave features demonstrated in this example to their corresponding HIPAA regulatory requirements:

| HIPAA Requirement | Citation | AgentWeave Feature | Implementation |
|-------------------|----------|-------------------|----------------|
| Minimum Necessary Standard | 45 CFR 164.502(b) | Field-level filtering via `ACCESS_LEVELS` and `_filter_fields` | Allowlist-based: only explicitly listed fields are returned for each access tier. New fields default to non-disclosure. |
| Access Controls | 45 CFR 164.312(a)(1) | SPIFFE cryptographic identity + `@requires_peer` decorator | Each agent has a unique SPIFFE ID verified via mTLS. Access is denied at the transport layer if the certificate does not match. |
| Unique User Identification | 45 CFR 164.312(a)(2)(i) | SPIFFE IDs as caller identifiers | Every agent is uniquely identified by its SPIFFE ID (e.g., `spiffe://hospital.health/agent/ehr`), logged in every audit entry. |
| Audit Controls | 45 CFR 164.312(b) | `_log_access` method + `@audit_log` decorator | Every access event records timestamp, caller identity, action, fields accessed, and justification. |
| Accounting of Disclosures | 45 CFR 164.528 | Audit trail with patient-level filtering | Compliance officers can generate per-patient disclosure reports showing every external access to that patient's PHI. |
| Transmission Security | 45 CFR 164.312(e)(1) | mTLS with TLS 1.3 minimum | All agent-to-agent communication is encrypted with mutual TLS. The transport configuration enforces `tls_min_version: "1.3"`. |
| Integrity Controls | 45 CFR 164.312(c)(1) | mTLS + strict peer verification | Transport configuration sets `peer_verification: strict`, preventing man-in-the-middle attacks and data tampering. |
| Authorization/Supervision | 45 CFR 164.308(a)(3) | OPA policy engine with default-deny | Rego policies define which SPIFFE identities can invoke which capabilities. The default action is `deny`. |
| Person or Entity Authentication | 45 CFR 164.312(d) | SPIFFE/SPIRE workload attestation | Agent identity is attested by SPIRE based on workload properties (kernel PID, Kubernetes service account, etc.), not shared secrets. |
| Business Associate Requirements | 45 CFR 164.314(a) | Cross-domain federation with explicit trust | The `allowed_trust_domains` configuration requires explicit opt-in for each federated organization. Insurance agents are technically constrained to only the capabilities and fields they are authorized to access. |

---

## Production Deployment Considerations

This example uses an in-memory patient database and audit trail for demonstration purposes. A production deployment serving real patient data would require additional infrastructure and operational practices:

### HL7 FHIR Integration

Replace the `PATIENT_DB` dictionary with a FHIR R4-compliant data source. The `ACCESS_LEVELS` map would reference FHIR resource types (Patient, Condition, MedicationRequest, DiagnosticReport) and element-level access using FHIR's `_elements` parameter or SMART on FHIR scopes (`patient/Condition.read`, `patient/MedicationRequest.read`). The field filtering logic would operate on FHIR resource bundles rather than flat dictionaries.

### Encrypted Audit Log Storage

The in-memory `_audit_trail` list must be replaced with a persistent, tamper-evident audit store. Options include:

- **Append-only databases** such as Amazon QLDB or Azure Confidential Ledger, which provide cryptographic proof of data integrity.
- **Encrypted log shipping** to a SIEM (Security Information and Event Management) system such as Splunk, Elastic Security, or Microsoft Sentinel.
- **Write-once storage** (S3 Object Lock, Azure Blob immutable storage) for long-term retention.

HIPAA requires that audit logs be retained for a minimum of six years (45 CFR 164.530(j)).

### Breach Notification System

Under the HITECH Act (42 U.S.C. 17932), breaches affecting 500 or more individuals must be reported to HHS within 60 days and to affected individuals without unreasonable delay. The audit trail should feed into an automated anomaly detection system that flags:

- Unusual access patterns (e.g., an agent querying hundreds of patients in rapid succession).
- Denied access attempts that suggest probing.
- Access outside of normal business hours.

### Business Associate Agreements (BAAs)

HIPAA requires covered entities to execute Business Associate Agreements with all organizations that handle PHI on their behalf (45 CFR 164.314(a)). In the AgentWeave model, the technical enforcement (trust domain federation, OPA policies, field filtering) should be referenced in the BAA as the technical safeguards that implement the contractual obligations. The `allowed_trust_domains` configuration serves as the technical equivalent of the BAA relationship: only organizations with federated trust domains can communicate.

### Key Management and Certificate Rotation

Production deployments should configure SPIRE with short-lived SVIDs (1-4 hour TTL) and automatic rotation. The transport configuration in this example already includes circuit breaker and retry settings to handle transient certificate rotation events:

```yaml
transport:
  tls_min_version: "1.3"
  peer_verification: strict
  circuit_breaker:
    failure_threshold: 3
    recovery_timeout_seconds: 15
  retry:
    max_attempts: 3
    backoff_base_seconds: 1.0
    backoff_max_seconds: 10.0
```

### Data Retention and Disposal

The `retention_notice` field in the `get_claim_data` response ("Data must be deleted after claim resolution") is informational in this example. A production system should implement automated data retention policies, including:

- Time-limited data caches on the insurance side.
- Cryptographic erasure (rotating encryption keys) for expired data.
- Automated notifications when claim resolution triggers the data deletion obligation.

### Multi-Region and Disaster Recovery

Healthcare data often falls under state-level regulations in addition to HIPAA. Some states (e.g., California under CCPA/CMIA, New York under SHIELD Act) impose additional requirements on data residency and breach notification timelines. The AgentWeave deployment should account for data sovereignty requirements when deploying across regions.

---

## Key Takeaways

This example demonstrates several principles that apply broadly when building agents for regulated industries with AgentWeave:

1. **Security is structural, not behavioral.** The insurance agent cannot access restricted fields because the field filter physically removes them from the response. There is no code path -- no flag, no override, no admin mode -- that bypasses the filter for unauthorized callers.

2. **Identity is cryptographic, not self-asserted.** The caller's organizational affiliation is proven by an X.509 certificate issued by their SPIRE server, not by an API key, bearer token, or self-reported header. This eliminates an entire class of impersonation attacks.

3. **Authorization is declarative and auditable.** The OPA policy is a plain-text Rego file that can be reviewed by compliance officers, version-controlled, and diff-audited. Policy changes are visible in the git history.

4. **Default-deny eliminates the forgotten-permission class of bugs.** New capabilities are inaccessible until an explicit policy grants access. New data fields are invisible until an explicit access level includes them. This matches the HIPAA principle that PHI should not be disclosed unless there is a specific authorization.

5. **Audit trails are a first-class feature, not an afterthought.** The `@audit_log` decorator and `_log_access` method ensure that every data access event is recorded with full provenance, whether the access was granted or denied.

6. **Cross-organization data sharing does not require shared infrastructure.** The hospital and insurance company each run their own SPIRE servers, OPA instances, and agent deployments. Federation is achieved through trust bundle exchange, not shared databases or VPNs.

These properties make AgentWeave suitable for healthcare (HIPAA), financial services (SOX, PCI-DSS, GLBA), government (FedRAMP, FISMA), and any domain where data access must be controlled, auditable, and defensible under regulatory scrutiny.
