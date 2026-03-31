# Food Safety Audit Pipeline — Agent Context

## What This Project Does

This is an automated food safety compliance pipeline built on AO. It executes HACCP audits,
classifies findings by regulatory severity, generates corrective action plans tracked as GitHub issues,
and produces regulatory-ready compliance reports with trend analysis across facilities.

## Three Workflows

### 1. `facility-audit` (on-demand)
Full facility inspection pipeline. Enqueue with facility ID. Generates a HACCP checklist,
reviews submitted evidence, classifies findings (CRITICAL → shutdown + manual gate, CONDITIONAL-PASS → CAPs,
PASS → direct report), and produces an audit certificate.

### 2. `daily-temperature-review` (scheduled: 6 AM daily)
Ingests temperature logs from `data/temperature-logs/`, analyzes for exceedances using
time-temperature abuse calculations, generates alerts for warning/critical conditions,
and logs compliance history to memory.

### 3. `monthly-compliance-summary` (scheduled: 1st of month, 7 AM)
Compiles 12-month audit history from memory, generates a compliance trend report ranked by facility,
flags regulatory risks (3 fails in 12 months = FDA notification), and exports a distribution package.

## File Paths

- **Facility profiles**: `data/facilities/{facility_id}.json`
- **Audit evidence**: `data/facilities/{facility_id}/audit-evidence/`
- **Temperature logs**: `data/temperature-logs/{facility_id}_{date}.json`
- **Checklists**: `checklists/{facility_id}/{date}_checklist.json`
- **Audit reports**: `reports/{facility_id}/{date}/audit-report.md`
- **Emergency notices**: `reports/{facility_id}/{date}/emergency-escalation.md`
- **Monthly reports**: `reports/monthly/{YYYY-MM}/compliance-report.md`

## Memory Keys

| Key Pattern | Contents |
|---|---|
| `facility/{id}/audit-history` | Array of past audit summaries with dates and results |
| `facility/{id}/open-caps` | List of open corrective action plans with due dates |
| `facility/{id}/trend` | Compliance rate trend over time |
| `temperature/{id}/{date}` | Daily temperature analysis results |
| `temperature/daily-log` | Rolling log of daily temperature compliance status |
| `temperature/alerts/{date}` | Temperature alerts generated |

## Severity Definitions

| Severity | Definition | Response Time | Audit Verdict Impact |
|---|---|---|---|
| CRITICAL | Immediate food safety hazard | 24 hours + shutdown recommendation | FAIL |
| MAJOR | Significant regulatory violation | 30 days corrective action | FAIL if ≥3, CONDITIONAL-PASS if ≤2 |
| MINOR | Low-risk deviation | 90 days corrective action | PASS if ≤3 |
| OBSERVATION | Best practice gap | No formal CAP required | Never fails |

## GitHub Issue Format

Corrective actions are tracked as GitHub issues:
- Title: `[{SEVERITY}] {facility_id}: {finding_summary}`
- Labels: severity level, facility name, audit date
- Milestone: due date

## Environment Variables

| Variable | Purpose |
|---|---|
| `GH_TOKEN` | GitHub access for creating corrective action issues |

## Key Regulatory References

- **FDA 21 CFR 117**: Current Good Manufacturing Practice and FSMA Preventive Controls
- **HACCP 7 Principles**: Hazard analysis, CCPs, critical limits, monitoring, corrective actions, verification, records
- **FDA Reportable Food Registry**: Required when reasonable probability of serious adverse health consequences
- **SQF/GFSI**: Third-party certification standards referenced in facility profiles
