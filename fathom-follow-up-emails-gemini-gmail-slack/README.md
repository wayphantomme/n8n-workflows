# Draft client follow-up emails from Fathom meetings with Gemini, Gmail, Google Sheets and Slack review

**Status:** Under review on the n8n Creator portal as template **24133** (submitted 3 Dec 2026). This folder contains the live-tested v3b export.

## What it solves

After a client meeting, follow-up email often waits until someone has time to write it. This workflow listens for Fathom’s “meeting content ready” webhook, drafts a Gmail follow-up from the summary and transcript, writes a row to Google Sheets, and asks a reviewer in Slack to keep or delete the draft. Nothing is sent to the client automatically.

For anyone who records client calls in Fathom and wants a reviewable draft, not an auto-sent email.

## How it works

1. Fathom POSTs to the webhook when a recording’s content is ready.
2. Config is applied (your company name, sign-off, internal email domains, Slack channel, sheet id, optional webhook secret, blocked words).
3. The payload is read, an optional HMAC signature is checked, and internal-only meetings or meetings with no usable invitees stop quietly.
4. Google Sheets is checked for the `recording_id`. A meeting that was already handled is skipped.
5. Gemini writes a structured follow-up (subject, opening, agreed points, action items, next step, internal recap). Greeting and sign-off are added in code, not by the model.
6. A quality check holds the draft back (Slack “held for review”, no Gmail draft) if it trips blocked words or other rules.
7. A Gmail draft is created (never sent) to the external attendees, then the sheet row is written as `draft_created`.
8. Slack asks the reviewer to keep or delete the draft. The sheet is updated to `draft_kept` or `draft_deleted`. If there was nothing to write, Slack gets a short skip note.

```mermaid
flowchart TD
  A[Fathom webhook] --> B[Verify and read meeting]
  B --> C{Already in Sheets log?}
  C -->|yes| D[Skip]
  C -->|no| E{Summary or transcript?}
  E -->|no| F[Slack skip note + log]
  E -->|yes| G[Gemini draft]
  G --> H{Quality check}
  H -->|hold back| I[Slack held-back post + log]
  H -->|pass| J[Create Gmail draft]
  J --> K[Log draft_created]
  K --> L[Slack: keep or delete]
  L --> M[Update log + maybe delete draft]
```

## Apps and free tiers

Checked against official pages on 2 Dec 2026 unless noted.

| App | Free tier | What matters here |
| --- | --- | --- |
| Fathom | Free plan, $0: unlimited recordings, transcription, and instant AI summaries. API keys and webhooks are on every plan, including Free. | Premium-only features (AI action items, Fathom’s own follow-up emails) are not required. |
| Google Gemini API | `gemini-3.5-flash-lite` input/output is free of charge on the Free tier. Free-tier content may be used to improve Google products. | Official docs do not print a fixed RPM. A test on this model returned 15 requests/minute in an error message (observed, not a published quota). |
| Gmail API | Standard Tier on a personal Google account is no charge. | `drafts.create` costs 10 quota units. The workflow only creates or deletes drafts; it never sends. |
| Google Sheets API | API use is no extra cost. | 300 read and 300 write requests/minute/project. This workflow does a small number of reads and writes per meeting. |
| Slack | Free: 90 days of searchable history, up to 10 apps, unlimited channels. | The Slack app must be in the review channel. Send-and-wait needs a recent n8n version. |
| n8n | Cloud 14-day trial, or self-hosted Community Edition. | One execution per meeting, plus the review wait. |
| Anthropic Claude (optional swap) | No free tier on the Claude Console API. Prepaid credits required (minimum purchase $5, official billing page). | Only needed if you swap the model node. |

## Credentials to set up

- **Gemini account** (`googlePalmApi`) on the Gemini model node.
- **Gmail account** (`gmailOAuth2`) on the create-draft and delete-draft nodes.
- **Google Sheets account** (`googleSheetsOAuth2Api`) on the log nodes.
- **Slack account** (`slackOAuth2Api`) on the review, skip, held-back, and alert nodes.

In Fathom, point the “new meeting content ready” webhook at this workflow’s production URL and include the transcript and summary.

In **Set follow-up config**, set `yourCompany`, `senderName`, `slackChannel`, `internalDomains` (comma-separated, no `@`), `sheetId` (`YOUR_GOOGLE_SHEET_ID` until you paste yours), and optionally `fathomWebhookSecret` and blocked words.

Sheet tab headers should include: `recording_id`, `meeting_title`, `meeting_date`, `client_emails`, `status`, `quality_flags`, `draft_id`, `reviewer_note`, `updated_at`.

## Setup steps

1. Import `workflow.json` into n8n.
2. Create the four credentials above and attach them.
3. Create the Google Sheet and paste its id into the config node.
4. Invite the Slack app to the review channel.
5. Publish the workflow, copy the production webhook URL into Fathom.
6. Test with a sample payload (fictional attendees on `example.org`) before pointing it at real meetings.

## Customization

- Edit the Gemini prompt and the quality-check blocked words in the config node.
- Swap the **Gemini model** node for **Anthropic Chat Model** to use Claude (your own API key; Anthropic’s console has no free tier).
- Change the Slack wait (keep / delete) timeout in the send-and-wait node.
- Point the draft at a shared mailbox by changing the Gmail credential.

## Tested

Documented in the project notes (3 Dec 2026, Asia/Makassar / UTC+8), on an n8n Cloud trial, with sample Fathom payloads only (fictional “Cedar Row Physio”, `example.org` addresses). Real Gemini, real Gmail drafts, real Slack, and real Sheets were used.

| Run | Case | Observed |
| --- | --- | --- |
| Earlier v3 build, then fixed | Keep path | A parallel sheet write overwrote the final row (`draft_created` instead of `draft_kept`). Fixed in v3b by writing the draft-created row in a straight line before the Slack question waits. |
| v3b keep | Keep | Final sheet row `draft_kept` with the reviewer note. |
| v3b delete | Delete | Gmail draft deleted; sheet row `draft_deleted`. |
| v3b no content | No usable summary or transcript | Row `skipped_no_content`; Slack skip note. |
| v3b repeat | Same `recording_id` again | Stopped at “Skip: already handled”; no new row. |
| v3b QC | Blocked word in the trial config | No Gmail draft; row `needs_review`; Slack “Draft held back for review”. |

A real Fathom delivery has not been received; samples follow the documented schema. Not tested live: the 48-hour “no answer” timeout, the Gemini error path, a failed sheet-write alert, and a signed webhook with a secret.

**Estimate only (not measured):** writing a follow-up by hand is assumed at about 10–15 minutes, and reviewing a ready draft at about 2–3 minutes.

Screenshots in `screenshots/`: v2 live run (executions, Gmail draft, Slack), Creator portal card from 2 Dec 2026, and v3b paths (delete, duplicate skip, QC hold-back, Slack review). `v3-bug-exec14-*` shows the overwrite bug that v3b fixed.

## Files

- `workflow.json` — v3b template (33 working nodes + 7 sticky notes, one Webhook trigger).
