# Pilar 2 — Security, Privacy & Compliance

> "Maximize the security of your data and workloads in the cloud, design for privacy, and align with regulatory requirements and standards."
> Fuente: https://docs.cloud.google.com/architecture/framework/security

Foco: confidencialidad, integridad, disponibilidad, privacidad y cumplimiento. **Defense in depth** como estrategia rectora.

---

## 2.1 Implement security by design

URL: `/security/implement-security-by-design`

**Idea central**: Integrar seguridad desde la fase de diseño, no como capa al final.

**Cómo aplicar**:
- Threat modeling (STRIDE / LINDDUN) en RFC de servicios nuevos.
- VPC Service Controls para perímetro alrededor de datos sensibles.
- Private Service Connect / Private Google Access para evitar tráfico por internet hacia APIs Google.
- Service accounts dedicadas por servicio, principio de menor privilegio. Workload Identity en GKE (no key files montadas).
- Org Policies que prevengan errores comunes: prohibir IPs públicas en Cloud SQL, requerir CMEK donde aplique, restringir locations.

**Anti-patterns**:
- Una service account "default" usada por 10 servicios.
- Reglas firewall `0.0.0.0/0` en VPC de prod.

---

## 2.2 Implement zero trust

URL: `/security/implement-zero-trust`

**Idea central**: "Never trust, always verify". Acceso basado en verificación continua de identidad + contexto + dispositivo.

**Cómo aplicar**:
- IAP (Identity-Aware Proxy) para accesos a apps internas en lugar de VPN abierta cuando sea posible.
- Chrome Enterprise Premium / BeyondCorp para acceso device-aware.
- Keycloak (SSO) ya centraliza identidad → enriquecer con MFA obligatorio para roles privilegiados.
- IAM Conditions: limitar acceso por hora, IP, dispositivo cuando aplique.
- Microsegmentación: NetworkPolicy en GKE; firewall egress restrictivo en Cloud Run.

**Anti-patterns**:
- VPN como único mecanismo de acceso → si se compromete, lateral movement amplio.
- IAM `roles/owner` o `roles/editor` a usuarios humanos en prod.

---

## 2.3 Implement shift-left security

URL: `/security/implement-shift-left-security`

**Idea central**: Detectar y prevenir defectos de seguridad antes de aplicarlos al sistema. Mover controles a las primeras etapas del SDLC.

**Cómo aplicar**:
- SAST/DAST/SCA en GitHub Actions (gates en PR, no solo informativos).
- Cloud Build + Binary Authorization: solo imágenes firmadas y escaneadas se despliegan en GKE/Cloud Run.
- Artifact Registry con vulnerability scanning habilitado; bloquear deploys con CVEs críticas.
- `terraform plan` revisado con tfsec/Checkov en CI.
- Pre-commit hooks: `gitleaks`, secretos, SAST básico.
- SOPS+KMS ya gestiona secretos en repo — auditar que no haya secretos plaintext con `gitleaks` periódicamente.

**Anti-patterns**:
- Escaneos en post-deploy que nadie atiende.
- Suprimir findings sin justificar en código.

---

## 2.4 Implement preemptive cyber defense

URL: `/security/implement-preemptive-cyber-defense`

**Idea central**: Postura proactiva con threat intelligence + controles en capas para fortalecer detección y respuesta.

**Cómo aplicar**:
- Cloud Armor con WAF rules (OWASP Top 10 preconfig) en Load Balancers externos. **Gap actual conocido**: WAF no implementado → prioridad alta.
- Security Command Center Premium/Enterprise para findings + threat detection.
- Event Threat Detection, Container Threat Detection en GKE.
- Cloud IDS para tráfico crítico.
- Centralizar logs en sinks → BigQuery/Chronicle para análisis. Considerar SIEM (Chronicle SIEM, Splunk) si la madurez lo justifica — actualmente sin SIEM.
- DDoS protection (Cloud Armor + Adaptive Protection) en LBs externos.

**Anti-patterns**:
- LB externo sin Cloud Armor → expuesto a OWASP Top 10 sin filtrado.
- Logs en Cloud Logging sin sink ni retención > 30 días para forense.

---

## 2.5 Use AI securely and responsibly

URL: `/security/use-ai-securely-and-responsibly`

**Idea central**: Desarrollar y desplegar AI alineado con Google Secure AI Framework (SAIF).

**Cómo aplicar**:
- Si se usan LLMs (Vertex AI, Gemini): logging de prompts/responses para auditoría, redacción de PII (DLP API).
- Model Armor para protección contra prompt injection, jailbreaks, data leakage.
- Sensitive Data Protection (DLP) antes de entrenar/fine-tunear con datos propios.
- Documentar data lineage y tarjetas de modelo.

---

## 2.6 Use AI for security

URL: `/security/use-ai-for-security`

**Idea central**: Aprovechar Gemini in Security para automatizar hygiene, detección y remediación.

**Cómo aplicar**:
- Gemini in Security Command Center para resumir findings y proponer fixes.
- Threat investigation asistido en Chronicle.
- Code review asistido para identificar vulnerabilidades.

---

## 2.7 Meet regulatory, compliance, and privacy needs

URL: `/security/meet-regulatory-compliance-and-privacy-needs`

**Idea central**: Cumplir regulaciones específicas, estándares de compliance y privacidad.

**Cómo aplicar**:
- Assured Workloads para cargas que requieran data residency, control packs (ISO, FedRAMP, IL4, etc.).
- Organization Policy Service: bloqueo a nivel org de comportamientos no compliant (regiones, IPs públicas, key types).
- Audit Logs (Admin Activity, Data Access) habilitados y exportados; Data Access logs solo donde estén justificados (costo).
- Para BASC / ISO 27001 / habilitaciones logística: mapear controles → policies → evidencia automatizada.
- Data Catalog + DLP para clasificación de datos sensibles.
- Customer-Managed Encryption Keys (CMEK) en Cloud SQL, GCS, BigQuery cuando lo requiera el control.

**Anti-patterns**:
- Compliance "preparada para auditoría" cada año → fatiga + huecos. Compliance continua y automatizada.

---

## Quick checklist Security

- [ ] Threat modeling en RFCs de servicios nuevos
- [ ] Service accounts dedicadas con menor privilegio (Workload Identity en GKE)
- [ ] Cloud Armor + WAF en LBs externos (**gap actual**)
- [ ] Binary Authorization activo en GKE/Cloud Run
- [ ] SAST/DAST/SCA + tfsec/Checkov como gates en CI
- [ ] Audit Logs habilitados y exportados a sink long-term
- [ ] CMEK donde el control lo exija
- [ ] Org Policies que prevengan IPs públicas, regiones no permitidas
- [ ] MFA obligatorio para roles privilegiados (Keycloak)
- [ ] DLP / Sensitive Data Protection en datos clasificados
- [ ] SIEM o equivalente para correlación (**gap actual**)
