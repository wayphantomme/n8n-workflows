# YouTube Shorts Automation with Kie AI

**Creator status:** Implement changes (submitted 9 Mar 2026). The reviewer feedback was sent by email and is not included here.

## What it does

On a schedule, this workflow sends a text prompt to Kie AI (Kling 2.6 text-to-video), waits for the render, downloads the vertical 9:16 video, picks a random caption, and uploads the video to YouTube as a public Short.

## How it works

1. **Schedule Trigger** — every hour (default interval; change it to daily or weekly).
2. **Kie AI - Submit Job** (HTTP Request, Bearer Auth) — `POST https://api.kie.ai/api/v1/jobs/createTask` with model `kling-2.6/text-to-video`, a slow-motion food prompt, `aspect_ratio` 9:16, `duration` 5, no sound.
3. **Save Task ID** (Set) — stores the Kie AI task id.
4. **Wait 60s** → **Kie AI - Check Status** (`GET /api/v1/jobs/recordInfo?taskId=...`).
5. **Video Ready?** (IF) — checks `data.state == "success"`.
   - Not ready: **Wait 30s Retry** → back to **Kie AI - Check Status**.
   - Ready: **Download Video** (downloads `resultUrls[0]` as a file) → **Add Caption** (Code: picks a random caption from a list) → **Upload to YouTube** (video upload, title "McD Food Drop #Shorts", privacy **public**, category 22, region ID).

## Things to know before you run it

- **The random caption is not sent to YouTube.** *Add Caption* writes it to `json.caption`, but *Upload to YouTube* has no description field mapped, so the caption is dropped. Map it to the upload's description option if you want it on the video.
- **No retry limit or failure branch.** If Kie AI reports a failed state or never reaches `success`, the 30 s polling loop keeps running. Consider adding a max-attempts check or a check for a failed state.
- **Uploads are public by default** (`privacyStatus: public`). Switch to `private` or `unlisted` while testing.
- The sample prompt, title, and captions mention a fast-food brand (McDonald's). Replace them with your own content and check brand and trademark rules before publishing.

## Apps and free tiers

| App | Free tier | Notes |
| --- | --- | --- |
| Kie AI | Paid, pay-as-you-go credits (about $0.005 per credit). New users get 80 free credits for testing (per kie.ai). No free plan after that. Check current model pricing on kie.ai/pricing. | Each scheduled run submits one video job. |
| YouTube (YouTube Data API v3) | Free API quota (default 10,000 units per day); each video upload uses a large share of it. | Hourly public uploads can hit the quota quickly. Unverified API projects may have uploads restricted to private. |
| n8n | Cloud trial or self-hosted Community Edition. | Wait nodes pause the execution between polls. |

## Credentials to set up

- **Kie AI account** (`httpBearerAuth`, Kie AI API key) on *Kie AI - Submit Job* and *Kie AI - Check Status*
- **YouTube account** (`youTubeOAuth2Api`, Google OAuth2 with YouTube Data API v3 enabled) on *Upload to YouTube*

## Setup steps

1. Import `workflow.json` and attach both credentials.
2. Edit the `prompt` in the JSON body of **Kie AI - Submit Job**.
3. Edit the `captions[]` list in **Add Caption**, and the title and privacy in **Upload to YouTube**.
4. Set the schedule in **Schedule Trigger**.
5. Run once manually with a private upload before activating.

## Customization

- Change prompt, aspect ratio, or duration in the Kie AI request body.
- Increase the Wait nodes to 120–180 s if renders are slow.
- Add a failure / max-retry branch to the polling loop.

## Sanitized in this export

Workflow id, version id, instance id, and two workflow tags with instance tag ids were removed. No pin data was present. Credential ids were cleared. The Kie AI credential name "Kie Megatha" was renamed to "Kie AI account". The Wait nodes' `webhookId` labels (`wait-simple-001`, `wait-simple-002`) were kept: they are placeholder labels, not secrets. Workflow logic is unchanged.

## Tested

Not re-tested for this archive. No live Kie AI or YouTube call was made from this repo.

## Files

- `workflow.json` — 15 nodes (10 working nodes + 5 sticky notes).
