# Update GoHighLevel deals and send deal-won alerts with PandaDoc and Slack

**Creator status:** Implement changes (submitted 20 Oct 2026). The reviewer feedback was sent by email and is not included here.

Name inside the export: *Update GoHighLevel deals and notify Slack when PandaDoc documents are signed*.

## What it does

When a PandaDoc document is completed (signed), this workflow finds the signer in GoHighLevel by email, adds deal-won tags to the contact, stores the PandaDoc details in contact custom fields, upserts the opportunity as **won** in your Closed Won stage, and posts a deal-won message to Slack. If no GoHighLevel contact matches the signer's email, Slack gets a warning instead.

## How it works

1. **Receive PandaDoc Webhook** (POST `pandadoc-document-signed`) receives every PandaDoc document state change.
2. **Respond to PandaDoc** replies `OK` right away.
3. **Workflow Configuration** (Set) holds `ghlLocationId`, `ghlPipelineId`, `ghlStageIdWon`, and `slackChannelId` (placeholders `YOUR_...`).
4. **Extract Document Data** (Code) reads the document id, name, and status, picks the first recipient with role *Signer*, and finds the deal value (grand total first, then fields or tokens containing "deal", "value", or "amount") and the client company.
5. **Check Document Completed** (IF) continues only when the status is `document.completed`.
6. **Lookup GHL Contact by Email** calls `GET /contacts/search/duplicate` on the GoHighLevel API (`services.leadconnectorhq.com`).
7. **Check Contact Found** (IF) double-checks that the returned contact's email matches the signer.
   - Found: **Add Deal Won Tags in GHL** (tags `signed`, `pandadoc-completed`, `deal-won`) → **Update GHL Contact Custom Fields** (`pandadoc_document_id`, `pandadoc_signed_at`, `pandadoc_deal_value`) → **Move Deal to Closed Won in GHL** (`POST /opportunities/upsert` with status `won`) → **Send Slack Deal Won Notification**.
   - Not found: **Slack - Contact Not Found Warning** asks the team to create the contact and move the deal manually.

There is no AI model in this workflow.

## Apps and free tiers

| App | Free tier | Notes |
| --- | --- | --- |
| PandaDoc | Free eSign plan ($0, up to 5 document sends per month); it lists "limited API access" and no third-party integrations. Check whether webhooks are available on your plan. | Source of the webhook. |
| GoHighLevel | Paid. 14-day free trial (card required, billing starts automatically). Check current pricing. | Four API calls per signed document at most. Uses HTTP Header Auth, not the GoHighLevel node. |
| Slack | Free plan exists (limited message history and apps). | Two message nodes: deal won, and contact not found. |
| n8n | Cloud trial or self-hosted Community Edition. | One execution per PandaDoc webhook. |

## Credentials to set up

The export has **no credential objects attached** to the GoHighLevel HTTP Request nodes or the Slack nodes. After import:

- **HTTP Header Auth** for GoHighLevel (header `Authorization`, value `Bearer YOUR_GHL_TOKEN`) on all four GoHighLevel HTTP Request nodes: *Lookup GHL Contact by Email*, *Add Deal Won Tags in GHL*, *Update GHL Contact Custom Fields*, *Move Deal to Closed Won in GHL*.
- **Slack account** (`slackOAuth2Api` or `slackApi`) on *Send Slack Deal Won Notification* and *Slack - Contact Not Found Warning*.

In GoHighLevel, create contact custom fields with keys `pandadoc_document_id`, `pandadoc_signed_at`, and `pandadoc_deal_value`.

## Setup steps

1. Import `workflow.json`.
2. Attach the GoHighLevel Header Auth and Slack credentials as above.
3. Fill in **Workflow Configuration**: GHL location ID, pipeline ID, Closed Won stage ID (from `GET /opportunities/pipelines`), and Slack channel ID.
4. Activate the workflow and add a PandaDoc webhook (Settings > Integrations > Webhooks) pointing to the production URL, subscribed to *Document state changed*.
5. Test with a document you sign yourself before using it on real deals.

## Customization

- Add a Gemini node for a personalized win summary.
- Trigger a GoHighLevel automation or nurture sequence after the update.
- Change the tag names in **Add Deal Won Tags in GHL**.

## Sanitized in this export

Workflow id, version id, instance id, and three webhook ids were removed. No pin data was present. The configuration values were already placeholders (`YOUR_GHL_LOCATION_ID`, `YOUR_GHL_PIPELINE_ID`, `YOUR_GHL_STAGE_ID_CLOSED_WON`, `YOUR_SLACK_CHANNEL_ID`). Workflow logic is unchanged from the submitted version.

## Tested

Not re-tested for this archive. No live PandaDoc, GoHighLevel, or Slack call was made from this repo.

## Files

- `workflow.json` — 16 nodes (12 working nodes + 4 sticky notes).
