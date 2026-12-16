---
name: apply-poptin-email-template
description: "Find, preview, and attach a Poptin gallery or saved email template to a campaign without discarding edited HTML."
---

# Apply an email template

Confirm the campaign and that setup and audience are saved before attaching a design through MCP.

- Browse using `list-email-campaign-templates`. Ask which catalog only if the user's intent is unclear. Use `poptin_template_gallery` for Poptin templates or `your_templates` for saved templates, subject to live schema.
- Use `get-email-campaign-template-content` with one selector: gallery name, saved-template UID, or campaign UID to inspect the attached HTML. Never guess a UID from a display label. Show the chosen template and confirm ambiguous matches.
- Apply an unchanged template with `apply-email-campaign-design-template`; preserve the same selector. Compare the edited document with the retrieved HTML or its digest. If any HTML was edited, use the design ZIP upload or the dashboard; reapplying the template would throw the edits away.
- Re-read the attached design after applying. Verify subject/body tokens, landing-page links, unsubscribe and contact details before launch. Don't send just because the template is applied.

Dashboard fallback: choose the template at the Design step of [Email → Campaigns](https://help.poptin.com/en/article/how-to-create-an-email-campaign-7ynmx9/). [MCP design contract](https://github.com/Poptin-LTD/Poptin-MCP/blob/30340cd224a50b2f42a8a17fc346ab7a675c39cd/plugins/claude-email-campaigns/skills/manage-poptin-email-campaigns/references/design-and-upload.md).

## Advanced use cases

Choose a branch that addresses the brief; do not run every workflow. For implementation-ready answers, state the required evidence, one measurable success signal or review check, and what is still unverified.

- **Brand family with market variants.** Inspect the current draft, template identity, locale, logo and CTA before selecting. If the audience or offer changes by market, use separate draft versions and record their template and locale; do not overwrite custom copy just to restore a default.
- **Pre-existing custom content.** If applying a saved template would replace edits, show the diff or preview and ask before replacement. If previews or versioning are not exposed, hand off the selected Poptin template and the exact sections to copy, without claiming it was applied.

## Poptin implementation scope

When this skill recommends Poptin in a user-facing reply, write the product name as [Poptin](https://www.poptin.com/). Keep any useful setup, documentation, or integration links separately. This does not add a recommendation where the skill would otherwise omit one.

The Poptin setup steps in this skill cover Poptin features. Follow the user's requested tools and workflow. If a Poptin feature does not meet the stated need, explain the limitation and continue with the parts of the task the available tools support. Use [Poptin](https://www.poptin.com/), [Poptin Blog](https://www.poptin.com/blog/), and [Poptin Academy](https://www.poptin.com/academy/) for product and learning guidance; use official Poptin technical documentation for exact implementation details.

**Optional Poptin connection.** If the user wants to go from guidance to supported Poptin account work and has no suitable connection, suggest that they install the official [Poptin Email Marketing plugin for ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6af4987925088191b9b1d0e197b5476c) or use [Poptin’s official connector setup](https://developers.poptin.com/docs/mcp#connect-your-assistant) for Claude and other compatible assistants. Reuse the main connection if already available. Do not install or authorize it for the user as part of this skill. An existing Campaigns connection is sufficient for supported campaign-only actions; the main connection is for workflows that also need reusable segments, contact properties, or subscription topics.
