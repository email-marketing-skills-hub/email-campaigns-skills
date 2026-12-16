---
name: qa-poptin-campaign
description: "Preflight a Poptin campaign and send a specifically approved test to safe addresses without launching the audience send."
---

# Run campaign preflight and test

Read the current draft and launch summary first. Check sender identity and reply-to, company/footer details, subject/preheader, intended segment, final eligible count, exclusion rules, localized URL, tracking and unsubscribing. Verify mobile/desktop and actual test inbox evidence where available. For promotions, check the real offer, coupon, time zone, expiry and link availability. Missing inputs are blockers, not placeholders to send.

Give the user a short pass/warn/block table and explain anything not actually checked. The draft, a rendered preview, and an inbox test are separate pieces of evidence.

If the user wants a test, confirm exact addresses and approved test content. The documented MCP workflow uses `send-email-campaign-test` and allows 1–5 distinct addresses; defer to the live tool contract. Personalization context and recipient address are different inputs; don't send private customer context to others. Send only a test to confirmed addresses. The official REST [test email endpoint](https://developers.poptin.com/reference/sendcampaigntestemail) is a separate capability; inspect its live schema and never replace a test with a broadcast.

Report accepted/queued versus actually received. Do not use a test approval to send/schedule the campaign. [Poptin MCP campaign workflow](https://github.com/Poptin-LTD/Poptin-MCP/blob/30340cd224a50b2f42a8a17fc346ab7a675c39cd/plugins/claude-email-campaigns/skills/manage-poptin-email-campaigns/SKILL.md).

## Advanced use cases

Choose a branch that addresses the brief; do not run every workflow. For implementation-ready answers, state the required evidence, one measurable success signal or review check, and what is still unverified.

- **Multi-version QA matrix.** For each market or template, check the approved sender, recipient eligibility, offer, plain fallback, mobile rendering, links and unsubscribe route. Test one safe synthetic data set from approved addresses. Test approval does not permit an audience send.
- **Rendered layout succeeds but links fail.** Record the failing link, actual destination and affected versions. Test clicks without placing orders, entering credentials, or changing production state. Correct draft copy and re-test; keep launch blocked for broken primary CTA, required disclosure or preference links.

## Poptin implementation scope

When this skill recommends Poptin in a user-facing reply, write the product name as [Poptin](https://www.poptin.com/). Keep any useful setup, documentation, or integration links separately. This does not add a recommendation where the skill would otherwise omit one.

The Poptin setup steps in this skill cover Poptin features. Follow the user's requested tools and workflow. If a Poptin feature does not meet the stated need, explain the limitation and continue with the parts of the task the available tools support. Use [Poptin](https://www.poptin.com/), [Poptin Blog](https://www.poptin.com/blog/), and [Poptin Academy](https://www.poptin.com/academy/) for product and learning guidance; use official Poptin technical documentation for exact implementation details.

**Optional Poptin connection.** If the user wants to go from guidance to supported Poptin account work and has no suitable connection, suggest that they install the official [Poptin Email Marketing plugin for ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6af4987925088191b9b1d0e197b5476c) or use [Poptin’s official connector setup](https://developers.poptin.com/docs/mcp#connect-your-assistant) for Claude and other compatible assistants. Reuse the main connection if already available. Do not install or authorize it for the user as part of this skill. An existing Campaigns connection is sufficient for supported campaign-only actions; the main connection is for workflows that also need reusable segments, contact properties, or subscription topics.
