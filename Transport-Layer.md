# Transport Layer

## 1. Overview

The transport layer provides secure, resilient communication infrastructure. All communication uses mTLS with SPIFFE identity verification.

## 2. SecureChannel

Wraps `httpx.AsyncClient` with mandatory mTLS. `verify_peer` is always True and cannot be disabled.

TransportConfig (immutable):

- `tls_min_version`: Default TLSv1_3 (minimum TLSv1_2)
- `tls_max_version`: Default TLSv1_3
- `timeout`: Default 30.0 seconds
- `verify_peer`: Always True (security guarantee)
- `retry_config`: Optional retry policy

Key features:

- SPIFFE ID extraction from X.509 SAN extension
- Custom peer verification callback during TLS handshake
- Request UUID for tracing
- Full audit trail with request/response logging

HTTP methods: `request()`, `get()`, `post()`, `put()`, `delete()`

mTLS flow:

1. Identity provider supplies SVID (cert + key)
2. SSL context configured with CERT_REQUIRED
3. Peer cert extracted, SPIFFE ID verified
4. Trust domain extracted from peer SPIFFE ID
5. Trust bundle loaded for domain-specific CA verification

## 3. ConnectionPool

Thread-safe pooling of SecureChannel instances.

PoolConfig:

- `max_connections_per_target`: Default 10
- `max_total_connections`: Default 100
- `idle_timeout`: Default 60.0 seconds
- `health_check_interval`: Default 30.0 seconds
- `cleanup_interval`: Default 10.0 seconds

PooledConnection metadata: channel, target_id, created_at, last_used, in_use, health_status, use_count

Background tasks:

- Cleanup loop: removes idle connections
- Health check loop: monitors connection health

Usage:

```python
async with pool.acquire("spiffe://example.com/agent/search") as channel:
    response = await channel.get("/api/data")
```

Configuration:

```yaml
transport:
  connection_pool:
    max_connections: 10
    idle_timeout_seconds: 60
    max_lifetime_seconds: 300
```

## 4. CircuitBreaker

Prevents cascading failures with three states:

- **CLOSED**: Normal, requests pass through
- **OPEN**: Failures exceeded threshold, requests fail fast
- **HALF_OPEN**: Testing recovery after timeout

```
CLOSED --(failures >= threshold)--> OPEN
OPEN --(timeout elapsed)--> HALF_OPEN
HALF_OPEN --(success >= threshold)--> CLOSED
HALF_OPEN --(any failure)--> OPEN
```

CircuitBreakerConfig:

- `failure_threshold`: Default 5
- `success_threshold`: Default 2 (in HALF_OPEN)
- `timeout`: Default 30.0 seconds
- `excluded_exceptions`: Don't count as failures

CircuitBreakerRegistry: manages per-target circuit breakers with lazy creation.

Metrics:

- State tracking (0=closed, 1=open, 2=half-open)
- Failure/success counts
- Total calls

Configuration:

```yaml
transport:
  circuit_breaker:
    failure_threshold: 5
    recovery_timeout_seconds: 30
    half_open_requests: 2
```

## 5. RetryPolicy

Automatic retry with exponential backoff and jitter.

RetryConfig:

- `max_retries`: Default 3
- `base_delay`: Default 1.0 second
- `max_delay`: Default 30.0 seconds
- `exponential_base`: Default 2.0
- `jitter`: Default True

Backoff formula:

```
delay = min(base_delay * (exponential_base ^ attempt), max_delay)
if jitter: delay = random.uniform(0, delay)
```

Usage:

```python
policy = RetryPolicy(config)
result = await policy.execute(some_async_function, *args)
```

Decorator:

```python
@with_retry(max_retries=3, base_delay=1.0)
async def unreliable_operation():
    ...
```

Configuration:

```yaml
transport:
  retry:
    max_attempts: 3
    backoff_base_seconds: 1.0
    backoff_max_seconds: 30.0
    backoff_multiplier: 2.0
    retryable_status_codes: [502, 503, 504]
```

## 6. Transport Configuration

Full transport section:

```yaml
transport:
  tls_min_version: "1.3"
  peer_verification: strict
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
```

## 7. Resilience Patterns Summary

| Pattern | Purpose | Default |
|---------|---------|---------|
| Connection Pooling | Reuse connections | 10 per target, 100 total |
| Circuit Breaker | Prevent cascading failures | Open after 5 failures |
| Retry with Backoff | Handle transient errors | 3 retries, exponential |
| Health Checks | Monitor connection health | Every 30 seconds |
| Idle Cleanup | Free unused resources | After 60 seconds idle |
