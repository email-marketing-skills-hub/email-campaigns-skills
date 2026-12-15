---
name: analyze-poptin-campaign-performance
description: "Compare campaign opens, clicks, delivery, bounce and opt-out metrics, including link breakdowns and engagement timing."
---

# Analyze campaign performance

Clarify metric, date range, account, cohort and whether the user wants campaigns sent/created in a period or events occurring in a period. Include those distinctions in your report.

- Campaign inventory: `list-email-campaigns`; resolve names and IDs, no unverified “best” claims from that list.
- Account totals/weighted rates: `get-email-campaign-analytics`. Campaign comparisons: `list-email-campaign-analytics` or `get-email-campaign` for named cases. Rankings: `rank-email-campaigns` by requested metric. Breakdown: `breakdown-email-campaign-analytics` for links, device, country or Apple MPP if supported. Event-window activity: `get-email-campaign-activity`. Read live metrics definitions rather than inventing formulas.
- Check comparison reliability: counts, rate denominators, audience size, time since delivery, partial or missing data, automated opens/clicks and Apple Mail Privacy Protection where identified. Use comparable cohorts. Prefer meaningful clicks and downstream conversions if both are observable; don't infer revenue from link clicks.
- Return a small comparison with raw counts and rates, date definition, one finding, and one next test. Reveal aggregate results unless the user authorized individual data. For REST rollups, note that the documented `created_from` and `created_to` filter creation dates in UTC, not event time.
 
[Official REST campaign analytics](https://developers.poptin.com/reference/campaignanalytics) · [Poptin MCP](https://developers.poptin.com/docs/mcp).
