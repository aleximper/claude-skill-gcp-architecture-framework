# Pillar 2 — Security, Privacy & Compliance

> "Maximize the security of your data and workloads in the cloud, design for privacy, and align with regulatory requirements and standards."
> Source: https://docs.cloud.google.com/architecture/framework/security

Focus: confidentiality, integrity, availability, privacy, and compliance. **Defense in depth** as the guiding strategy.

---

## 2.1 Implement security by design

URL: `/security/implement-security-by-design`

**Core idea**: Integrate security from the design phase, not as a final layer.

**How to apply**:
- Threat modeling (STRIDE / LINDDUN) in RFCs for new services.
- VPC Service Controls for a perimeter around sensitive data.
- Private Service Connect / Private Google Access to avoid traffic over the public internet to Google APIs.
- Dedicated service accounts per service, principle of least privilege. Workload Identity on GKE (no mounted key files).
- Org Policies that prevent common mistakes: forbid public IPs on Cloud SQL, require CMEK where applicable, restrict locations.

**Anti-patterns**:
- A single "default" service account used by 10 services.
- Firewall rules `0.0.0.0/0` in prod VPC.

---

## 2.2 Implement zero trust

URL: `/security/implement-zero-trust`

**Core idea**: "Never trust, always verify". Access based on continuous verification of identity + context + device.

**How to apply**:
- IAP (Identity-Aware Proxy) for access to internal apps instead of an open VPN whenever possible.
- Chrome Enterprise Premium / BeyondCorp for device-aware access.
- Keycloak (SSO) already centralizes identity → enrich with mandatory MFA for privileged roles.
- IAM Conditions: limit access by time, IP, device when applicable.
- Microsegmentation: NetworkPolicy on GKE; restrictive egress firewall on Cloud Run.

**Anti-patterns**:
- VPN as the only access mechanism → if compromised, broad lateral movement.
- IAM `roles/owner` or `roles/editor` granted to human users in prod.

---

## 2.3 Implement shift-left security

URL: `/security/implement-shift-left-security`

**Core idea**: Detect and prevent security defects before they reach the system. Move controls to early SDLC stages.

**How to apply**:
- SAST/DAST/SCA in GitHub Actions (PR gates, not just informational).
- Cloud Build + Binary Authorization: only signed and scanned images get deployed to GKE/Cloud Run.
- Artifact Registry with vulnerability scanning enabled; block deploys with critical CVEs.
- `terraform plan` reviewed with tfsec/Checkov in CI.
- Pre-commit hooks: `gitleaks`, secrets, basic SAST.
- SOPS+KMS already manages secrets in the repo — periodically audit with `gitleaks` to ensure no plaintext secrets.

**Anti-patterns**:
- Post-deploy scans nobody acts on.
- Suppressing findings without justification in code.

---

## 2.4 Implement preemptive cyber defense

URL: `/security/implement-preemptive-cyber-defense`

**Core idea**: Proactive posture with threat intelligence + layered controls to strengthen detection and response.

**How to apply**:
- Cloud Armor with WAF rules (preconfigured OWASP Top 10) on external Load Balancers. **Known current gap**: WAF not implemented → high priority.
- Security Command Center Premium/Enterprise for findings + threat detection.
- Event Threat Detection, Container Threat Detection on GKE.
- Cloud IDS for critical traffic.
- Centralize logs into sinks → BigQuery/Chronicle for analysis. Consider a SIEM (Chronicle SIEM, Splunk) once maturity justifies it — currently no SIEM.
- DDoS protection (Cloud Armor + Adaptive Protection) on external LBs.

**Anti-patterns**:
- External LB without Cloud Armor → exposed to OWASP Top 10 with no filtering.
- Logs in Cloud Logging without sink or retention > 30 days for forensics.

---

## 2.5 Use AI securely and responsibly

URL: `/security/use-ai-securely-and-responsibly`

**Core idea**: Develop and deploy AI aligned with Google's Secure AI Framework (SAIF).

**How to apply**:
- If LLMs are used (Vertex AI, Gemini): logging of prompts/responses for auditing, PII redaction (DLP API).
- Model Armor for protection against prompt injection, jailbreaks, data leakage.
- Sensitive Data Protection (DLP) before training/fine-tuning with proprietary data.
- Document data lineage and model cards.

---

## 2.6 Use AI for security

URL: `/security/use-ai-for-security`

**Core idea**: Leverage Gemini in Security to automate hygiene, detection, and remediation.

**How to apply**:
- Gemini in Security Command Center to summarize findings and propose fixes.
- Assisted threat investigation in Chronicle.
- Assisted code review to identify vulnerabilities.

---

## 2.7 Meet regulatory, compliance, and privacy needs

URL: `/security/meet-regulatory-compliance-and-privacy-needs`

**Core idea**: Comply with specific regulations, compliance standards, and privacy.

**How to apply**:
- Assured Workloads for workloads requiring data residency, control packs (ISO, FedRAMP, IL4, etc.).
- Organization Policy Service: org-level blocking of non-compliant behaviors (regions, public IPs, key types).
- Audit Logs (Admin Activity, Data Access) enabled and exported; Data Access logs only where justified (cost).
- For BASC / ISO 27001 / regulated logistics certifications: map controls → policies → automated evidence.
- Data Catalog + DLP for sensitive data classification.
- Customer-Managed Encryption Keys (CMEK) on Cloud SQL, GCS, BigQuery whenever the control requires it.

**Anti-patterns**:
- Compliance "prepared for audit" once a year → fatigue + gaps. Compliance must be continuous and automated.

---

## Quick checklist Security

- [ ] Threat modeling in new-service RFCs
- [ ] Dedicated service accounts with least privilege (Workload Identity on GKE)
- [ ] Cloud Armor + WAF on external LBs (**current gap**)
- [ ] Binary Authorization active on GKE/Cloud Run
- [ ] SAST/DAST/SCA + tfsec/Checkov as CI gates
- [ ] Audit Logs enabled and exported to a long-term sink
- [ ] CMEK where the control requires it
- [ ] Org Policies preventing public IPs and disallowed regions
- [ ] Mandatory MFA for privileged roles (Keycloak)
- [ ] DLP / Sensitive Data Protection on classified data
- [ ] SIEM or equivalent for correlation (**current gap**)
