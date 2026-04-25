# Perspectiva Cross-Pillar — Financial Services Industry (FSI)

> "FS organizations have specific considerations, particularly for architecture and resilience."
> Fuente: https://docs.cloud.google.com/architecture/framework/perspectives/fsi

Industrias financieras (banca, pagos, seguros, mercados) tienen exigencias regulatorias, de resiliencia y rendimiento que ajustan los pilares estándar.

> Nota: aunque la empresa principal es logística, ciertos flujos pueden tener requerimientos similares (manejo de medios de pago, integración con clientes financieros, certificaciones de control). Aplica selectivamente.

---

## FSI — Operational Excellence

URL: `/perspectives/fsi/operational-excellence`

- **Change windows estrictos**: cambios productivos en ventanas autorizadas. Approvals de Risk + Compliance en cambios críticos.
- **Runbooks regulatorios**: documentados, ejecutados y auditados.
- **Capacity para cierres** (fin de mes, fin de año, T+1 settlement).
- **Observabilidad para auditoría**: logs inmutables (Cloud Logging con retention policies + Bucket Lock en GCS).

## FSI — Security

URL: `/perspectives/fsi/security`

- **Regulatorio**: PCI-DSS (pagos), SOX (controles financieros), GLBA, regulaciones locales (Superintendencia financiera, BCRA, CMF según país).
- **Encryption everywhere**: at-rest (CMEK obligatorio en datos financieros), in-transit (TLS 1.2+), in-use (Confidential Computing donde lo justifique).
- **Key management**: HSM-backed keys (Cloud HSM / External Key Manager) para tokens de pago.
- **Tokenization** para PAN (números de tarjeta) — NUNCA almacenar en claro.
- **Fraud detection**: integrar con services como reCAPTCHA Enterprise, Fraud Prevention.
- **Assured Workloads**: control packs para FSI cuando aplique.
- **Privileged Access Management** estricto: just-in-time, approvals dual-control para producción.

## FSI — Reliability

URL: `/perspectives/fsi/reliability`

- **DR multi-region obligatoria**: RTO/RPO en minutos para sistemas core (no horas).
- **Hot-hot active-active** para servicios críticos donde el regulador lo exija.
- **Determinismo**: idempotencia obligatoria en transacciones (avoid double charging).
- **Reconciliación**: procesos de reconciliación automatizada al cierre, con alertas de discrepancias.
- **Settlement & clearing windows**: tolerancia cero a missed deadlines.
- **Audit trail**: cada transacción trazable end-to-end (correlation IDs + tracing + immutable logs).

## FSI — Cost Optimization

URL: `/perspectives/fsi/cost-optimization`

- Trade-off central: **costo vs compliance/availability**. Usualmente compliance gana, pero documentar.
- **CUDs amplios** para baseline regulado (es predecible).
- **Tier por sensibilidad regulatoria**: datos PCI en infra dedicada con controles más caros; datos no regulados en infra estándar.
- Costos de auditoría/compliance son recurrentes — incluir en TCO desde día 1.

## FSI — Performance Optimization

URL: `/perspectives/fsi/performance-optimization`

- **Latencia ultra-baja** en trading/pagos: Premium Network tier, regional placement cuidadoso, kernel tuning si aplica.
- **Throughput sostenido** en cierres: capacity reservada (committed) + headroom.
- **Determinismo > peak performance**: tail latency (P99.9) importa más que promedio.
- **Testing realista**: cargas de cierre simuladas con datos reales anonimizados.

---

## Cuándo usar esta perspectiva

- Sistemas que procesan pagos / facturación / cobranzas
- Integración con instituciones financieras (open banking, PSE, ACH)
- Almacenamiento de datos sensibles regulados (PAN, datos personales financieros)
- Servicios bajo contratos con SLA externo financiero
- Certificaciones tipo PCI-DSS, SOC 2 Type II, ISO 27001 con foco financiero

## Quick checklist FSI

- [ ] CMEK en datos financieros
- [ ] Tokenization para PAN; nunca almacenar en claro
- [ ] HSM-backed keys donde lo exija el regulador
- [ ] Privileged Access Management con just-in-time + dual approval
- [ ] Audit trail end-to-end con correlation IDs
- [ ] Logs inmutables (Bucket Lock + retention policy)
- [ ] DR multi-region con RTO/RPO en minutos
- [ ] Idempotencia obligatoria en transacciones
- [ ] Reconciliación automatizada con alertas
- [ ] Tail latency P99.9 dentro del SLA
- [ ] Compliance continua, no anual de auditoría
