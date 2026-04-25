# Pillar 4 — Cost Optimization

> "Maximize the business value of your investment in Google Cloud."
> Source: https://docs.cloud.google.com/architecture/framework/cost-optimization

Focus: align spend with business value. **It's not "cut cost at all costs"** — it's about maximizing value-per-dollar.

---

## 4.1 Align cloud spending with business value

URL: `/cost-optimization/align-cloud-spending-business-value`

**Core idea**: Ensure every dollar spent on cloud delivers measurable value to the business.

**How to apply**:
- Mandatory cost tags in Terraform: `team`, `cost-center`, `product`, `environment`. Without them, there is no accountability.
- Showback (informational) → chargeback (assigned) per team. Start with monthly showback.
- Map GCP services to products / business lines. Cost reports per product.
- Tier decisions based on criticality: tier 1 (pays for premium HA), tier 3 (preemptible is fine).

**Anti-patterns**:
- Resources without an owner → nobody turns them off, nobody downsizes them.
- "Cost optimization" as a quarterly project instead of a continuous practice.

---

## 4.2 Foster a culture of cost awareness

URL: `/cost-optimization/foster-culture-cost-awareness`

**Core idea**: Everyone considers the cost impact of their decisions; they have access to cost information.

**How to apply**:
- Cost dashboards accessible to engineering (not just finance).
- Budget alerts to the owning team's Slack/Email before crossing the threshold.
- Cost review in sprint planning for services with an upward trend.
- A rotating "cost engineering champion" per team.
- Share wins (e.g., "we cut $X by moving QA Cloud Run to min-instances=0").

---

## 4.3 Optimize resource usage

URL: `/cost-optimization/optimize-resource-usage`

**Core idea**: Provision only what's needed; pay only for what's consumed.

**How to apply**:
- **Right-sizing**:
  - GKE: VPA recommendations → tune requests. Workload Identity instead of privileged nodes.
  - Cloud Run: validate CPU allocation ("only during requests" where applicable), real concurrency, min-instances=0 in QA/Staging.
  - Cloud SQL: review tier; use read replicas for offload instead of upgrading.
  - GCS: lifecycle policies to Nearline/Coldline/Archive.
- **Commitments and discounts**:
  - 1-year CUDs (Committed Use Discounts) for stable baseline (DBs, fixed GKE node pools).
  - Spot VMs for batch / build / non-critical on GKE.
- **Cleanup**:
  - Unattached disks, unassigned static IPs, old snapshots, unused images in Artifact Registry.
  - Recommender API: idle resources, oversizing.
- **Network**:
  - Premium tier only where global latency justifies it.
  - Cross-region / cross-zone egress: measure and minimize.
  - Private Google Access / VPC Peering instead of NAT where applicable.

**Anti-patterns**:
- 35 Cloud Run services with `min-instances: 1` "to avoid cold starts" → invisible fixed cost.
- Cloud Logging logs with default retention and no sink → bill grows unchecked.

---

## 4.4 Optimize continuously

URL: `/cost-optimization/optimize-continuously`

**Core idea**: Continuous monitoring of usage and cost, proactive adjustments before they snowball.

**How to apply**:
- Monthly FinOps cycle: inform → optimize → operate.
- Anomaly detection in Billing (detect spikes > X%).
- BigQuery export of billing → Looker Studio dashboards with trends per service/tag.
- Weekly Recommender review on projects with spend above the threshold.
- Proactive decommissioning: delete deprecated services — don't keep them "just in case".

---

## Quick checklist Cost Optimization

- [ ] Mandatory tags in Terraform (team, cost-center, product, env)
- [ ] Showback / chargeback per team
- [ ] Budget alerts wired to Slack
- [ ] Recommender reviewed monthly
- [ ] Lifecycle policies on GCS buckets
- [ ] CUDs evaluated for stable baseline
- [ ] Cloud Run min-instances=0 in QA/Staging
- [ ] Logs sink to long-term storage; bounded Cloud Logging retention
- [ ] BigQuery billing export + active dashboard
- [ ] Spot VMs / Preemptibles for batch/builds
- [ ] Periodic cleanup (orphan disks, IPs, snapshots, images)
