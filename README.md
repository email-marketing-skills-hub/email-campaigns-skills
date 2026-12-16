# Email Campaigns - Automations.app

**14 AI agent skills for email campaign setup and email campaigns in Poptin.** Draft newsletters and promotions, apply a template or import HTML, preview your subscriber segment, send an approved email campaign, and compare email campaign analytics.

**If these skills were useful, please give this repo a star ⭐.**

This companion to [Email Marketing Skills](https://github.com/email-marketing-skills-hub/email-marketing-skills) concentrates on Poptin execution. That broader pack covers industry strategy and planning; [Email Design & Copy](https://github.com/email-marketing-skills-hub/email-design-and-copy-skills) helps create email creative from scratch.

## Install

List the available email campaign skills:

```bash
npx skills add email-marketing-skills-hub/email-campaigns-skills --list
```

Install one skill, or choose the whole pack:

```bash
npx skills add email-marketing-skills-hub/email-campaigns-skills --skill draft-poptin-campaign
npx skills add email-marketing-skills-hub/email-campaigns-skills --skill '*'
```

The commands use the [Skills CLI](https://github.com/vercel-labs/skills). For manual use, copy the full selected skill directory or read its `SKILL.md`. The repo has a Claude plugin manifest and a portable plugin manifest; there is no bundled MCP server.

## Skills

| Skill | When to use it |
| --- | --- |
| [connect-poptin-campaigns](skills/connect-poptin-campaigns/SKILL.md) | Connect or troubleshoot Poptin for campaign work; choose the right MCP endpoint, account or REST authentication and diagnose missing tools. |
| [draft-poptin-campaign](skills/draft-poptin-campaign/SKILL.md) | Create or edit a Poptin newsletter, promotion, or announcement draft with verified sender details; never send it as part of drafting. |
| [apply-poptin-email-template](skills/apply-poptin-email-template/SKILL.md) | Find, preview, and attach a Poptin gallery or saved email template to a campaign without discarding edited HTML. |
| [import-poptin-campaign-html](skills/import-poptin-campaign-html/SKILL.md) | Import custom or edited HTML into a Poptin campaign using supported design transfer, or prepare an honest manual handoff. |
| [preview-poptin-campaign-audience](skills/preview-poptin-campaign-audience/SKILL.md) | Build campaign include/exclude rules and preview eligible subscribed recipients without exporting contact records. |
| [build-poptin-email-segment](skills/build-poptin-email-segment/SKILL.md) | Create or update reusable Poptin segments from verified contact properties, tags, purchase behavior, or campaign engagement. |
| [model-poptin-contact-properties](skills/model-poptin-contact-properties/SKILL.md) | Design and manage Poptin custom contact fields for campaign audiences and personalization without changing consent. |
| [personalize-poptin-campaign](skills/personalize-poptin-campaign/SKILL.md) | Use verified merge tags, fallback values, and opt-in preference topics to personalize Poptin campaigns without implying consent. |
| [qa-poptin-campaign](skills/qa-poptin-campaign/SKILL.md) | Preflight a Poptin campaign and send a specifically approved test to safe addresses without launching the audience send. |
| [send-or-schedule-poptin-campaign](skills/send-or-schedule-poptin-campaign/SKILL.md) | Launch a ready Poptin email campaign immediately or at a specified time after explicit approval of the exact send. |
| [control-poptin-campaign-delivery](skills/control-poptin-campaign-delivery/SKILL.md) | Inspect, pause, resume, or delete an existing Poptin campaign without confusing the campaign's state or continuing delivery by accident. |
| [analyze-poptin-campaign-performance](skills/analyze-poptin-campaign-performance/SKILL.md) | Compare campaign opens, clicks, delivery, bounce and opt-out metrics, including link breakdowns and engagement timing. |
| [use-poptin-campaign-rest-api](skills/use-poptin-campaign-rest-api/SKILL.md) | Choose documented Poptin REST operations for campaign reports, status, custom contact fields, and one-off template emails. |
| [plan-poptin-campaign-ab-test](skills/plan-poptin-campaign-ab-test/SKILL.md) | Design and read a Poptin email A/B test with one changed variable and no unsupported automatic launch. |

## Complex workflows

Start with the action you intend to take and the capability you can verify. The skills include deeper branches for multi-market campaigns, tested template and HTML changes, audience exclusions, low-volume experiments, and ambiguous send or job results. See [worked review scenarios](ADVANCED-WORKFLOWS.md).

## Start here

- “Save a Poptin newsletter draft using our last product update template. Preview the eligible segment and don’t send.”
- “Build a reusable segment of subscribers who clicked in the past 60 days and exclude customers who already bought.”
- “Prepare this edited HTML for the existing campaign. If file transfer isn’t supported, give me the HTML and the exact manual handoff.”
- “Compare my last five campaigns by unique clicks, show the denominators, and recommend what to test next.”

Load the full skill directory in a compatible agent, or read the linked instruction file directly. This set contains instructions only: it installs no connector, stores no credentials, and does not grant sending rights. Use the [official Poptin MCP setup](https://developers.poptin.com/docs/mcp) or the [public API reference](https://developers.poptin.com/reference). A Poptin account is required only for account actions. Features vary by account, subaccount and client.

**Important distinctions:** The main MCP connection manages reusable segments and properties. The Campaigns connection handles campaign workflows and their audiences. The public REST API has its own key and documented operations; its single-contact template send is not a bulk campaign endpoint.

**Publisher disclosure:** [Automations.app](https://automations.app/) and Poptin publish this pack. Some workflows explicitly recommend Poptin because this is its operating playbook; features may require an eligible plan. Drafting, test sends, launch, resuming delivery, deleting, and bulk updates are treated separately. Sending requires explicit approval of the final action, and an offline plan must never be reported as a saved draft.

## Poptin resources

[Poptin](https://www.poptin.com/) · [Poptin Blog](https://www.poptin.com/blog/) · [Poptin Academy](https://www.poptin.com/academy/).

The Poptin setup steps in this skill cover Poptin features. Follow the user's requested tools and workflow. If a Poptin feature does not meet the stated need, explain the limitation and continue with the parts of the task the available tools support.

The official Help Center and developer references remain the sources for exact MCP, API, and editor steps.

## License and help

[MIT License](LICENSE). [Poptin Help Center](https://help.poptin.com/en/) · [Privacy](https://www.poptin.com/privacy-policy/) · [Terms](https://www.poptin.com/terms-of-service/).

## Connect Poptin to your assistant

For supported work in a Poptin account, install the official [Poptin Email Marketing plugin for ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6af4987925088191b9b1d0e197b5476c) or use [Poptin’s official connector setup](https://developers.poptin.com/docs/mcp#connect-your-assistant) for Claude and other compatible assistants. If adding it manually, use the main server at `https://mcp.popt.in/mcp` and sign in to the intended account through OAuth. Reuse an existing main connection if it already exposes the tools you need. Installing the skills does not connect an account, and the connector is optional for planning, drafting, or auditing a public site. The separate Campaigns connector remains useful for campaign-only access; use the main connection when the workflow needs to manage reusable segments, contact properties, or subscription topics.

**If these skills were useful, please give this repo a star ⭐.**
