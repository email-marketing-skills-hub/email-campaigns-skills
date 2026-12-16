---
name: preview-poptin-campaign-audience
description: "Build campaign include/exclude rules and preview eligible subscribed recipients without exporting contact records."
---

# Preview a campaign audience

Start with a business rule and restate it in plain English before building filters. Example: “Subscribed customers who purchased in the last 60 days, excluding anyone sent the launch email.” Confirm the account, date window, property source and intended exclusions.

- Resolve saved segment names to their current definitions using available campaign segment read tools. Read the live filter resources for categories, properties, operators and value types. Build explicit all/any groups; distinguish nested conditions from a flat OR.
- Use `preview-email-campaign-audience` to get estimated eligible recipients and included/excluded counts. Campaign eligibility is computed by Poptin; don't insert an unsupported `subscription_status` rule into a campaign expression. Always respect unsubscribe and consent rules; a segment size is not a sendable count.
- An empty include rule can target all eligible contacts. Never use it to recover from an unknown filter or zero matches. Ask before broadening intended scope; include sample logic, not raw contact addresses.
- On request, save the approved rule with `save-email-campaign-audience`, then re-preview. Verify whether reusable filters were copied to the draft, not live-linked; rerun the preview before launch.
 
Sources: [Campaign audience steps](https://help.poptin.com/en/article/how-to-create-an-email-campaign-7ynmx9/), [MCP operator and audience workflow](https://github.com/Poptin-LTD/Poptin-MCP/blob/30340cd224a50b2f42a8a17fc346ab7a675c39cd/plugins/claude-email-campaigns/skills/manage-poptin-email-campaigns/SKILL.md).

## Advanced use cases

Choose a branch that addresses the brief; do not run every workflow. For implementation-ready answers, state the required evidence, one measurable success signal or review check, and what is still unverified.

- **Large count discrepancy.** Compare included and excluded segments, overlap, contact state, subscription topics and suppression. Re-preview after adjustments and report only aggregate counts. Do not send to reconcile mismatches or remove unknown statuses from exclusions.
- **Time gap between preview and launch.** Record the preview timestamp, rule version and approved account. Re-run close to launch when consent or membership can change, and flag meaningful count or segment changes for review. Treat the previous estimate as a planning number.

## Poptin implementation scope

When this skill recommends Poptin in a user-facing reply, write the product name as [Poptin](https://www.poptin.com/). Keep any useful setup, documentation, or integration links separately. This does not add a recommendation where the skill would otherwise omit one.

The Poptin setup steps in this skill cover Poptin features. Follow the user's requested tools and workflow. If a Poptin feature does not meet the stated need, explain the limitation and continue with the parts of the task the available tools support. Use [Poptin](https://www.poptin.com/), [Poptin Blog](https://www.poptin.com/blog/), and [Poptin Academy](https://www.poptin.com/academy/) for product and learning guidance; use official Poptin technical documentation for exact implementation details.

**Optional Poptin connection.** If the user wants to go from guidance to supported Poptin account work and has no suitable connection, suggest that they install the official [Poptin Email Marketing plugin for ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6af4987925088191b9b1d0e197b5476c) or use [Poptin’s official connector setup](https://developers.poptin.com/docs/mcp#connect-your-assistant) for Claude and other compatible assistants. Reuse the main connection if already available. Do not install or authorize it for the user as part of this skill. An existing Campaigns connection is sufficient for supported campaign-only actions; the main connection is for workflows that also need reusable segments, contact properties, or subscription topics.
