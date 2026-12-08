# AI Drink Image Generator - Save to Google Drive

**Creator status:** Implement changes (submitted 9 Mar 2026). The reviewer feedback was sent by email and is not included here.

Name inside the export: *Drink Image Generator - Single Image*.

## What it does

Generates one AI drink product image from a text prompt with Kie AI (4o Image API) and saves the result to a Google Drive folder. Useful for product mockups, drink marketing visuals, and social media content.

## How it works

1. **Start** (Manual Trigger).
2. **Set Prompt** (Set): `final_prompt` (a levitating caramel frappuccino product shot) and `file_name` = `drink_design_<yyyyMMdd_HHmmss>.png`.
3. **Kie AI Generate Image** (HTTP Request, Bearer Auth) — `POST https://api.kie.ai/api/v1/gpt4o-image/generate` with the prompt, `size` 1:1.
4. **Extract Task ID** (Set) — keeps `task_id` and `file_name`.
5. **Wait 40s** → **Check Status** (`GET /api/v1/gpt4o-image/record-info?taskId=...`) → **Extract Status** (Set: `status`, `task_id`, `image_url`, `file_name`).
6. **Is Done?** (IF) — checks `status == "SUCCESS"`.
   - Not done: back to **Wait 40s** (loops).
   - Done: **Download Image** (downloads `image_url` as a file) → **Upload to Google Drive** (file name from `file_name`, folder `YOUR_GOOGLE_DRIVE_FOLDER_ID`).

## Things to know before you run it

- **No retry limit or failure branch.** If Kie AI returns a failed status or never returns `SUCCESS`, the 40 s loop keeps running. Consider adding a max-attempts check or a failure branch.
- The sample prompt mentions a coffee-chain product (Starbucks). Replace it with your own product and check brand and trademark rules before using the image commercially.

## Apps and free tiers

| App | Free tier | Notes |
| --- | --- | --- |
| Kie AI | Paid, pay-as-you-go credits (about $0.005 per credit). New users get 80 free credits for testing (per kie.ai). No free plan after that. Check current model pricing on kie.ai/pricing. | One image job per run. |
| Google Drive | Free with a Google account (storage limits apply). | One file upload per run. |
| n8n | Cloud trial or self-hosted Community Edition. | Manual run. |

## Credentials to set up

- **Bearer Auth account 3** (`httpBearerAuth`, Kie AI API key) on *Kie AI Generate Image* and *Check Status*
- **Google Drive account** (`googleDriveOAuth2Api`) on *Upload to Google Drive*

## Setup steps

1. Import `workflow.json` and attach both credentials.
2. Edit `final_prompt` in **Set Prompt**.
3. In **Upload to Google Drive**, replace `YOUR_GOOGLE_DRIVE_FOLDER_ID` with your folder ID.
4. Click **Execute workflow** and wait about 40–80 seconds, then check the folder in Google Drive.

## Customization

- Change the prompt, image `size`, or file-name pattern in **Set Prompt**.
- Adjust the polling interval in **Wait 40s**.
- Add a failure / max-retry branch to the polling loop.

## Sanitized in this export

Workflow id, version id, and instance id were removed. No pin data was present. Credential ids were cleared (credential names kept). The live Google Drive folder ID and its cached URL (folder named "N8N") were replaced with `YOUR_GOOGLE_DRIVE_FOLDER_ID`. The Wait node's `webhookId` label (`wait-drink-loop`) was kept: it is a placeholder label, not a secret. Workflow logic is unchanged.

## Tested

Not re-tested for this archive. No live Kie AI or Google Drive call was made from this repo.

## Files

- `workflow.json` — 14 nodes (10 working nodes + 4 sticky notes).
