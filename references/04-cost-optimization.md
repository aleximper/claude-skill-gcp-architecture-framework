# Pilar 4 — Cost Optimization

> "Maximize the business value of your investment in Google Cloud."
> Fuente: https://docs.cloud.google.com/architecture/framework/cost-optimization

Foco: alinear gasto con valor de negocio. **No es "reducir costo a toda costa"**, es maximizar value-per-dollar.

---

## 4.1 Align cloud spending with business value

URL: `/cost-optimization/align-cloud-spending-business-value`

**Idea central**: Asegurar que cada dólar gastado en cloud entrega valor medible al negocio.

**Cómo aplicar**:
- Tags de costo obligatorios en Terraform: `team`, `cost-center`, `product`, `environment`. Sin esto, no hay accountability.
- Showback (informativo) → chargeback (asignado) por equipo. Empezar por showback mensual.
- Mapear servicios GCP a productos/líneas de negocio. Reportes de costo por producto.
- Decisiones tier por criticidad: tier 1 (paga premium HA), tier 3 (preemptible OK).

**Anti-patterns**:
- Recursos sin owner → nadie los apaga, nadie los reduce.
- "Cost optimization" como proyecto trimestral en vez de práctica continua.

---

## 4.2 Foster a culture of cost awareness

URL: `/cost-optimization/foster-culture-cost-awareness`

**Idea central**: Cada persona considera el impacto de costo en sus decisiones; tienen acceso a la información de costo.

**Cómo aplicar**:
- Dashboards de costo accesibles a engineering (no solo finanzas).
- Budget alerts a Slack/Email del equipo dueño antes de pasar el umbral.
- Cost review en sprint planning para servicios con tendencia ascendente.
- "Cost engineering champion" rotativo por equipo.
- Compartir wins (ej. "redujimos $X migrando a Cloud Run min-instances=0 en QA").

---

## 4.3 Optimize resource usage

URL: `/cost-optimization/optimize-resource-usage`

**Idea central**: Provisionar solo lo necesario; pagar solo lo consumido.

**Cómo aplicar**:
- **Right-sizing**:
  - GKE: VPA recommendations → ajustar requests. Workload Identity en lugar de nodos privilegiados.
  - Cloud Run: validar CPU allocation ("only during requests" donde aplique), concurrency real, min-instances=0 en QA/Staging.
  - Cloud SQL: revisar tier; usar read replicas para offload en lugar de upgrade.
  - GCS: lifecycle policies a Nearline/Coldline/Archive.
- **Commitments y discounts**:
  - CUDs (Committed Use Discounts) 1-año para baseline estable (DBs, GKE node pools fijos).
  - Spot VMs para batch / build / non-critical en GKE.
- **Cleanup**:
  - Discos sin attachment, IPs estáticas no asignadas, snapshots viejos, imágenes no usadas en Artifact Registry.
  - Recommender API: idle resources, sobredimensionamiento.
- **Network**:
  - Premium tier solo donde se justifique latencia global.
  - Egress entre regiones / zonas: medir y minimizar.
  - Private Google Access / VPC Peering en lugar de NAT cuando aplique.

**Anti-patterns**:
- 35 servicios Cloud Run con `min-instances: 1` "para evitar cold start" → costo fijo invisible.
- Logs Cloud Logging con retención default sin sink → factura crece sin control.

---

## 4.4 Optimize continuously

URL: `/cost-optimization/optimize-continuously`

**Idea central**: Monitoreo continuo de uso y costo, ajustes proactivos antes de que escalen.

**Cómo aplicar**:
- FinOps cycle mensual: inform → optimize → operate.
- Anomaly detection en Billing (detectar picos > X%).
- BigQuery export de billing → dashboards Looker Studio con tendencias por servicio/tag.
- Revisar Recommender weekly en proyectos con gasto > umbral.
- Decommission proactivo: servicios deprecados borrar, no dejar "por si acaso".

---

## Quick checklist Cost Optimization

- [ ] Tags obligatorios en Terraform (team, cost-center, product, env)
- [ ] Showback / chargeback por equipo
- [ ] Budget alerts configurados a Slack
- [ ] Recommender revisado mensualmente
- [ ] Lifecycle policies en buckets GCS
- [ ] CUDs evaluados para baseline estable
- [ ] Cloud Run min-instances=0 en QA/Staging
- [ ] Logs con sink a long-term storage; retención Cloud Logging acotada
- [ ] BigQuery export billing + dashboard activo
- [ ] Spot VMs / Preemptibles para batch/builds
- [ ] Cleanup periódico (discos huérfanos, IPs, snapshots, imágenes)
