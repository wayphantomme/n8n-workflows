# Chase unsigned PandaDoc documents with Gemini reminders and Slack approval

**Status:** Draft — not submitted to the n8n Creator portal. Not live-tested against real APIs.

## What it solves

Sent proposals and contracts often sit unsigned with no consistent follow-up. Each weekday this workflow lists PandaDoc documents in `document.sent` or `document.viewed`, decides which recipients are due a reminder, has Gemini write the text, and asks a sales rep in Slack to approve it. Only then is the reminder sent through PandaDoc (so it comes from the original sender). After a cap, the row is escalated instead of reminded again.

PandaDoc is the source of truth (sent vs opened, per signer, signing order). Nothing is sent without approval.

## How it works

1. Schedule trigger: weekdays 09:00 in the workflow time zone.
2. The Sheets `Reminders` log is read. PandaDoc lists documents with status 1 (sent) and 5 (viewed), optionally filtered by tag.
3. Code keeps documents that are not expired or already escalated, have waited at least `staleAfterDays`, and have not been reminded more recently than `daysBetweenReminders`, capped at `maxDocumentsPerRun` (oldest first).
4. Document details are fetched (recipients, signing order, totals).
5. Gemini writes a reminder subject and message.
6. Slack send-and-wait: approve, edit, or skip. Approved reminders are posted through PandaDoc’s send-reminder API. The log is updated. After the cap, Slack asks the team to call, and the document is marked escalated.
7. A short run summary is posted to Slack.

## Apps and free tiers

| App | Free tier | Notes |
| --- | --- | --- |
| PandaDoc | A free or trial plan may exist; the public API and reminders typically require a paid plan. Confirm on PandaDoc’s pricing and API docs. | Uses list, document details, and `POST /public/v1/documents/{id}/send-reminder`. A 409 is expected if the document is no longer remindable. |
| Google Gemini API | Free tier available at Google AI Studio; free-tier content may be used to improve Google products. | One draft per due document in the run. |
| Google Sheets | Free with a Google account. | Reminder counts and last-reminded dates live here. |
| Slack | Free: 90 days of history, up to 10 apps. | Approval and escalation. Send-and-wait needs a recent n8n version. |
| n8n | Cloud trial or self-hosted Community Edition. | One weekday run, plus approval waits. |
| Anthropic Claude (optional swap) | No free tier. | Swap the Gemini model if you prefer Claude. |

## Credentials to set up

- **PandaDoc API key (Header Auth)** (`httpHeaderAuth`) on the list, details, and send-reminder requests
- **Gemini account** (`googlePalmApi`)
- **Google Sheets account** (`googleSheetsOAuth2Api`)
- **Slack account** (`slackApi`)

Replace `YOUR_GOOGLE_SHEET_ID` and the Slack channel in the config node. Set stale/reminder/cap rules there too.

The export includes synthetic pin data only (fictional company names, `example.com` recipients).

## Setup steps

1. Import `workflow.json` and attach the credentials.
2. Create the Reminders log sheet and paste its id.
3. Invite the Slack app to the review channel.
4. Run once against a test document you own before enabling the schedule.

## Customization

- Change `staleAfterDays`, `daysBetweenReminders`, and `maxDocumentsPerRun`.
- Swap the **Gemini model** node for **Anthropic Chat Model** to use Claude (your own API key; Anthropic’s console has no free tier).
- Filter by PandaDoc tag if you only want one product line reminded.

## Tested

Documented on 2 Dec 2026, local n8n 2.49.9, **no external APIs**: import succeeded; offline executions of test copies (success paths and skip / escalate branches) succeeded with synthetic pin data. Not tested: any real PandaDoc, Gemini, Sheets, or Slack call; list pagination above 100 documents per status; a live Slack approval timeout.

## Files

- `workflow.json` — template (30 nodes, synthetic pin data).
