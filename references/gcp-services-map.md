# Map: Framework Principle → GCP Service

Quick lookup for "I need X — which GCP service should I use?". Organized by need, not by pillar.

---

## Compute & Orchestration

| Need | GCP service | When to use |
|---|---|---|
| Stateful microservices with rich orchestration | **GKE** (Standard / Autopilot) | You need StatefulSets, DaemonSets, granular control; you already run 38 apps |
| Stateless microservices, low ops overhead | **Cloud Run** (services) | API/HTTP, autoscale to zero; you already run 35 apps |
| Batch jobs / cron | **Cloud Run Jobs** or **Cloud Scheduler + Cloud Run** | Finite tasks, no permanent server |
| Multi-step workflows | **Workflows** | Serverless orchestration of services |
| Event-driven functions | **Cloud Run Functions** (formerly Cloud Functions) | Pub/Sub, Storage triggers, etc. |
| GPU/TPU workloads | **GKE with GPU/TPU node pools** or **Vertex AI** | ML training/inference |
| Traditional VM | **Compute Engine** | Legacy software, kernel tuning, ISVs |

## Networking & Edge

| Need | GCP service | When to use |
|---|---|---|
| Global L7 load balancing | **Global External Application Load Balancer** | Already in use for GKE and MFs |
| Regional load balancing | **Regional External/Internal ALB** | Region-only traffic |
| WAF + DDoS | **Cloud Armor** (rules + Adaptive Protection) | **Current gap** — high priority |
| CDN | **Cloud CDN** | Static assets, GCS microfrontends |
| Zero-trust access to internal apps | **IAP (Identity-Aware Proxy)** | Replaces / complements VPN |
| Hybrid connectivity | **Cloud VPN / Interconnect / Cross-Cloud Interconnect** | On-prem or multi-cloud |
| Private access to Google APIs | **Private Google Access / Private Service Connect** | Avoid the public internet |
| API Gateway | **Apigee** or **API Gateway** or **Kong** (already in use) | Rate limiting, monetization, devportal |
| Service Mesh | **Cloud Service Mesh** (Anthos / Istio) | Mutual TLS + inter-service telemetry |
| Managed DNS | **Cloud DNS** | Internal and external zones |

## Data & Storage

| Need | GCP service | When to use |
|---|---|---|
| Managed RDBMS | **Cloud SQL** (Postgres/MySQL/SQL Server) | Standard OLTP |
| Globally distributed RDBMS | **AlloyDB** (Postgres-compatible) or **Spanner** | Strict HA + global scale |
| NoSQL document | **Firestore** | Real-time, mobile/web backends |
| NoSQL columnar / wide | **Bigtable** | Time series, IoT, ad-tech |
| In-memory cache | **Memorystore** (Redis / Memcached / Valkey) | Hot-data cache, sessions |
| Object storage | **GCS** | Assets, backups, data lake |
| Analytics warehouse | **BigQuery** | Analytics, ML, billing export, log sink |
| Streaming ETL | **Dataflow** (Apache Beam) | Unified stream + batch |
| Async messaging | **Pub/Sub** | Events, fan-out, decoupling |
| Deferred task queue | **Cloud Tasks** | Async tasks with retries |

## Identity & Security

| Need | GCP service | When to use |
|---|---|---|
| Cloud IAM | **IAM + IAM Conditions** | Roles for humans and SAs |
| Enterprise SSO | **Keycloak** (already in use) or **Cloud Identity** | Federation, MFA |
| Pod identity on GKE | **Workload Identity** | NEVER mounted key files |
| Secret store | **Secret Manager** or **SOPS+KMS** (already in use) | Credentials, keys |
| Encryption keys | **Cloud KMS** (CMEK) or **Cloud HSM** or **EKM** | Compliance / data sovereignty |
| Audit logs | **Cloud Audit Logs** + **Log Sink BigQuery/GCS** | Forensics, compliance |
| Cloud threat detection | **Security Command Center** (Premium/Enterprise) | Findings, threat intel |
| Container threat detection | **Container Threat Detection** | GKE runtime |
| WAF + bot mitigation | **Cloud Armor** + **reCAPTCHA Enterprise** | OWASP Top 10, anti-bot |
| Sensitive data classification | **Sensitive Data Protection (DLP)** | PII discovery, redaction |
| AI security | **Model Armor** | Prompt injection, jailbreaks |
| Compliance frameworks | **Assured Workloads** | FedRAMP, IL4, EU regions |

## Observability

| Need | GCP service | When to use |
|---|---|---|
| Metrics | **Cloud Monitoring** | Dashboards, alerts, SLOs |
| Logs | **Cloud Logging** | Centralization, sinks |
| Traces | **Cloud Trace** + **OpenTelemetry** | Distributed tracing |
| Continuous profiling | **Cloud Profiler** | CPU/mem hot spots in prod |
| Synthetic monitoring | **Synthetic Monitoring** (Cloud Monitoring) | External probes for flows |
| Error reporting | **Error Reporting** | Exception grouping |
| SIEM | **Chronicle SIEM** (current gap) | Correlation + detection |

## CI/CD & Supply Chain

| Need | GCP service | When to use |
|---|---|---|
| CI/CD | **GitHub Actions** (already in use) | Workflow templates in `workflows-templates/` |
| Managed build | **Cloud Build** | Reproducible builds + Binary Authorization integration |
| Image / artifact registry | **Artifact Registry** | Docker, Maven, npm, Python, OS pkgs |
| Image signing & verification | **Binary Authorization** | Only signed images → prod |
| IaC | **Terraform** (already in use) | tf-infrastructure/ + tf-modules/ |

## AI / ML

| Need | GCP service | When to use |
|---|---|---|
| End-to-end ML platform | **Vertex AI** | Pipelines, training, serving, registry |
| Managed LLM | **Gemini in Vertex AI** | Multimodal, function calling |
| Document AI | **Document AI** | OCR + structured extraction |
| Speech-to-Text / Text-to-Speech | **Speech APIs** | Enterprise audio |
| Translation | **Cloud Translation** | Multi-language |
| Recommendations | **Vertex AI Search & Conversation** | Retail / catalogs |

---

## By specific requirement

### "I need regional redundancy for a critical service"
- Compute: **GKE regional cluster** or **Cloud Run multi-region** + **Global External ALB**
- DB: **Cloud SQL HA + cross-region read replicas**, or **Spanner / AlloyDB**
- Storage: **GCS dual-region / multi-region**
- DNS: **Cloud DNS** with geo-routing

### "I need WAF + DDoS protection"
- **Cloud Armor** with preconfigured WAF rules (OWASP Top 10) on the external LB
- Adaptive Protection for L7 DDoS
- Rate-based rules + bot management

### "I need end-to-end SLOs"
- **Cloud Monitoring SLOs** (native objects)
- **Burn-rate alerting policies** (multi-window: fast burn 1h + slow burn 6h)
- Error budget tracking via dashboard

### "I need to enforce infra practices"
- **Organization Policies** (location restrictions, public IPs, etc.)
- **Policy Intelligence** + **Policy Analyzer** for discovery
- **tfsec / Checkov** in CI for Terraform
- **Forseti** or **Cloud Custodian** for continuous validation

### "I need secure access to internal apps"
- **IAP** + **Identity Platform** or federation with Keycloak
- **BeyondCorp Enterprise** (Chrome Enterprise Premium) for device trust
- **VPC-SC** around sensitive data

### "I need SIEM / log correlation"
- **Chronicle SIEM** (covers the current gap)
- Alternative: log sink → **BigQuery** + scheduled queries / Looker dashboards

### "I need to reduce Cloud Run cold starts"
- Configure `min-instances` only in prod (not QA)
- **Startup CPU boost**
- **CPU always allocated** if it justifies the cost
- **Cloud Run gen2 execution environment**

### "I need versioned secrets accessible from GKE"
- **Secret Manager** + **External Secrets Operator** (sync to K8s Secrets)
- Workload Identity binding to the pod's SA
- Current alternative: SOPS+KMS for repo secrets
