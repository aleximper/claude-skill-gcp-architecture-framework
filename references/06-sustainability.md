# Pillar 6 — Sustainability

> "Design, build, and manage workloads in Google Cloud that are energy-efficient and carbon-aware."
> Source: https://docs.cloud.google.com/architecture/framework/sustainability

Focus: minimize environmental footprint. Almost always aligns with cost optimization (efficient resources = less energy = less cost).

---

## 6.1 Use low-carbon regions

URL: `/sustainability/low-carbon-regions`

**Core idea**: Pick GCP regions with renewable energy and low carbon intensity.

**How to apply**:
- Check the Carbon Free Energy (CFE) score per region: https://cloud.google.com/sustainability/region-carbon
- For workloads with no data residency regulation: prioritize high-CFE regions (e.g. `europe-north1`, `us-central1`, `southamerica-east1`).
- For LATAM with residency requirements: `southamerica-east1` (São Paulo) has a high CFE compared to other options in the region.
- Org Policies to restrict allowed regions — align with sustainability and compliance.

---

## 6.2 Optimize AI and ML workloads

URL: `/sustainability/ai-ml-energy-efficiency`

**Core idea**: AI/ML consumes a lot — optimization is critical.

**How to apply**:
- Efficient models: distillation, quantization, pruning before reaching for "more GPUs".
- Batch inference where latency allows.
- TPU for workloads that scale — more energy-efficient than GPU in many cases.
- Reuse embeddings/precompute instead of recomputing.
- Model lifecycle: retire unused models.

---

## 6.3 Optimize resource usage

URL: `/sustainability/optimize-resource-usage`

**Core idea**: Right-sizing, autoscaling, removing idle.

**How to apply** (same approach as Cost Optimization 4.3):
- VPA / HPA, Cloud Run min-instances=0 in non-prod, Spot VMs for batch.
- Aggressive autoscaling in QA/Staging outside business hours.
- Decommission deprecated services.

---

## 6.4 Develop energy-efficient software

URL: `/sustainability/energy-efficient-software`

**Core idea**: Software optimized for performance inherently uses fewer resources.

**How to apply**:
- Efficient algorithms (O(n) > O(n²) — yes, it matters).
- Efficient languages/runtimes for hot paths (Go/Rust > Python for CPU-bound).
- Cache where possible — work-not-done is the most efficient kind.
- N+1 queries and over-fetching are energy waste as much as a performance problem.
- Optimized builds: tree-shaking, minification for microfrontends → fewer bytes shipped = less edge-to-user energy.

---

## 6.5 Optimize data and storage

URL: `/sustainability/optimize-storage`

**Core idea**: Lifecycle management, archival, storage optimization.

**How to apply**:
- GCS lifecycle policies: Standard → Nearline (30 days) → Coldline (90) → Archive (365). Auto-delete obsolete objects.
- BigQuery: partitioning, clustering, table expiration. Storage billing model (logical vs physical).
- Cloud SQL: tune disk size to actual usage; compress backups; rotate PITR.
- Log compression (BigQuery sink with clustering).
- Data deduplication: snapshots, dev copies of prod.

---

## 6.6 Continuously measure and improve

URL: `/sustainability/continuously-measure-improve`

**Core idea**: Track sustainability metrics to find opportunities.

**How to apply**:
- Carbon Footprint reports in the Cloud Console (free).
- Export to BigQuery → dashboard with CO2e per project / product / service.
- KPIs: gCO2e/request, kWh/transaction.
- Quarterly review with engineering.

---

## 6.7 Promote a culture of sustainability

URL: `/sustainability/culture`

**Core idea**: Organizational commitment to sustainable practices.

**How to apply**:
- Include sustainability as a design-review criterion.
- Recognize sustainability wins (not only cost wins).
- Tech talks on Green Software Engineering.

---

## 6.8 Align with industry guidelines

URL: `/sustainability/industry-guidelines`

**Core idea**: Comply with recognized standards and certifications.

**How to apply**:
- ISO 14064 (GHG quantification).
- SBTi (Science Based Targets) if the company adopts them.
- ESG reports backed by exported Carbon Footprint data.
- Green Software Foundation principles.

---

## Quick checklist Sustainability

- [ ] Regions selected considering CFE score
- [ ] Active GCS lifecycle policies
- [ ] Non-prod workloads shut down outside business hours
- [ ] Carbon Footprint reports reviewed quarterly
- [ ] BigQuery with partitioning + expiration
- [ ] Decommissioning of deprecated services as a standing practice
- [ ] Sustainability as a criterion in design reviews
- [ ] AI/ML: optimization before scaling GPU
