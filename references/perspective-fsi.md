# Cross-Pillar Perspective — Financial Services Industry (FSI)

> "FS organizations have specific considerations, particularly for architecture and resilience."
> Source: https://docs.cloud.google.com/architecture/framework/perspectives/fsi

Financial industries (banking, payments, insurance, markets) carry regulatory, resilience, and performance demands that adjust the standard pillars.

> Note: even when the primary business is logistics, certain flows can carry similar requirements (payment-method handling, integrations with financial customers, control certifications). Apply selectively.

---

## FSI — Operational Excellence

URL: `/perspectives/fsi/operational-excellence`

- **Strict change windows**: production changes only inside authorized windows. Risk + Compliance approvals on critical changes.
- **Regulatory runbooks**: documented, executed, and audited.
- **Capacity for closes** (month-end, year-end, T+1 settlement).
- **Audit-grade observability**: immutable logs (Cloud Logging with retention policies + Bucket Lock on GCS).

## FSI — Security

URL: `/perspectives/fsi/security`

- **Regulatory**: PCI-DSS (payments), SOX (financial controls), GLBA, local regulations (financial superintendency, BCRA, CMF depending on country).
- **Encryption everywhere**: at-rest (CMEK mandatory on financial data), in-transit (TLS 1.2+), in-use (Confidential Computing where it justifies the cost).
- **Key management**: HSM-backed keys (Cloud HSM / External Key Manager) for payment tokens.
- **Tokenization** for PAN (card numbers) — NEVER store in clear.
- **Fraud detection**: integrate with services like reCAPTCHA Enterprise, Fraud Prevention.
- **Assured Workloads**: control packs for FSI when applicable.
- **Privileged Access Management** strict: just-in-time, dual-control approvals for production.

## FSI — Reliability

URL: `/perspectives/fsi/reliability`

- **Multi-region DR mandatory**: RTO/RPO in minutes for core systems (not hours).
- **Hot-hot active-active** for critical services where the regulator requires it.
- **Determinism**: idempotency mandatory in transactions (avoid double charging).
- **Reconciliation**: automated reconciliation processes at close, with discrepancy alerts.
- **Settlement & clearing windows**: zero tolerance for missed deadlines.
- **Audit trail**: every transaction traceable end-to-end (correlation IDs + tracing + immutable logs).

## FSI — Cost Optimization

URL: `/perspectives/fsi/cost-optimization`

- Central trade-off: **cost vs compliance/availability**. Compliance usually wins, but document it.
- **Wide CUDs** for the regulated baseline (it's predictable).
- **Tiering by regulatory sensitivity**: PCI data on dedicated infra with more expensive controls; non-regulated data on standard infra.
- Audit/compliance costs are recurring — include them in TCO from day 1.

## FSI — Performance Optimization

URL: `/perspectives/fsi/performance-optimization`

- **Ultra-low latency** in trading/payments: Premium Network tier, careful regional placement, kernel tuning where applicable.
- **Sustained throughput** at close: reserved (committed) capacity + headroom.
- **Determinism > peak performance**: tail latency (P99.9) matters more than the average.
- **Realistic testing**: simulate close-time loads with anonymized real data.

---

## When to use this perspective

- Systems processing payments / billing / collections
- Integrations with financial institutions (open banking, PSE, ACH)
- Storing regulated sensitive data (PAN, financial personal data)
- Services under contracts with external financial SLAs
- Certifications such as PCI-DSS, SOC 2 Type II, ISO 27001 with a financial focus

## Quick checklist FSI

- [ ] CMEK on financial data
- [ ] Tokenization for PAN; never store in clear
- [ ] HSM-backed keys where the regulator requires
- [ ] Privileged Access Management with just-in-time + dual approval
- [ ] End-to-end audit trail with correlation IDs
- [ ] Immutable logs (Bucket Lock + retention policy)
- [ ] Multi-region DR with RTO/RPO in minutes
- [ ] Mandatory idempotency in transactions
- [ ] Automated reconciliation with alerts
- [ ] Tail latency P99.9 within the SLA
- [ ] Continuous compliance, not annual audit-prep
