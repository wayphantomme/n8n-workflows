# Publish SEO articles to a Markdown blog with Claude, Unsplash, Google Sheets and GitHub

**Status:** Draft — not yet live-tested, not submitted to the n8n Creator portal.

The shipped model in this export is **Claude** (Anthropic Chat Model, Claude Haiku `claude-haiku-5-5`). A live trial, if you run one, should use a Gemini swap and must be labelled **“Gemini run, not Claude.”** This workflow has not been tested with Claude (no Anthropic credential was available when it was built). Offline tests only are documented below.

Demo output repo for published Markdown: [wayphantomme/ai-content-engine-demo](https://github.com/wayphantomme/ai-content-engine-demo).

## What it solves

For agencies, shops, and niche sites that want a steady Markdown blog on a static site (Next.js, Astro, Hugo, Eleventy). On a schedule the workflow takes the next topic from a Google Sheets queue (or lets the model pick one in a rotating category), skips topics already published, and respects a daily cap. Claude writes a structured article. A code check holds the post back, with reasons in Slack, if it misses length or section rules, leaves placeholders, repeats a title, or cites statistics or sources you did not supply. Passing posts get a unique slug, an Unsplash cover with the required photographer credit, and are committed to GitHub so the site can rebuild. Optional Slack approval. Every outcome is logged.

## How it works

1. Schedule trigger four times a day (00:00, 06:00, 12:00, 18:00 UTC).
2. The Topics queue and Post log are read from Google Sheets.
3. A planner picks the next topic (rotation, daily cap, dedup by topic and title).
4. Claude writes title, meta description, Markdown body, key takeaways, and FAQ.
5. A quality check may hold the post (`needs_review` in Slack and the log).
6. A unique slug is chosen against the log and files already in the repo.
7. An Unsplash photo is selected, credited, and the required download ping is sent.
8. Markdown with frontmatter is built. If approval is on, Slack must approve before the commit.
9. The file is committed to GitHub under `content/posts`. The topic and post log are updated; Slack gets the outcome.

```mermaid
flowchart TD
  A[Schedule] --> B[Read Topics + Post log]
  B --> C[Pick next topic]
  C --> D{Cap or no topic?}
  D -->|stop| E[End]
  D -->|go| F[Claude writes article]
  F --> G{Quality check}
  G -->|hold| H[Log + Slack needs review]
  G -->|pass| I[Slug + Unsplash cover]
  I --> J{Approval required?}
  J -->|yes| K[Slack approve or hold]
  J -->|no| L[Commit Markdown to GitHub]
  K -->|approve| L
  K -->|hold| M[Log held by editor]
  L --> N[Update log, topic, Slack]
```

## Apps and free tiers

| App | Free tier | What matters here |
| --- | --- | --- |
| Anthropic Claude | **No free tier.** Prepaid credits; official minimum purchase is $5. | Default model in this file is Claude Haiku. Cost note below is an estimate only. |
| Google Gemini (test swap) | Free tier available at Google AI Studio; free-tier content may be used to improve Google products. | Use this only for a labelled “Gemini run, not Claude.” |
| Unsplash API | Free developer app. Demo mode allows 50 requests per hour. | Attribution and the download/ping call are required. Use Header Auth: `Authorization: Client-ID <key>`. |
| GitHub | Free for a public repo. | A fine-grained token with **Contents: Read and write** on that repo only is enough. |
| Google Sheets | Free with a Google account. | Tabs: Topics and Post log. |
| Slack | Free: 90 days of history, up to 10 apps. | Outcomes and optional approval. |
| n8n | Cloud trial or self-hosted Community Edition. | Four scheduled runs per day, plus approval waits if enabled. |

**Estimate only (not measured):** about 3–4k output tokens per article, roughly $0.002 per post on Claude Haiku 5.5 at the listed $0.10 / $0.50 per million tokens (docs.claude.com pricing, checked 6 Dec 2026). Replace with measured usage after a real Claude run.

## Credentials to set up

- **Anthropic account** (`anthropicApi`) — or a **Gemini account** if you are running the test swap
- **Google Sheets account** (`googleSheetsOAuth2Api`)
- **GitHub account** (`githubApi`)
- **Unsplash Access Key** (Header Auth, `httpHeaderAuth`)
- **Slack account** (`slackOAuth2Api`)

In **Set content engine config**, set `sheetId`, tab names, categories, caps, word range, `githubOwner`, `githubRepo`, `githubBranch`, `postsPath`, `postUrlPattern`, `unsplashAppName`, `slackChannel`, and whether approval is required.

Topics headers: `topic_id`, `category`, `topic`, `keywords`, `facts`, `status`, `slug`, `url`, `updated_at`.

Post log headers: `updated_at`, `run_id`, `topic_id`, `category`, `title`, `slug`, `status`, `quality_flags`, `word_count`, `image_id`, `url`, `commit_sha`, `note`.

Put verified figures in the `facts` column. With `strictFacts` on, only those numbers may appear in a published post.

## Setup steps

1. Import `workflow.json`.
2. Create a public (or private) blog repo with a `content/posts` folder, or use the [demo repo](https://github.com/wayphantomme/ai-content-engine-demo).
3. Create the Google Sheet, Unsplash app, and GitHub token. Store secrets in n8n credentials, not in the workflow.
4. Fill the config node. Start with `requireApproval` on if you want to review the first posts.
5. Run once by hand, then enable the schedule.

## Customization

- Swap the **Anthropic Chat Model** (`Claude model`) for **Google Gemini Chat Model** (or another chat model). The chain, parser, and checks stay the same. Label any Gemini trial “Gemini run, not Claude.”
- Edit categories, word range, blocked phrases, daily cap, and posts path in the config node.
- Replace the GitHub commit node with WordPress, Ghost, or a database insert to publish somewhere else.

## Tested

Documented 6 Dec 2026:

- Offline: `node test/codetest.js` — 31 passed, 0 failed (topic pick, rotation, daily cap, dedup, QC including unsupported statistics, slug uniqueness, Unsplash credit, Markdown frontmatter, log rows, template structure).
- Offline: local n8n 2.49.9 import/export round-trip of `workflow.json` succeeded.
- **Not tested live.** **Not tested with Claude.**

No screenshots are included (none existed in the source folder).

## Files

- `workflow.json` — template (34 working nodes + 6 sticky notes, one Schedule trigger).

## Batch variant

[`batch/`](./batch/) holds a lean manual batch version (Gemini, 10 posts per run, staggered scheduled publish dates). It produced the 10 posts in [ai-content-engine-demo](https://github.com/wayphantomme/ai-content-engine-demo/tree/main/content/posts) on 7 December 2026.
