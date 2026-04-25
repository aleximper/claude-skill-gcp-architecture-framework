---
name: gcp-architecture-framework
description: Google Cloud Well-Architected Framework — the 6 official pillars (Operational Excellence, Security/Privacy/Compliance, Reliability, Cost Optimization, Performance Optimization, Sustainability) plus the cross-pillar AI/ML and Financial Services perspectives. Use when designing, reviewing, or auditing GCP architecture; writing or reviewing Terraform for GCP; planning new services on GKE/Cloud Run; defining SLOs or failover strategies; evaluating cost/FinOps; running security audits (zero trust, IAM, Cloud Armor, WAF); optimizing performance; or running cloud architecture design reviews. Maps every official principle to concrete GCP services and actionable decisions.
license: MIT
metadata:
  source: https://docs.cloud.google.com/architecture/framework
  last_synced: "2026-04-25"
  version: "1.0.0"
---

# GCP Architecture Framework

The Google Cloud Well-Architected Framework distilled for practical use: official principles, recommendations, and mapping to concrete GCP services.

## When to activate this skill

Load the references when:

- Designing or reviewing GCP architecture (a new microservice, microfrontend, customer-facing API Gateway integration)
- Writing or auditing Terraform in `tf-infrastructure/`, `tf-modules/`, or similar modules
- Defining SLOs/SLIs/SLAs, retries, healthchecks, or failover/DR strategies
- Evaluating GCP cost / FinOps / right-sizing / commitments
- Auditing security (zero trust, IAM, Cloud Armor, IAP, WAF, BASC, ISO/PCI/HIPAA)
- Optimizing performance (autoscaling, latency, throughput, caching)
- Planning AI/ML workloads on Vertex AI / GKE
- Regulated workloads (financial, regulated logistics)
- Running a design review, HLD, or RFC

## The 6 pillars

| # | Official pillar (EN) | Focus | Reference |
|---|---|---|---|
| 1 | Operational Excellence | CloudOps, incidents, resources, automation, continuous improvement | [`references/01-operational-excellence.md`](references/01-operational-excellence.md) |
| 2 | Security, Privacy & Compliance | Security-by-design, zero trust, shift-left, preemptive defense, secure AI, regulatory | [`references/02-security.md`](references/02-security.md) |
| 3 | Reliability | UX-driven SLOs, redundancy, horizontal scaling, observability, graceful degradation, recovery | [`references/03-reliability.md`](references/03-reliability.md) |
| 4 | Cost Optimization | Align spend with value, cost-aware culture, continuous optimization | [`references/04-cost-optimization.md`](references/04-cost-optimization.md) |
| 5 | Performance Optimization | Planning, elasticity, modularity, continuous monitoring | [`references/05-performance-optimization.md`](references/05-performance-optimization.md) |
| 6 | Sustainability | Low-carbon regions, energy efficiency, data lifecycle, culture | [`references/06-sustainability.md`](references/06-sustainability.md) |

## Cross-pillar perspectives

- **AI / ML** → [`references/perspective-ai-ml.md`](references/perspective-ai-ml.md)
- **Financial Services Industry (FSI)** → [`references/perspective-fsi.md`](references/perspective-fsi.md)

## Cross-cutting resources

- **Design review checklist** (30+ questions for PR/RFC) → [`references/design-review-checklist.md`](references/design-review-checklist.md)
- **"Principle → GCP service" map** → [`references/gcp-services-map.md`](references/gcp-services-map.md)

## How to use this skill

1. **Specific question on a single pillar** → read only that reference (`references/0X-*.md`)
2. **Design review / PR review** → load `design-review-checklist.md`
3. **"I need regional redundancy / WAF / SLO — what do I use?"** → `gcp-services-map.md`
4. **AI/ML or regulated workload** → the relevant perspective on top of the base pillar
5. **Canonical official source**: https://docs.cloud.google.com/architecture/framework

## Cross-pillar principles (always applicable)

- **Explicit trade-offs**: Pillars compete (reliability vs cost, performance vs sustainability). Document why you prioritized one.
- **Workload-driven**: Don't apply generic recommendations. First define criticality, RTO/RPO, load profile, regulatory requirements.
- **Continuous, not one-shot**: Optimization, observability, and security are ongoing processes, not deliverables.
- **Shared responsibility**: Google Cloud handles security *of* the cloud; you handle security *in* the cloud (data, IAM, configuration, code).
- **Reversibility as currency**: Reversible decisions → move fast. Irreversible ones (schemas, regions, multi-tenancy) → evaluate against the 6 pillars.

## Convention

- Each reference cites the **official English title** (for greppability against the docs) and the relative URL under `https://docs.cloud.google.com/architecture/framework`
- "How to apply" maps to the typical stack (GKE, Cloud Run, GCS, Cloud Armor, IAP, IAM, Cloud Logging, Terraform, etc.) where applicable
