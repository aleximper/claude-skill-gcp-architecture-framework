---
name: gcp-architecture-framework
description: Google Cloud Well-Architected Framework — los 6 pilares oficiales (Operational Excellence, Security/Privacy/Compliance, Reliability, Cost Optimization, Performance Optimization, Sustainability) más las perspectivas cross-pillar AI/ML y Financial Services. Usar cuando se diseñe, revise o audite arquitectura GCP, se escriba o revise Terraform para GCP, se planeen nuevos servicios en GKE/Cloud Run, se definan SLOs o estrategias de failover, se evalúen costos/FinOps, se hagan auditorías de seguridad (zero trust, IAM, Cloud Armor, WAF), se optimice performance, o se ejecuten design reviews de arquitectura cloud. Mapea cada principio oficial a servicios GCP concretos y a decisiones accionables.
license: MIT
metadata:
  source: https://docs.cloud.google.com/architecture/framework
  last_synced: "2026-04-25"
  version: "1.0.0"
---

# GCP Architecture Framework

Google Cloud Well-Architected Framework destilado para uso práctico en español: principios oficiales, recomendaciones, y mapeo a servicios GCP concretos.

## Cuándo activar este skill

Carga las referencias cuando:

- Se diseñe o revise arquitectura en GCP (nuevo microservicio, microfrontend, integración con cliente vía API Gateway)
- Se escriba o audite Terraform en `tf-infrastructure/`, `tf-modules/`, o módulos similares
- Se definan SLOs/SLIs/SLAs, retries, healthchecks, o estrategias de failover/DR
- Se evalúen costos GCP / FinOps / right-sizing / commitments
- Se audite seguridad (zero trust, IAM, Cloud Armor, IAP, WAF, BASC, ISO/PCI/HIPAA)
- Se optimice performance (autoscaling, latencia, throughput, caching)
- Se planeen workloads de AI/ML en Vertex AI / GKE
- Apliquen requisitos regulatorios financieros o de logística regulada
- Se haga un design review de arquitectura, HLD, RFC

## Los 6 pilares

| # | Pilar oficial (EN) | Foco | Referencia |
|---|---|---|---|
| 1 | Operational Excellence | CloudOps, incidentes, recursos, automatización, mejora continua | [`references/01-operational-excellence.md`](references/01-operational-excellence.md) |
| 2 | Security, Privacy & Compliance | Security-by-design, zero trust, shift-left, preemptive defense, AI seguro, regulatorio | [`references/02-security.md`](references/02-security.md) |
| 3 | Reliability | SLOs UX-driven, redundancia, escalabilidad horizontal, observabilidad, degradación, recovery | [`references/03-reliability.md`](references/03-reliability.md) |
| 4 | Cost Optimization | Alinear gasto con valor, cultura cost-aware, optimización continua | [`references/04-cost-optimization.md`](references/04-cost-optimization.md) |
| 5 | Performance Optimization | Planificación, elasticidad, modularidad, monitoreo continuo | [`references/05-performance-optimization.md`](references/05-performance-optimization.md) |
| 6 | Sustainability | Regiones bajo-carbono, eficiencia energética, lifecycle de datos, cultura | [`references/06-sustainability.md`](references/06-sustainability.md) |

## Perspectivas cross-pillar

- **AI / ML** → [`references/perspective-ai-ml.md`](references/perspective-ai-ml.md)
- **Financial Services Industry (FSI)** → [`references/perspective-fsi.md`](references/perspective-fsi.md)

## Recursos transversales

- **Design review checklist** (30+ preguntas para PR/RFC) → [`references/design-review-checklist.md`](references/design-review-checklist.md)
- **Mapa "principio → servicio GCP"** → [`references/gcp-services-map.md`](references/gcp-services-map.md)

## Cómo usar este skill

1. **Pregunta puntual de un pilar** → lee solo esa referencia (`references/0X-*.md`)
2. **Design review / PR review** → carga `design-review-checklist.md`
3. **"Necesito redundancia regional / WAF / SLO, ¿qué uso?"** → `gcp-services-map.md`
4. **Workload AI/ML o regulado** → la perspectiva relevante además del pilar base
5. **Fuente canónica oficial**: https://docs.cloud.google.com/architecture/framework

## Principios cross-pillar (siempre aplicables)

- **Trade-offs explícitos**: Los pilares compiten (reliability vs cost, performance vs sustainability). Documenta por qué priorizaste uno.
- **Workload-driven**: No apliques recomendaciones genéricas. Define primero criticidad, RTO/RPO, perfil de carga, requisitos regulatorios.
- **Continuous, no one-shot**: Optimization, observability y security son procesos continuos, no entregables.
- **Shared responsibility**: Google Cloud gestiona la seguridad *del* cloud; tú gestionas la seguridad *en* el cloud (datos, IAM, configuración, código).
- **Reversibilidad como divisa**: Decisiones reversibles → moverse rápido. Irreversibles (esquemas, regiones, multi-tenancy) → evaluar contra los 6 pilares.

## Convención

- Cada referencia cita el **título oficial en inglés** (para grep contra docs) y la URL relativa bajo `https://docs.cloud.google.com/architecture/framework`
- "Cómo aplicar" se mapea contra el stack típico (GKE, Cloud Run, GCS, Cloud Armor, IAP, IAM, Cloud Logging, Terraform, etc.) cuando aplica
