# Pilar 5 — Performance Optimization

> "Design and tune your cloud resources for optimal performance."
> Fuente: https://docs.cloud.google.com/architecture/framework/performance-optimization

Foco: performance predecible y eficiente. **"Performance is a feature"** — afecta UX, conversión, costo y reliability.

---

## 5.1 Plan resource allocation

URL: `/performance-optimization/plan-resource-allocation`

**Idea central**: Definir requisitos granulares de performance por capa antes del diseño.

**Cómo aplicar**:
- Por servicio: definir P50/P95/P99 latency target, throughput target (RPS), payload size.
- Identificar workload characteristics: CPU-bound, memory-bound, I/O-bound, latency-sensitive.
- Compute right por workload:
  - CPU-bound: C-series (Compute-optimized) o Cloud Run con vCPU adecuado.
  - Memory-bound: M-series o Memorystore frente a DB.
  - Burst: E2 / Cloud Run.
- DB sizing: contención, locks, conexiones máximas, IOPS de disco.
- Considerar GKE node pools especializados (GPU, high-mem) en lugar de un pool general que no encaja a nadie.

**Anti-patterns**:
- "Empezar con default y ver qué pasa" en prod → degradación visible al usuario antes de detectarse.

---

## 5.2 Take advantage of elasticity

URL: `/performance-optimization/elasticity`

**Idea central**: Patrones elásticos y escalables. "Autoscaling provee performance predecible y reduce costos en demanda baja".

**Cómo aplicar**:
- Autoscaling proactivo, no reactivo: basado en métricas leading (queue depth, RPS) no lagging (CPU al 90%).
- Cloud Run: latency-based + concurrency tuning. Test cargas reales para encontrar concurrency óptimo.
- GKE HPA + Cluster Autoscaler + (opcional) Karpenter-style con Node Auto-Provisioning.
- Pre-warming antes de eventos predecibles (Black Friday, releases marketing).
- Async + queuing (Pub/Sub, Cloud Tasks) para absorber picos sin impactar latencia user-facing.
- CDN (Cloud CDN) para microfrontends y assets estáticos en GCS — ya 10 microfrontends, validar hit rate.

**Anti-patterns**:
- HPA con cooldown agresivo → flapping de pods.
- Sin pre-warm → cold start en Cloud Run con min-instances=0 visible al usuario.

---

## 5.3 Promote modular design

URL: `/performance-optimization/promote-modular-design`

**Idea central**: Arquitectura modular permite optimizar componentes independientemente.

**Cómo aplicar**:
- Microservicios delimitados por bounded context (DDD), no por capas técnicas.
- Caching layers por dominio: Memorystore (Redis) para hot data, Cloud CDN para edge.
- Read replicas + CQRS donde el read/write ratio lo justifique.
- Async boundaries entre dominios via Pub/Sub para desacoplar criticidad.
- Materialized views / pre-aggregation para queries pesadas.

---

## 5.4 Continuously monitor and improve performance

URL: `/performance-optimization/continuously-monitor-and-improve-performance`

**Idea central**: Logs, traces, metrics, alerts en ciclo continuo. "Optimization es continuo, no one-shot".

**Cómo aplicar**:
- Tracing distribuido (Cloud Trace + OpenTelemetry) operativo en flujos críticos. Sin esto, debugging de latencia es adivinar.
- Profiling continuo: Cloud Profiler en producción para CPU/memory hot spots.
- Real User Monitoring (RUM) para microfrontends — Core Web Vitals.
- Synthetic monitoring para flujos críticos (login, transacción).
- Dashboards de performance por servicio + alertas en SLO burn-rate.
- Performance regression tests en CI (k6, Locust) para servicios críticos.
- DB: pg_stat_statements / Query Insights para identificar queries top.

**Anti-patterns**:
- Optimizar sin medir: "creímos que esto era el cuello de botella" — siempre profile primero.
- Monitorear solo en prod → encontrar regresiones tarde.

---

## Quick checklist Performance Optimization

- [ ] P50/P95/P99 targets definidos por servicio crítico
- [ ] Compute type alineado con workload characteristics
- [ ] Autoscaling basado en métricas leading (no solo CPU)
- [ ] Concurrency Cloud Run tuned con datos reales
- [ ] CDN activo para assets estáticos / microfrontends
- [ ] Async + queuing para absorber picos
- [ ] Caching layer (Memorystore) donde aplique
- [ ] Distributed tracing operativo end-to-end
- [ ] Cloud Profiler en producción
- [ ] RUM para microfrontends (Core Web Vitals)
- [ ] Performance regression tests en CI
- [ ] DB: query insights / slow query log activo
