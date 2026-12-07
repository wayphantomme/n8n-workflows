# Track deadlines and commitments from labeled Gmail emails in Google Sheets with Gemini and Slack nudges

**Status:** Under review on the n8n Creator portal as template **24088** (submitted 2 Dec 2026). Live-tested the same day on an n8n Cloud trial.

## What it solves

Deadlines buried in email are easy to miss. You add a Gmail label (for example `track-deadlines`) to the threads you care about. On weekday mornings the workflow reads only those messages, extracts commitments with Gemini, appends rows to a Google Sheet, and posts a Slack digest of what is overdue, due today, or due soon.

Nothing is sent to anyone except your Slack channel. The workflow never writes back to Gmail (no labels added, no mail marked read, no drafts).

## How it works

1. Schedule trigger: weekdays 08:00 in the workflow time zone.
2. Config is checked (label, lookback, sheet id, reminder window). A placeholder sheet id stops the run with a clear error.
3. Gmail is searched with `label:<label> newer_than:<n>d`.
4. Existing sheet rows are read. Already-logged Gmail message ids are skipped. Quoted replies are stripped; bodies are capped at 6,000 characters.
5. If there are new emails, Gemini extracts structured items. Invalid or invented dates are dropped. Emails with no dates get a `no_deadline` row; a Gemini failure gets a `needs_review` row. A failing email does not stop the rest of the run.
6. Rows are appended with RAW cell format so email text cannot become a formula.
7. Open items are grouped (overdue / today / next N days) and posted to Slack, or Slack is skipped when the digest is empty.

## Apps and free tiers

Checked against official pages on 2 Dec 2026.

| App | Free tier | What matters here |
| --- | --- | --- |
| Gmail API | Standard Tier is no charge. | `messages.get` in raw format costs 60 quota units; 20 emails per run is about 1,200 units, under the 6,000 units/minute/user cap. |
| Google Sheets API | API use is no extra cost. | 300 read and 300 write requests/minute/project. This workflow makes 2 reads and 1 write per run. |
| Google account | $0 personal account, 15 GB shared storage. | Used for Gmail and Sheets. |
| Google Gemini API | `gemini-3.5-flash-lite` is free of charge on the Free tier. Free-tier content may be used to improve Google products. | Rate limits are shown in Google AI Studio. |
| Slack | Free: 90 days of history, up to 10 apps, unlimited channels. | One digest post per run. |
| n8n | Cloud trial or self-hosted Community Edition. | One scheduled run per weekday. |
| Anthropic Claude (optional swap) | No free tier. | Only if you swap the model node. |

## Credentials to set up

- **Gmail account** (`gmailOAuth2`)
- **Google Sheets account** (`googleSheetsOAuth2Api`)
- **Gemini account** (`googlePalmApi`)
- **Slack account** (`slackOAuth2Api`)

In **Set deadline tracker config**, set the Gmail label, lookback days, max emails, reminder days, your name, Slack channel, and `sheetId` / tab name.

Sheet tab `Deadlines` row 1 should include: `item_key`, `message_id`, `thread_link`, `received_date`, `from`, `subject`, `task`, `due_date`, `owner`, `kind`, `confidence`, `evidence`, `status`, `added_at`.

## Setup steps

1. Import `workflow.json` and set the workflow time zone (digest “today” follows it).
2. Create the credentials and the Sheet with the headers above.
3. Create the Gmail label and apply it to a few sample threads first.
4. Attach credentials, fill the config node, and run once by hand before enabling the schedule.

## Customization

- Change the label, lookback, reminder window, and overdue cut-off in the config node.
- Swap the **Gemini model** node for **Anthropic Chat Model** to use Claude (your own API key; Anthropic’s console has no free tier).
- Adjust the digest format in the “Find due and overdue items” code node.

## Tested

Documented on 2 Dec 2026 (Asia/Makassar / UTC+8).

- Offline: `gemini-3.5-flash-lite` on 10 fictional `example.com` emails produced valid JSON and met the written expectations (including ignoring a prompt-injection attempt). Code-node tests: 38 checks passed. Local n8n 2.49.9 wiring tests covered empty sheet, already-logged mail, no labeled mail, and a per-email Gemini failure.
- Live Cloud trial, manual run, 22.086 s, success: 7 labeled sample emails became 7 sheet rows; an unlabeled message was ignored; the injection sample produced only the real item. Slack posted a digest: “Deadline check for Wed 2 Dec — 4 open items need attention” (1 overdue, 1 due today, 2 in the next 3 days). No logic change was required after the run.

Not tested live: a second immediate run (idempotency), hand-edited statuses, failure paths, and a scheduled (non-manual) 08:00 run. “Today” on the manual run did use Asia/Makassar.

Screenshots: `screenshots/05-creator-under-review.png` is the Creator portal card from 2 Dec 2026. Live canvas, sheet, and Slack shots were kept out of this repo because the originals showed a trial instance URL, a Google Sheet id, or Slack workspace/channel ids in the browser address bar.

## Files

- `workflow.json` — template (22 nodes including 5 sticky notes, one Schedule trigger).
