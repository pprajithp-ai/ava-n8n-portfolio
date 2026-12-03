# AVA n8n Edition — Visual Architecture

This diagram is a visual companion to [Architecture](architecture.md). It represents the node sequence and connections in the reviewed workflow export. It intentionally omits internal addresses, webhook identifiers, credential identifiers and other deployment-specific details.

```mermaid
flowchart TD
    subgraph INPUT["1. Input and authorisation"]
        W["Webhook"] --> V["Validate Input"]
        V --> A["Authorise Target"]
    end

    subgraph DISCOVERY["2. Network discovery"]
        N["Run Nmap Scan"] --> P["Parse Nmap XML"]
    end

    subgraph INTEL["3. Vulnerability intelligence and applicability"]
        D["Prepare NVD Data"] --> L["Loop Over Items"]
        L -->|"Next service / product"| T["Wait"]
        T --> Q["NVD Vulnerability Lookup"]
        Q --> C["Process CVE Results"]
        C --> L
        L -->|"Loop complete"| CVE["Validate CPE / Version"]
        CVE --> F["Filter Applicable Findings"]
        F --> AG["Aggregate Findings"]
    end

    subgraph ANALYSIS["4. Analysis and report preparation"]
        AI["AI Security Analysis"] --> FR["Prepare Final Report"]
        FR --> GR["Generate Report"]
    end

    subgraph DELIVERY["5. PDF generation and delivery"]
        GR --> PDF["Prepare PDF Files"]
        PDF --> COVER["Generate Cover PDF"]
        PDF --> MAIN["Generate Main PDF"]
        COVER --> JOIN["Combine PDF Files"]
        MAIN --> JOIN
        JOIN --> PREP["Prepare Merge PDFs"]
        PREP --> MERGE["Merge PDFs"]
        MERGE --> RENAME["Rename PDF1"]
        RENAME --> EMAIL["Notification"]
    end

    A --> N
    P --> D
    AG --> AI
```

## How to read the diagram

- The loop sends each prepared service/product query through the wait and NVD lookup path. When the loop completes, the workflow proceeds to CPE/version validation.
- Applicable findings are consolidated before the Gemini analysis stage.
- PDF preparation splits the report into cover and main-report branches. The generated PDFs are then combined, merged, renamed and sent by email.
- Arrows represent the connections configured in the reviewed workflow export; the diagram does not imply that every external service is continuously available or that every candidate finding is confirmed.

## Important security context

The reviewed workflow and the Flask API source both use an `authorized_network` value supplied in the assessment request. This is not an independently trusted server-side allowlist. The API source reviewed for this portfolio also has no request authentication and defaults to listening on all IPv4 interfaces. The legacy deployment should therefore remain restricted to an isolated, authorised lab environment. See [Security and responsible use](security-and-responsible-use.md).

**Source:** The user-provided AVA n8n workflow export and the documented September 2026 implementation baseline. This diagram is documentation only; it does not include a runnable workflow export.
