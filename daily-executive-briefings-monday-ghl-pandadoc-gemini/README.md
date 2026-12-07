# Send daily executive briefings from Monday.com, GoHighLevel and PandaDoc with Gemini

**Status:** Published on the n8n template library as [template 21040](https://n8n.io/workflows/21040).

This export was taken from the public library copy and sanitized (instance metadata, webhook IDs, and credential IDs removed). There is no separate live-test write-up in the local project folders for this template.

## What it solves

Leaders often check three tools each morning: tasks, pipeline, and proposals. This workflow runs daily at 08:00, pulls recent records from Monday.com, GoHighLevel, and PandaDoc, computes a short set of metrics, has Gemini write a three-paragraph briefing, and delivers it to Slack, Microsoft Outlook, and a Monday.com dashboard board.

## How it works

1. Schedule trigger: every day at 08:00 (workflow time zone).
2. Config is loaded (board IDs, column IDs, GHL location, thresholds, Slack channel, Outlook recipient).
3. The latest 100 Monday tasks, 100 GHL contacts, and 100 PandaDoc documents are fetched.
4. Code aggregates completion and overdue counts, lead totals and hot/warm/new counts, estimated pipeline value, proposal status totals, and simple anomaly flags.
5. Gemini writes a short executive summary with a red/yellow/green status and one priority action.
6. The briefing is formatted and posted to Slack, emailed via Microsoft Graph (Outlook), and stored as a new Monday dashboard item.

## Apps and free tiers

| App | Free tier | Notes |
| --- | --- | --- |
| Monday.com | Free plan exists, with **200 API calls/day**. | Two boards are read/written (tasks + dashboard). Stay inside the daily cap on Free. |
| GoHighLevel | Paid product; API access depends on your plan. | Contacts are read, not written. |
| PandaDoc | A free or trial plan may exist; API access is typically on paid plans. Confirm on PandaDoc’s pricing and API docs. | Documents are listed, not sent. |
| Google Gemini API | Free tier available at Google AI Studio; free-tier content may be used to improve Google products. | One briefing write per run. |
| Slack | Free: 90 days of history, up to 10 apps. | One management-channel post per day. |
| Microsoft Outlook | A Microsoft 365 / Outlook account is required for Graph `sendMail`. Personal Outlook.com access depends on the app registration. | One email per run. |
| n8n | Cloud trial or self-hosted Community Edition. | One scheduled run per day. |
| Anthropic Claude (optional swap) | No free tier. | Swap the Gemini model if you prefer Claude. |

## Credentials to set up

- HTTP Header Auth for Monday.com, GoHighLevel (`Authorization: Bearer YOUR_GHL_TOKEN`), and PandaDoc
- **Gemini account** (`googlePalmApi`)
- **Slack account**
- **Microsoft Outlook account** (`microsoftOutlookOAuth2Api`) on the send-mail request

In **Workflow Configuration**, replace `YOUR_MONDAY_TASKS_BOARD_ID`, `YOUR_MONDAY_DASHBOARD_BOARD_ID`, `YOUR_GHL_LOCATION_ID`, `YOUR_SLACK_CHANNEL_ID`, and `user@example.com`, plus column IDs and thresholds.

## Setup steps

1. Import `workflow.json` and attach the credentials.
2. Fill every placeholder in the configuration node.
3. Set the workflow time zone so 08:00 is the morning you want.
4. Run once by hand and read the Slack / Outlook / Monday outputs before enabling the schedule.

## Customization

- Change which metrics are computed in the aggregate code node, and the Gemini prompt for tone and length.
- Swap the **Gemini Chat Model** for **Anthropic Chat Model** to use Claude (your own API key; Anthropic’s console has no free tier).
- Drop Outlook or the Monday dashboard node if you only want Slack.

## Tested

No local live-test log is included for this published template. Confirm behaviour with your own boards and a non-production mailbox.

## Files

- `workflow.json` — sanitized library export (17 nodes).
