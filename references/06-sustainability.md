# Pilar 6 — Sustainability

> "Design, build, and manage workloads in Google Cloud that are energy-efficient and carbon-aware."
> Fuente: https://docs.cloud.google.com/architecture/framework/sustainability

Foco: minimizar huella ambiental. Casi siempre se alinea con cost optimization (recursos eficientes = menos energía = menos costo).

---

## 6.1 Use low-carbon regions

URL: `/sustainability/low-carbon-regions`

**Idea central**: Seleccionar regiones GCP con energía renovable y baja intensidad de carbono.

**Cómo aplicar**:
- Consultar Carbon Free Energy (CFE) score por región: https://cloud.google.com/sustainability/region-carbon
- Para workloads sin restricción regulatoria de data residency: priorizar regiones con CFE alto (ej. `europe-north1`, `us-central1`, `southamerica-east1`).
- Para Latam con requisitos de residencia: `southamerica-east1` (São Paulo) tiene CFE alto comparado con otras opciones de la región.
- Org Policies para restringir regiones permitidas — alinear con sostenibilidad y compliance.

---

## 6.2 Optimize AI and ML workloads

URL: `/sustainability/ai-ml-energy-efficiency`

**Idea central**: AI/ML consume mucho — optimizar es clave.

**Cómo aplicar**:
- Modelos eficientes: distillation, quantization, pruning antes de "más GPUs".
- Batch inference donde latencia lo permita.
- TPU para workloads que escalen — más eficiente energéticamente que GPU para muchos casos.
- Reutilizar embeddings/precompute en lugar de recalcular.
- Model lifecycle: retire modelos no usados.

---

## 6.3 Optimize resource usage

URL: `/sustainability/optimize-resource-usage`

**Idea central**: Right-sizing, autoscaling, eliminar idle.

**Cómo aplicar** (mismo enfoque que Cost Optimization 4.3):
- VPA / HPA, Cloud Run min-instances=0 en no-prod, Spot VMs para batch.
- Autoscaling agresivo en QA/Staging fuera de horario laboral.
- Decommission servicios deprecados.

---

## 6.4 Develop energy-efficient software

URL: `/sustainability/energy-efficient-software`

**Idea central**: Software optimizado para performance usa menos recursos inherentemente.

**Cómo aplicar**:
- Algoritmos eficientes (O(n) > O(n²) — sí, importa).
- Lenguajes/runtimes eficientes para hot paths (Go/Rust > Python para CPU-bound).
- Cache donde sea posible — cómputo no-realizado es el más eficiente.
- N+1 queries y over-fetching son derroche energético tanto como performance.
- Build optimizado: tree-shaking, minification para microfrontends → menos bytes transmitidos = menos energía edge-to-user.

---

## 6.5 Optimize data and storage

URL: `/sustainability/optimize-storage`

**Idea central**: Lifecycle management, archival, optimización de storage.

**Cómo aplicar**:
- GCS lifecycle policies: Standard → Nearline (30 días) → Coldline (90) → Archive (365). Auto-delete obsoletos.
- BigQuery: partitioning, clustering, tabla con expiration. Storage billing model (logical vs physical).
- Cloud SQL: ajustar tamaño de disco al uso real; comprimir backups; rotar PITR.
- Compresión de logs (sink BigQuery con clustering).
- Deduplicación de datos: snapshots, copias dev de prod.

---

## 6.6 Continuously measure and improve

URL: `/sustainability/continuously-measure-improve`

**Idea central**: Tracking de métricas de sostenibilidad para identificar oportunidades.

**Cómo aplicar**:
- Carbon Footprint reports en Cloud Console (gratis).
- Export a BigQuery → dashboard con CO2e por proyecto / producto / servicio.
- KPIs: gCO2e/request, kWh/transacción.
- Revisión trimestral con engineering.

---

## 6.7 Promote a culture of sustainability

URL: `/sustainability/culture`

**Idea central**: Compromiso organizacional con prácticas sostenibles.

**Cómo aplicar**:
- Incluir sustainability como criterio de design review.
- Reconocer wins de sostenibilidad (no solo costo).
- Tech talks sobre Green Software Engineering.

---

## 6.8 Align with industry guidelines

URL: `/sustainability/industry-guidelines`

**Idea central**: Cumplir estándares y certificaciones reconocidas.

**Cómo aplicar**:
- ISO 14064 (cuantificación de GHG).
- SBTi (Science Based Targets) si la empresa los adopta.
- Reportes ESG con datos de Carbon Footprint exportados.
- Green Software Foundation principles.

---

## Quick checklist Sustainability

- [ ] Regiones seleccionadas considerando CFE score
- [ ] Lifecycle policies activas en GCS
- [ ] Workloads no-prod apagados fuera de horario
- [ ] Carbon Footprint reports revisados trimestralmente
- [ ] BigQuery con partitioning + expiration
- [ ] Decommission de servicios deprecados como práctica
- [ ] Sustainability como criterio en design reviews
- [ ] AI/ML: optimización antes de escalar GPU
