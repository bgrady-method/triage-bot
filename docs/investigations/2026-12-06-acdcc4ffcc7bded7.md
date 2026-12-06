# Investigation: acdcc4ffcc7bded7 — 2026-12-06 05:50 UTC

## Alert summary
- **Channel:** alert-system
- **Source bot / system:** Datadog (degraded cycle: DD events API diff, Slack MCP read path absent)
- **Alert time:** 05:50 UTC
- **Alert text:** RTC Screen Load p95 Triggered 05:50:20Z / 06:12:20Z / 06:29:20Z + RTC Action Execution p95 (117279738) Triggered 05:59:18Z; each recovered within 1-6 min
- **Alerts in group:** 4 (satellites: ffb80b79e624938f (alert-system 05:59:18Z), 3ef6b15485bada17 (alert-system 06:12:20Z), c6e6aa0894cf2736 (alert-system 06:29:20Z))
- **Permalinks:** n/a (degraded cycle)

## Classification
- **Result:** known-issue-recurrence
- **Confidence:** 0.75
- **Action taken:** suppressed (known-issue-window)
- **Matched KB entry:** ki-2026-05-24-runtime-core-rtc-p95-recurring
- **Gate:** known-issue-window

## Investigation

### Time window
Group span from the first to last transition, padded ±15 min (see tool rows for exact windows).

### Services identified
| Service | Source | Repo checked | Recent deploy? | Owning team (would tag — not tagged) |
|---|---|---|---|---|
| per monitor 115456700 | DD monitor / events API | not checked (methodcrm GH_TOKEN 403; deploys go via TFS) | unknown | `Vertical App Experience` (`sales management` / `team-sales-management`) |

### Tools run
| Tool | Query / args | Result summary |
|---|---|---|
| DD events API | `sources=alert` since cutoff 2026-12-05T20:33:38Z | transition(s) above |
| DD metric | screen-load p95 (KB evidence_query) 05:40-06:30Z | 145 points; 1 over 3s: 3.15s @05:49:40Z |
| DD metric | `p95:...resource_name:post_/api/v1/runtime/_actionid_*` 05:50-06:10Z | 75 points; 3 over 3s, max 4.61s @05:57:40Z |
| DD APM spans | `env:prod @duration:>3s @component:SqlClient` per 10 min | 05:50-06:00: 0; 06:10-06:20: 12; 06:20-06:30: 2 (the stall begins 06:30) |
| ES | not queried | ES 401 (chronic since 11-26) |

### Key findings
- Pre-stall RTC flaps: slow SQL spans are near zero before 06:30Z, so these precede the Sunday stall and are NOT caused by it (causality check).
- 06:29:20Z fire precedes the first stall slow span (06:30Z) and recovered 06:30:20Z, so it stays here, not in the stall group.

### Likely cause
Recurring low-volume RTC p95 flap (KB ki-2026-05-24); separate from the 06:30Z SQL stall.

### Evidence links
- DD monitor: https://app.datadoghq.com/monitors/115456700
- DD monitor: https://app.datadoghq.com/monitors/117279738
- DD metric: https://app.datadoghq.com/metric/explorer?live=false&page=0&exp_metric=trace.aspnet_core.request&exp_scope=env%3Aprod%2Cservice%3Aruntime-core-api%2Cresource_name%3Apost_/api/v1/runtime/load/_screenid%2A&exp_agg=p95&start=1796535600&end=1796538600
- Kibana: not queried (ES 401; not the evidence datasource)

## What we couldn't determine
Slack permalinks / operator engagement (Slack read path absent). Per-tenant impact (no SQL tunnel for account_impact.py).

## Suggested KB entry (if applicable)
none (KB counters bumped)

## Lessons / follow-up
none beyond the KB entry playbook
