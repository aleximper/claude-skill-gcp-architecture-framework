# Pillar 3 — Reliability

> "Design and operate resilient and highly available workloads in the cloud."
> Source: https://docs.cloud.google.com/architecture/framework/reliability

Focus: the system performs its function under failure, scales with demand, and recovers fast. **Reliability is the responsibility of the entire org**, not just SRE.

---

## 3.1 Define reliability based on user-experience goals

URL: `/reliability/define-reliability-based-on-user-experience-goals`

**Core idea**: Reliability is measured from the user's perspective, not from the resource's.

**How to apply**:
- SLI = "% of requests the user perceives as successful" (status 2xx/3xx + latency < threshold), not "% of time the pod is Ready".
- Define golden signals per service: latency, traffic, errors, saturation.
- Critical first: login (Keycloak), payments, customer integrations (Kong). Lower tiers can tolerate looser SLOs.

---

## 3.2 Set realistic targets for reliability

URL: `/reliability/set-targets`

**Core idea**: Achievable targets, aligned with the business. Reliability is an organizational responsibility.

**How to apply**:
- Each extra nine doubles the cost. 99.9% (43 min/month) ≠ 99.99% (4 min/month).
- Formal error budget: if it burns, freeze releases until restored.
- SLO < external SLA (safety margin).
- Document the SLO in the service repo + an internal public dashboard.

**Anti-patterns**:
- "99.99% across the board" → disproportionate cost and never actually achieved.

---

## 3.3 Build highly available systems through resource redundancy

URL: `/reliability/build-highly-available-systems`

**Core idea**: Infrastructure redundancy to survive the failure of individual components.

**How to apply**:
- Multi-zone is mandatory for tier 1: GKE regional clusters (not zonal), Cloud Run multi-region when the service justifies it.
- Cloud SQL HA with failover replica + backups + PITR.
- GCS multi-region or dual-region for critical data; lifecycle policies into colder classes.
- Global Load Balancer with backends in multiple regions for critical external services.
- For microfrontends in GCS: dual-region + Cloud CDN.

**Anti-patterns**:
- Zonal GKE in prod (cheap resource but a zone = SPOF).
- Cloud SQL with no HA replica "because we have backups" — backup ≠ HA.

---

## 3.4 Take advantage of horizontal scalability

URL: `/reliability/horizontal-scalability`

**Core idea**: Distributing load across multiple instances improves reliability and capacity.

**How to apply**:
- Stateless by default. State in Cloud SQL, Memorystore, Firestore — never on a local pod.
- HPA on GKE based on custom metrics (RPS, queue depth) when CPU doesn't reflect demand.
- Cloud Run autoscales effortlessly, but validate `max-instances` to prevent runaway cost.
- Pub/Sub to decouple producers/consumers and absorb spikes.

---

## 3.5 Detect potential failures by using observability

URL: `/reliability/observability`

**Core idea**: Continuous monitoring to detect trends and prevent failures.

**How to apply**:
- 3 pillars: metrics (Cloud Monitoring), logs (Cloud Logging), traces (Cloud Trace) — all correlated by trace ID.
- OpenTelemetry as the standard; auto-instrumentation for common frameworks.
- Per-service dashboards: golden signals + dependencies.
- Alerts based on SLO burn-rate (multi-window, multi-burn-rate).
- Distributed tracing to diagnose latency in Kong → Cloud Run → Cloud SQL chains.

---

## 3.6 Design for graceful degradation

URL: `/reliability/graceful-degradation`

**Core idea**: Maintain partial functionality instead of a total outage.

**How to apply**:
- Circuit breakers (resilience4j, Polly, etc.) on clients to upstreams.
- Aggressive timeouts + retries with exponential jitter.
- Bulkheads: isolate thread/connection pools per dependency.
- Degraded mode: if the recommendation engine fails, show a flat list. If search fails, show cached results.
- Feature flags to turn off non-critical features under pressure.

**Anti-patterns**:
- Retries with no jitter or cap → retry storms.
- Cascading failures because no service has a timeout.

---

## 3.7 Perform testing for recovery from failures

URL: `/reliability/perform-testing-for-recovery-from-failures`

**Core idea**: Validate that automated recovery and failover mechanisms actually work.

**How to apply**:
- Controlled chaos engineering, in QA/Staging first (kill pod, drop network, increase latency).
- Scheduled DR drills: regional failover documented, executed, timed.
- Quarterly game days for critical incidents.
- Validate real RTO, not assumed RTO.

---

## 3.8 Perform testing for recovery from data loss

URL: `/reliability/perform-testing-for-recovery-from-data-loss`

**Core idea**: Test backups and restoration periodically — don't assume they work.

**How to apply**:
- Restore backups in an isolated project periodically (monthly for tier 1).
- Validate real RPO against the expected one.
- Cloud SQL: PITR + on-demand backups + scheduled exports to GCS.
- GCS: versioning + Object Lifecycle + retention policies for critical data.
- Document the restoration runbook with the already-validated `_restore` table pattern.

**Anti-patterns**:
- "We have backups" but never restored them → theoretical backup.

---

## 3.9 Conduct thorough postmortems

URL: `/reliability/conduct-postmortems`

**Core idea**: Learn from each incident and prevent recurrences.

**How to apply**:
- Blameless: focus on systems, processes, tools — not people.
- Template: timeline, impact, root cause, contributing factors, action items with owner+date.
- Centralized, searchable postmortem repository.
- Action items in the backlog with real priority, not "we'll keep an eye on it".

---

## Quick checklist Reliability

- [ ] UX-driven SLOs/SLIs defined per critical service
- [ ] Active error budget with consequences (release freeze)
- [ ] GKE regional (not zonal) in prod
- [ ] Cloud SQL HA + PITR + exported backups
- [ ] GCS dual/multi-region for critical data
- [ ] Stateless + HPA with custom metrics
- [ ] Distributed tracing (OpenTelemetry) operational
- [ ] Alerts based on SLO burn-rate
- [ ] Circuit breakers + timeouts + retries with jitter
- [ ] DR drills executed (not just documented)
- [ ] Backup restoration validated periodically
- [ ] Blameless postmortems with assigned owners
