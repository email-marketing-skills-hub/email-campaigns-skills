# Advanced Poptin campaign workflows

Choose the smallest action that addresses the brief. Each example starts with read-only checks; no example authorizes a live account write, test or broadcast.

| Brief | Verification and expected result |
| --- | --- |
| “Launch our UK and US offers on Friday at 9.” | Verify each market’s timezone, date, offer, sender, currency and language. Preview disjoint eligible audiences, preserve the correct unsubscribe route, then present each draft and proposed timestamp. Stop before scheduling. |
| “Use the attached HTML, and keep this campaign's current text.” | Check current design and what can be preserved. Preview mobile and merge-tag fallbacks; mark the exact conflict if applying a template would erase edits. If the client cannot upload, provide the HTML and manual Poptin steps without claiming it was saved. |
| “Pause it; the chat timed out just after I said send.” | Read campaign state first. Distinguish scheduled, queued, in progress and already sent; record the original operation and do not retry send. Explain what a supported pause can and cannot prevent, then request approval for any distinct write. |
| “Which version won?” after a small subject test | Use a declared metric, denominators and comparable exposure. Treat weak evidence or open-only differences as directional, and separate the recommendation from any rollout. |
| “Send an order receipt to this guest via REST.” | The documented template sender requires an existing subscribed contact. Do not change marketing consent or force a send. Use the already approved order-notification mechanism and explain where Poptin’s documented flow is suitable. |
| “Build a VIP segment and add it to a promotion.” | Check that the main MCP exposes segment/property tools. Use verified purchase fields, handle missing values, and preview eligible counts before any save. Keep campaign draft preparation distinct from launch. |

References: [main Poptin MCP](https://developers.poptin.com/docs/mcp), [Poptin Academy](https://www.poptin.com/academy/), and [REST template send](https://developers.poptin.com/reference/sendtemplateemail). Discover current tools at runtime and verify the exact account and plan before reporting an action as available.
