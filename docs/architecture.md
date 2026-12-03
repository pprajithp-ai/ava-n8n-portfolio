# AVA n8n Edition — Architecture

This document describes the architecture of the Automated Vulnerability Assessment (AVA) n8n Edition as recorded in the project report covering 15–29 September 2026.

It is an implementation overview, not a deployment guide. Credentials, internal addresses, workflow identifiers and private service configuration are intentionally excluded.

See the [visual architecture diagram](architecture-diagram.md) for a flowchart of the exported node connections, and [testing and validation](testing-and-validation.md) for the evidence review and identified limitations.

## 1. Architectural overview

AVA uses n8n as the workflow orchestrator. A separate Python Flask service provides controlled access to Nmap. The workflow processes the discovered service inventory, retrieves vulnerability information, evaluates applicability evidence, consolidates findings for AI-assisted interpretation, prepares PDF reports and sends the final report by email.

The system is organised into five layers:

1. Input and authorisation.
2. Network discovery.
3. Vulnerability intelligence and applicability.
4. Finding aggregation and analysis.
5. Report generation and delivery.

## 2. End-to-end workflow

The documented workflow sequence is:

~~~text
Webhook
  → Validate Input
  → Authorise Target
  → Run Nmap Scan
  → Parse Nmap XML
  → Prepare NVD Data
  → Loop Over Items
      → Wait
      → NVD Vulnerability Lookup
      → Process CVE Results
  → Validate CPE / Version
  → Filter Applicable Findings
  → Aggregate Findings
  → AI Security Analysis
  → Prepare Final Report
  → Generate Report
  → Prepare PDF Files
      ├─ Generate Cover PDF
      └─ Generate Main PDF
  → Combine PDF Files
  → Prepare Merge PDFs
  → Merge PDFs
  → Rename PDF1
  → Notification
~~~

The loop processes discovered service and product/version information through the vulnerability lookup and result-processing steps. After the loop completes, the workflow continues to CPE validation, applicability filtering and the consolidated analysis path.

## 3. Layer descriptions

### 3.1 Input and authorisation

The workflow begins with a webhook request containing three runtime values:

- source_ip — the address from which the assessment is initiated.
- target_ip — the system selected for assessment.
- authorized_network — the explicitly authorised CIDR network.

The input-validation and authorisation stages check the request before scanning. The target is compared with the authorised network carried in the request. The project moved these values from fixed local configuration into the request so the workflow could be used when the lab network changed.

**Security limitation identified during the December 2026 static review:** the authorised network is supplied by the same caller whose target is being checked. The reviewed Flask API uses that same request value for its membership check. This is a CIDR comparison, but it is not an independently trusted server-side allowlist and should not be described as a complete authorisation boundary. A secure successor should enforce permitted scope from trusted server-side configuration or policy and authenticate callers.

### 3.2 Network discovery

The n8n workflow invokes a separate Python Flask Nmap API rather than requiring Nmap to be installed inside the n8n container.

The documented API provides two functions:

- A health-check function to report whether the scanning service is available.
- A scan function that invokes Nmap service/version discovery and returns XML output.

The scan uses Nmap service/version detection and XML output. This is a discovery step; it does not attempt to exploit discovered services.

### 3.3 Nmap XML processing

The workflow parses the XML response into structured data. The parsed information includes host state and service inventory fields such as port, protocol, port state, service name, product name and detected version.

The project report notes that the discovered-service inventory is retained through subsequent workflow data transformations so it can be included in the final assessment report as well as used for vulnerability research.

### 3.4 Vulnerability intelligence and applicability

The workflow prepares product/version lookup information from the discovered services. It then processes the services through a loop:

1. Wait.
2. Query NVD vulnerability information.
3. Process the returned CVE records.

The resulting records pass through CPE validation/verifier logic and an applicability filter. These stages are intended to reduce irrelevant matches and carry forward findings that may be relevant to the discovered service evidence.

A vulnerability record returned by a product or version search is not, by itself, proof that the target is vulnerable or exploitable. The project report explicitly treats findings as potentially applicable pending appropriate verification.

### 3.5 Finding aggregation

The Aggregate Findings stage was introduced on 24 September 2026 between the applicability filter and AI Security Analysis.

It runs after the per-service processing path and consolidates the findings into one structured item. The documented output includes target and source context, the authorised network value, a finding count and a findings array.

Each finding can retain details such as finding number, port, protocol, service, product, version, CVE identifier, CVSS score, severity, validation status and description.

This design gives the analysis stage the full finding set in one input instead of sending one independent AI request for each finding. The report records this as a way to reduce unnecessary AI requests and align the analysis with the overall report.

### 3.6 AI-assisted security analysis

The AI Security Analysis stage uses the Gemini API to interpret the consolidated findings and prepare report-oriented content.

The documented prompt asks for sections such as executive summary, vulnerability summary, affected service and version, security impact, exploitation conditions, recommended remediation, risk considerations, and verification/validation notes.

The project report states that the prompt instructs the model not to invent patches, versions, exploits, attack results, CVSS details or claims of compromise. AI output is intended as assistance for report interpretation, not a replacement for technical validation.

**External dependency:** During the September 2026 test period, the Gemini API returned HTTP 429 due to a free-tier request quota limit for the configured model. The report identifies this as an external quota condition, not a failure in the Aggregate Findings data flow. AI analysis therefore remains dependent on provider availability and quota.

### 3.7 PDF generation and email delivery

The reporting pipeline combines assessment information while retaining the discovered-service inventory.

The documented report path is:

1. Prepare final report data.
2. Generate report content.
3. Prepare the PDF inputs.
4. Generate the cover PDF and main PDF in separate branches.
5. Combine and prepare the PDF components for merging.
6. Merge the components using Gotenberg.
7. Rename the resulting PDF.
8. Send the report by email using Gmail OAuth.

The project report records successful PDF generation, merging and email delivery during end-to-end validation. It also records earlier Gotenberg and Gmail problems that were diagnosed and resolved during development.

## 4. Runtime and service architecture

The September 2026 implementation used:

| Component | Responsibility |
|---|---|
| Kali Linux host | Development and assessment environment |
| Docker / Docker Compose | Runs and connects containerised services |
| n8n Community Edition | Orchestrates the assessment workflow |
| Flask Nmap API | Performs controlled Nmap requests and health checks |
| Nmap | Discovers ports, services and versions |
| NVD / CVE service | Supplies vulnerability records |
| Gemini API | Provides assistive AI interpretation |
| Gotenberg | Converts report content to PDF and merges PDF files |
| Gmail OAuth | Delivers the final report |
| Python launcher | Starts/checks services and monitors workflow execution |

The n8n and Gotenberg services were managed using Docker Compose with persistent n8n data. The project used a dedicated Compose network for service communication. Gotenberg was resource-tuned to reduce PDF-generation load on the Kali host; the report records approximately 1.5 CPU, 1 GB memory and Chromium concurrency limited to one.

Credentials and API keys were kept outside workflow/source text where described by the project report. This public architecture document deliberately omits credential locations, workflow identifiers, endpoint hosts, network addresses and deployment-specific values.

## 5. Operational launcher and execution monitoring

The Python-based ava.sh launcher was developed as the operator-facing entry point.

The documented sequence is:

1. Check Docker availability.
2. Start or check the n8n and Gotenberg services.
3. Wait for n8n readiness.
4. Check the Flask Nmap API and start it if required.
5. Check access to the n8n monitoring API.
6. Collect source, target and authorised-network inputs.
7. Record the latest workflow execution ID as a baseline.
8. Submit the assessment request through the production webhook.
9. Poll the workflow execution API until a newer execution is detected.
10. Retrieve execution data and report the latest recorded node, calculated progress and final outcome when available.

Using a baseline execution ID helps the launcher distinguish the new assessment from an earlier execution.

**Monitoring limitation:** n8n execution run data records nodes as they complete. The report notes that this is not a continuous event stream; intermediate node transitions may not appear one by one while a node is still running. The launcher therefore provides API-based execution monitoring, not guaranteed real-time per-node streaming.

## 6. Security and trust boundaries

The architecture has several important trust boundaries:

- **Assessment input:** Runtime values are validated before assessment.
- **Authorisation:** The target must belong to the explicitly supplied authorised network.
- **Scanning service:** The Flask API is a separate service that invokes Nmap.
- **External intelligence and AI:** NVD and Gemini are external dependencies with their own availability and rate limits.
- **Reporting and delivery:** Reports can contain sensitive host, service and vulnerability details and must be protected.
- **Credentials:** API keys and OAuth credentials must not be committed to source code, workflow exports or public documentation.

The original report also identifies the need for stronger authentication and network controls around the scanning and monitoring APIs, and replacing the Flask development server with a production WSGI server before broader deployment. A static review of the active Flask API source on 3 December 2026 additionally confirmed that the `/scan` route has no request-authentication check and that the default bind address is all IPv4 interfaces. Keep this legacy service isolated; do not expose it to the public internet.

## 7. Reported limitations and future improvements

The project report dated 29 September 2026 identifies the following areas for future work:

- Add robust retry and backoff handling for NVD, Gemini and Gotenberg.
- Improve CPE matching and vulnerability applicability checks.
- Add stronger authentication and access controls to the scanning and monitoring services.
- Use a production WSGI server for the Flask API.
- Add persistent assessment identifiers, scan history and a database.
- Improve severity aggregation, dashboards and historical reporting.
- Add centralised audit logging and report integrity or digital-signing controls.
- Develop the deferred web-based GUI and improve visibility of assessment progress.

A later GUI was developed in the legacy project workspace. Its implementation details are intentionally not incorporated into this September 2026 architecture baseline; they should be documented separately after reviewing that version.

## 8. Scope and responsible use

AVA is designed for controlled and authorised vulnerability assessment. The documented workflow covers discovery, vulnerability information retrieval, applicability assessment and reporting. It is not designed to exploit vulnerabilities or obtain unauthorised access.

Only assess systems for which explicit permission has been granted. Do not bypass the authorisation stage. Treat scan results and reports as sensitive. Treat AI-generated content as assistive and verify technical claims independently.

---

**Source:** AVA Final Project Report, covering 15–29 September 2026. This document summarises the architecture described in that report and distinguishes the reported implementation baseline from limitations and later work.
