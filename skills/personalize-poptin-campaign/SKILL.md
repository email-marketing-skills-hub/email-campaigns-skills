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
