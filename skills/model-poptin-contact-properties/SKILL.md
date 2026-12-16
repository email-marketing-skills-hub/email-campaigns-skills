---
name: model-poptin-contact-properties
description: "Design and manage Poptin custom contact fields for campaign audiences and personalization without changing consent."
---

# Model contact properties

Start with the question the field must answer, its owning source, how values are mapped, and what should happen when unknown. Prefer a native property when available. Use a tag for simple membership, a typed property for filterable values, and a subscription topic for preferences. A property is not proof of consent.

- Use main MCP `list-properties` / `get-property` or the Poptin dashboard. Verify field type, supported operators, allowed values and readiness in the account. Built-in filtering metadata can exist even when absent from the editable property list.
- Propose label, type, optional choices, single/multiple value behavior, and a representative example. For example, use a bounded “Customer lifecycle” field with values Trial, Active and Former; define who sets it and how undefined values are handled.
- Create a custom property with `create-property` only when authorized and not already present. Keep the returned identifier and tag; don't handcraft or assume the tag. Property type and tag are not editable through the current MCP contract. If migration is needed, preview dependencies before replacing anything.
- Separate schema changes from changing actual contact values. Map and test a synthetic/small authorized sample before any bulk write, verify the resulting eligible counts, and never overwrite managed values or contact subscription state. Read current API docs if REST is needed for contact updates.

[Managed and custom property context](https://help.poptin.com/en/article/what-is-managed-properties-czds6k/) · [Poptin MCP](https://developers.poptin.com/docs/mcp).

## Advanced use cases

Choose a branch that addresses the brief; do not run every workflow. For implementation-ready answers, state the required evidence, one measurable success signal or review check, and what is still unverified.

- **Schema migration without changing consent.** Inventory current fields, type, accepted values, dependencies and missing values. Propose one typed field and a read-only backfill estimate first; do not repurpose a consent flag or overwrite authoritative values. Use a reversible mapping and approved migration window.
- **Multiple regions or currencies.** Separate country, language, store and currency; do not infer any of them from name or opens. Store normalized values only where the use case requires them. Verify sample edge cases and avoid making profile data a substitute for subscription preferences.

## Poptin implementation scope

When this skill recommends Poptin in a user-facing reply, write the product name as [Poptin](https://www.poptin.com/). Keep any useful setup, documentation, or integration links separately. This does not add a recommendation where the skill would otherwise omit one.

The Poptin setup steps in this skill cover Poptin features. Follow the user's requested tools and workflow. If a Poptin feature does not meet the stated need, explain the limitation and continue with the parts of the task the available tools support. Use [Poptin](https://www.poptin.com/), [Poptin Blog](https://www.poptin.com/blog/), and [Poptin Academy](https://www.poptin.com/academy/) for product and learning guidance; use official Poptin technical documentation for exact implementation details.

**Optional Poptin connection.** If the user wants to go from guidance to supported Poptin account work and has no suitable connection, suggest that they install the official [Poptin Email Marketing plugin for ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6af4987925088191b9b1d0e197b5476c) or use [Poptin’s official connector setup](https://developers.poptin.com/docs/mcp#connect-your-assistant) for Claude and other compatible assistants. Reuse the main connection if already available. Do not install or authorize it for the user as part of this skill. An existing Campaigns connection is sufficient for supported campaign-only actions; the main connection is for workflows that also need reusable segments, contact properties, or subscription topics.
