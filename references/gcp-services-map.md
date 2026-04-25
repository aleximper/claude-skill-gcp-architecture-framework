# Mapa: Principio del Framework → Servicio GCP

Lookup rápido para "necesito X, ¿qué servicio GCP usar?". Organizado por necesidad, no por pilar.

---

## Compute & Orquestación

| Necesidad | Servicio GCP | Cuándo usar |
|---|---|---|
| Microservicios stateful con orquestación rica | **GKE** (Standard / Autopilot) | Necesitas StatefulSets, DaemonSets, control granular, ya tienes 38 apps |
| Microservicios stateless, bajo overhead ops | **Cloud Run** (services) | API/HTTP, autoscale a cero, ya tienes 35 apps |
| Jobs batch / cron | **Cloud Run Jobs** o **Cloud Scheduler + Cloud Run** | Tareas finitas, no servidor permanente |
| Workflows multi-step | **Workflows** | Orquestación serverless de servicios |
| Functions evento-driven | **Cloud Run Functions** (antes Cloud Functions) | Triggers Pub/Sub, Storage, etc. |
| Workloads con GPU/TPU | **GKE con node pools GPU/TPU** o **Vertex AI** | ML training/inference |
| VM tradicional | **Compute Engine** | Software legacy, kernel tuning, ISVs |

## Networking & Edge

| Necesidad | Servicio GCP | Cuándo usar |
|---|---|---|
| Load balancing global L7 | **Global External Application Load Balancer** | Ya en uso para GKE y MFs |
| Load balancing regional | **Regional External/Internal ALB** | Tráfico solo regional |
| WAF + DDoS | **Cloud Armor** (rules + Adaptive Protection) | **Gap actual** — prioridad alta |
| CDN | **Cloud CDN** | Assets estáticos, microfrontends GCS |
| Acceso zero-trust a apps internas | **IAP (Identity-Aware Proxy)** | Reemplaza/complementa VPN |
| Conectividad híbrida | **Cloud VPN / Interconnect / Cross-Cloud Interconnect** | On-prem o multi-cloud |
| Acceso privado a APIs Google | **Private Google Access / Private Service Connect** | Evitar internet público |
| API Gateway | **Apigee** o **API Gateway** o **Kong** (ya en uso) | Rate limiting, monetización, devportal |
| Service Mesh | **Cloud Service Mesh** (Anthos / Istio) | Mutual TLS + telemetry inter-servicios |
| DNS gestionado | **Cloud DNS** | Internal y external zones |

## Datos & Storage

| Necesidad | Servicio GCP | Cuándo usar |
|---|---|---|
| RDBMS gestionado | **Cloud SQL** (Postgres/MySQL/SQL Server) | OLTP estándar |
| RDBMS distribuido global | **AlloyDB** (Postgres-compatible) o **Spanner** | HA estricta + escala global |
| NoSQL documental | **Firestore** | Real-time, mobile/web backends |
| NoSQL columnar / wide | **Bigtable** | Series temporales, IoT, ad-tech |
| Cache in-memory | **Memorystore** (Redis / Memcached / Valkey) | Cache hot data, sesiones |
| Object storage | **GCS** | Assets, backups, data lake |
| Analytics warehouse | **BigQuery** | Analytics, ML, billing export, log sink |
| Streaming ETL | **Dataflow** (Apache Beam) | Stream + batch unificado |
| Mensajería async | **Pub/Sub** | Eventos, fan-out, desacople |
| Task queue diferida | **Cloud Tasks** | Tareas asincrónicas con retries |

## Identidad & Seguridad

| Necesidad | Servicio GCP | Cuándo usar |
|---|---|---|
| IAM cloud | **IAM + IAM Conditions** | Roles a humanos y SAs |
| SSO empresarial | **Keycloak** (ya en uso) o **Cloud Identity** | Federación, MFA |
| Pod identity en GKE | **Workload Identity** | NUNCA key files montadas |
| Secret store | **Secret Manager** o **SOPS+KMS** (ya en uso) | Credenciales, claves |
| Encryption keys | **Cloud KMS** (CMEK) o **Cloud HSM** o **EKM** | Compliance / data sovereignty |
| Audit logs | **Cloud Audit Logs** + **Log Sink BigQuery/GCS** | Forense, compliance |
| Threat detection cloud | **Security Command Center** (Premium/Enterprise) | Findings, threat intel |
| Container threat detection | **Container Threat Detection** | GKE runtime |
| WAF + bot mitigation | **Cloud Armor** + **reCAPTCHA Enterprise** | OWASP Top 10, anti-bot |
| Sensitive data classification | **Sensitive Data Protection (DLP)** | PII discovery, redaction |
| AI security | **Model Armor** | Prompt injection, jailbreaks |
| Compliance frameworks | **Assured Workloads** | FedRAMP, IL4, EU regions |

## Observabilidad

| Necesidad | Servicio GCP | Cuándo usar |
|---|---|---|
| Metrics | **Cloud Monitoring** | Dashboards, alertas, SLOs |
| Logs | **Cloud Logging** | Centralización, sinks |
| Traces | **Cloud Trace** + **OpenTelemetry** | Distributed tracing |
| Continuous profiling | **Cloud Profiler** | CPU/mem hot spots en prod |
| Synthetic monitoring | **Synthetic Monitoring** (Cloud Monitoring) | Probes externas a flujos |
| Error reporting | **Error Reporting** | Agrupación de excepciones |
| SIEM | **Chronicle SIEM** (gap actual) | Correlación + detección |

## CI/CD & Supply Chain

| Necesidad | Servicio GCP | Cuándo usar |
|---|---|---|
| CI/CD | **GitHub Actions** (ya en uso) | Workflow templates en `workflows-templates/` |
| Build managed | **Cloud Build** | Builds reproducibles + integration con BinAuth |
| Image / artifact registry | **Artifact Registry** | Docker, Maven, npm, Python, OS pkgs |
| Image signing & verification | **Binary Authorization** | Solo imágenes firmadas → prod |
| IaC | **Terraform** (ya en uso) | tf-infrastructure/ + tf-modules/ |

## AI / ML

| Necesidad | Servicio GCP | Cuándo usar |
|---|---|---|
| Plataforma ML end-to-end | **Vertex AI** | Pipelines, training, serving, registry |
| LLM gestionado | **Gemini en Vertex AI** | Multimodal, function calling |
| Document AI | **Document AI** | OCR + extracción estructurada |
| Speech-to-Text / Text-to-Speech | **Speech APIs** | Audio enterprise |
| Translation | **Cloud Translation** | Multilenguaje |
| Recommendations | **Vertex AI Search & Conversation** | Retail / catálogos |

---

## Por requisito específico

### "Necesito redundancia regional para servicio crítico"
- Compute: **GKE regional cluster** o **Cloud Run multi-region** + **Global External ALB**
- DB: **Cloud SQL HA + cross-region read replicas**, o **Spanner / AlloyDB**
- Storage: **GCS dual-region / multi-region**
- DNS: **Cloud DNS** con geo-routing

### "Necesito WAF + protección DDoS"
- **Cloud Armor** con preconfigured WAF rules (OWASP Top 10) en LB externo
- Adaptive Protection para DDoS L7
- Rate-based rules + bot management

### "Necesito SLOs end-to-end"
- **Cloud Monitoring SLOs** (objects nativos)
- **Burn-rate alerting policies** (multi-window: fast burn 1h + slow burn 6h)
- Error budget tracking via dashboard

### "Necesito enforcement de prácticas en infra"
- **Organization Policies** (location restrictions, IPs públicas, etc.)
- **Policy Intelligence** + **Policy Analyzer** para discovery
- **tfsec / Checkov** en CI para Terraform
- **Forseti** o **Cloud Custodian** para validación continua

### "Necesito acceso seguro a apps internas"
- **IAP** + **Identity Platform** o federación con Keycloak
- **BeyondCorp Enterprise** (Chrome Enterprise Premium) para device trust
- **VPC-SC** alrededor de datos sensibles

### "Necesito SIEM / correlación de logs"
- **Chronicle SIEM** (cubre gap actual)
- Alternativa: log sink → **BigQuery** + queries scheduled / Looker dashboards

### "Necesito reducir cold starts en Cloud Run"
- Configurar `min-instances` solo en prod (no QA)
- **Startup CPU boost**
- **CPU always allocated** si justifica costo
- **Cloud Run gen2 execution environment**

### "Necesito secretos versionados accesibles desde GKE"
- **Secret Manager** + **External Secrets Operator** (sync a K8s Secrets)
- Workload Identity binding al SA del pod
- Alternativa actual: SOPS+KMS para secretos en repo
