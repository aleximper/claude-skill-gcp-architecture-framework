# Design Review Checklist — GCP Architecture Framework

Checklist accionable para revisión de diseños, RFCs, ADRs y PRs de arquitectura GCP. Cubre los 6 pilares + perspectivas. Marca **✅ pass / ⚠️ flag / ❌ block**.

> Uso: copia las secciones relevantes al PR/RFC. No todas aplican a todo cambio — usar criterio. Si una pregunta no aplica, justificar por qué.

---

## A. Contexto del workload

- [ ] **A.1** ¿Cuál es la **criticidad** del servicio? (Tier 1/2/3) → determina nivel de inversión en HA, DR, observabilidad.
- [ ] **A.2** ¿Cuáles son los **requisitos regulatorios**? (BASC, ISO, PCI, HIPAA, residencia de datos)
- [ ] **A.3** ¿Hay **datos sensibles**? (PII, financieros, de salud) — clasificación documentada.
- [ ] **A.4** **RTO/RPO** declarados y validados con stakeholders.
- [ ] **A.5** **Patrón de carga**: estable / pico predecible / picos impredecibles → influye en autoscaling y commitments.

---

## B. Operational Excellence

- [ ] **B.1** **SLOs definidos** y monitoreados desde el día de release (no postergar).
- [ ] **B.2** **Runbook** de operación / incidentes versionado en repo (no wiki).
- [ ] **B.3** **Dashboard** con golden signals + dependencias.
- [ ] **B.4** **Alertas** basadas en SLO burn-rate (multi-window), no solo thresholds estáticos.
- [ ] **B.5** **Logs estructurados** (JSON) con correlation/trace IDs.
- [ ] **B.6** **Recursos etiquetados** (`team`, `cost-center`, `product`, `environment`) en Terraform.
- [ ] **B.7** **Cambios automatizados** vía CI/CD con gates → no `gcloud` manual en prod.
- [ ] **B.8** **Service ownership** explícita (CODEOWNERS + on-call).

---

## C. Security, Privacy & Compliance

- [ ] **C.1** **Threat model** ejecutado (STRIDE básico al menos).
- [ ] **C.2** **Service account dedicada**, mínimo privilegio, **Workload Identity** en GKE.
- [ ] **C.3** **VPC privada**; sin IPs públicas en DBs ni recursos backend.
- [ ] **C.4** **Cloud Armor + WAF** en LBs externos (gap actual del workspace).
- [ ] **C.5** **IAP / zero trust** para acceso a apps internas (alternativa a VPN abierta).
- [ ] **C.6** **Binary Authorization** activa para imágenes que llegan a prod.
- [ ] **C.7** **SAST/DAST/SCA + tfsec/Checkov** como **gates** en CI (no solo informativos).
- [ ] **C.8** **Audit Logs** habilitados y exportados a sink long-term (BigQuery/GCS).
- [ ] **C.9** **CMEK** donde el control regulatorio lo exija.
- [ ] **C.10** **Org Policies** previenen IPs públicas, regiones no permitidas, key types débiles.
- [ ] **C.11** **MFA** obligatorio para roles privilegiados en Keycloak.
- [ ] **C.12** **Secretos**: SOPS+KMS o Secret Manager — nunca en plaintext.
- [ ] **C.13** **DLP / Sensitive Data Protection** en flujos con datos clasificados.
- [ ] **C.14** Si usa **AI/LLM**: Model Armor para prompt injection + logging redactado.

---

## D. Reliability

- [ ] **D.1** **Multi-zona** obligatorio en tier 1 (GKE regional, Cloud SQL HA).
- [ ] **D.2** **Multi-región** evaluado para tier 1 user-facing.
- [ ] **D.3** **Stateless**; estado en Cloud SQL / Memorystore / Firestore.
- [ ] **D.4** **HPA / autoscaling** con métricas relevantes (no solo CPU).
- [ ] **D.5** **Distributed tracing** end-to-end operativo.
- [ ] **D.6** **Circuit breakers + timeouts + retries con jitter** en clientes a upstreams.
- [ ] **D.7** **Modo degradado** definido; feature flags para apagar features no críticas.
- [ ] **D.8** **DR drill** ejecutado (no solo documentado) con tiempos reales medidos.
- [ ] **D.9** **Backup restore** validado en proyecto aislado.
- [ ] **D.10** **Postmortem template** disponible y se ejecuta tras incidentes.

---

## E. Cost Optimization

- [ ] **E.1** **Tags de costo** en todos los recursos (Terraform).
- [ ] **E.2** **Budget alerts** configurados al equipo dueño.
- [ ] **E.3** **Right-sizing**: requests basados en datos (VPA recommendations), no defaults.
- [ ] **E.4** **min-instances=0** en QA/Staging si Cloud Run.
- [ ] **E.5** **Lifecycle policies** en buckets GCS.
- [ ] **E.6** **CUDs** evaluados para baseline estable.
- [ ] **E.7** **Spot VMs** para batch / build / non-critical en GKE.
- [ ] **E.8** **Logs Cloud Logging** con sink + retención acotada.
- [ ] **E.9** **Recommender** revisado pre-release y mensualmente.
- [ ] **E.10** **Cleanup** post-release: recursos temporales borrados.

---

## F. Performance Optimization

- [ ] **F.1** **P50/P95/P99 latency targets** definidos por endpoint crítico.
- [ ] **F.2** **Compute type** alineado con workload (CPU/mem/IO bound).
- [ ] **F.3** **Concurrency Cloud Run** tuned con load testing.
- [ ] **F.4** **Cloud CDN** para assets estáticos (microfrontends).
- [ ] **F.5** **Caching layer** (Memorystore) donde el access pattern lo justifique.
- [ ] **F.6** **Async + queuing** (Pub/Sub, Cloud Tasks) para absorber picos.
- [ ] **F.7** **Cloud Profiler** activo en prod.
- [ ] **F.8** **Performance regression tests** en CI para servicios críticos.
- [ ] **F.9** **DB query insights** activos; queries top revisadas.
- [ ] **F.10** **N+1 queries** y **over-fetching** revisados (REST/GraphQL).

---

## G. Sustainability

- [ ] **G.1** **Región** seleccionada considerando CFE score + residencia.
- [ ] **G.2** **No-prod apagado** fuera de horario laboral.
- [ ] **G.3** **GCS lifecycle** activo (Standard → Nearline → Coldline → Archive).
- [ ] **G.4** **BigQuery partitioning + expiration**.
- [ ] **G.5** **Decommission** de servicios deprecados como práctica activa.
- [ ] **G.6** **Carbon Footprint** revisado trimestralmente.

---

## H. Trade-offs documentados

- [ ] **H.1** ¿Qué pilares se priorizaron y cuáles se sacrificaron? **Justificación explícita**.
- [ ] **H.2** ¿Qué decisiones son **irreversibles**? (esquemas DB, regiones, multi-tenancy) → mayor escrutinio.
- [ ] **H.3** ¿Qué **debt técnico/de seguridad** se acepta y con qué fecha de pago?

---

## I. Resultado del review

- **Verdict**: ✅ Aprobado / ⚠️ Aprobado con flags (issues abiertos) / ❌ Bloqueado
- **Issues abiertos** (con owner + fecha):
- **Risks aceptados** (firmados por accountable):
- **Action items pre-go-live**:
