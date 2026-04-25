# Pilar 1 — Operational Excellence

> "Efficiently deploy, operate, monitor, and manage your cloud workloads."
> Fuente: https://docs.cloud.google.com/architecture/framework/operational-excellence

Foco: que la arquitectura sea **fácil de operar, monitorear y mantener** en el tiempo. Optimización operativa continua, no entregable.

---

## 1.1 Ensure operational readiness and performance using CloudOps

URL: `/operational-excellence/operational-readiness-and-performance-using-cloudops`

**Idea central**: Define SLOs claros y respáldalos con monitoreo, performance testing y capacity planning.

**Cómo aplicar**:
- Define SLOs por servicio antes de pasar a prod (latencia p95/p99, error rate, availability). Documéntalos en el repo del servicio.
- Cloud Monitoring + Cloud Logging como base de observabilidad. Si no hay SIEM, al menos centraliza logs en sinks BigQuery/GCS para forense.
- Capacity planning: revisar cuotas GCP por proyecto/región antes de eventos de carga. Solicitar incrementos con anticipación.
- Performance testing en QA/Staging (que están dimensionados menores que prod, considerar ese gap al extrapolar).
- Synthetic monitoring para flujos críticos (login Keycloak, llamadas a Kong, etc.).

**Anti-patterns**:
- "Monitoreo = alertas en CPU". CPU casi nunca refleja experiencia de usuario.
- SLOs copiados ("99.99%") sin validar contra el costo de cumplirlos.

---

## 1.2 Manage incidents and problems

URL: `/operational-excellence/manage-incidents-and-problems`

**Idea central**: Minimizar el impacto de incidentes y prevenir recurrencia con observabilidad, runbooks, retrospectivas y medidas preventivas.

**Cómo aplicar**:
- Runbooks versionados en repo (no en wiki que nadie actualiza). Uno por servicio crítico.
- Postmortems blameless obligatorios para incidentes con impacto a usuario; action items con owner y fecha.
- Alerting basado en SLO burn-rate, no en thresholds estáticos.
- Distinguir incident management (apagar fuego) de problem management (causa raíz). Tickets separados.
- On-call rotation con handoff documentado.

**Anti-patterns**:
- Postmortem que termina en "se le hizo seguimiento". Sin owner, no existe.
- Alertar en cada deploy "por si acaso" → fatiga de alertas → ignorarlas.

---

## 1.3 Manage and optimize cloud resources

URL: `/operational-excellence/manage-and-optimize-cloud-resources`

**Idea central**: Right-sizing, autoscaling y cost monitoring continuo.

**Cómo aplicar**:
- GKE: usar HPA + VPA en modo recomendación inicialmente, luego enforcement; node autoprovisioning para workloads variables.
- Cloud Run: configurar concurrency, min/max instances con base en datos reales, no por defecto.
- Recommender API (Active Assist) para idle resources, sobredimensionamiento, IAM excesivo.
- Etiquetar recursos con `team`, `environment`, `cost-center` desde Terraform, sin excepciones.
- Cloud Quotas + Budget alerts por proyecto.

**Anti-patterns**:
- Cloud Run con `min-instances: 1` "por si acaso" en 35 servicios → costo fijo invisible.
- Discos sobredimensionados que nunca se reducen.

---

## 1.4 Automate and manage change

URL: `/operational-excellence/automate-and-manage-change`

**Idea central**: Automatizar procesos, change management estructurado, reducir trabajo manual.

**Cómo aplicar**:
- Terraform como única fuente de verdad para infra. Cambios manuales en consola = drift, prohibirlos vía Org Policy si posible.
- GitHub Actions con gates: plan → review → apply. Approvals para `tf-infrastructure/` prod.
- CI/CD con etapas QA/Staging idénticas a prod (ya implementado, mantenerlo).
- Feature flags para desacoplar deploy de release.
- Workflow templates en `workflows-templates/` para reutilización.

**Anti-patterns**:
- "Cambios urgentes" en consola GCP que nunca regresan a Terraform → drift acumulado.
- Aprobar tu propio `terraform apply` en prod.

---

## 1.5 Continuously improve and innovate

URL: `/operational-excellence/continuously-improve-and-innovate`

**Idea central**: Cultura de mejora continua, experimentación, mantenerse al día con innovaciones GCP.

**Cómo aplicar**:
- Reservar capacity (ej. 10-20%) para mejora técnica / debt / experimentación.
- Revisar release notes de GCP por servicio crítico (Cloud Run, GKE, Cloud SQL) trimestralmente; evaluar deprecations.
- POCs aislados (proyecto separado, label `experiment`) antes de adoptar servicios nuevos.
- Compartir aprendizajes vía postmortems, internal tech talks.

---

## Quick checklist Operational Excellence

- [ ] SLOs definidos y monitoreados por servicio crítico
- [ ] Runbooks versionados en repo
- [ ] Postmortems blameless con action items asignados
- [ ] Alerting basado en SLO burn-rate
- [ ] Recursos etiquetados (team/env/cost-center) desde Terraform
- [ ] Cambios manuales en consola = excepción documentada, no norma
- [ ] Recommender revisado mensualmente
- [ ] Capacity para mejora técnica reservada en planning
