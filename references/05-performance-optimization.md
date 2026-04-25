# Pillar 5 — Performance Optimization

> "Design and tune your cloud resources for optimal performance."
> Source: https://docs.cloud.google.com/architecture/framework/performance-optimization

Focus: predictable, efficient performance. **"Performance is a feature"** — it shapes UX, conversion, cost, and reliability.

---

## 5.1 Plan resource allocation

URL: `/performance-optimization/plan-resource-allocation`

**Core idea**: Define granular per-layer performance requirements before designing.

**How to apply**:
- Per service: define P50/P95/P99 latency targets, throughput target (RPS), payload size.
- Identify workload characteristics: CPU-bound, memory-bound, I/O-bound, latency-sensitive.
- Right compute per workload:
  - CPU-bound: C-series (Compute-optimized) or Cloud Run with appropriate vCPU.
  - Memory-bound: M-series, or Memorystore in front of the DB.
  - Burst: E2 / Cloud Run.
- DB sizing: contention, locks, max connections, disk IOPS.
- Consider specialized GKE node pools (GPU, high-mem) instead of one general pool that fits no one.

**Anti-patterns**:
- "Start with defaults and see what happens" in prod → user-visible degradation before you detect it.

---

## 5.2 Take advantage of elasticity

URL: `/performance-optimization/elasticity`

**Core idea**: Elastic, scalable patterns. "Autoscaling delivers predictable performance and cuts cost in low demand."

**How to apply**:
- Proactive, not reactive autoscaling: based on leading metrics (queue depth, RPS), not lagging (CPU at 90%).
- Cloud Run: latency-based + concurrency tuning. Load test with real traffic to find the optimal concurrency.
- GKE HPA + Cluster Autoscaler + (optional) Karpenter-style with Node Auto-Provisioning.
- Pre-warming ahead of predictable events (Black Friday, marketing releases).
- Async + queuing (Pub/Sub, Cloud Tasks) to absorb spikes without affecting user-facing latency.
- CDN (Cloud CDN) for microfrontends and static assets in GCS — already 10 microfrontends, validate hit rate.

**Anti-patterns**:
- HPA with aggressive cooldown → pod flapping.
- No pre-warm → user-visible cold start in Cloud Run with min-instances=0.

---

## 5.3 Promote modular design

URL: `/performance-optimization/promote-modular-design`

**Core idea**: A modular architecture lets you optimize components independently.

**How to apply**:
- Microservices bounded by bounded context (DDD), not by technical layers.
- Caching layers per domain: Memorystore (Redis) for hot data, Cloud CDN for the edge.
- Read replicas + CQRS where the read/write ratio justifies it.
- Async boundaries between domains via Pub/Sub to decouple criticality.
- Materialized views / pre-aggregation for heavy queries.

---

## 5.4 Continuously monitor and improve performance

URL: `/performance-optimization/continuously-monitor-and-improve-performance`

**Core idea**: Logs, traces, metrics, alerts in a continuous loop. "Optimization is continuous, not one-shot."

**How to apply**:
- Distributed tracing (Cloud Trace + OpenTelemetry) operational on critical flows. Without it, latency debugging is guesswork.
- Continuous profiling: Cloud Profiler in production for CPU/memory hot spots.
- Real User Monitoring (RUM) for microfrontends — Core Web Vitals.
- Synthetic monitoring for critical flows (login, transaction).
- Per-service performance dashboards + SLO burn-rate alerts.
- Performance regression tests in CI (k6, Locust) for critical services.
- DB: pg_stat_statements / Query Insights to identify top queries.

**Anti-patterns**:
- Optimize without measuring: "we thought this was the bottleneck" — always profile first.
- Monitor only in prod → regressions caught late.

---

## Quick checklist Performance Optimization

- [ ] P50/P95/P99 targets defined per critical service
- [ ] Compute type aligned with workload characteristics
- [ ] Autoscaling driven by leading metrics (not just CPU)
- [ ] Cloud Run concurrency tuned with real data
- [ ] CDN active for static assets / microfrontends
- [ ] Async + queuing to absorb spikes
- [ ] Caching layer (Memorystore) where applicable
- [ ] Distributed tracing operational end-to-end
- [ ] Cloud Profiler in production
- [ ] RUM for microfrontends (Core Web Vitals)
- [ ] Performance regression tests in CI
- [ ] DB: query insights / slow query log active
