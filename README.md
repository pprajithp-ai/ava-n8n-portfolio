# AVA — Automated Vulnerability Assessment (n8n Edition)

**A controlled, workflow-driven network vulnerability assessment and reporting system.**

AVA is an academic and practical cybersecurity automation project developed to orchestrate an authorised vulnerability assessment using n8n, Python Flask, Nmap, NVD/CVE information, Gemini-assisted analysis, PDF generation and email notification.

> **Project status:** The September 2026 implementation baseline was validated end-to-end for assessment workflow execution, PDF report generation and email delivery. Gemini analysis is implemented but depends on external API quota and availability. This repository is being prepared as a sanitised portfolio record; source components and workflow exports will be added only after security review.

## Project objectives

- Accept source IP, target IP and an explicitly authorised network as runtime inputs.
- Validate assessment input and enforce the authorised-network check before scanning.
- Discover network services and versions using Nmap through a Flask API.
- Parse Nmap XML into structured service information.
- Retrieve relevant vulnerability information from NVD/CVE sources.
- Apply CPE and applicability checks to reduce irrelevant findings.
- Aggregate the assessment findings before AI-assisted interpretation.
- Generate a structured PDF report and deliver it by email.
- Provide an operational launcher to start, check and monitor the assessment workflow.

## Architecture

The documented workflow is:

```text
Webhook
  → Validate Input
  → Authorise Target
  → Run Nmap Scan (Flask API)
  → Parse Nmap XML
  → Prepare NVD Data
  → Loop Over Items
      → Wait
      → NVD Vulnerability Lookup
      → Process CVE Results
  → Validate CPE / Version
  → Filter Applicable Findings
  → Aggregate Findings
  → AI Security Analysis (Gemini)
  → Prepare Final Report
  → Generate Report
  → Generate Cover PDF + Main PDF
  → Combine / Merge PDFs (Gotenberg)
  → Rename PDF1
  → Email Notification
```

The architecture is organised into five functional layers:

1. **Input and authorisation** — runtime parameters and a CIDR-based authorisation gate.
2. **Network discovery** — Flask API and Nmap service/version scanning.
3. **Vulnerability intelligence** — NVD/CVE retrieval and CPE/applicability processing.
4. **Analysis and report preparation** — consolidated findings and AI-assisted interpretation.
5. **Report delivery** — PDF generation/merging and email notification.

## Technology stack

| Component | Role |
|---|---|
| n8n Community Edition | Workflow automation and orchestration |
| Docker / Docker Compose | Containerised services |
| Python / Flask | Controlled Nmap API |
| Nmap | Network service and version discovery |
| Nmap XML | Structured scan output |
| NVD / CVE | Vulnerability intelligence |
| Gemini API | Assistive security analysis |
| Gotenberg 8.x | PDF generation and merging |
| Gmail OAuth | Email delivery |
| Python launcher (`ava.sh`) | Startup checks and execution monitoring |

## Engineering highlights

### Runtime authorisation

The workflow accepts `source_ip`, `target_ip` and `authorized_network` dynamically and performs a CIDR membership check before scanning. **Important limitation:** the reviewed workflow and Flask API both take the authorised network from the incoming request; it is not an independently trusted server-side allowlist. The legacy implementation must remain restricted to an isolated, authorised lab environment until server-side scope enforcement and API authentication are implemented. See [Security and responsible use](docs/security-and-responsible-use.md) and [Testing and validation](docs/testing-and-validation.md).

### Nmap integration through Flask

A separate Flask service provides `/health` and `/scan` endpoints. It invokes Nmap with service/version detection and XML output, allowing the workflow to consume structured scan results without requiring Nmap inside the n8n container.

### Aggregated findings before AI analysis

An **Aggregate Findings** stage was introduced before Gemini analysis. It consolidates target context, a finding count and a findings array into one structured item. This gives the analysis stage the complete assessment context and helps avoid unnecessary per-finding AI requests.

### Operational launcher and execution monitoring

The Python-based `ava.sh` launcher checks Docker services and the Flask API, validates access to the n8n monitoring API, collects assessment parameters, records a baseline execution ID, detects the new execution and monitors its recorded progress and outcome.

### Automated reporting and delivery

The reporting path generates a cover and main report, combines and merges the PDF components through Gotenberg, renames the final report and sends it using Gmail OAuth. Successful end-to-end report delivery was recorded in the project report.

## Validation and development record

The final documented implementation baseline is dated **29 September 2026**.

The project report records:
- Successful production webhook-triggered workflow executions.
- Dynamic input and authorisation checks.
- Nmap scanning and XML processing.
- NVD/CVE processing and applicability filtering.
- Tested Aggregate Findings output.
- Successful PDF generation and merging after service tuning.
- Successful Gmail report delivery after OAuth reconnection.
- Execution monitoring using the n8n API and a baseline execution ID.
- A successful example launcher run in which execution 313 reached completion and the final report was sent by email.

The report also records an external Gemini free-tier HTTP 429 quota condition during testing. The AI stage is implemented, but its availability depends on external API quotas and service availability.

## Limitations and further work

The September 2026 report identifies these areas for improvement:

- Retry, backoff and rate-limit handling for NVD, Gemini and Gotenberg.
- Stronger authentication and access controls for the scanning and monitoring APIs.
- A production WSGI server for the Flask service.
- Improved CPE matching and vulnerability applicability checks.
- Persistent assessment IDs, scan history and a database.
- Better real-time workflow-stage visibility; n8n's stored execution run data does not behave as a continuous event stream.
- More comprehensive audit logging and report integrity controls.

A later GUI was developed separately in the legacy project workspace; its source and status will be documented only after a separate review.

## Responsible use and safety

AVA is intended for **authorised security assessment and educational use only**.

- Scan only systems for which you have explicit permission.
- Preserve the target authorisation control.
- Treat scan reports and vulnerability details as sensitive.
- Keep API keys, OAuth credentials and other secrets outside source code and workflow exports.
- Treat AI-generated text as assistive; it does not replace technical verification.
- A CVE candidate or version match alone does not prove that a vulnerability is present or exploitable.

## Repository contents

This repository is initially a documentation and portfolio record. Workflow exports, source code, configuration examples and sample reports will be added only after checking them for credentials, personal information, internal network details and other sensitive data.

Documentation:

- [Architecture](docs/architecture.md) — system components and data flow.
- [Visual architecture diagram](docs/architecture-diagram.md) — the workflow represented as a Mermaid flowchart.
- [Development history](docs/development-history.md) — milestones and engineering decisions.
- [Testing and validation](docs/testing-and-validation.md) — historical validation evidence, static-review findings and recommended regression tests.
- [Security and responsible use](docs/security-and-responsible-use.md) — safeguards, limitations and safe operating principles.
- [Workflow screenshots](screenshots/README.md) — sanitised visual evidence of the workflow and reporting stages.

## Author

**Dr Prajith P.**  
Cybersecurity practitioner focused on vulnerability assessment, security automation and Python-based security tooling.

- GitHub: [@pprajithp-ai](https://github.com/pprajithp-ai)
- Portfolio: [GitHub profile](https://github.com/pprajithp-ai)

---

*Documented from the AVA Final Project Report covering 15–29 September 2026. This README describes the reported implementation baseline and distinguishes completed work from limitations and future enhancements.*
