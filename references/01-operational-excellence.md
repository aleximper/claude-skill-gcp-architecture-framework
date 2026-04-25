# Pillar 1 — Operational Excellence

> "Efficiently deploy, operate, monitor, and manage your cloud workloads."
> Source: https://docs.cloud.google.com/architecture/framework/operational-excellence

Focus: making the architecture **easy to operate, monitor, and maintain** over time. Operations is a continuous optimization, not a deliverable.

---

## 1.1 Ensure operational readiness and performance using CloudOps

URL: `/operational-excellence/operational-readiness-and-performance-using-cloudops`

**Core idea**: Define clear SLOs and back them up with monitoring, performance testing, and capacity planning.

**How to apply**:
- Define SLOs per service before going to prod (p95/p99 latency, error rate, availability). Document them in the service's repo.
- Cloud Monitoring + Cloud Logging as the observability baseline. If there's no SIEM, at least centralize logs in BigQuery/GCS sinks for forensics.
- Capacity planning: review GCP quotas per project/region before load events. Request increases ahead of time.
- Performance testing in QA/Staging (which are smaller than prod — account for that gap when extrapolating).
- Synthetic monitoring for critical flows (Keycloak login, calls to Kong, etc.).

**Anti-patterns**:
- "Monitoring = CPU alerts". CPU rarely reflects user experience.
- Copy-pasted SLOs ("99.99%") without validating the cost of meeting them.

---

## 1.2 Manage incidents and problems

URL: `/operational-excellence/manage-incidents-and-problems`

**Core idea**: Minimize incident impact and prevent recurrence with observability, runbooks, retrospectives, and preventive measures.

**How to apply**:
- Versioned runbooks in the repo (not in a wiki nobody updates). One per critical service.
- Mandatory blameless postmortems for incidents with user impact; action items with owner and date.
- Alerting based on SLO burn-rate, not static thresholds.
- Distinguish incident management (firefighting) from problem management (root cause). Separate tickets.
- On-call rotation with documented handoff.

**Anti-patterns**:
- A postmortem that ends with "we'll keep an eye on it". No owner, no progress.
- Alerting on every deploy "just in case" → alert fatigue → ignored alerts.

---

## 1.3 Manage and optimize cloud resources

URL: `/operational-excellence/manage-and-optimize-cloud-resources`

**Core idea**: Right-sizing, autoscaling, and continuous cost monitoring.

**How to apply**:
- GKE: use HPA + VPA in recommendation mode initially, then enforcement; node auto-provisioning for variable workloads.
- Cloud Run: set concurrency, min/max instances based on real data, not defaults.
- Recommender API (Active Assist) for idle resources, oversizing, excessive IAM.
- Tag resources with `team`, `environment`, `cost-center` from Terraform — no exceptions.
- Cloud Quotas + Budget alerts per project.

**Anti-patterns**:
- Cloud Run with `min-instances: 1` "just in case" across 35 services → invisible fixed cost.
- Oversized disks that never get reduced.

---

## 1.4 Automate and manage change

URL: `/operational-excellence/automate-and-manage-change`

**Core idea**: Automate processes, structured change management, reduce manual work.

**How to apply**:
- Terraform as the single source of truth for infrastructure. Manual console changes = drift; forbid them via Org Policy where possible.
- GitHub Actions with gates: plan → review → apply. Approvals for `tf-infrastructure/` prod.
- CI/CD with QA/Staging stages identical to prod (already in place — keep it).
- Feature flags to decouple deploy from release.
- Workflow templates in `workflows-templates/` for reuse.

**Anti-patterns**:
- "Urgent changes" in the GCP console that never make it back to Terraform → drift accumulates.
- Approving your own `terraform apply` in prod.

---

## 1.5 Continuously improve and innovate

URL: `/operational-excellence/continuously-improve-and-innovate`

**Core idea**: Culture of continuous improvement, experimentation, staying current with GCP innovations.

**How to apply**:
- Reserve capacity (e.g. 10–20%) for technical improvement / debt / experimentation.
- Review GCP release notes for critical services (Cloud Run, GKE, Cloud SQL) quarterly; evaluate deprecations.
- Isolated POCs (separate project, label `experiment`) before adopting new services.
- Share learnings via postmortems, internal tech talks.

---

## Quick checklist Operational Excellence

- [ ] SLOs defined and monitored per critical service
- [ ] Runbooks versioned in repo
- [ ] Blameless postmortems with assigned action items
- [ ] Alerting based on SLO burn-rate
- [ ] Resources tagged (team/env/cost-center) from Terraform
- [ ] Manual console changes = documented exception, not the norm
- [ ] Recommender reviewed monthly
- [ ] Capacity for technical improvement reserved in planning
