# Deployment

## 1. Overview

AgentWeave supports deployment to Docker, Kubernetes, Helm, and all major cloud providers (AWS EKS, GCP GKE, Azure AKS). All deployment targets require SPIFFE/SPIRE infrastructure and OPA for production use.

## 2. Supported Targets

| Target | Best For | Complexity |
|--------|----------|-----------|
| Docker Compose | Development, simple setups | Low |
| Kubernetes | Production, scalable | Medium |
| Helm | Templated K8s deployments | Medium |
| AWS (EKS) | Amazon cloud | Medium-High |
| GCP (GKE) | Google cloud | Medium-High |
| Azure (AKS) | Microsoft cloud | Medium-High |
| Hybrid/Multi-Cloud | Cross-cloud | High |

## 3. Prerequisites

| Component | Purpose | Required |
|-----------|---------|----------|
| SPIRE Server | Issue SVIDs, manage trust | Yes (production) |
| SPIRE Agent | Provide Workload API | Yes (production) |
| OPA Server | Policy evaluation | Yes (production) |
| Prometheus | Metrics scraping | Recommended |
| Jaeger/Tempo | Distributed tracing | Recommended |

## 4. Docker Compose (Development)

```yaml
# deploy/docker-compose.yaml
version: "3.8"
services:
  agent:
    build: .
    ports:
      - "8443:8443"
      - "9090:9090"
    volumes:
      - ./config.yaml:/app/config.yaml
    environment:
      - AGENTWEAVE_CONFIG_PATH=/app/config.yaml

  spire-server:
    image: ghcr.io/spiffe/spire-server:latest
    volumes:
      - ./spire/server:/opt/spire/conf/server

  spire-agent:
    image: ghcr.io/spiffe/spire-agent:latest
    volumes:
      - ./spire/agent:/opt/spire/conf/agent
      - spire-socket:/run/spire/sockets
    depends_on:
      - spire-server

  opa:
    image: openpolicyagent/opa:latest
    ports:
      - "8181:8181"
    command: ["run", "--server", "--addr", "0.0.0.0:8181", "/policies"]
    volumes:
      - ./policies:/policies

volumes:
  spire-socket:
```

## 5. Kubernetes Deployment

### Sidecar Model (Recommended)

Each pod contains: Agent + SPIRE Agent sidecar + OPA sidecar.

```yaml
# deploy/kubernetes/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: agentweave-agent
  labels:
    app: agentweave
spec:
  replicas: 2
  selector:
    matchLabels:
      app: agentweave
  template:
    metadata:
      labels:
        app: agentweave
    spec:
      containers:
        - name: agent
          image: myregistry/my-agent:latest
          ports:
            - containerPort: 8443
              name: a2a
            - containerPort: 9090
              name: metrics
          volumeMounts:
            - name: spire-socket
              mountPath: /run/spire/sockets
            - name: config
              mountPath: /app/config.yaml
              subPath: config.yaml
          resources:
            requests:
              cpu: 100m
              memory: 128Mi
            limits:
              cpu: 500m
              memory: 512Mi
          livenessProbe:
            httpGet:
              path: /health
              port: 8443
              scheme: HTTPS
            initialDelaySeconds: 10
            periodSeconds: 30
          readinessProbe:
            httpGet:
              path: /health
              port: 8443
              scheme: HTTPS
            initialDelaySeconds: 5
            periodSeconds: 10

        - name: spire-agent
          image: ghcr.io/spiffe/spire-agent:latest
          volumeMounts:
            - name: spire-socket
              mountPath: /run/spire/sockets
          resources:
            requests:
              cpu: 50m
              memory: 64Mi
            limits:
              cpu: 200m
              memory: 256Mi

        - name: opa
          image: openpolicyagent/opa:latest
          args: ["run", "--server", "--addr", "0.0.0.0:8181", "/policies"]
          ports:
            - containerPort: 8181
          volumeMounts:
            - name: policies
              mountPath: /policies
          resources:
            requests:
              cpu: 50m
              memory: 64Mi
            limits:
              cpu: 200m
              memory: 256Mi

      volumes:
        - name: spire-socket
          emptyDir: {}
        - name: config
          configMap:
            name: agent-config
        - name: policies
          configMap:
            name: opa-policies
```

### Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: agentweave-agent
spec:
  selector:
    app: agentweave
  ports:
    - name: a2a
      port: 8443
      targetPort: 8443
    - name: metrics
      port: 9090
      targetPort: 9090
```

### DaemonSet Model

Shared SPIRE Agent per node (more resource-efficient):

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: spire-agent
spec:
  selector:
    matchLabels:
      app: spire-agent
  template:
    metadata:
      labels:
        app: spire-agent
    spec:
      containers:
        - name: spire-agent
          image: ghcr.io/spiffe/spire-agent:latest
          volumeMounts:
            - name: spire-socket
              mountPath: /run/spire/sockets
      volumes:
        - name: spire-socket
          hostPath:
            path: /run/spire/sockets
            type: DirectoryOrCreate
```

## 6. Helm Chart

```bash
# Install
helm install my-agent deploy/helm/agentweave/ \
  --set agent.name=my-agent \
  --set agent.trustDomain=example.com \
  --set identity.provider=spiffe \
  --set authorization.provider=opa

# Upgrade
helm upgrade my-agent deploy/helm/agentweave/ -f values-production.yaml

# Uninstall
helm uninstall my-agent
```

## 7. Architecture Patterns

| Pattern | Best For | Pros | Cons |
|---------|----------|------|------|
| **Sidecar** | Production | Strong isolation, independent scaling | Higher resource usage |
| **DaemonSet** | Resource-constrained | Efficient resources, faster startup | Shared resource, node-level failure |
| **Centralized OPA** | Simple setups | Central policy management | Network dependency, potential bottleneck |

## 8. Resource Requirements

| Component | CPU (request) | Memory (request) | CPU (limit) | Memory (limit) |
|-----------|--------------|-------------------|-------------|-----------------|
| Agent | 100m | 128Mi | 500m | 512Mi |
| SPIRE Agent | 50m | 64Mi | 200m | 256Mi |
| OPA | 50m | 64Mi | 200m | 256Mi |
| **Total** | **200m** | **256Mi** | **900m** | **1Gi** |

## 9. Cloud-Specific Guides

### AWS (EKS)

- Use IRSA (IAM Roles for Service Accounts) for SPIRE server credentials
- ALB or NLB for agent ingress (NLB recommended for mTLS passthrough)
- AWS PrivateLink for cross-VPC agent communication
- Store SPIRE server CA in AWS Secrets Manager

### GCP (GKE)

- Workload Identity for SPIRE server authentication
- Cloud Load Balancing for agent ingress
- VPC peering for cross-project agent communication
- Store secrets in Secret Manager

### Azure (AKS)

- Managed Identity for SPIRE server authentication
- Azure Load Balancer for agent ingress
- VNet peering for cross-subscription agent communication
- Store secrets in Azure Key Vault

## 10. Production Security Checklist

Before deploying to production, verify:

- [ ] SPIRE trust domain properly configured
- [ ] Restrictive SPIRE registration selectors (k8s namespace, service account)
- [ ] OPA policies default to deny
- [ ] TLS 1.3 enforced (minimum 1.2)
- [ ] `peer_verification: strict` in config
- [ ] `audit.enabled: true` in config
- [ ] `default_action: deny` in config
- [ ] Secrets stored in vault/secret manager (not in config files)
- [ ] Network policies restrict pod-to-pod communication
- [ ] Resource limits set on all containers
- [ ] Health checks configured (liveness + readiness)
- [ ] Monitoring and alerting active
- [ ] Log aggregation configured
- [ ] SVID rotation verified working

## 11. Health Checks

```yaml
livenessProbe:
  httpGet:
    path: /health
    port: 8443
    scheme: HTTPS
  initialDelaySeconds: 10
  periodSeconds: 30

readinessProbe:
  httpGet:
    path: /health
    port: 8443
    scheme: HTTPS
  initialDelaySeconds: 5
  periodSeconds: 10
```

## 12. Monitoring

### Prometheus Scrape Config

```yaml
scrape_configs:
  - job_name: agentweave
    static_configs:
      - targets: ['agent:9090']
    metrics_path: /metrics
    scrape_interval: 15s
```

### ServiceMonitor (Prometheus Operator)

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: agentweave
spec:
  selector:
    matchLabels:
      app: agentweave
  endpoints:
    - port: metrics
      interval: 15s
      path: /metrics
```

## 13. Troubleshooting

| Issue | Cause | Solution |
|-------|-------|----------|
| Agent won't start | Missing SPIRE socket | Verify SPIRE agent is running and socket is mounted |
| Authorization failures | OPA not reachable | Check OPA sidecar health and network policies |
| Certificate errors | SVID expired | Verify SPIRE agent rotation is working |
| Connection refused | mTLS mismatch | Ensure both agents share trust bundle |
| High latency | OPA cold cache | Configure `cache_ttl_seconds` in authorization config |
