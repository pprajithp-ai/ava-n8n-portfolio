# AVA n8n Edition — Development History

This document records the development milestones and troubleshooting history described in the **AVA Final Project Report**, covering 15–29 September 2026. It is based on that project report and describes the implementation baseline as documented at the end of that period.

## 1. Development timeline

| Period | Milestones recorded in the project report |
|---|---|
| **15 September 2026** | Project started. The initial AVA architecture and n8n workflow design were established. |
| **16–19 September 2026** | Core n8n workflow, Flask/Nmap API, dynamic assessment inputs and authorisation, and the NVD lookup path were developed. |
| **20 September 2026** | PDF generation, PDF merging and email delivery were demonstrated successfully. |
| **21–22 September 2026** | Report data flow was corrected so the complete Nmap-discovered service inventory was retained for the final report. |
| **23 September 2026** | Workflow and reporting state were consolidated and stabilised. |
| **24 September 2026** | Aggregate Findings was introduced before AI Security Analysis. The Python launcher gained n8n API-based execution monitoring and baseline execution detection. A Gemini free-tier quota limitation was diagnosed. |
| **25–26 September 2026** | Launcher and execution-monitoring behaviour were tested further, and timeout behaviour was analysed. |
| **27 September 2026** | Gotenberg and Gmail issues were diagnosed and corrected. Successful workflow executions were recorded; a further run exposed temporary Flask API unavailability, which was addressed before another successful end-to-end run. |
| **29 September 2026** | A stable submission baseline was established. GUI integration and live-progress development were deferred as future work. |

## 2. Significant engineering decisions

### 2.1 Separate scanning service

The initial n8n container did not provide the required Nmap scanning capability. The project therefore used a separate Python Flask API on the Kali host to expose controlled health-check and scan functions. This kept Nmap execution separate from workflow orchestration.

### 2.2 Runtime assessment parameters

An early design depended on network information being edited in the Flask application. This was replaced with runtime webhook parameters for the source address, target address and authorised network. The change made the assessment flow adaptable to changing lab networks without editing the application for each network change.

### 2.3 Preserve the complete service inventory

During report development, the final PDF did not retain the complete Nmap-discovered service inventory. The data flow was corrected so service information remained available through the NVD preparation and final-report stages. This allowed the report to describe the discovered attack surface as well as the vulnerability findings.

### 2.4 Consolidate findings before AI analysis

The Aggregate Findings stage was added on 24 September 2026 between applicability filtering and Gemini analysis. It gathered the finding set into one structured item with target context, a finding count and a findings array.

This addressed the need to provide the AI stage with the full assessment context rather than sending an independent request for each finding. The project report records this as a way to reduce unnecessary AI requests and align analysis with the consolidated report.

### 2.5 Monitor workflow executions from the launcher

The Python launcher initially served as an operational startup tool and was extended to monitor n8n executions. It records a baseline execution identifier before submitting the assessment request, then detects a newer execution and retrieves its recorded execution data. This avoids confusing a previous run with the assessment just submitted.

## 3. Problems encountered and recorded responses

| Problem encountered | Response recorded in the project report |
|---|---|
| Nmap was unavailable in the n8n image. | A separate Flask/Nmap API on the Kali host was used. |
| Local network details changed between environments. | Source, target and authorised-network values were moved into the webhook request rather than being fixed in the Flask application. |
| Docker host networking and service resolution needed adjustment. | A working Docker bridge/Compose network arrangement was established for service communication. |
| Gotenberg was unavailable or slow during PDF generation. | Its health endpoint was checked and CPU, memory, Chromium concurrency and API timeout settings were tuned. |
| PDF generation placed load on the Kali host. | Resource limits were applied to Gotenberg. |
| The final PDF lost discovered-service details. | The service inventory was preserved through the NVD preparation and final-report data flow. |
| The editor appeared to remain associated with a test webhook event. | The published production webhook was tested and confirmed to create webhook-triggered executions. |
| The launcher could not reliably identify the newly created execution. | A baseline execution identifier was recorded before submission, and the launcher searched for a newer execution. |
| Intermediate workflow stages were not always visible continuously. | The launcher used n8n execution API polling and recorded-node analysis. The report notes that stored run data is not a continuous event stream. |
| Gemini returned HTTP 429 during testing. | The error was diagnosed as free-tier API quota exhaustion. Aggregate Findings was introduced to reduce unnecessary AI request volume. |
| Gotenberg and Gmail experienced failures during earlier validation. | The report records subsequent service/configuration corrections and successful PDF delivery after the issues were addressed. |
| A later run encountered temporary Flask API unavailability. | The API availability issue was addressed and a subsequent end-to-end run completed successfully. |

## 4. Validation milestones

The project report records the following validation outcomes by 29 September 2026:

- Production webhook requests were accepted and generated assessment executions.
- The n8n API returned workflow execution information used by the launcher.
- The launcher detected a newly created execution after establishing a baseline.
- Execution data was used to identify the recorded workflow stage and a failed AI stage during troubleshooting.
- Aggregate Findings produced a single structured item containing the consolidated findings array.
- PDF generation and email notification had been demonstrated successfully.
- After Gotenberg and Gmail issues were corrected, successful end-to-end report delivery was confirmed.

The report also describes an example launcher run that reached completion and displayed confirmation that the final report had been sent by email.

## 5. Issues and limitations remaining at the documented baseline

The report dated 29 September 2026 did not describe every enhancement as complete. The following remained limitations or future-work items:

- Gemini analysis depended on external API availability and free-tier quota.
- NVD matching depended on the quality of product/version identification and the available vulnerability records.
- A CVE match did not establish exploitability; technical applicability and verification remained necessary.
- Live stage display was limited by the way n8n records completed node run data.
- Stronger authentication and access controls were still needed for the scanning and monitoring services.
- The Flask development server was to be replaced with a production WSGI server before broader deployment.
- Retry/backoff handling, persistent assessment history, dashboards, improved applicability checks, audit logging and report integrity controls were future enhancements.
- A professional web GUI and live progress view were deferred beyond the documented submission baseline.

## 6. Development outcome

By 29 September 2026, the report described an operational n8n-based assessment pipeline combining controlled input and authorisation, Nmap discovery, NVD/CVE processing, applicability filtering, consolidated findings, AI-assisted interpretation, PDF generation and email delivery. The Python launcher provided a repeatable operational entry point with service checks and execution monitoring.

The documented work demonstrates iterative engineering: identifying integration and data-flow problems, separating scanning from orchestration, preserving assessment evidence through reporting, reducing unnecessary AI calls, and improving operational visibility.

---

**Source:** *AVA Final Project Report*, 20 pages, covering 15–29 September 2026. This history distinguishes the report's recorded implementation baseline from limitations and future enhancements; it does not claim that planned items were completed.
