# Architecture Overview

AgntSpark is built on a cloud-native, microservices architecture designed for high availability, horizontal scalability, and secure multi-tenancy.

## Design Principles

1. **Container-First** — Every agent runs in an isolated container
2. **API-Driven** — All operations are available via REST API and SDK
3. **Cloud-Agnostic** — Deployable on AWS, GCP, Azure, or Oracle Cloud
4. **Observability Built-In** — Metrics, tracing, and logging from day one
5. **Security by Default** — Network policies, secrets management, RBAC

## System Architecture

```
                    ┌─────────────────────────┐
                    │      Cloudflare CDN      │
                    │   (Static + Edge WAF)    │
                    └────────────┬────────────┘
                                 │
                    ┌────────────▼────────────┐
                    │     API Gateway (HTTPS)  │
                    │   Rate Limit + Auth + WAF │
                    └────────────┬────────────┘
                                 │
         ┌───────────────────────┼───────────────────────┐
         │                       │                       │
┌────────▼───────┐  ┌───────────▼────────┐  ┌───────────▼───────┐
│  Control Plane  │  │   Agent Runtime   │  │  Observability    │
│                 │  │                    │  │                   │
│ - Scheduler     │  │ - K8s Pod Manager  │  │ - Prometheus      │
│ - Auto-Scaler   │  │ - Health Monitor   │  │ - Grafana         │
│ - Config Store  │  │ - Resource Limits  │  │ - Jaeger (trace)  │
│ - Secret Store  │  │ - Network Policies │  │ - ELK (logs)      │
└────────┬───────┘  └───────────┬────────┘  └───────────────────┘
         │                       │
         └───────────┬──────────┘
                     │
          ┌──────────▼──────────┐
          │   Data Layer         │
          │                      │
          │ - PostgreSQL (state) │
          │ - pgvector (embed)   │
          │ - Redis (cache)      │
          │ - S3 (artifacts)     │
          └──────────────────────┘
```

## Components

### Control Plane

Manages the agent lifecycle — scheduling, scaling, configuration, and secret management. The control plane is stateless and horizontally scalable.

### Agent Runtime

Each agent runs in an isolated Docker container on Kubernetes. The runtime handles:
- Container creation and teardown
- Health monitoring with automatic restart
- Resource limits (CPU, memory, timeout)
- Network isolation between agents

### Observability Stack

- **Prometheus** — Metrics collection (agent count, latency, error rate)
- **Grafana** — Dashboard and alerting
- **Jaeger** — Distributed tracing across agent calls
- **ELK** — Centralized log aggregation

### Data Layer

- **PostgreSQL + pgvector** — Agent state and vector embeddings
- **Redis** — Caching and session management
- **S3-compatible storage** — Agent artifacts, logs, and outputs

## Multi-Cloud Strategy

AgntSpark is designed to run on multiple cloud providers:

| Provider | Compute | Storage | AI/ML Services |
|----------|---------|---------|----------------|
| Oracle Cloud | A1 Flex (ARM) | Object Storage | — |
| AWS | EC2 Spot / Fargate | S3 | Bedrock |
| Google Cloud | GKE Autopilot | GCS | Vertex AI |
| Azure | AKS | Blob Storage | Azure OpenAI |

This enables cost optimization through multi-cloud arbitrage and avoids vendor lock-in.
