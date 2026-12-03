# AVA n8n Edition — Testing and Validation

## 1. Purpose and evidence basis

This document records what is supported by the project report and the workflow/API review, and separates those facts from checks that still need to be performed.

**Evidence reviewed:**

- The AVA Final Project Report covering 15–29 September 2026.
- The exported `Automated Vulnerability Assessment` n8n workflow JSON supplied for review.
- The active Flask Nmap API source at `~/nmap-api/app.py`, pasted for review on 3 December 2026.

**Review limitation:** The review of the exported workflow and Flask source was static. No workflow was executed, no network scan was initiated, and no API configuration was changed as part of preparing this document. Historical outcomes below are reported from the project report; they are not a claim that the same tests were rerun on 3 December 2026.

## 2. Workflow components inspected

The supplied export contains 24 nodes and connections for the following processing stages:

1. Webhook input, input validation and target authorisation.
2. Flask/Nmap scan request and Nmap XML parsing.
3. NVD query preparation, loop, wait, vulnerability lookup and CVE result processing.
4. CPE/version validation, applicability filtering and finding aggregation.
5. Gemini-assisted analysis and final report preparation.
6. HTML/PDF preparation, cover and main PDF generation, PDF merging, file renaming and email notification.

The workflow export also contains pinned webhook sample data, workflow/webhook identifiers, credential references and a recipient email address. These details are deliberately not repeated here. The original export should not be committed to the public portfolio repository.

## 3. Validation evidence

| Area | Evidence in the reviewed material | Status and qualification |
|---|---|---|
| Runtime input validation | The workflow has a dedicated `Validate Input` Code node. The Flask API independently parses source IP, target IP and CIDR input. | Implemented in the reviewed source. Comprehensive negative-input testing was not rerun during this review. |
| Target-scope check | The workflow's `Authorise Target` node checks target membership in a CIDR value. The Flask API repeats a membership check. | A check is present, but the CIDR is supplied by the request itself. It is not a trusted server-side allowlist; see Section 4. |
| Nmap integration | The workflow calls the Flask `/scan` endpoint. The reviewed API builds an argument-list command for Nmap service/version detection and XML output, with a configurable timeout. | Integration is present in the design. The project report records successful scan and XML-processing runs. No scan was run during this review. |
| Nmap XML processing | The `Parse Nmap XML` node extracts open ports and service/product/version information. | Static implementation inspected. The report records successful use of the Nmap discovery path. |
| NVD/CVE lookup | The workflow prepares product/version keyword queries, loops over items, includes a wait node, calls the NVD CVE API and processes CVE descriptions, CVSS metrics and CPE information. | Implemented in the export. The project history records external rate-limit/quota errors; robust retry/backoff behaviour remains a limitation. |
| CPE/version applicability | The `Validate CPE / Version` node normalises selected product names and compares CPE product/vendor/version information. | Implemented as candidate filtering. Static inspection shows simplified version comparison and flattened CPE matches; this is not proof of complete applicability accuracy. |
| Finding aggregation | `Aggregate Findings` builds one structured item with a finding count and findings array before the Gemini node. | The project report records this stage and its structured output. A downstream multi-finding mapping concern is noted in Section 4 and needs regression testing. |
| Gemini analysis | The Gemini node receives consolidated findings and contains instructions not to invent patches, exploit results or claims of compromise. | Prompt and node configuration inspected. The project report records a free-tier HTTP 429 quota condition; AI availability remains dependent on the provider. |
| PDF generation and merge | The workflow has separate cover and main PDF branches, a combine/prepare stage, a Gotenberg merge request and a final rename step. | The project report records successful PDF generation and merging after service tuning. No PDF was generated during this static review. |
| Email delivery | The final notification node uses Gmail OAuth and attaches the merged PDF. | The project report records successful email delivery after earlier OAuth/configuration troubleshooting. No email was sent during this review. |
| Launcher monitoring | The project history documents a Python launcher that checks services, records a baseline execution identifier and polls the n8n execution API. | Historical behaviour is documented in the project report. Current launcher source was not part of this review. |

## 4. Issues identified during static review

These are code/configuration observations, not reports of an exploit or proof that a specific system was compromised.

### 4.1 Request-controlled authorisation network

Both the workflow and the reviewed Flask API use the `authorized_network` value supplied in the incoming request. The API's `validate_request` function parses that value and checks whether the target belongs to it.

A caller who can reach the unauthenticated API could potentially submit a broader network value. The target-scope decision is therefore not an independent authorisation boundary.

**Required improvement:** Configure the allowed CIDR scope on the server side (or retrieve it from a trusted policy store), authenticate callers, and reject requests outside that trusted scope. Do not use a client-supplied CIDR as the authority for permission.

### 4.2 Flask API exposure and authentication

The reviewed API has no authentication check on `/scan` and defaults to `0.0.0.0`. This binds the service to all IPv4 interfaces available to the host.

**Required improvement:** Restrict network reachability to the intended local/container network, add caller authentication and authorisation, and use a production-grade WSGI server before any broader deployment. Do not expose the legacy API to the public internet.

### 4.3 Potential multi-finding report mapping issue

The workflow aggregates the applicable findings into one item before the Gemini node. The `Prepare Final Report` code then pairs AI output items with individual items from `Filter Applicable Findings` using an index.

Because the AI stage is supplied with an aggregated item, this mapping may carry only the first original finding into the structured final-report output when multiple findings exist. This needs a targeted multi-finding execution test and a data-mapping correction before the report can be relied on for multi-finding assessments.

### 4.4 Duplicate product/version query handling

The `Prepare NVD Data` node deduplicates lookup strings using product and version. When the same product/version is discovered on more than one port, the retained query record can preserve only the first matching service's port metadata. Test and revise the aggregation so one lookup result can be associated with every relevant discovered port.

### 4.5 Simplified applicability comparison

The workflow's CPE logic uses simplified product matching and numeric version comparison, and extracts CPE matches without preserving the full logical structure of every NVD configuration. Complex version formats, vendor backports and nested configuration logic may not be handled accurately. Treat results as candidates requiring verification.

### 4.6 No-applicable-findings path

The filter and aggregation sequence should be tested when no candidate passes the applicability filter. Confirm that the workflow still produces a clear report stating that no applicable findings were identified, rather than terminating without a report.

## 5. Historical end-to-end outcomes recorded in the project report

The project report covering 15–29 September 2026 records:

- Successful production-webhook-triggered executions.
- Successful Nmap service discovery and XML processing.
- NVD/CVE processing and applicability filtering as part of the assessment pipeline.
- Introduction and testing of the Aggregate Findings structured output.
- Successful cover/main PDF generation and PDF merging after Gotenberg tuning.
- Successful Gmail report delivery after OAuth/configuration issues were corrected.
- Launcher monitoring that identified a newly created execution using a baseline execution identifier.
- An example end-to-end run that completed and delivered the final report.

The report also records temporary external-service problems, including Gemini free-tier HTTP 429 quota exhaustion, NVD rate limiting and earlier Gotenberg/Gmail/API availability issues. The successful historical runs do not remove these external dependencies.

## 6. Recommended regression test plan

The following tests are recommended for any future maintenance. They are **not represented as completed tests**.

| Test | Expected result |
|---|---|
| Missing, malformed or non-object webhook payload | Request rejected safely; no scan initiated. |
| Invalid source/target address or malformed CIDR | Request rejected with a safe error response. |
| Target outside the server-configured allowlist, even if request supplies a broader CIDR | Request rejected; no Nmap process started. |
| Valid caller and target within trusted authorised scope | Scan proceeds only after authentication and scope checks. |
| Nmap unavailable, timeout or non-zero exit status | Controlled error returned; no misleading successful XML response. |
| NVD returns zero, one or multiple CVE records | Each case handled without losing service context. |
| Same product/version discovered on multiple ports | Each relevant port remains associated with the correlated results. |
| CPE exact version, inclusive/exclusive ranges and vendor-specific package versions | Applicability decision matches independently verified test cases. |
| Multiple applicable findings | Every finding is present in the AI input and final report exactly once. |
| No applicable findings | A clear zero-finding report is still generated and delivered. |
| Gemini quota or provider failure | Workflow handles the failure predictably and does not fabricate analysis. |
| PDF generation/merge failure | Workflow reports failure accurately and does not email an incomplete report as successful. |
| Successful PDF/email path | The delivered attachment opens and contains the expected assessment data. |

## 7. Publication guidance

The repository should contain this validation record and other sanitised explanatory documentation only. Do not publish the original workflow JSON, the unreviewed Flask source, populated configuration files, raw logs or scan outputs.

Before publishing any future code, workflow export or screenshot, review it for:

- Internal IP addresses, network ranges, hostnames and service addresses.
- Webhook URLs, identifiers and workflow/instance identifiers.
- API keys, passwords, OAuth tokens and credential references.
- Personal email addresses and account information.
- Pinned execution data, raw scan output and target-specific findings.

**Summary:** The project report documents successful end-to-end operation for its September 2026 baseline. The December 2026 static review identified important authorisation, exposure and multi-finding reporting concerns. Historical success and current design limitations should both remain visible in an honest portfolio record.

---

**Evidence basis:** AVA Final Project Report (15–29 September 2026), supplied n8n workflow export and the active Flask API source pasted for review on 3 December 2026.
