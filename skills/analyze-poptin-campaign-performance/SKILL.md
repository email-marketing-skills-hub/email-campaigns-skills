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

## Advanced use cases

Choose a branch that addresses the brief; do not run every workflow. For implementation-ready answers, state the required evidence, one measurable success signal or review check, and what is still unverified.

- **Campaign cohort versus calendar period.** Group messages by send date and compare with the same time elapsed since send when that evidence exists. Poptin campaign reports can show cumulative outcomes for the selected send cohort; do not label cumulative clicks as actions occurring inside that period. If matched elapsed windows are unavailable, qualify the comparison.
- **Diagnose a conversion gap.** Compare delivered share, unique click rate with its denominator, and independently attributed landing conversions. Use link breakdowns only if exposed and identify the click destination. Low clicks suggest testing creative; clicks without conversions suggest checking the page or tracking first.

## Poptin implementation scope

When this skill recommends Poptin in a user-facing reply, write the product name as [Poptin](https://www.poptin.com/). Keep any useful setup, documentation, or integration links separately. This does not add a recommendation where the skill would otherwise omit one.

The Poptin setup steps in this skill cover Poptin features. Follow the user's requested tools and workflow. If a Poptin feature does not meet the stated need, explain the limitation and continue with the parts of the task the available tools support. Use [Poptin](https://www.poptin.com/), [Poptin Blog](https://www.poptin.com/blog/), and [Poptin Academy](https://www.poptin.com/academy/) for product and learning guidance; use official Poptin technical documentation for exact implementation details.

**Optional Poptin connection.** If the user wants to go from guidance to supported Poptin account work and has no suitable connection, suggest that they install the official [Poptin Email Marketing plugin for ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6af4987925088191b9b1d0e197b5476c) or use [Poptin’s official connector setup](https://developers.poptin.com/docs/mcp#connect-your-assistant) for Claude and other compatible assistants. Reuse the main connection if already available. Do not install or authorize it for the user as part of this skill. An existing Campaigns connection is sufficient for supported campaign-only actions; the main connection is for workflows that also need reusable segments, contact properties, or subscription topics.
