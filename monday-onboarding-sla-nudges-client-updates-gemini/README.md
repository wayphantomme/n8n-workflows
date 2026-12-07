# Keep Monday.com client onboarding on track with a nudge ladder, Gemini client updates and Slack approval

**Status:** Draft — not yet live-tested. This folder contains **v3** (`upgrade-v3.json` from the project files): 28 working nodes + 6 sticky notes, one Schedule trigger. It has not been submitted to the n8n Creator portal.

An earlier **v2** was live-tested on 2 Dec 2026 and submitted as template 24071, which was rejected as “too basic”. v3 adds a nudge ladder with board state, manager escalation, an AI output check, and Slack approval before any Monday client-update write. v2 results must not be read as v3 results.

## What it solves

Agencies that run client onboarding on a Monday.com board often chase late checklist steps and write progress updates by hand. Each weekday this workflow compares every active client with the days allowed for its stage, nudges owners in Slack when work is late, escalates after a set number of nudges, and — when a client is due an update — has Gemini draft a short message. A person approves, edits, or skips that draft in Slack. Only then is a note saved on the Monday item. Nothing is emailed to clients.

## How it works

1. Schedule trigger: weekdays 08:00 in the workflow time zone.
2. The board is found **by name**, and columns are found **by title** (no board or column IDs to copy).
3. Items and subitems are loaded (up to 200 items). Finished stages are skipped.
4. Late work is detected: days in stage vs allowed, overdue subitems (not Done, not Waiting on client).
5. Owners get a Slack nudge. Two board columns, **Nudge count** and **Last nudged**, remember state: no second nudge the same day; the counter resets when work is on time; at a set count the workflow escalates once to a manager channel.
6. If a client is due an update, Gemini drafts a short progress note. A quality check holds back drafts that mention delays, owner names, or numbers that are not on the board, or that forget to ask for what the client owes.
7. Slack send-and-wait: approve, approve with edits, or skip. Only an approval writes the Monday note and stamps **Last client update**.

## Apps and free tiers

Checked against official pages on 2 Dec 2026 unless noted.

| App | Free tier | What matters here |
| --- | --- | --- |
| monday.com | Free plan: 2 seats, 3 boards, 200 items. API is available; Free is limited to **200 API calls/day** (Standard/Basic 1,000, Pro 10,000), resetting at midnight UTC. | One v3 run on a small demo board is estimated (not measured on Free) at about 7 Monday calls (list boards, get items, state writes, and a write per approved draft). |
| Slack | Free: 90 days of history, up to 10 apps, unlimited channels. | The app must be in the nudge and manager channels. Send-and-wait needs a recent n8n version (Slack node v2.5 is used). |
| Google Gemini API | `gemini-3.5-flash-lite` is free of charge on the Free tier. Free-tier content may be used to improve Google products. | At most `maxClientUpdatesPerRun` drafts are requested per run, one at a time. |
| n8n | Cloud trial or self-hosted Community Edition. | One weekday run, plus time waiting on Slack approvals. |
| Anthropic Claude (optional swap) | No free tier. | Only if you swap the model node. |

## Credentials to set up

- **Monday.com account** (`mondayComApi`) on the list, get-items, save-state, and write-note nodes
- **Slack account** (`slackOAuth2Api`) on the nudge, escalation, approval, held-back, and alert nodes
- **Gemini account** (`googlePalmApi`)

In **Set onboarding config**, set `boardName`, column titles, `stageDaysAllowed`, `nudgeEveryDays`, `escalateAfterNudges`, `managerSlackChannel`, `maxClientUpdatesPerRun`, `neverMentionWords`, and `maxUpdateWords`.

The board needs item columns: Stage (status), Stage started (date), Account owner (people), Client email, Last client update (date), **Nudge count (numbers)**, **Last nudged (date)**. Subitems need Status (including Done and Waiting on client), Owner, and Date.

## Setup steps

1. Import `workflow.json`.
2. Add the two state columns to your board if they are missing.
3. Attach credentials and fill the config node with your board and column names.
4. Invite the Slack app to the owner and manager channels.
5. Run once by hand on a demo board before enabling the schedule.

## Customization

- Edit stage lengths, nudge spacing, escalation count, and the quality-check word list in the config node.
- Swap the **Gemini model** node for **Anthropic Chat Model** to use Claude (your own API key; Anthropic’s console has no free tier).
- Change the Slack approval wait (default 6 hours) in the send-and-wait node.

## Tested

- **v3, offline (3 Dec 2026):** `node test/codetest_v3.js` passed 34 checks on synthetic board data (escalation, first nudge, reset, same-day skip, draft cap, quality-check flags, approve / edit / skip). **No live v3 run is documented.**
- **v2, live (2 Dec 2026), a different workflow:** one run on a demo board produced 1 owner nudge and 2 drafts; a repeat run produced no new drafts and posted the owner nudge again (the repeat nudge is what v3 is built to fix). The v2 test account was on a monday.com Pro trial (10,000 API calls/day), not the Free 200/day cap.

**Estimate only (not measured):** about 1–2 hours per week saved on a ~10-client board by not chasing late steps and writing updates by hand. The approval step adds a short review per draft.

No local screenshots are included: there was no v3 shot in the source folder, and earlier v2 images were not stored locally here.

## Files

- `workflow.json` — v3 template (34 nodes including 6 sticky notes, one Schedule trigger).
