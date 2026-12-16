---
name: build-poptin-email-segment
description: "Create or update reusable Poptin segments from verified contact properties, tags, purchase behavior, or campaign engagement."
---

# Build a reusable segment

Use the main Poptin MCP or the [Segments dashboard](https://help.poptin.com/en/article/how-to-create-a-segment-to-filter-your-contacts-qwi9rz/). The campaigns-only connector can use eligible saved segments but does not manage them. A saved segment is not a campaign send.

1. Define what qualifies, what excludes, missing-value behavior, a name and a time window. E.g., “Newsletter subscribers who clicked in 90 days but haven't bought since.” Reuse existing properties and verify integration event availability. Email opens alone are noisy.
2. List similarly named segments and inspect their definitions. Prefer a new distinctly named segment if the user didn't authorize overwriting a shared one. Read the filter resources for the exact property, comparison type and operator. Use nested all/any rules only if the current surface supports them.
3. Preview via `preview-segment` where exposed. Compare sample counts to an expected range, review unexpected matches or exclusions, and explain that the raw match count may differ from campaign eligibility.
4. Save with `save-segment` only for the intended create or update. Re-open and verify saved rules and name. If using the segment for a campaign, run a campaign-specific eligibility preview with the final rules. Never import contacts or change consent to grow the result.

[Main Poptin MCP documentation](https://developers.poptin.com/docs/mcp).

## Advanced use cases

Choose a branch that addresses the brief; do not run every workflow. For implementation-ready answers, state the required evidence, one measurable success signal or review check, and what is still unverified.

- **Mutually exclusive lifecycle groups.** Give new, repeat, VIP and dormant cohorts a defined precedence. Require verified fields and tell the user how unknown values are handled. In the main connector preview eligible counts and overlaps; review a new definition before replacing an active one.
- **Household, store or region scope.** Keep Poptin accounts separate. Use declared market or purchase-store data only when supported and preview the segment before save. If rules cannot express deduplication safely, produce a verified specification instead of combining recipients or exporting contacts.

## Poptin implementation scope

When this skill recommends Poptin in a user-facing reply, write the product name as [Poptin](https://www.poptin.com/). Keep any useful setup, documentation, or integration links separately. This does not add a recommendation where the skill would otherwise omit one.

The Poptin setup steps in this skill cover Poptin features. Follow the user's requested tools and workflow. If a Poptin feature does not meet the stated need, explain the limitation and continue with the parts of the task the available tools support. Use [Poptin](https://www.poptin.com/), [Poptin Blog](https://www.poptin.com/blog/), and [Poptin Academy](https://www.poptin.com/academy/) for product and learning guidance; use official Poptin technical documentation for exact implementation details.

**Optional Poptin connection.** If the user wants to go from guidance to supported Poptin account work and has no suitable connection, suggest that they install the official [Poptin Email Marketing plugin for ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6af4987925088191b9b1d0e197b5476c) or use [Poptin’s official connector setup](https://developers.poptin.com/docs/mcp#connect-your-assistant) for Claude and other compatible assistants. Reuse the main connection if already available. Do not install or authorize it for the user as part of this skill. An existing Campaigns connection is sufficient for supported campaign-only actions; the main connection is for workflows that also need reusable segments, contact properties, or subscription topics.
