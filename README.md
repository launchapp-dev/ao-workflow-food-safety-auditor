# Food Safety Audit Pipeline

Automated HACCP audit pipeline — generates facility-specific checklists, executes evidence-based inspections, classifies findings by severity, creates corrective action plans tracked as GitHub issues, and produces regulatory-ready compliance reports with trend analysis.

---

## Workflow Diagram

```
FACILITY AUDIT (on-demand)
══════════════════════════

 Queue: ao queue enqueue --title "facility-audit" ...
        │
        ▼
 ┌─────────────────────┐
 │  generate-checklist │  haccp-specialist (Opus)
 │  HACCP + FDA/FSMA   │  → reads facility profile + memory history
 └─────────┬───────────┘
           │
           ▼
 ┌─────────────────────┐
 │   execute-audit     │  audit-executor (Sonnet)
 │   Review evidence   │  → rates each checklist item PASS/FAIL/OBS
 └─────────┬───────────┘
           │
           ▼
 ┌─────────────────────┐   verdict: pass ──────────────────────┐
 │  classify-findings  │   verdict: conditional-pass ──────┐   │
 │  CRITICAL/MAJOR/    │   verdict: fail ──────────┐       │   │
 │  MINOR/OBSERVATION  │                           │       │   │
 └─────────────────────┘                           │       │   │
                                                   ▼       │   │
                                     ┌─────────────────┐   │   │
                                     │emergency-       │   │   │
                                     │escalation       │   │   │
                                     │+ shutdown notice│   │   │
                                     └────────┬────────┘   │   │
                                              │             │   │
                                              ▼             │   │
                                     ┌─────────────────┐   │   │
                                     │manual-critical- │   │   │
                                     │review (gate)    │   │   │
                                     │Human signs off  │   │   │
                                     └────────┬────────┘   │   │
                                    approve   │   reject    │   │
                                              │──────►execute-audit (retry)
                                              │             │   │
                                              └─────────────┘   │
                                                    │            │
                                                    ▼            ▼
                                     ┌──────────────────────────────┐
                                     │  create-corrective-actions   │
                                     │  CAPs + GitHub issues        │
                                     └────────────────┬─────────────┘
                                                      │
                                                      ▼
                                          ┌────────────────────┐
                                          │ generate-audit-    │◄──────────┘
                                          │ report             │  (pass also lands here)
                                          │ Certificate + PDF  │
                                          └────────┬───────────┘
                                                   │
                                                   ▼
                                          ┌────────────────────┐
                                          │ archive-artifacts  │
                                          └────────────────────┘


DAILY TEMPERATURE REVIEW (6:00 AM every day)
═════════════════════════════════════════════

 ┌──────────────────────┐
 │ ingest-temperature-  │  bash — validates log files
 │ logs                 │
 └──────────┬───────────┘
            │
            ▼
 ┌──────────────────────┐  verdict: compliant ──────────────────┐
 │ analyze-temperature- │  verdict: warning ────────┐           │
 │ data                 │  verdict: critical ───┐   │           │
 │ (Haiku)              │                       │   │           │
 └──────────────────────┘                       ▼   ▼           │
                                     ┌───────────────────────┐  │
                                     │ generate-temperature- │  │
                                     │ alert                 │  │
                                     └──────────┬────────────┘  │
                                                │                │
                                                └────────────────┘
                                                        │
                                                        ▼
                                             ┌─────────────────────┐
                                             │ log-temperature-    │
                                             │ compliance          │
                                             └─────────────────────┘


MONTHLY COMPLIANCE SUMMARY (1st of each month, 7:00 AM)
════════════════════════════════════════════════════════

 ┌──────────────────────┐
 │ compile-audit-history│  compliance-reporter (Haiku)
 │ All facilities,      │  → pulls memory for 12-month history
 │ 12-month trend       │
 └──────────┬───────────┘
            │
            ▼
 ┌──────────────────────┐
 │ generate-monthly-    │  → compliance rate trends, risk ranking,
 │ compliance-report    │     CAP status, regulatory risk flags
 └──────────┬───────────┘
            │
            ▼
 ┌──────────────────────┐
 │ export-compliance-   │  bash — creates package manifest
 │ package              │     for distribution
 └──────────────────────┘
```

---

## Quick Start

```bash
cd workflows/food-safety-auditor
ao daemon start

# Run a full facility audit
ao queue enqueue \
  --title "facility-audit" \
  --description "Audit facility: Riverside Cold Storage (FACILITY-001)" \
  --workflow-ref facility-audit

# Monitor progress
ao daemon stream --pretty

# Manually trigger the daily temperature review
ao workflow run daily-temperature-review

# Generate monthly compliance report
ao workflow run monthly-compliance-summary
```

---

## Agents

| Agent | Model | Role |
|---|---|---|
| `haccp-specialist` | claude-opus-4-6 | Generates HACCP/FDA-compliant audit checklists tailored to facility type and history |
| `audit-executor` | claude-sonnet-4-6 | Reviews submitted evidence, rates each checklist item PASS/FAIL/OBSERVATION |
| `finding-classifier` | claude-sonnet-4-6 | Classifies findings by severity (CRITICAL/MAJOR/MINOR), determines audit verdict |
| `corrective-action-writer` | claude-sonnet-4-6 | Writes corrective action plans, creates GitHub issues for tracking |
| `compliance-reporter` | claude-haiku-4-5 | Generates audit reports, monthly summaries, and trend dashboards |
| `temperature-analyst` | claude-haiku-4-5 | Analyzes temperature logs for cold chain exceedances and food safety risk |

---

## AO Features Demonstrated

| Feature | Where |
|---|---|
| **Scheduled workflows** | Daily temperature review (6 AM), monthly compliance report (1st of month) |
| **Decision routing** | `classify-findings` → routes to emergency escalation, corrective actions, or direct report based on verdict |
| **Manual gate** | `manual-critical-review` — human sign-off required on critical food safety violations |
| **Rework loops** | Audit rejected at manual gate re-enters `execute-audit` (up to 2 retries) |
| **Decision contracts** | `classify-findings` enforces `verdict`, `overall_result`, `critical_count`, `shutdown_recommended` |
| **Multi-agent pipeline** | 6 specialized agents across 3 separate workflows |
| **Memory MCP** | Persistent audit history, open CAPs, temperature trends, and facility baselines |
| **GitHub MCP** | Corrective actions tracked as labeled GitHub issues |
| **Command phases** | Log ingestion validation, artifact archiving, compliance package export |
| **Output contracts** | Structured JSON output at each phase consumed by the next |

---

## Directory Structure

```
food-safety-auditor/
├── .ao/workflows/
│   ├── agents.yaml          # 6 specialized agents
│   ├── phases.yaml          # 13 phases across 3 workflows
│   ├── workflows.yaml       # facility-audit, daily-temp, monthly-summary
│   ├── mcp-servers.yaml     # filesystem, memory, sequential-thinking, github
│   └── schedules.yaml       # 2 cron schedules
├── data/
│   ├── facilities/
│   │   └── {facility_id}.json           # Facility profiles
│   │   └── {facility_id}/audit-evidence/ # Evidence packages
│   └── temperature-logs/
│       └── {facility_id}_{date}.json    # Daily temperature logs
├── checklists/
│   └── {facility_id}/{date}_checklist.json
├── reports/
│   ├── {facility_id}/{date}/
│   │   ├── audit-raw-results.json
│   │   ├── classified-findings.json
│   │   ├── corrective-action-plans.md
│   │   ├── audit-report.md
│   │   └── emergency-escalation.md      # Critical findings only
│   ├── temperature/{date}/
│   │   ├── analysis.json
│   │   └── alert.md                     # Warning/critical only
│   └── monthly/{YYYY-MM}/
│       ├── compiled-history.json
│       ├── compliance-report.md
│       ├── executive-summary.md
│       └── package-manifest.json
└── README.md
```

---

## Requirements

### API Keys / Auth

| Service | Variable | Required For |
|---|---|---|
| GitHub | `GH_TOKEN` | Creating corrective action issues |

```bash
export GH_TOKEN=your_github_token
```

### Tools

- Node.js 18+ (for MCP servers via npx)
- `ao` CLI installed and configured
- GitHub repository for corrective action tracking

### MCP Servers (auto-installed via npx)

- `@modelcontextprotocol/server-filesystem` — read/write audit artifacts
- `@modelcontextprotocol/server-memory` — persistent audit history and facility baselines
- `@modelcontextprotocol/server-sequential-thinking` — structured HACCP analysis
- `gh-cli-mcp` — create GitHub issues for corrective actions

---

## Sample Facility Profile

Create `data/facilities/FACILITY-001.json`:

```json
{
  "facility_id": "FACILITY-001",
  "name": "Riverside Cold Storage & Distribution",
  "address": "123 Industrial Blvd, Riverside, CA 92501",
  "facility_type": "cold-storage-distribution",
  "product_categories": ["raw-produce", "dairy", "frozen-foods"],
  "risk_classification": "high",
  "applicable_standards": ["FDA 21 CFR 117", "FSMA Preventive Controls", "CA CDFA"],
  "audit_frequency_days": 90,
  "last_audit_date": "2025-12-15",
  "last_audit_result": "conditional-pass",
  "third_party_certifications": ["SQF Level 2", "GFSI"],
  "github_repo": "your-org/food-safety-caps"
}
```

## Sample Temperature Log

Create `data/temperature-logs/FACILITY-001_2026-03-31.json`:

```json
{
  "facility_id": "FACILITY-001",
  "log_date": "2026-03-31",
  "readings": [
    { "equipment_id": "COOLER-A", "equipment_type": "refrigeration", "timestamp": "2026-03-31T00:00:00Z", "temp_f": 38.2, "location": "Zone A" },
    { "equipment_id": "COOLER-A", "equipment_type": "refrigeration", "timestamp": "2026-03-31T01:00:00Z", "temp_f": 38.5, "location": "Zone A" },
    { "equipment_id": "FREEZER-1", "equipment_type": "freezer", "timestamp": "2026-03-31T00:00:00Z", "temp_f": -2.1, "location": "Freezer Bay" }
  ]
}
```
