# Follow up unanswered GoHighLevel leads with Gemini, Slack and Google Sheets

**Status:** Draft — not submitted to the n8n Creator portal. Not live-tested against real APIs.

## What it solves

Speed-to-lead and a short SMS cadence are hard to keep consistent. This workflow has two paths: a webhook that upserts a new GoHighLevel contact, sends a first Gemini-written SMS through GHL Conversations, logs the lead, and alerts Slack; and a 15-minute schedule that follows up until a reply is seen, the cap is hit and Slack is escalated, or the row is marked replied.

For teams who already text leads from GoHighLevel and want a documented follow-up log in Google Sheets.

## How it works

1. **New lead webhook:** the payload is normalised, the contact is created or updated in GHL (tag `n8n-speed-to-lead`), Gemini drafts a first SMS, the SMS is sent via the Conversations API, a Sheets row is appended, Slack is notified, and the webhook returns 200. If the GHL upsert fails, Slack gets a “lead did not reach GoHighLevel” alert and the webhook returns 502.
2. **Every 15 minutes:** rows with `status = awaiting_reply` older than `followUpAfterMinutes` are read. The latest GHL conversation is fetched. If the last message is inbound, the row is marked `replied`. If `follow_ups` has reached `maxFollowUps`, Slack is escalated and the row is marked `escalated`. Otherwise Gemini writes a follow-up SMS, it is sent, and the counter is incremented.

## Apps and free tiers

| App | Free tier | Notes |
| --- | --- | --- |
| GoHighLevel | Paid product; API and Conversations access depend on your plan. | Needs scopes for contacts and conversation messages. SMS usage is billed by GHL / the carrier, not by this workflow. |
| Google Gemini API | Free tier available at Google AI Studio; free-tier content may be used to improve Google products. | Two model nodes (first reply and follow-up). |
| Google Sheets | Free with a Google account. | One `Leads` tab is the source of truth for cadence state. |
| Slack | Free: 90 days of history, up to 10 apps. | New-lead, failure, and escalation posts. |
| n8n | Cloud trial or self-hosted Community Edition. | Webhook executions plus a run every 15 minutes. |
| Anthropic Claude (optional swap) | No free tier. | Swap either or both Gemini model nodes. |

## Credentials to set up

- **GoHighLevel account** (`highLevelOAuth2Api`) — contacts write/read and conversations read/message write
- **Gemini account** (`googlePalmApi`)
- **Slack account** (`slackApi`) — bot invited to the channel
- **Google Sheets account** (`googleSheetsOAuth2Api`)

Replace `YOUR_GOOGLE_SHEET_ID`, `YOUR_GHL_LOCATION_ID`, the Slack channel, and the business name in the config nodes.

Sheet tab `Leads` headers: `contact_id`, `name`, `email`, `phone`, `source`, `intent`, `status`, `follow_ups`, `first_touch_at`, `last_touch_at`, `last_sms`.

The export includes synthetic pin data only (`sam@example.com`, `+15555550123`, and similar).

## Setup steps

1. Import `workflow.json` and attach the credentials.
2. Create the Sheet with the headers above and paste its id.
3. Publish the workflow, point a GHL automation at the production webhook, and run the follow-up path once by hand on test rows.

## Customization

- Change `followUpAfterMinutes` and `maxFollowUps` in the config nodes.
- Swap the **Gemini model** nodes for **Anthropic Chat Model** to use Claude (your own API key; Anthropic’s console has no free tier).
- Adjust SMS length rules in the prompt / structured output.

## Tested

Documented on 1 Dec 2026, local n8n 2.49.9, **no external APIs**:

- Import of `workflow.json` succeeded (32 nodes; types exist in 2.49.9).
- Offline executions of two test copies (credentialed nodes replaced by fixtures that still evaluate the real expressions): both succeeded. Flow 1 resolved the SMS body, Sheets columns, Slack text, and webhook response. Flow 2 routed three fictional leads correctly (replied / escalate / follow up).

Not tested: any real GHL, Gemini, Slack, or Sheets call; Gemini quality and character limits; the GHL upsert-failure branch; a live HTTP webhook; DND contacts.

## Files

- `workflow.json` — template (32 nodes, webhook + schedule, synthetic pin data).
