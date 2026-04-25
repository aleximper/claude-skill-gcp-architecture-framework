# Pilar 3 — Reliability

> "Design and operate resilient and highly available workloads in the cloud."
> Fuente: https://docs.cloud.google.com/architecture/framework/reliability

Foco: que el sistema cumpla su función ante fallas, escale con la demanda y se recupere rápido. **Reliability es responsabilidad de toda la org**, no solo SRE.

---

## 3.1 Define reliability based on user-experience goals

URL: `/reliability/define-reliability-based-on-user-experience-goals`

**Idea central**: Reliability se mide desde la perspectiva del usuario, no del recurso.

**Cómo aplicar**:
- SLI = "% de requests que el usuario percibe como exitosos" (status 2xx/3xx + latencia < umbral), no "% de tiempo que el pod está Ready".
- Definir golden signals por servicio: latency, traffic, errors, saturation.
- Críticos primero: login (Keycloak), pagos, integraciones cliente (Kong). Tier inferior puede tolerar SLOs menos estrictos.

---

## 3.2 Set realistic targets for reliability

URL: `/reliability/set-targets`

**Idea central**: Targets alcanzables, alineados con el negocio. La reliability es responsabilidad organizacional.

**Cómo aplicar**:
- Cada nueve adicional duplica costo. 99.9% (43 min/mes) ≠ 99.99% (4 min/mes).
- Error budget formal: si se quema, freeze de releases hasta restablecer.
- SLO < SLA externo (margen de seguridad).
- Documentar SLO en repo del servicio + dashboard público interno.

**Anti-patterns**:
- "99.99% en todo" → costo desproporcionado y nunca real.

---

## 3.3 Build highly available systems through resource redundancy

URL: `/reliability/build-highly-available-systems`

**Idea central**: Redundancia en infra para sobrevivir fallas de componentes individuales.

**Cómo aplicar**:
- Multi-zona obligatorio para tier 1: GKE regional clusters (no zonal), Cloud Run multi-region si el servicio lo justifica.
- Cloud SQL HA con failover replica + backups + PITR.
- GCS multi-region o dual-region para datos críticos; lifecycle policies para clases más frías.
- Load Balancer global con backends en múltiples regiones para servicios externos críticos.
- Para microfrontends en GCS: dual-region + Cloud CDN.

**Anti-patterns**:
- GKE zonal en prod (recurso barato pero zona = SPOF).
- Cloud SQL sin réplica HA "porque hay backup" — backup ≠ HA.

---

## 3.4 Take advantage of horizontal scalability

URL: `/reliability/horizontal-scalability`

**Idea central**: Distribuir carga en múltiples instancias mejora reliability y capacity.

**Cómo aplicar**:
- Stateless por defecto. Estado en Cloud SQL, Memorystore, Firestore — nunca en pod local.
- HPA en GKE basado en métricas custom (RPS, queue depth) cuando CPU no refleje demanda.
- Cloud Run autoscale sin esfuerzo, pero validar `max-instances` para evitar costos desbocados.
- Pub/Sub para desacoplar productores/consumidores y absorber picos.

---

## 3.5 Detect potential failures by using observability

URL: `/reliability/observability`

**Idea central**: Monitoreo continuo para detectar tendencias y prevenir fallas.

**Cómo aplicar**:
- 3 pilares: metrics (Cloud Monitoring), logs (Cloud Logging), traces (Cloud Trace) — todos correlacionados por trace ID.
- OpenTelemetry como estándar; auto-instrumentation para frameworks comunes.
- Dashboards por servicio: golden signals + dependencies.
- Alertas basadas en SLO burn-rate (multi-window, multi-burn-rate).
- Distributed tracing para diagnosticar latencia en cadenas Kong → Cloud Run → Cloud SQL.

---

## 3.6 Design for graceful degradation

URL: `/reliability/graceful-degradation`

**Idea central**: Mantener funcionalidad parcial en lugar de outage total.

**Cómo aplicar**:
- Circuit breakers (resilience4j, Polly, etc.) en clientes hacia upstreams.
- Timeouts agresivos + retries con jitter exponencial.
- Bulkheads: aislar pools de threads/conexiones por dependencia.
- Modo degradado: si recommendation engine falla, mostrar listado plano. Si search falla, mostrar resultados cacheados.
- Feature flags para apagar features no críticas bajo presión.

**Anti-patterns**:
- Retries sin jitter ni cap → tormenta de retries.
- Cascada de fallas porque ningún servicio tiene timeout.

---

## 3.7 Perform testing for recovery from failures

URL: `/reliability/perform-testing-for-recovery-from-failures`

**Idea central**: Validar que mecanismos automáticos de recovery y failover funcionan.

**Cómo aplicar**:
- Chaos engineering controlado en QA/Staging primero (kill pod, drop network, increase latency).
- DR drills agendados: failover regional documentado, ejecutado, cronometrado.
- Game days trimestrales para incidentes críticos.
- Validar RTO real, no asumido.

---

## 3.8 Perform testing for recovery from data loss

URL: `/reliability/perform-testing-for-recovery-from-data-loss`

**Idea central**: Probar backups y restauración periódicamente — no asumir que funcionan.

**Cómo aplicar**:
- Restaurar backups en proyecto aislado periódicamente (mensual para tier 1).
- Validar RPO real contra esperado.
- Cloud SQL: PITR + on-demand backups + export schedule a GCS.
- GCS: versioning + Object Lifecycle + retention policies para datos críticos.
- Documentar runbook de restauración con el patrón de tablas `_restore` ya validado.

**Anti-patterns**:
- "Tenemos backups" sin haber restaurado nunca → backup teórico.

---

## 3.9 Conduct thorough postmortems

URL: `/reliability/conduct-postmortems`

**Idea central**: Aprender de cada incidente y prevenir recurrencias.

**Cómo aplicar**:
- Blameless: foco en sistemas, procesos, herramientas — no personas.
- Template: timeline, impacto, causa raíz, contributing factors, action items con owner+fecha.
- Repositorio centralizado de postmortems searchable.
- Action items en backlog con prioridad real, no "se le hace seguimiento".

---

## Quick checklist Reliability

- [ ] SLOs/SLIs UX-driven definidos por servicio crítico
- [ ] Error budget activo con consecuencias (freeze releases)
- [ ] GKE regional (no zonal) en prod
- [ ] Cloud SQL HA + PITR + backups exportados
- [ ] GCS dual/multi-region para datos críticos
- [ ] Stateless + HPA con métricas custom
- [ ] Distributed tracing (OpenTelemetry) operativo
- [ ] Alertas basadas en SLO burn-rate
- [ ] Circuit breakers + timeouts + retries con jitter
- [ ] DR drills ejecutados (no solo documentados)
- [ ] Restauración de backups validada periódicamente
- [ ] Postmortems blameless con action items con owner
