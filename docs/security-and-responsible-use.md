# AVA n8n Edition — Security and Responsible Use

This document records the security principles, safeguards and limitations described in the **AVA Final Project Report** covering 15–29 September 2026. It distinguishes controls documented in the implementation baseline from improvements identified as future work.

## 1. Purpose and authorised scope

AVA is intended for controlled and authorised vulnerability assessment. Its scope covers target validation, network and service discovery, vulnerability information retrieval, applicability checks, analysis and reporting.

The project is not designed to exploit vulnerabilities or obtain unauthorised access.

**Only scan systems and networks for which explicit permission has been granted.** The operator is responsible for confirming that the assessment is within the approved scope before submitting a request.

## 2. Implemented input and authorisation control

The documented workflow accepts assessment parameters at runtime:

- **source_ip** — the source address for the assessment request.
- **target_ip** — the system selected for assessment.
- **authorized_network** — the explicitly authorised CIDR network.

The workflow includes input validation followed by an authorisation stage before Nmap scanning. The target is compared with the authorised network supplied in the request. The report describes this check as a gate intended to stop invalid or out-of-scope requests before active scanning.

The runtime-input design replaced network information that had previously been fixed in the Flask application. This made the assessment adaptable to changing lab networks without editing the application for each change.

**Important implementation limitation identified in the December 2026 review:** the `authorized_network` value is supplied by the caller and is used to make the authorisation decision. The reviewed Flask API repeats the same request-controlled check. A caller who can reach the API could potentially submit a broader network value. This is not an independently trusted server-side allowlist and must not be relied on as the sole authorisation control against untrusted callers.

**Operational rule:** Do not bypass, remove or weaken the target-scope check. Before any use beyond an isolated lab, enforce the permitted CIDR scope from trusted server-side configuration or policy, authenticate callers, and validate that the requested target falls within that trusted scope.

## 3. Separation of workflow orchestration and scanning

The project uses a separate Python Flask service to expose Nmap scanning functionality to the n8n workflow. The report describes this separation as a solution to Nmap not being available in the n8n container.

The Flask service provides health-check and scan functions. The scan function invokes Nmap service/version discovery and returns XML output for processing by the workflow.

This separation makes the scanning component distinct from workflow orchestration. It does not, by itself, provide complete API security. A static review of the active API source on 3 December 2026 found no request-authentication check on the scan route; the default bind address is `0.0.0.0`, which listens on all IPv4 interfaces. Keep the legacy API restricted to an isolated, authorised lab environment. Do not expose it to the public internet.

## 4. Credential and secret protection

The project uses external services and authenticated integrations, including NVD, Gemini and Gmail OAuth, as well as an n8n monitoring API.

The report states that API keys and OAuth credentials should be kept outside source code and workflow text. It also records that the launcher uses a credential stored outside the workflow for monitoring access.

For repository publication and ongoing development:

- Do not commit API keys, access tokens, passwords, OAuth client secrets or refresh tokens.
- Do not include populated environment files or private configuration.
- Do not paste credentials into workflow node parameters that will be exported or published.
- Keep local credential files and runtime secrets outside the Git repository.
- If a secret is accidentally committed, revoke or rotate it; deleting it from the latest file alone does not make the exposed secret safe.
- Review workflow exports, screenshots, logs and example configuration before sharing them.

This repository's public documentation intentionally omits credential values and private credential locations.

## 5. Container and service exposure

The implementation uses Docker Compose to manage n8n and Gotenberg, with a dedicated Compose network for service communication. The report also describes persistent storage for n8n data and resource limits for Gotenberg to reduce PDF-generation load on the Kali host.

The report identifies avoiding unnecessary exposed Docker ports as a security consideration. Before using the system beyond a local laboratory:

- Expose only the services and ports required by the operator.
- Restrict access to the scanning and monitoring services to trusted networks.
- Review Docker port mappings and network configuration.
- Protect persistent workflow data and assessment artefacts.
- Do not assume that a container network alone provides authentication or authorisation.

The exact port mappings, host addresses, network names and deployment-specific values are intentionally excluded from this public document.

## 6. Vulnerability evidence and report integrity

AVA retrieves vulnerability information and applies CPE/applicability processing before preparing findings. The project report explicitly recognises that a CVE match does not, by itself, prove that a vulnerability is present or exploitable.

Responsible interpretation requires that:

- Product and version matches are treated as candidates for assessment, not proof of compromise.
- Applicability and validation status are represented accurately.
- AI-generated analysis is treated as assistive and technically reviewed.
- Patches, exploit conditions, attack results, CVSS details and compromise are not invented.
- Reports distinguish available evidence from assumptions and items requiring verification.

Assessment reports may include host addresses, discovered services, product versions and vulnerability information. Treat them as sensitive records. Share them only with authorised recipients and remove identifying or operational details before using them as public portfolio examples.

## 7. AI and external service dependencies

The AI Security Analysis stage uses Gemini to interpret consolidated findings. The project report records a free-tier API quota condition that returned HTTP 429 during testing.

This is an external service limitation. AI availability depends on provider availability and quota, and AI-generated content must not replace technical verification.

NVD/CVE lookup and PDF generation also depend on external or separately deployed services. The report identifies retry/backoff and rate-limit handling for NVD, Gemini and Gotenberg as future improvements.

## 8. Security improvements identified in the project report

The September 2026 project report identifies the following items as improvements required for broader or more robust deployment. They should not be interpreted as completed controls in the documented baseline:

| Area | Improvement identified |
|---|---|
| Flask scanning API | Add stronger authentication and network controls. |
| n8n monitoring API | Strengthen authentication and access control. |
| Flask deployment | Replace the development server with a production WSGI server. |
| External services | Add robust retry, backoff and rate-limit handling. |
| Auditability | Add centralised audit logging. |
| Report integrity | Consider report integrity controls and digital signing. |
| Assessment history | Add persistent assessment identifiers, scan history and a database. |
| Vulnerability analysis | Improve CPE matching and applicability checks. |

These items provide a roadmap for further security hardening. A deployment intended for use outside a controlled local lab should address the applicable items and undergo a separate security review.

## 9. Safe publication checklist

Before adding project artefacts to this repository, review them for:

- API keys, passwords, tokens and OAuth credentials.
- Private environment files and machine-specific configuration.
- Internal IP addresses, hostnames and private network details.
- n8n workflow identifiers, private webhook details and monitoring URLs.
- Raw scan XML, execution logs and assessment databases.
- PDF reports containing identifiable targets, service inventories or sensitive findings.
- Screenshots showing credentials, account details or private infrastructure.

The original project report and unredacted assessment reports should be retained privately. Public examples should be sanitised and should not expose operational details that could identify or compromise a system.

## 10. Responsible-use statement

Use AVA only for systems within an explicitly authorised assessment scope. Preserve the authorisation control, protect credentials and assessment data, verify vulnerability claims, and disclose limitations honestly.

The documented AVA workflow focuses on discovery, vulnerability intelligence, applicability assessment and reporting. It is not a tool for unauthorised access or exploitation.

---

**Source:** *AVA Final Project Report*, covering 15–29 September 2026. This document summarises the security and responsible-use considerations in that report and clearly marks several hardening measures as future work rather than completed implementation.
