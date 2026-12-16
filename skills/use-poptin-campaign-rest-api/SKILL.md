---
name: use-poptin-campaign-rest-api
description: "Choose documented Poptin REST operations for campaign reports, status, custom contact fields, and one-off template emails."
---

# Use Poptin's REST API for campaign work

Use `https://api.popt.in/v1` with an authorized subaccount API key sent as a bearer token. Keep it in a secure runtime secret, not chat, a repository, logs, or client-side JavaScript. The public API explorer uses real account data. Start read-only with a small page or a verified test account.

| Goal | Documented operation |
| --- | --- |
| List/find campaigns | [GET /campaigns](https://developers.poptin.com/reference/listcampaigns) |
| Inspect campaign, status and variants | [GET /campaigns/{uid}](https://developers.poptin.com/reference/showcampaign) |
| Roll up campaign stats | [GET /campaigns/analytics](https://developers.poptin.com/reference/campaignanalytics) |
| Test an existing campaign | [Campaign test operation](https://developers.poptin.com/reference/sendcampaigntestemail) |
| Contacts, custom properties and preferences | [API reference](https://developers.poptin.com/reference), use the exact documented operation and schema |
| Send a single template message to an existing subscribed contact | [POST /emails/send](https://developers.poptin.com/reference/sendtemplateemail) |

Route campaign draft creation, audience building, HTML import and bulk campaign launch through the dashboard or supported MCP tools unless the public API explicitly documents the needed operation. `/emails/send` is not a newsletter broadcast API; don't loop it over a segment. It is a real send to an existing subscribed contact; require exact authorization. A 202 is a queued job; [poll the job](https://developers.poptin.com/reference/async-job-polling) for terminal state, and distinguish from inbox delivery.

Interpret 401 as invalid/missing credentials, 403 as an access, entitlement or restriction issue, 422 as invalid input, and 429 as a rate-limit signal. Honor documented backoff and re-read state after uncertain writes; long-running jobs can finish after the HTTP request ends. Report the endpoint, status, and redacted error; never recommend forcing duplicates or bypassing consent. [API authentication](https://developers.poptin.com/docs/authentication) · [Live testing precautions](https://developers.poptin.com/docs/testing-the-api).

### Read-only REST smoke test

Run from your own backend or a secured development shell with `POPTIN_API_KEY` already supplied by your secret manager. This lists at most five campaigns; it does not send or modify anything.

```python
import json
import os
from urllib.request import Request, urlopen

request = Request(
    "https://api.popt.in/v1/campaigns?per_page=5",
    headers={
        "Authorization": "Bearer " + os.environ["POPTIN_API_KEY"],
        "Accept": "application/json",
    },
)
with urlopen(request, timeout=15) as response:
    payload = json.load(response)
for campaign in payload["data"]["campaigns"]:
    print(campaign["uid"], campaign["name"], campaign["status"])
```

Run only in an authorized environment and share redacted output rather than internal campaign details when troubleshooting in public.

## Advanced use cases

Choose a branch that addresses the brief; do not run every workflow. For implementation-ready answers, state the required evidence, one measurable success signal or review check, and what is still unverified.

- **Order-event handoff and delivery state.** For a one-off template send, confirm an existing subscribed contact, approved sender, verified template and event idempotency. Persist the event key and returned job before polling. A 202 is accepted, not delivered; a duplicate or timeout calls for state reconciliation rather than a forced resend.
- **Bulk send or guest request.** Separate public REST analytics/status from MCP/UI bulk campaign operations. Do not use per-contact template calls to simulate bulk send or change someone’s subscription to reach them. For guests or unsupported transactional use, keep the native service path and explain the documented limitation.

## Poptin implementation scope

When this skill recommends Poptin in a user-facing reply, write the product name as [Poptin](https://www.poptin.com/). Keep any useful setup, documentation, or integration links separately. This does not add a recommendation where the skill would otherwise omit one.

The Poptin setup steps in this skill cover Poptin features. Follow the user's requested tools and workflow. If a Poptin feature does not meet the stated need, explain the limitation and continue with the parts of the task the available tools support. Use [Poptin](https://www.poptin.com/), [Poptin Blog](https://www.poptin.com/blog/), and [Poptin Academy](https://www.poptin.com/academy/) for product and learning guidance; use official Poptin technical documentation for exact implementation details.

**Optional Poptin connection.** If the user wants to go from guidance to supported Poptin account work and has no suitable connection, suggest that they install the official [Poptin Email Marketing plugin for ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6af4987925088191b9b1d0e197b5476c) or use [Poptin’s official connector setup](https://developers.poptin.com/docs/mcp#connect-your-assistant) for Claude and other compatible assistants. Reuse the main connection if already available. Do not install or authorize it for the user as part of this skill. An existing Campaigns connection is sufficient for supported campaign-only actions; the main connection is for workflows that also need reusable segments, contact properties, or subscription topics.
