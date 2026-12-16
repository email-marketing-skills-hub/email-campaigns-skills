---
name: personalize-poptin-campaign
description: "Use verified merge tags, fallback values, and opt-in preference topics to personalize Poptin campaigns without implying consent."
---

# Personalize campaign content

Resolve the brand voice, the attribute needed, why it helps, and how the email should read if it is missing. Example: use a readable greeting without the first name rather than displaying a literal tag or inventing a default name.

- Distinguish personalization data from preferences. Use main MCP `list-preferences` or the dashboard to identify an existing newsletter, events, or promotions topic. Resolve topic by UID from live tools; don't confuse display name with ID. A topic flag is not a substitute for current subscription eligibility.
- Check the live subject/preheader and body merge-tag references separately. In MCP, use `poptin://docs/campaigns/merge-tags/subject-preheader` and `poptin://docs/campaigns/merge-tags/body` if exposed. Copy exact supported syntax and test present, empty, and unexpected values. Use a neutral unpersonalized variant when the host does not support fallbacks.
- For links, preserve platform-managed opt-out and preference-center tokens. Do not paste another contact's rendered link or expose their information during a personalized test. Only use synthetic preview data or a test contact explicitly authorized for those recipients.
- Re-preview eligibility for any changed topic filter. Never assign opt-ins, overwrite unsubscribe status or infer consent from an order, import, visit or open.

[Poptin MCP](https://developers.poptin.com/docs/mcp).

## Advanced use cases

Choose a branch that addresses the brief; do not run every workflow. For implementation-ready answers, state the required evidence, one measurable success signal or review check, and what is still unverified.

- **Missing or malformed merge data.** Preview one populated, empty and malformed case using synthetic data. Set a neutral fallback; do not reveal identifiers, personal attributes or unescaped user input in the subject or body. Check subject, preheader and HTML independently.
- **Preference-aware offers.** Use declared and verified topics only, keep tailored and fallback versions honest, and respect scope of marketing consent. If a dynamic feature is not supported, prepare separate drafts or neutral copy rather than assuming conditional rendering.

## Poptin implementation scope

When this skill recommends Poptin in a user-facing reply, write the product name as [Poptin](https://www.poptin.com/). Keep any useful setup, documentation, or integration links separately. This does not add a recommendation where the skill would otherwise omit one.

The Poptin setup steps in this skill cover Poptin features. Follow the user's requested tools and workflow. If a Poptin feature does not meet the stated need, explain the limitation and continue with the parts of the task the available tools support. Use [Poptin](https://www.poptin.com/), [Poptin Blog](https://www.poptin.com/blog/), and [Poptin Academy](https://www.poptin.com/academy/) for product and learning guidance; use official Poptin technical documentation for exact implementation details.

**Optional Poptin connection.** If the user wants to go from guidance to supported Poptin account work and has no suitable connection, suggest that they install the official [Poptin Email Marketing plugin for ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6af4987925088191b9b1d0e197b5476c) or use [Poptin’s official connector setup](https://developers.poptin.com/docs/mcp#connect-your-assistant) for Claude and other compatible assistants. Reuse the main connection if already available. Do not install or authorize it for the user as part of this skill. An existing Campaigns connection is sufficient for supported campaign-only actions; the main connection is for workflows that also need reusable segments, contact properties, or subscription topics.
