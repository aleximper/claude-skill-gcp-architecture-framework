# Perspectiva Cross-Pillar — AI / ML

> "Principles and recommendations to design, build, and manage AI and ML workloads in Google Cloud."
> Fuente: https://docs.cloud.google.com/architecture/framework/perspectives/ai-ml

Aplica los 6 pilares al contexto AI/ML. Workloads AI/ML tienen perfil distinto a apps tradicionales: alto consumo, datos sensibles, modelos como artefactos críticos, ciclos de feedback.

---

## AI/ML — Operational Excellence

URL: `/perspectives/ai-ml/operational-excellence`

- **MLOps maduro**: pipelines reproducibles (Vertex AI Pipelines, Kubeflow). Modelo + datos + código versionados juntos.
- **Model registry** (Vertex AI Model Registry): versionado, lineage, aprobación.
- **Monitoring de modelos**: drift de datos (schema, distribution), drift de modelo (performance degradation), feature attribution.
- **Continuous training (CT)**: re-train automatizado al detectar drift.
- **Incident management para ML**: rollback de modelo es ≠ rollback de código (Champion/Challenger, A/B).

## AI/ML — Security

URL: `/perspectives/ai-ml/security`

- **Datos**: DLP / Sensitive Data Protection en pipelines de training. Anonimización antes de salir de zona de confianza.
- **Modelo**: protección contra model theft (rate limiting, watermarking), prompt injection (Model Armor para LLMs).
- **Pipelines**: VPC-SC alrededor de datasets sensibles. CMEK en buckets de training data.
- **Responsible AI**: alineado con Google SAIF (Secure AI Framework). Bias evaluation, fairness metrics.
- **Auditoría**: logging de prompts/responses para LLMs (con PII redactada).

## AI/ML — Reliability

URL: `/perspectives/ai-ml/reliability`

- **Serving HA**: Vertex AI Endpoints multi-region para inference crítica.
- **Fallbacks**: si el modelo no responde a tiempo, cae a heurística simple o cache.
- **Load testing inference** antes de prod — patrones de tráfico AI son distintos.
- **Backups de modelos** en Model Registry; rollback rápido a versión previa.
- **Capacity para training**: TPU/GPU quotas validadas antes del ciclo.

## AI/ML — Cost Optimization

URL: `/perspectives/ai-ml/cost-optimization`

- **Training**: usar Spot/Preemptible para training tolerante a fallas.
- **Inference**: model distillation / quantization para reducir compute.
- **Batch vs online**: batch inference cuando latencia lo permita (mucho más barato).
- **Right-size endpoints**: Vertex AI con autoscaling configurado.
- **Reservations** (CUDs) para workloads constantes; on-demand para spikes.
- **Cache embeddings** y predicciones repetidas.

## AI/ML — Performance Optimization

URL: `/perspectives/ai-ml/performance-optimization`

- **Hardware adecuado**: TPU para training transformer-style; GPU para mixed; CPU para batch ligero.
- **Quantization (INT8/FP16)** para inference cuando precisión lo permita.
- **Model serving optimizado**: TF Serving, Triton, vLLM según el caso.
- **Batching dinámico** para mejorar throughput sin destruir latencia.
- **Feature store** (Vertex AI Feature Store) para evitar recomputo y skew train/serve.

---

## Cuándo usar esta perspectiva

- Servicios que llamen LLMs (Gemini, Claude, modelos propios)
- Pipelines de training/serving en Vertex AI / Kubeflow
- Recommendation engines, ranking, scoring models
- Routing optimization / ETA prediction (relevante para logística)
- Document AI, OCR, Speech-to-Text en flujos de negocio

## Quick checklist AI/ML

- [ ] MLOps con Vertex AI Pipelines o equivalente
- [ ] Model Registry con versioning + lineage
- [ ] Monitoring de drift (datos + modelo)
- [ ] DLP en pipelines con datos sensibles
- [ ] Model Armor en LLMs externos
- [ ] Endpoints HA (multi-region) para inference crítica
- [ ] Fallback a heurística si modelo falla
- [ ] Spot VMs para training tolerante
- [ ] Quantization / distillation evaluadas
- [ ] Batch inference donde latencia lo permita
- [ ] Feature Store para reuso y consistencia train/serve
