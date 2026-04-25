# Claude Skill — GCP Architecture Framework

A skill for [Claude Code](https://docs.anthropic.com/claude/docs/claude-code) (also compatible with Claude.ai through the skills model) that distills the **[Google Cloud Well-Architected Framework](https://docs.cloud.google.com/architecture/framework)** into an actionable reference.

It covers the **6 official pillars** plus the two cross-pillar perspectives (AI/ML and Financial Services), with each principle paired with **how to apply it on concrete GCP services** (GKE, Cloud Run, Cloud Armor, IAP, Terraform, etc.).

Content is in English, aligned with the canonical documentation.

## What's included

| Resource | Purpose |
|---|---|
| `SKILL.md` | Entry point: activation triggers + index |
| `references/01-operational-excellence.md` | Pillar 1: CloudOps, incidents, automation (5 principles) |
| `references/02-security.md` | Pillar 2: security-by-design, zero trust, shift-left, secure AI (7 principles) |
| `references/03-reliability.md` | Pillar 3: UX-driven SLOs, redundancy, observability, recovery (9 principles) |
| `references/04-cost-optimization.md` | Pillar 4: align with value, cost-awareness (4 principles) |
| `references/05-performance-optimization.md` | Pillar 5: planning, elasticity, modularity (4 principles) |
| `references/06-sustainability.md` | Pillar 6: low-carbon regions, efficiency (8 principles) |
| `references/perspective-ai-ml.md` | Cross-pillar: AI/ML workloads |
| `references/perspective-fsi.md` | Cross-pillar: financial services industry |
| `references/design-review-checklist.md` | 30+ questions for reviewing PRs / RFCs / ADRs |
| `references/gcp-services-map.md` | "Need → GCP service" map |

## Installation

### Option A — Global skill (every Claude Code session)

```bash
git clone https://github.com/aleximper/claude-skill-gcp-architecture-framework.git \
  ~/.claude/skills/gcp-architecture-framework
```

### Option B — Per-project skill

```bash
git clone https://github.com/aleximper/claude-skill-gcp-architecture-framework.git \
  .claude/skills/gcp-architecture-framework
```

### Option C — As a submodule

```bash
git submodule add \
  https://github.com/aleximper/claude-skill-gcp-architecture-framework.git \
  .claude/skills/gcp-architecture-framework
```

Verify it appears in the available skills list when Claude Code starts.

## When does it activate?

Claude invokes it automatically when working on:

- GCP architecture design or review (microservice, microfrontend, integration)
- Terraform for GCP (`tf-infrastructure/`, `tf-modules/`, cloud modules)
- SLO/SLI definitions, retries, healthchecks, failover/DR
- Cost / FinOps / right-sizing / commitments evaluation
- Security audits (zero trust, IAM, Cloud Armor, IAP, WAF)
- Performance optimization (autoscaling, latency, throughput)
- AI/ML workloads on Vertex AI / GKE
- Regulatory compliance (financial, data residency)
- Architecture design reviews / RFCs / ADRs

## Structure of a principle (example)

```markdown
## 2.4 Implement preemptive cyber defense

URL: /security/implement-preemptive-cyber-defense

**Core idea**: Proactive posture with threat intelligence + layered controls.

**How to apply**:
- Cloud Armor with WAF rules (OWASP Top 10) on external Load Balancers
- Security Command Center Premium/Enterprise for findings + threat detection
- Container Threat Detection on GKE
- ...

**Anti-patterns**:
- External LB without Cloud Armor → exposed to OWASP Top 10
- ...
```

## Canonical source

https://docs.cloud.google.com/architecture/framework — last synced: **April 2026**.

The framework is maintained by Google Cloud. This repo is an actionable, opinionated distillation — **not** a fork or literal reproduction.

## Design philosophy

- **Token-efficient**: `SKILL.md` is compact (~5K); references are loaded on demand when Claude needs them
- **Actionable mapping**: every principle → concrete GCP service, not just theory
- **Explicit trade-offs**: pillars compete (reliability vs cost). The skill insists on documenting the decisions
- **Anti-patterns**: every pillar includes the common mistakes already known from the field

## Contributing

Issues and PRs welcome for:

- New GCP services that show up in the catalog
- Additional anti-patterns observed in production
- Corrections when Google updates the official framework

## License

[MIT](LICENSE) © 2026 Jhon Ortiz
