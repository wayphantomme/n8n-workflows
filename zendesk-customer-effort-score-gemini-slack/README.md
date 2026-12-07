# Score Zendesk customer effort from ticket history with Gemini, Slack and Sheets

**Status:** Draft — not submitted to the n8n Creator portal. Not live-tested against real APIs.

## What it solves

A single ticket comment rarely shows how hard the customer had to work. This workflow scores customer effort from ticket history: comments, channels, reassignments, reopens, and follow-ups. Gemini proposes a score; deterministic rules may **raise** it but never lower it. The score is written back to Zendesk (tags + a private note), logged in Google Sheets, and (when above a threshold) posted to a topic Slack channel. A backtest mode logs only, without writing to Zendesk or Slack, so a lead can compare scores to a human column later.

## How it works

1. **Live:** a Zendesk Trigger on tickets that are not yet solved (created or updated) loads the ticket id.
2. The ticket, comments, and audits are fetched.
3. Code counts history signals (follow-ups, reopens, reassignments, group transfers, distinct channels).
4. Gemini returns a model score and topic. Rules may raise the score; tags such as `ces_score_4` and `ces_topic_billing` are applied, and a previous run’s tags are replaced. A loop guard stops if the ticket already has the current run’s tag.
5. The ticket is updated and a private note is added. A row is appended to the Live log. High-effort tickets alert Slack.
6. **Backtest:** a separate path can score recently solved tickets into a Backtest tab only (no Zendesk write, no Slack).

## Apps and free tiers

| App | Free tier | Notes |
| --- | --- | --- |
| Zendesk | Trial plans exist; API tokens are available on paid and trial accounts. Confirm current limits on Zendesk’s API docs. | The trigger creates a webhook and trigger in Zendesk (admin access). |
| Google Gemini API | Free tier available at Google AI Studio; free-tier content may be used to improve Google products. | One score per ticket that passes the loop guard. |
| Google Sheets | Free with a Google account. | Tabs `Live` and `Backtest`. |
| Slack | Free: 90 days of history, up to 10 apps. | Topic channels are mapped in config. |
| n8n | Cloud trial or self-hosted Community Edition. | One execution per ticket update, plus optional backtest runs. |
| Anthropic Claude (optional swap) | No free tier. | Swap the Gemini model if you prefer Claude. |

## Credentials to set up

- **Zendesk account** (`zendeskApi`, API token) — trigger plus ticket / comment / audit / update requests
- **Gemini account** (`googlePalmApi`)
- **Google Sheets account** (`googleSheetsOAuth2Api`)
- **Slack account** (`slackApi`) — bot invited to each topic channel

Replace `your-subdomain`, `YOUR_GOOGLE_SHEET_ID`, the `slackChannels` JSON, topic list, and `highEffortThreshold` in the config node.

Sheet headers (both tabs): `ticket_id`, `scored_at`, `topic`, `model_score`, `effort_score`, `rules_applied`, `reason`, `signals`, `human_score`, `human_topic`.

The export includes synthetic pin data only (ticket `1001`, no real requester emails).

## Setup steps

1. Import `workflow.json` and attach the credentials.
2. Create the Sheet with Live and Backtest tabs.
3. Set the Zendesk subdomain and Slack channel map.
4. Run backtest on a handful of already-solved tickets first, fill `human_score`, and compare. Only then activate the live trigger on a test ticket.

## Customization

- Edit signal weights and the high-effort threshold in the config / rules code.
- Swap the **Gemini model** node for **Anthropic Chat Model** to use Claude (your own API key; Anthropic’s console has no free tier).
- Add more topic-to-channel mappings in `slackChannels`.

## Tested

Documented on 1 Dec 2026, local n8n 2.49.9, **no external APIs**:

- Import succeeded (27 node types exist; credential IDs empty).
- Three offline test copies all succeeded: (1) live path counted signals, raised a model score of 3 to 4 by rules, built the tag/PUT body and Slack text; (2) backtest wrote only to the Backtest log; (3) a ticket already tagged `ces_rc3` stopped before Gemini.

Not tested: any real Zendesk, Gemini, Sheets, or Slack call; trigger payload shape on a live account; comments/audits pagination above 100 entries; scoring accuracy vs a human label (that comparison has not been run).

## Files

- `workflow.json` — template (27 nodes, synthetic pin data).
