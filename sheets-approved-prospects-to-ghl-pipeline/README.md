# Push approved Google Sheets prospects into GoHighLevel pipelines with Gemini call prep

**Status:** Draft — not submitted to the n8n Creator portal. Not live-tested against real APIs.

## What it solves

Outbound prospects often sit in a sheet until someone copies them into the CRM. This workflow reads rows marked `review_status = approved`, has Gemini write a short opener and call-prep note, creates or updates a GoHighLevel contact, creates an opportunity on a chosen pipeline, adds a call task, and writes the GHL ids back to the sheet. A Slack summary is posted at the end of the batch (or the row is marked as an error).

It covers the “human-approved sheet → GHL contact + opportunity + task” step only. It does not enrich leads or run a drip.

## How it works

1. Schedule trigger every 30 minutes.
2. Config is applied (sheet id, pipeline id, batch size, Slack channel).
3. Approved rows with an empty `ghl_status` and a valid email are kept, capped at `batchSize`.
4. Gemini writes an opener and call-prep notes from the row fields.
5. A GHL contact is created or updated, an opportunity is created, and a call task is created.
6. The row is marked pushed (or error) and a Slack summary is posted.

## Apps and free tiers

| App | Free tier | Notes |
| --- | --- | --- |
| Google Sheets | Free with a Google account. API use is no extra cost. | One read and one write per batch / row update. |
| Google Gemini API | Free tier available at Google AI Studio; free-tier content may be used to improve Google products. | One call per prospect in the batch. |
| GoHighLevel | Paid product; API access depends on your plan. | Contact, opportunity, and task writes. |
| Slack | Free: 90 days of history, up to 10 apps. | One summary per run. |
| n8n | Cloud trial or self-hosted Community Edition. | One run every 30 minutes. |
| Anthropic Claude (optional swap) | No free tier. | Swap the Gemini model if you prefer Claude. |

## Credentials to set up

- **Google Sheets account** (`googleSheetsOAuth2Api`)
- **Gemini account** (`googlePalmApi`)
- **GoHighLevel account** (`highLevelOAuth2Api`)
- **Slack account** (`slackApi`)

In **Set pipeline config**, replace `YOUR_GOOGLE_SHEET_ID`, the pipeline id, and the Slack channel.

Sheet tab `Prospects` headers: `first_name`, `last_name`, `title`, `company`, `industry`, `website`, `email`, `phone`, `notes`, `review_status`, `ghl_status`, `ghl_contact_id`, `ghl_opportunity_id`, `opener`, `pushed_at`, `error`.

The export includes synthetic pin data only (`jordan@acme.example.com`, `priya@northwind.example.com`, and similar).

## Setup steps

1. Import `workflow.json` and attach the credentials.
2. Create the Sheet, keep `review_status` blank or `pending` until a person sets `approved`.
3. Fill the pipeline id and sheet id, then run once on a single test row.

## Customization

- Change `batchSize` and the opportunity name pattern in the config / code nodes.
- Swap the **Gemini model** node for **Anthropic Chat Model** to use Claude (your own API key; Anthropic’s console has no free tier).
- Add a second approval in Slack before the GHL writes if you want a two-step gate.

## Tested

Documented on 1 Dec 2026, local n8n 2.49.9, **no external APIs**: import succeeded; an offline wiring run with synthetic pin data executed successfully. Not tested: any real GHL, Gemini, Sheets, or Slack call; duplicate contact matching on a live sub-account; pipeline permissions.

## Files

- `workflow.json` — template (20 nodes, synthetic pin data).
