# Identity and Security

## Overview

AgentWeave uses SPIFFE (Secure Production Identity Framework for Everyone) to provide cryptographic identity to every agent workload. Combined with mTLS, this ensures every agent has a verifiable identity and all communication is encrypted and mutually authenticated.

## SPIFFE Concepts

**SPIFFE ID**: A URI identifying a workload: `spiffe://trust-domain/path`
- Example: `spiffe://agentweave.io/agent/search-service`
- Trust domain is like a namespace for identities
- Path identifies the specific workload

**SVID (SPIFFE Verifiable Identity Document)**: An X.509 certificate containing the SPIFFE ID in the Subject Alternative Name (SAN) URI extension.

**Trust Bundle**: A set of CA certificates used to verify SVIDs from a trust domain.

**SPIRE**: The reference implementation of the SPIFFE specification. Consists of:
- **SPIRE Server**: Issues SVIDs, manages trust
- **SPIRE Agent**: Runs on each node, provides Workload API

## Identity Provider Architecture

Abstract base class `IdentityProvider` defines the contract:

```python
class IdentityProvider(ABC):
    async def get_identity(self) -> str        # Get SPIFFE ID
    async def get_svid(self) -> X509Svid       # Get certificate + key
    async def get_trust_bundle(trust_domain=None) -> X509Bundle  # Get CA certs
    async def create_tls_context(server=False) -> ssl.SSLContext  # Create mTLS context
    async def health_check() -> bool           # Check provider health
```

## Provider Implementations

### SPIFFEIdentityProvider (Production)

- Connects to SPIRE Workload API via Unix socket or TCP
- Default endpoint: `unix:///run/spire/sockets/agent.sock`
- Automatic SVID rotation (polls every 30 seconds)
- Trust bundle caching with lazy fetching
- Rotation callbacks for updating connection pools
- Temporary files for cert/key with 0o600 permissions

Configuration:

```yaml
identity:
  provider: spiffe
  spiffe_endpoint: "unix:///run/spire/sockets/agent.sock"
  allowed_trust_domains:
    - agentweave.io
    - partner.example.com
```

### StaticMTLSProvider (Development)

- Loads certificates from files (no automatic rotation)
- Logs warning: "NOT recommended for production"
- Validates file permissions (warns if key not 0o600)
- Checks certificate expiry on health check

Configuration:

```yaml
identity:
  provider: mtls-static
  certificate_path: /etc/certs/agent.crt
  private_key_path: /etc/certs/agent.key
  ca_cert_path: /etc/certs/ca.crt
```

### EnvironmentMTLSProvider (Development)

- Wraps StaticMTLSProvider, reads paths from environment variables:
  - `AGENTWEAVE_CERT_PATH`
  - `AGENTWEAVE_KEY_PATH`
  - `AGENTWEAVE_CA_BUNDLE_PATH`
  - `AGENTWEAVE_SPIFFE_ID`

## mTLS Details

All SSL contexts are configured with:
- `ssl.CERT_REQUIRED` - mutual authentication mandatory
- `check_hostname = False` - SPIFFE uses SPIFFE ID verification, not hostname
- TLS 1.3 minimum by default (configurable to 1.2)
- Certificate chain loaded from SVID
- CA bundle loaded from trust bundle

```python
# How mTLS context is created internally
ctx = ssl.SSLContext(ssl.PROTOCOL_TLS_CLIENT)
ctx.verify_mode = ssl.CERT_REQUIRED
ctx.check_hostname = False
ctx.minimum_version = ssl.TLSVersion.TLSv1_3
ctx.load_cert_chain(certfile=cert_path, keyfile=key_path)
ctx.load_verify_locations(cafile=ca_path)
```

## SVID Rotation

The SPIFFEIdentityProvider handles automatic certificate rotation:

1. Background task polls Workload API every 30 seconds
2. When new SVID is available, cache is updated
3. Registered rotation callbacks are invoked
4. Connection pools can refresh their TLS contexts
5. On errors, retries with 10-second backoff

Register rotation callbacks:

```python
async def on_rotation(new_svid):
    logger.info(f"SVID rotated: {new_svid.spiffe_id}")
    # Refresh connection pools, etc.

provider.register_rotation_callback(on_rotation)
```

## Trust Domain Federation

Agents in different trust domains can communicate via federated trust bundles:

```yaml
identity:
  provider: spiffe
  allowed_trust_domains:
    - mycompany.com         # Own domain
    - partner.example.com   # Partner domain
```

The trust bundle for each domain is fetched and cached. Peer certificates are verified against the appropriate domain's bundle.

## Security Validation Rules

At startup, configuration is validated:

| Rule | Condition | Environment |
|------|-----------|-------------|
| TLS Version | Must be 1.2 or 1.3 | All |
| Peer Verification | Must be "strict" | Production |
| Identity Provider | Cannot skip identity | All |
| Audit Logging | Must be enabled | Production |

## Exception Types

```python
IdentityError            # Base identity error
├── SVIDError            # SVID-specific issues (expiry, parsing)
├── TrustDomainError     # Unknown/untrusted domain
└── IdentityConnectionError  # Can't reach SPIRE
```

All exceptions carry structured `details` dict for programmatic handling.

## Testing Identity

The SDK provides `MockIdentityProvider` for testing:

```python
from agentweave.testing import MockIdentityProvider

provider = MockIdentityProvider(
    spiffe_id="spiffe://test.local/agent/test",
    trust_domain="test.local"
)
await provider.initialize()

# Self-signed certificates generated automatically
svid = await provider.get_svid()
assert svid.spiffe_id == "spiffe://test.local/agent/test"

# Manual rotation for testing
await provider.rotate_svid()
```
