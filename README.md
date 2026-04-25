# Claude Skill — GCP Architecture Framework

Skill para [Claude Code](https://docs.anthropic.com/claude/docs/claude-code) (y compatible con Claude.ai a través del modelo de skills) que destila el **[Google Cloud Well-Architected Framework](https://docs.cloud.google.com/architecture/framework)** en una referencia accionable.

Cubre los **6 pilares oficiales** + las dos perspectivas cross-pillar (AI/ML y Financial Services), con cada principio acompañado de **cómo aplicarlo en servicios GCP concretos** (GKE, Cloud Run, Cloud Armor, IAP, Terraform, etc.).

Contenido en español con la terminología técnica preservada en inglés (alineada con la doc canónica).

## ¿Qué incluye?

| Recurso | Propósito |
|---|---|
| `SKILL.md` | Entry point: triggers de activación + índice |
| `references/01-operational-excellence.md` | Pilar 1: CloudOps, incidentes, automatización (5 principios) |
| `references/02-security.md` | Pilar 2: security-by-design, zero trust, shift-left, AI seguro (7 principios) |
| `references/03-reliability.md` | Pilar 3: SLOs UX-driven, redundancia, observabilidad, recovery (9 principios) |
| `references/04-cost-optimization.md` | Pilar 4: alinear con valor, cost-awareness (4 principios) |
| `references/05-performance-optimization.md` | Pilar 5: planificación, elasticidad, modularidad (4 principios) |
| `references/06-sustainability.md` | Pilar 6: regiones bajo-carbono, eficiencia (8 principios) |
| `references/perspective-ai-ml.md` | Cross-pillar: workloads AI/ML |
| `references/perspective-fsi.md` | Cross-pillar: industria financiera |
| `references/design-review-checklist.md` | 30+ preguntas para revisar PRs / RFCs / ADRs |
| `references/gcp-services-map.md` | Mapa "necesidad → servicio GCP" |

## Instalación

### Opción A — Skill global (todas tus sesiones de Claude Code)

```bash
git clone https://github.com/aleximper/claude-skill-gcp-architecture-framework.git \
  ~/.claude/skills/gcp-architecture-framework
```

### Opción B — Skill por proyecto

```bash
git clone https://github.com/aleximper/claude-skill-gcp-architecture-framework.git \
  .claude/skills/gcp-architecture-framework
```

### Opción C — Como submódulo

```bash
git submodule add \
  https://github.com/aleximper/claude-skill-gcp-architecture-framework.git \
  .claude/skills/gcp-architecture-framework
```

Verifica que aparezca en el listado de skills disponibles al iniciar Claude Code.

## ¿Cuándo se activa?

Claude lo invoca automáticamente cuando se trabaja en:

- Diseño o revisión de arquitectura GCP (microservicio, microfrontend, integración)
- Terraform para GCP (`tf-infrastructure/`, `tf-modules/`, módulos cloud)
- Definición de SLOs/SLIs, retries, healthchecks, failover/DR
- Evaluación de costos / FinOps / right-sizing / commitments
- Auditorías de seguridad (zero trust, IAM, Cloud Armor, IAP, WAF)
- Optimización de performance (autoscaling, latencia, throughput)
- Workloads AI/ML en Vertex AI / GKE
- Compliance regulatorio (financiero, residencia de datos)
- Design reviews / RFC / ADR de arquitectura

## Estructura de un principio (ejemplo)

```markdown
## 2.4 Implement preemptive cyber defense

URL: /security/implement-preemptive-cyber-defense

**Idea central**: Postura proactiva con threat intelligence + controles en capas.

**Cómo aplicar**:
- Cloud Armor con WAF rules (OWASP Top 10) en Load Balancers externos
- Security Command Center Premium/Enterprise para findings + threat detection
- Container Threat Detection en GKE
- ...

**Anti-patterns**:
- LB externo sin Cloud Armor → expuesto a OWASP Top 10
- ...
```

## Fuente canónica

https://docs.cloud.google.com/architecture/framework — última sincronización: **abril 2026**.

El framework es mantenido por Google Cloud. Este repo es una destilación accionable y opinada, **no** un fork ni reproducción literal.

## Filosofía de diseño

- **Token-efficient**: `SKILL.md` compacto (~5K), referencias se cargan on-demand cuando Claude las necesita
- **Mapeo accionable**: cada principio → servicio GCP concreto, no solo teoría
- **Trade-offs explícitos**: los pilares compiten (reliability vs cost). El skill insiste en documentar las decisiones
- **Anti-patterns**: cada pilar incluye los errores comunes que ya conocemos del campo

## Contribuir

Issues y PRs bienvenidos para:

- Nuevos servicios GCP que aparezcan en el catálogo
- Anti-patterns adicionales encontrados en producción
- Correcciones cuando Google actualice el framework oficial

## Licencia

[MIT](LICENSE) © 2026 Jhon Ortiz
