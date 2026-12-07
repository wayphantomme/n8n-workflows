# Score and route GoHighLevel leads with Gemini, Slack, and Monday.com

**Status:** Published on the n8n template library as [template 20866](https://n8n.io/workflows/20866).

This export was taken from the public library copy and sanitized (instance metadata, webhook IDs, and credential IDs removed). There is no separate live-test write-up in the local project folders for this template; treat the library listing as the source of truth for its published status.

## What it solves

New or updated GoHighLevel leads need a consistent first sort. This workflow receives a GHL webhook, scores the lead 1–10 with Gemini, assigns a Hot / Warm / Cold tier, notifies Slack, applies GHL tags, and creates a Monday.com item for hot leads.

For teams who already capture leads in GoHighLevel and want scoring plus a visible follow-up task, without sending messages to the lead.

## How it works

1. A POST webhook from GoHighLevel (contact created or pipeline stage changed) is accepted and immediately answered with “OK”.
2. Config is loaded (Slack channel IDs, Monday board and status values, company name) and lead fields are normalised.
3. Gemini returns a strict JSON score (1–10), reasoning, and a recommended next step.
4. The score is clamped and mapped to Hot, Warm, or Cold.
5. Hot: urgent Slack alert, hot/priority tags on the GHL contact, and a new Monday.com item.
6. Warm: Slack nurture notice and warm tags.
7. Cold: cold/low-priority tags only.

## Apps and free tiers

| App | Free tier | Notes |
| --- | --- | --- |
| GoHighLevel | No full free CRM plan comparable to a personal Gmail account. Starter plans are paid; confirm current pricing on GoHighLevel’s site. API access depends on your plan. | You need permission to fire a workflow webhook and to add tags via the API. |
| Google Gemini API | Free tier available at Google AI Studio; free-tier content may be used to improve Google products. | Used only to score the normalised lead profile. |
| Slack | Free: 90 days of history, up to 10 apps, unlimited channels. | Separate channels can be set for hot and warm leads. |
| Monday.com | Free plan exists (limited seats, boards, and **200 API calls/day**). | One item create per hot lead. |
| n8n | Cloud trial or self-hosted Community Edition. | One execution per webhook. |
| Anthropic Claude (optional swap) | No free tier. | Swap the Gemini chat model if you prefer Claude. |

## Credentials to set up

- **Gemini account** (`googlePalmApi`)
- HTTP Header Auth for GoHighLevel (`Authorization: Bearer YOUR_GHL_TOKEN`) on the tag-update requests
- HTTP Header Auth for Monday.com (`Authorization: YOUR_MONDAY_TOKEN`) on the item-create request
- **Slack account** on the hot and warm notification nodes

In **Workflow Configuration**, replace `YOUR_SLACK_CHANNEL_ID_FOR_HOT_LEADS`, `YOUR_SLACK_CHANNEL_ID_FOR_WARM_LEADS`, `YOUR_MONDAY_BOARD_ID`, and the status column / label.

## Setup steps

1. Import `workflow.json` and attach the credentials.
2. Fill the configuration node.
3. Publish the workflow and paste the production webhook URL into a GoHighLevel automation (contact created and/or pipeline stage changed).
4. Send a test contact with fictional data before using it on live leads.

## Customization

- Change score thresholds and tag names in the parse / route steps.
- Swap the **Gemini Chat Model** for **Anthropic Chat Model** to use Claude (your own API key; Anthropic’s console has no free tier).
- Add or remove the Monday.com step if you only want Slack + GHL tags.

## Tested

No local live-test log is included for this published template. Confirm behaviour on your own GHL sub-account with sample leads.

## Files

- `workflow.json` — sanitized library export (18 nodes).
