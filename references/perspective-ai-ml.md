# Cross-Pillar Perspective — AI / ML

> "Principles and recommendations to design, build, and manage AI and ML workloads in Google Cloud."
> Source: https://docs.cloud.google.com/architecture/framework/perspectives/ai-ml

Applies the 6 pillars to the AI/ML context. AI/ML workloads have a different profile than traditional apps: high consumption, sensitive data, models as critical artifacts, feedback loops.

---

## AI/ML — Operational Excellence

URL: `/perspectives/ai-ml/operational-excellence`

- **Mature MLOps**: reproducible pipelines (Vertex AI Pipelines, Kubeflow). Model + data + code versioned together.
- **Model registry** (Vertex AI Model Registry): versioning, lineage, approvals.
- **Model monitoring**: data drift (schema, distribution), model drift (performance degradation), feature attribution.
- **Continuous training (CT)**: automated re-training when drift is detected.
- **Incident management for ML**: rolling back a model is ≠ rolling back code (Champion/Challenger, A/B).

## AI/ML — Security

URL: `/perspectives/ai-ml/security`

- **Data**: DLP / Sensitive Data Protection in training pipelines. Anonymize before leaving the trust zone.
- **Model**: protect against model theft (rate limiting, watermarking), prompt injection (Model Armor for LLMs).
- **Pipelines**: VPC-SC around sensitive datasets. CMEK on training-data buckets.
- **Responsible AI**: aligned with Google SAIF (Secure AI Framework). Bias evaluation, fairness metrics.
- **Auditing**: log prompts/responses for LLMs (PII redacted).

## AI/ML — Reliability

URL: `/perspectives/ai-ml/reliability`

- **HA serving**: Vertex AI Endpoints multi-region for critical inference.
- **Fallbacks**: if the model doesn't respond in time, fall back to a simple heuristic or cache.
- **Inference load testing** before prod — AI traffic patterns are different.
- **Model backups** in Model Registry; fast rollback to a previous version.
- **Training capacity**: TPU/GPU quotas validated before the cycle.

## AI/ML — Cost Optimization

URL: `/perspectives/ai-ml/cost-optimization`

- **Training**: use Spot/Preemptible for failure-tolerant training.
- **Inference**: model distillation / quantization to reduce compute.
- **Batch vs online**: batch inference whenever latency allows (much cheaper).
- **Right-size endpoints**: Vertex AI with autoscaling configured.
- **Reservations** (CUDs) for steady workloads; on-demand for spikes.
- **Cache embeddings** and repeated predictions.

## AI/ML — Performance Optimization

URL: `/perspectives/ai-ml/performance-optimization`

- **Right hardware**: TPU for transformer-style training; GPU for mixed; CPU for light batch.
- **Quantization (INT8/FP16)** for inference when precision allows.
- **Optimized model serving**: TF Serving, Triton, vLLM as appropriate.
- **Dynamic batching** to improve throughput without destroying latency.
- **Feature store** (Vertex AI Feature Store) to avoid recomputation and train/serve skew.

---

## When to use this perspective

- Services calling LLMs (Gemini, Claude, in-house models)
- Training/serving pipelines on Vertex AI / Kubeflow
- Recommendation engines, ranking, scoring models
- Routing optimization / ETA prediction (relevant for logistics)
- Document AI, OCR, Speech-to-Text in business flows

## Quick checklist AI/ML

- [ ] MLOps with Vertex AI Pipelines or equivalent
- [ ] Model Registry with versioning + lineage
- [ ] Drift monitoring (data + model)
- [ ] DLP in pipelines with sensitive data
- [ ] Model Armor on external LLMs
- [ ] HA endpoints (multi-region) for critical inference
- [ ] Fallback to a heuristic when the model fails
- [ ] Spot VMs for tolerant training
- [ ] Quantization / distillation evaluated
- [ ] Batch inference where latency allows
- [ ] Feature Store for reuse and train/serve consistency
