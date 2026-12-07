# Create Monday.com tasks from Fireflies transcripts with Gemini and Slack

**Status:** Published on the n8n template library as [template 20797](https://n8n.io/workflows/20797).

This export was taken from the public library copy and sanitized (instance metadata, webhook IDs, and credential IDs removed; the public library title is used). There is no separate live-test write-up in the local project folders for this template.

## What it solves

Action items from meeting transcripts often never become tasks. When Fireflies finishes a transcript, this workflow fetches it, has Gemini extract structured action items, creates a Monday.com item per task, and posts a recap to Slack.

For teams who already record in Fireflies and track work on Monday.com.

## How it works

1. Fireflies POSTs when a transcript is ready; the workflow answers OK immediately.
2. The Fireflies GraphQL API is queried for title, date, summary, and detected action items.
3. Gemini returns a JSON array of tasks (title, assignee, deadline, priority, notes).
4. Each task is created on a Monday.com board (deadlines and notes mapped to columns).
5. A formatted recap of the new items is posted to Slack.

## Apps and free tiers

| App | Free tier | Notes |
| --- | --- | --- |
| Fireflies.ai | A free plan exists; API / webhook access can depend on plan. Confirm on Fireflies’ pricing and API docs. | The workflow needs a transcript-ready webhook and an API key. |
| Google Gemini API | Free tier available at Google AI Studio; free-tier content may be used to improve Google products. | Used to structure action items. |
| Monday.com | Free plan exists, with **200 API calls/day**. | One API call per created task, plus the transcript fetch is on Fireflies. |
| Slack | Free: 90 days of history, up to 10 apps. | One recap per meeting. |
| n8n | Cloud trial or self-hosted Community Edition. | One execution per transcript. |
| Anthropic Claude (optional swap) | No free tier. | Swap the Gemini model if you prefer Claude. |

## Credentials to set up

- HTTP Header Auth for Fireflies (`Authorization: Bearer YOUR_API_KEY`)
- **Gemini account** (`googlePalmApi`)
- HTTP Header Auth for Monday.com (`Authorization: YOUR_MONDAY_TOKEN`)
- **Slack account**

In **Workflow Configuration**, set `YOUR_MONDAY_BOARD_ID`, column IDs (`status`, `date4`, `text` by default — change them to match your board), and `YOUR_SLACK_CHANNEL_ID`.

## Setup steps

1. Import `workflow.json` and attach the credentials.
2. Align Monday column IDs with your board.
3. Publish the workflow and set the Fireflies webhook to the production URL.
4. Test with a short internal recording before using it on client calls.

## Customization

- Edit the Gemini prompt for your task naming.
- Swap the **Gemini Flash** model node for **Anthropic Chat Model** to use Claude (your own API key; Anthropic’s console has no free tier).
- Route high-priority tasks to a different group or owner in Monday.com.

## Tested

No local live-test log is included for this published template. Confirm behaviour with a sample Fireflies transcript.

## Files

- `workflow.json` — sanitized library export (14 nodes).
