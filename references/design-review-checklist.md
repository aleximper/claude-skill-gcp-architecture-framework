# Design Review Checklist — GCP Architecture Framework

Actionable checklist for reviewing GCP architecture designs, RFCs, ADRs, and PRs. Covers the 6 pillars + perspectives. Mark **✅ pass / ⚠️ flag / ❌ block**.

> Usage: copy the relevant sections into the PR/RFC. Not every item applies to every change — use judgment. If a question doesn't apply, justify why.

---

## A. Workload context

- [ ] **A.1** What's the **criticality** of the service? (Tier 1/2/3) → drives the level of investment in HA, DR, observability.
- [ ] **A.2** What are the **regulatory requirements**? (BASC, ISO, PCI, HIPAA, data residency)
- [ ] **A.3** Is there **sensitive data**? (PII, financial, health) — classification documented.
- [ ] **A.4** **RTO/RPO** declared and validated with stakeholders.
- [ ] **A.5** **Load pattern**: steady / predictable peaks / unpredictable peaks → drives autoscaling and commitments.

---

## B. Operational Excellence

- [ ] **B.1** **SLOs defined** and monitored from the day of release (don't postpone).
- [ ] **B.2** **Runbook** for operations / incidents versioned in repo (not wiki).
- [ ] **B.3** **Dashboard** with golden signals + dependencies.
- [ ] **B.4** **Alerts** based on SLO burn-rate (multi-window), not just static thresholds.
- [ ] **B.5** **Structured logs** (JSON) with correlation/trace IDs.
- [ ] **B.6** **Tagged resources** (`team`, `cost-center`, `product`, `environment`) in Terraform.
- [ ] **B.7** **Automated changes** via CI/CD with gates → no manual `gcloud` in prod.
- [ ] **B.8** **Service ownership** explicit (CODEOWNERS + on-call).

---

## C. Security, Privacy & Compliance

- [ ] **C.1** **Threat model** executed (at least basic STRIDE).
- [ ] **C.2** **Dedicated service account**, least privilege, **Workload Identity** on GKE.
- [ ] **C.3** **Private VPC**; no public IPs on DBs or backend resources.
- [ ] **C.4** **Cloud Armor + WAF** on external LBs (current workspace gap).
- [ ] **C.5** **IAP / zero trust** for access to internal apps (alternative to open VPN).
- [ ] **C.6** **Binary Authorization** enabled for images reaching prod.
- [ ] **C.7** **SAST/DAST/SCA + tfsec/Checkov** as CI **gates** (not just informational).
- [ ] **C.8** **Audit Logs** enabled and exported to a long-term sink (BigQuery/GCS).
- [ ] **C.9** **CMEK** where the regulatory control requires it.
- [ ] **C.10** **Org Policies** prevent public IPs, disallowed regions, weak key types.
- [ ] **C.11** **MFA** mandatory for privileged Keycloak roles.
- [ ] **C.12** **Secrets**: SOPS+KMS or Secret Manager — never plaintext.
- [ ] **C.13** **DLP / Sensitive Data Protection** in flows with classified data.
- [ ] **C.14** If using **AI/LLM**: Model Armor for prompt injection + redacted logging.

---

## D. Reliability

- [ ] **D.1** **Multi-zone** mandatory in tier 1 (GKE regional, Cloud SQL HA).
- [ ] **D.2** **Multi-region** evaluated for tier 1 user-facing services.
- [ ] **D.3** **Stateless**; state in Cloud SQL / Memorystore / Firestore.
- [ ] **D.4** **HPA / autoscaling** with relevant metrics (not just CPU).
- [ ] **D.5** **Distributed tracing** end-to-end operational.
- [ ] **D.6** **Circuit breakers + timeouts + retries with jitter** on clients to upstreams.
- [ ] **D.7** **Degraded mode** defined; feature flags to turn off non-critical features.
- [ ] **D.8** **DR drill** executed (not just documented) with real measured times.
- [ ] **D.9** **Backup restore** validated in an isolated project.
- [ ] **D.10** **Postmortem template** available and used after incidents.

---

## E. Cost Optimization

- [ ] **E.1** **Cost tags** on every resource (Terraform).
- [ ] **E.2** **Budget alerts** wired to the owning team.
- [ ] **E.3** **Right-sizing**: requests based on data (VPA recommendations), not defaults.
- [ ] **E.4** **min-instances=0** in QA/Staging when on Cloud Run.
- [ ] **E.5** **Lifecycle policies** on GCS buckets.
- [ ] **E.6** **CUDs** evaluated for stable baseline.
- [ ] **E.7** **Spot VMs** for batch / build / non-critical on GKE.
- [ ] **E.8** **Cloud Logging logs** with sink + bounded retention.
- [ ] **E.9** **Recommender** reviewed pre-release and monthly.
- [ ] **E.10** **Cleanup** post-release: temporary resources removed.

---

## F. Performance Optimization

- [ ] **F.1** **P50/P95/P99 latency targets** defined per critical endpoint.
- [ ] **F.2** **Compute type** aligned with workload (CPU/mem/IO bound).
- [ ] **F.3** **Cloud Run concurrency** tuned with load testing.
- [ ] **F.4** **Cloud CDN** for static assets (microfrontends).
- [ ] **F.5** **Caching layer** (Memorystore) where the access pattern justifies it.
- [ ] **F.6** **Async + queuing** (Pub/Sub, Cloud Tasks) to absorb spikes.
- [ ] **F.7** **Cloud Profiler** active in prod.
- [ ] **F.8** **Performance regression tests** in CI for critical services.
- [ ] **F.9** **DB query insights** active; top queries reviewed.
- [ ] **F.10** **N+1 queries** and **over-fetching** reviewed (REST/GraphQL).

---

## G. Sustainability

- [ ] **G.1** **Region** selected considering CFE score + residency.
- [ ] **G.2** **Non-prod shut down** outside business hours.
- [ ] **G.3** **GCS lifecycle** active (Standard → Nearline → Coldline → Archive).
- [ ] **G.4** **BigQuery partitioning + expiration**.
- [ ] **G.5** **Decommissioning** of deprecated services as a standing practice.
- [ ] **G.6** **Carbon Footprint** reviewed quarterly.

---

## H. Documented trade-offs

- [ ] **H.1** Which pillars were prioritized and which were sacrificed? **Explicit justification**.
- [ ] **H.2** Which decisions are **irreversible**? (DB schemas, regions, multi-tenancy) → tighter scrutiny.
- [ ] **H.3** What **technical/security debt** is being accepted, and by what date is it paid down?

---

## I. Review outcome

- **Verdict**: ✅ Approved / ⚠️ Approved with flags (open issues) / ❌ Blocked
- **Open issues** (with owner + date):
- **Accepted risks** (signed off by accountable):
- **Pre-go-live action items**:
