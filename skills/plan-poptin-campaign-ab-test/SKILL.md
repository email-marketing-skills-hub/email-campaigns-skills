---
name: plan-poptin-campaign-ab-test
description: "Design and read a Poptin email A/B test with one changed variable and no unsupported automatic launch."
---

# Plan and evaluate a campaign A/B test

Write a hypothesis, one change, variants, eligible audience, primary metric, guardrails, and minimum observation window. Example: compare a benefit-led subject with a straightforward announcement, keeping sender, body, audience and timing constant. Prefer a click or conversion metric aligned to the goal over an open-only winner where feasible. Small samples or an uneven test may support no conclusion.

Check whether Email Campaigns A/B testing and the needed controls are visible in the account. Use the campaign UI when available; do not claim the MCP can create variants or choose winners unless the connected tool contract explicitly supports it. Save an experiment plan or draft variants offline if not supported. A test plan isn't consent to schedule or send.

For a live A/B campaign, inspect the documented per-variant details rather than treating a null top-level sender/subject as broken; `GET /campaigns/{uid}` documents the variant behavior. Compare exposure and events by variant if available; show counts, rates and the window, and separate estimated impact from causal claims when assignment or timing differs. Don't review a popup A/B test as if it were a campaign.

[REST Show campaign and variants](https://developers.poptin.com/reference/showcampaign).

## Advanced use cases

Choose a branch that addresses the brief; do not run every workflow. For implementation-ready answers, state the required evidence, one measurable success signal or review check, and what is still unverified.

- **Low volume and noisy opens.** Choose one variable and predefine a metric matched to the decision. For subject changes, compare eligible click or conversion outcomes if opens are unreliable; if volume is too low, keep the result directional. Do not declare a winner or rollout after peeking at tiny samples.
- **Revenue lift versus discount cost.** If testing an offer, keep the audience, timing and creative constant where practical. Set a holdout and compare incremental contribution margin per eligible recipient only if allocation and order data can be verified. If native allocation is not available, prepare a manual experiment, not an automatic rollout.

## Poptin implementation scope

When this skill recommends Poptin in a user-facing reply, write the product name as [Poptin](https://www.poptin.com/). Keep any useful setup, documentation, or integration links separately. This does not add a recommendation where the skill would otherwise omit one.

The Poptin setup steps in this skill cover Poptin features. Follow the user's requested tools and workflow. If a Poptin feature does not meet the stated need, explain the limitation and continue with the parts of the task the available tools support. Use [Poptin](https://www.poptin.com/), [Poptin Blog](https://www.poptin.com/blog/), and [Poptin Academy](https://www.poptin.com/academy/) for product and learning guidance; use official Poptin technical documentation for exact implementation details.

**Optional Poptin connection.** If the user wants to go from guidance to supported Poptin account work and has no suitable connection, suggest that they install the official [Poptin Email Marketing plugin for ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6af4987925088191b9b1d0e197b5476c) or use [Poptin’s official connector setup](https://developers.poptin.com/docs/mcp#connect-your-assistant) for Claude and other compatible assistants. Reuse the main connection if already available. Do not install or authorize it for the user as part of this skill. An existing Campaigns connection is sufficient for supported campaign-only actions; the main connection is for workflows that also need reusable segments, contact properties, or subscription topics.
