# n8n workflows

Public template library of [Wayan Phantom Megaditha](https://wayanphantom.vercel.app), AI Automation Consultant in Bali and [n8n Verified Creator](https://n8n.io/creators/wayphantomme/).

Each folder holds one workflow: an importable `workflow.json`, a README with setup notes, and screenshots when a clean local copy exists. Credential IDs, webhook IDs, instance metadata, and live spreadsheet / channel / board IDs have been removed. Config values use placeholders such as `YOUR_GOOGLE_SHEET_ID`.

## Workflows

### Published on the n8n template library

| Workflow | What it does | Apps | Folder |
| --- | --- | --- | --- |
| [Score and route GoHighLevel leads with Gemini, Slack, and Monday.com](https://n8n.io/workflows/20866) | Score inbound GHL leads 1–10, tag Hot / Warm / Cold, alert Slack, and create a Monday.com item for hot leads. | GoHighLevel, Gemini, Slack, Monday.com | [`score-and-route-ghl-leads-gemini-slack-monday`](./score-and-route-ghl-leads-gemini-slack-monday/) |
| [Create Monday.com tasks from Fireflies transcripts with Gemini and Slack](https://n8n.io/workflows/20797) | When a Fireflies transcript is ready, extract action items with Gemini, create Monday.com tasks, and post a Slack recap. | Fireflies, Gemini, Monday.com, Slack | [`fireflies-transcripts-to-monday-tasks-gemini-slack`](./fireflies-transcripts-to-monday-tasks-gemini-slack/) |
| [Send daily executive briefings from Monday.com, GoHighLevel, PandaDoc with Gemini](https://n8n.io/workflows/21040) | Each morning, pull tasks, pipeline, and proposal stats, have Gemini write a briefing, and send it to Slack, Outlook, and a Monday dashboard. | Monday.com, GoHighLevel, PandaDoc, Gemini, Slack, Outlook | [`daily-executive-briefings-monday-ghl-pandadoc-gemini`](./daily-executive-briefings-monday-ghl-pandadoc-gemini/) |

### Under review

| Workflow | What it does | Apps | Folder |
| --- | --- | --- | --- |
| Draft client follow-up emails from Fathom meetings (template 24133) | After a Fathom meeting, draft a Gmail follow-up with Gemini, log it, and let a reviewer keep or delete the draft in Slack. | Fathom, Gemini, Gmail, Google Sheets, Slack | [`fathom-follow-up-emails-gemini-gmail-slack`](./fathom-follow-up-emails-gemini-gmail-slack/) |
| Track email deadlines from Gmail (template 24088) | Read labeled Gmail mail, extract commitments with Gemini, log them in Sheets, and post a Slack digest of what is due. | Gmail, Gemini, Google Sheets, Slack | [`gmail-deadlines-sheets-slack-gemini`](./gmail-deadlines-sheets-slack-gemini/) |
| Triage website inquiries into Gmail draft replies (template 24089) | Qualify a contact form with Gemini, log the inquiry, create a Gmail draft (never sent), and alert Slack for hot leads. | n8n Form, Gemini, Google Sheets, Gmail, Slack | [`inbound-inquiry-triage-gemini-sheets-gmail-slack`](./inbound-inquiry-triage-gemini-sheets-gmail-slack/) |

### Draft (not yet submitted)

| Workflow | What it does | Apps | Folder |
| --- | --- | --- | --- |
| Monday.com onboarding SLA nudges and Gemini client updates | Nudge owners of late onboarding work, escalate after a cap, and approve Gemini client updates in Slack before writing a Monday note. | Monday.com, Gemini, Slack | [`monday-onboarding-sla-nudges-client-updates-gemini`](./monday-onboarding-sla-nudges-client-updates-gemini/) |
| AI Content Engine (Claude) | Pick a topic from a Sheets queue, write an article with Claude, quality-check it, add an Unsplash cover, and commit Markdown to GitHub. | Anthropic (Claude), Google Sheets, Unsplash, GitHub, Slack | [`claude-ai-content-engine`](./claude-ai-content-engine/) |
| Follow up unanswered GoHighLevel leads | Send a first Gemini-written SMS, then follow up until a reply is seen or the cap is hit and Slack is escalated. | GoHighLevel, Gemini, Google Sheets, Slack | [`ghl-lead-follow-up-gemini-slack`](./ghl-lead-follow-up-gemini-slack/) |
| Push approved Sheets prospects into a GoHighLevel pipeline | Take human-approved prospect rows, create a GHL contact and opportunity, and add a call-prep task. | Google Sheets, Gemini, GoHighLevel, Slack | [`sheets-approved-prospects-to-ghl-pipeline`](./sheets-approved-prospects-to-ghl-pipeline/) |
| Chase unsigned PandaDoc documents | Find sent or viewed unsigned documents, draft a reminder with Gemini, and send it through PandaDoc only after Slack approval. | PandaDoc, Gemini, Google Sheets, Slack | [`pandadoc-unsigned-document-reminders-gemini-slack`](./pandadoc-unsigned-document-reminders-gemini-slack/) |
| Score Zendesk customer effort | Score ticket effort from comment and audit history, write the score back to Zendesk, log it, and alert Slack. | Zendesk, Gemini, Google Sheets, Slack | [`zendesk-customer-effort-score-gemini-slack`](./zendesk-customer-effort-score-gemini-slack/) |

Status dates are taken from the project notes in each folder README. “Under review” means the template was submitted to the n8n Creator portal and had not been published or rejected in those notes.

## How to import a workflow

1. Open your n8n instance (n8n Cloud or self-hosted).
2. Click the **…** menu in the top right of the overview, or open a new workflow, then choose **Import from File**.
3. Select the folder’s `workflow.json`.
4. Create the credentials listed in that folder’s README and attach them to the matching nodes (types are already set; IDs are empty).
5. Open the config / Set node and replace placeholders such as `YOUR_GOOGLE_SHEET_ID`, board names, and Slack channel names.
6. Run a test with sample data before turning on the production trigger.

Most workflows that use Gemini can swap the **Gemini model** (or equivalent) sub-node for **Anthropic Chat Model** if you want to use Claude. Anthropic’s API has no free tier; you need your own prepaid key.

## License

[MIT](./LICENSE) © 2026 Wayan Phantom Megaditha
