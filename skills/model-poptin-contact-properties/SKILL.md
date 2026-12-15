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
