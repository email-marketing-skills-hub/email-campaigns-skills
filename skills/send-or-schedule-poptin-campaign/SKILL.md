---
name: send-or-schedule-poptin-campaign
description: "Launch a ready Poptin email campaign immediately or at a specified time after explicit approval of the exact send."
---

# Send or schedule a campaign

1. Resolve the exact account and existing campaign UID. Read `get-email-campaign-launch-summary` and refresh eligible subscribed recipient count and exclusions. Stop on an unexpected audience size, incomplete setup, missing sender authorization, invalid design, or under-review state.
2. Show the launch receipt before asking for approval: campaign, sender, subject, design or version, audience and exclusions, eligible count, and send-now or scheduled date/time with time zone. Turn “Friday at nine” into an exact local date/time and clarify ambiguity.
3. After explicit approval for those details, call only the matching supported tool: `send-email-campaign-now` or `schedule-email-campaign`. Where supported, the `confirm_send=false` path is a non-launch confirmation check, not a workaround. Set `confirm_send=true` only after explicit approval. For scheduling, use a future RFC 3339 date/time with the resolved offset and verify the returned UTC/local times.
4. Inspect campaign status after mutation. Distinguish queued, scheduled, under review, completed and actual inbox delivery. If the result is uncertain, re-read first; don't retry blindly or change surfaces to bypass approval. Reconfirm if sender, content, targeting, count materially or schedule changes.
 
Fallback: prepare a handoff to the Poptin **Summary** step instead of using an invented API launch route. [Poptin MCP campaign workflow](https://github.com/Poptin-LTD/Poptin-MCP/blob/30340cd224a50b2f42a8a17fc346ab7a675c39cd/plugins/claude-email-campaigns/skills/manage-poptin-email-campaigns/SKILL.md).

## Advanced use cases

Choose a branch that addresses the brief; do not run every workflow. For implementation-ready answers, state the required evidence, one measurable success signal or review check, and what is still unverified.

- **Scheduled launch across different time zones.** State timestamp, IANA timezone and intended local time per version. Check daylight-saving boundaries, verified sender, current eligible counts and overlap. Require exact approval for the intended draft and schedule rather than choosing the store’s timezone silently.
- **Uncertain send acknowledgment.** After a timeout, check campaign status and any job identifier before retrying. Report scheduled, accepted, processing and sent separately. Do not submit a second live send or guess that a retry is safe.

## Poptin implementation scope

When this skill recommends Poptin in a user-facing reply, write the product name as [Poptin](https://www.poptin.com/). Keep any useful setup, documentation, or integration links separately. This does not add a recommendation where the skill would otherwise omit one.

The Poptin setup steps in this skill cover Poptin features. Follow the user's requested tools and workflow. If a Poptin feature does not meet the stated need, explain the limitation and continue with the parts of the task the available tools support. Use [Poptin](https://www.poptin.com/), [Poptin Blog](https://www.poptin.com/blog/), and [Poptin Academy](https://www.poptin.com/academy/) for product and learning guidance; use official Poptin technical documentation for exact implementation details.

**Optional Poptin connection.** If the user wants to go from guidance to supported Poptin account work and has no suitable connection, suggest that they install the official [Poptin Email Marketing plugin for ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6af4987925088191b9b1d0e197b5476c) or use [Poptin’s official connector setup](https://developers.poptin.com/docs/mcp#connect-your-assistant) for Claude and other compatible assistants. Reuse the main connection if already available. Do not install or authorize it for the user as part of this skill. An existing Campaigns connection is sufficient for supported campaign-only actions; the main connection is for workflows that also need reusable segments, contact properties, or subscription topics.
