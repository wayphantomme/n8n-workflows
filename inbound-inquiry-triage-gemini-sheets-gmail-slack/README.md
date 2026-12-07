# Triage website inquiries into Gmail draft replies with Gemini, Sheets and Slack

**Status:** Under review on the n8n Creator portal as template **24089** (submitted 2 Dec 2026). Live-tested the same day on an n8n Cloud trial.

## What it solves

Website contact forms often land in a shared inbox and sit there. This workflow is an n8n Form Trigger: each submission is cleaned, qualified with Gemini, logged in Google Sheets, and — when it is not junk — turned into a Gmail draft reply that is never sent. Hot leads and existing clients also get a Slack alert.

For agencies and studios who want a first-pass reply ready to review, not an auto-sent email.

## How it works

1. The **Website contact form** collects Name, Email, Company, Budget, and Message.
2. Config is applied (business name, services, ideal client, minimum budget, booking link, which categories get a draft, repeat window, Slack channel, sheet id).
3. The entry is cleaned (email lower-cased, `<>` stripped). Invalid emails, messages under 15 characters, or messages with 3 or more links are marked as junk and skip Gemini.
4. Earlier rows for the same email inside the repeat window are summarised for context.
5. Gemini returns category, fit, reason, service, budget, timeline, summary, missing info, and a reply subject and body.
6. Code enforces guardrails: unknown categories become `other`; a “hot” lead under `minBudgetUsd` is dropped to warm; drafts are flagged `[CHECK]` if they mention a price, a promise, a non-booking link, or run long.
7. A Gmail draft is created only for configured categories (default: new lead, existing client, job seeker, other — not spam or vendor pitch).
8. One sheet row is appended. Slack is notified for hot leads or existing clients.

## Apps and free tiers

Checked against official pages on 2 Dec 2026 unless noted.

| App | Free tier | What matters here |
| --- | --- | --- |
| n8n | Cloud 14-day trial or self-hosted Community Edition. | The Form Trigger is built in. |
| Google Gemini API | `gemini-3.5-flash-lite` is free of charge on the Free tier. Free-tier content may be used to improve Google products. | Observed during testing: a 7th call within about 9 seconds returned HTTP 429; a retry about 60 seconds later succeeded. The node retries 3 times, 5 seconds apart, which may not be enough in a burst. |
| Google Sheets API | API use is no extra cost. | 1 read + 1 write per inquiry. |
| Gmail API | Standard Tier is no charge. | `drafts.create` costs 10 quota units. The node only creates drafts. |
| Slack | Free: 90 days of history, up to 10 apps. | One alert for hot / existing-client inquiries. |
| Anthropic Claude (optional swap) | No free tier. | Only if you swap the model node. |

Do not run real client inquiries through the Gemini free tier if that data must stay private; use a paid key or Claude instead.

## Credentials to set up

- **Gemini account** (`googlePalmApi`)
- **Google Sheets account** (`googleSheetsOAuth2Api`)
- **Gmail account** (`gmailOAuth2`) — create-draft only
- **Slack account** (`slackOAuth2Api`)

In **Set inquiry config**, set `sheetId`, `slackChannel`, `services`, `idealClient`, `minBudgetUsd`, `bookingLink`, `senderName`, and `businessName`.

Sheet tab `Inquiries` headers: `received_at`, `name`, `email`, `company`, `category`, `fit`, `fit_reason`, `service`, `budget_text`, `budget_usd`, `timeline`, `summary`, `repeat_count`, `draft_status`, `draft_subject`, `draft_id`, `flags`, `message_excerpt`.

## Setup steps

1. Import `workflow.json`.
2. Create the credentials and the Sheet with the headers above.
3. Fill the config node and invite the Slack app to the channel.
4. Publish the workflow and open the Form Trigger’s production URL (or embed the form).
5. Submit a few fictional `example.com` inquiries before using it on a live site.

## Customization

- Change which categories get a draft, the minimum budget, and the repeat window in the config node.
- Swap the **Gemini model** node for **Anthropic Chat Model** to use Claude (your own API key; Anthropic’s console has no free tier).
- Replace the Form Trigger with another source (Gmail, webhook, Typeform) if your inquiries do not arrive through this form — keep a single trigger.

## Tested

Documented on 2 Dec 2026 (Asia/Makassar / UTC+8), live on an n8n Cloud trial: five production form posts, five successful executions, 4 Gmail drafts, 0 emails sent, two Slack “Hot lead” alerts. The fifth submit was a repeat of the first address and the Slack alert included a “Repeat contact” line. Sample senders used `example.com` / `example.org` only.

Not tested: the Form Trigger test URL and thank-you page, live failure paths (bad sheet id, Gemini 429 after 3 retries, missing Slack channel), and quality beyond those five inquiries plus earlier offline samples.

Screenshots in `screenshots/` show the five executions, a hot-lead run, Slack alerts, the log sheet (sample addresses only; the sheet id was not in the frame), and the Creator portal card from 2 Dec 2026.

## Files

- `workflow.json` — template (21 nodes including 5 sticky notes, one Form Trigger).
