# Generate Instagram auto-DM comment captions with Google Gemini and Sheets

**Creator status:** Implement changes (submitted 2 Jul 2026). The reviewer feedback was sent by email and is not included here.

Name inside the export: *Simple AI Agent Caption for Comment Automation [Healthy Smoothie Bowl]*.

## What it does

Writes short "comment-to-DM" captions for Instagram, for example *"Comment 'smoothie' and I'll DM you our secret menu 🥗"*, with Google Gemini through an AI Agent and a structured output parser. Each caption is saved as its own row in Google Sheets so you can copy it into an Instagram auto-DM tool such as ManyChat. If Gemini or Google Sheets fails, the error is logged to a second sheet tab instead of stopping the run.

The workflow does not post to Instagram or send DMs itself. It only generates caption text.

## How it works

1. **Start** (Manual Trigger).
2. **Set Niche & Keywords** (Set): `niche` = "Healthy smoothies & bowls", `keywords` = "smoothie, bowl, health, healthy, protein", `captionCount` = 5.
3. **Generate DM Captions** (AI Agent) with **Google Gemini Chat Model** (`models/gemini-3.1-flash-lite`, temperature 0.7) and **Structured Output Parser** (expects `{ captions: [{ keyword, caption }] }`). The system message sets the rules: one keyword per caption in single quotes, under 20 words, exactly one emoji, no hashtags.
4. **Split Out Captions** turns the captions array into one item per caption.
5. **Format Row for Sheet** (Set): `Keyword`, `Caption`, `Niche`, `GeneratedAt`.
6. **Save Caption to Sheet** appends each row to tab `Sheet1`.
7. Error path: the error outputs of **Generate DM Captions** and **Save Caption to Sheet** go to **Format Error Log** (Set: `Keyword`, `Caption`, `ErrorMessage`, `FailedAt`, `Status` = Error) → **Log Error to Sheet** (appends to tab `Sheet2`).

## Apps and free tiers

| App | Free tier | Notes |
| --- | --- | --- |
| Google Gemini API | Free tier available at Google AI Studio; free-tier content may be used to improve Google products. | One agent call per run. |
| Google Sheets | Free with a Google account. | Two tabs: captions (`Sheet1`) and error log (`Sheet2`). |
| n8n | Cloud trial or self-hosted Community Edition. | Manual run. |
| Anthropic Claude (optional swap) | No free tier. | Swap the Gemini model if you prefer Claude. |

## Credentials to set up

- **Google Gemini(PaLM) Api account** (`googlePalmApi`) on *Google Gemini Chat Model*
- **Google Sheets account** (`googleSheetsOAuth2Api`) on *Save Caption to Sheet* and *Log Error to Sheet*

## Setup steps

1. Import `workflow.json` and attach both credentials.
2. Create a Google Sheet with a captions tab (`Sheet1`) and an error tab (rename `Sheet2`, or pick your own tab in *Log Error to Sheet*).
   - Captions tab headers: `Keyword`, `Caption`, `Niche`, `GeneratedAt`.
   - Error tab headers: `Keyword`, `Caption`, `ErrorMessage`, `FailedAt`, `Status`.
3. In both Google Sheets nodes, replace `YOUR_GOOGLE_SHEET_ID` with your spreadsheet ID and check the tab selection.
4. Optionally edit niche, keywords, and `captionCount` in **Set Niche & Keywords**.
5. Click **Execute workflow**.

## Customization

- Change the tone or add hashtags in the AI Agent system message.
- Swap **Google Gemini Chat Model** for **Anthropic Chat Model** to use Claude.
- Add a Schedule Trigger if you want a fresh batch of captions on a schedule.

## Sanitized in this export

Workflow id, version id, and instance id were removed. No pin data was present. Credential ids were cleared (credential names kept). The live Google Sheet ID and its cached URLs (spreadsheet named "n8n - Imagen Healthy Bowl") were replaced with `YOUR_GOOGLE_SHEET_ID`. The tab selectors pointed at instance-specific tab ids (`gid=0`, `1053937639`); they now select tabs by name (`Sheet1`, `Sheet2`). Workflow logic is unchanged.

## Tested

Not re-tested for this archive. No live Gemini or Google Sheets call was made from this repo.

## Files

- `workflow.json` — 15 nodes (10 working nodes including 2 AI sub-nodes + 5 sticky notes).
