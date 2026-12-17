# SFMC Automation POCs

Proofs of concept **built and tested** during my Salesforce Marketing Cloud work at LogicXcel. Each case study follows the same pattern: manual pain point → automation design → human-approval control → expected/observed benefit.

> Numbers in monitoring examples (e.g., 10,000 sent / 9,650 delivered / 96.50%) are **illustrative**, used to show calculation logic. No client or customer data is included.

## 1. POD ID Automation
**Problem:** Entering ~1,000 POD IDs manually into Journey Builder Decision Splits took 5–6 hours and was error-prone.
**Solution:** Python + Selenium automation driving an already-authenticated SFMC browser session (no credentials stored), bulk-entering POD IDs with consistent configuration.
**Result:** 1,000 entries in **under 1 hour** — roughly **80–85% time saved**, fewer typing errors, reusable across campaigns.
**Limitations:** Requires Chrome remote debugging and a logged-in session; SFMC UI changes may require script updates; higher RAM use.

## 2. Campaign Automation
**Problem:** Similar campaigns created daily for different clients; repetitive setup across Content Builder, Email Studio, and Journey Builder.
**Solution:** Generate campaign assets, emails (sender/delivery profile, subject, preheader), and journeys (entry source, activities, decision splits) from standardized inputs.
**Control:** Journey stays in review state; an authorized user validates content/audience/flow and activates manually.
**Benefits:** Faster turnaround, standardized configuration, fewer human errors, reusable framework.
**Challenges:** Development/testing effort, UAT, maintenance after SFMC updates, UI dependency, permissions, resource use.

## 3. WhatsApp Daily Monitoring
**Problem:** Daily manual checks of WhatsApp template status and delivery performance; paused templates easy to miss; inconsistent thresholds; no history.
**Solution:** Scheduled daily workflow — template-status check, sent/delivered aggregation, delivery-rate calculation (`delivered ÷ sent × 100`), Healthy/Warning/Critical classification with configurable thresholds, results stored in a Monitoring Data Extension, exception-only alerts (Teams/email).

```mermaid
flowchart LR
  A[Daily trigger] --> B[Template status check]
  A --> C[Delivery rate check]
  B --> D[Health evaluation]
  C --> D
  D --> E[(Monitoring Data Extension)]
  D --> F[Exception report / alert]
```
**Control principle:** Detect → validate → report. Never auto-resume or change production journeys.

## 4. WhatsApp Journey Monitoring & Goal Automation
Extends daily monitoring with weekly/monthly **goal-data extraction**, KPI refresh, period comparison from stored snapshots, and a consolidated report — replacing repeated manual exports.

```mermaid
flowchart LR
  A[Daily/Weekly/Monthly trigger] --> B[Template status]
  A --> C[Delivery rate]
  A --> D[Goal data extraction]
  B & C & D --> E[(Monitoring Data Extension)]
  E --> F[Health & KPI calculation]
  F --> G[Consolidated report + exception alerts]
```

## Monitoring data model (example)
| Field | Purpose |
|---|---|
| MonitoringDate | Daily snapshot date |
| JourneyName / JourneyVersion | Journey monitored |
| TemplateName / TemplateStatus | ACTIVE / PAUSED health |
| MessagesSent / MessagesDelivered | Window counts |
| DeliveryRate | Delivered ÷ Sent × 100 |
| HealthStatus / IssueReason | Healthy, Warning, Critical + reason |

## Tech
Salesforce Marketing Cloud (Journey Builder, Email Studio, Content Builder, Data Extensions), Python, Selenium, SQL.
