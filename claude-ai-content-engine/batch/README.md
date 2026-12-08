# AI Content Engine — batch 10 posts (Gemini)

**Status:** Test batch. Live-run on 7 December 2026 with Google Gemini (`gemini-3.5-flash-lite`), labelled **"Gemini run, not Claude."** The full engine (Claude, Google Sheets topic queue, Unsplash cover, Slack) is in the parent folder [`../`](../) and is still in progress.

Demo output: [wayphantomme/ai-content-engine-demo](https://github.com/wayphantomme/ai-content-engine-demo/tree/main/content/posts) (10 Markdown posts, scheduled publish dates 8–17 December 2026).

This is a lean, manual version of the Content Engine. One click writes 10 SEO articles and commits each one to a GitHub repo as a Markdown file, with staggered future publish dates.

## How it works

1. **Manual trigger** — click **Execute workflow** once. There is no schedule.
2. **Batch plan** (Code) — outputs 10 topics, each with a unique slug and a scheduled `publishDate`: one per day from 8 to 17 December 2026, each at a different hour (WITA, UTC+8). `generatedAt` is the run time.
3. **Basic LLM Chain** with **Google Gemini Chat Model** (`models/gemini-3.5-flash-lite`) and a **Structured Output Parser** (title, description, tags, bodyMarkdown). Batching is **batch size 1 with an 8 s delay** between items to stay under the Gemini free-tier limit of about 15 requests per minute. The node retries up to 3 times, 5 s apart.
4. **Build Markdown file** (Code, one item at a time) — pairs each article with its plan item and builds frontmatter (`title`, `description`, `date` = scheduled publish date, `generated` = run time, `tags`, `author`, `model`, `draft`) plus the body. Sets `fileName` = `content/posts/<slug>.md` and the commit message.
5. **Commit Markdown post to GitHub** — GitHub file **create** on `main`. **On Error: Continue**, so if one path already exists (GitHub create fails on an existing file), the other posts still commit.
6. **Done** — returns slug, scheduled date, commit SHA and file URL per post.

## Scheduled dates, not backdating

`date` in each post is a **scheduled publish date** (a content calendar). `generated` is the actual run time, and the git commits carry their real commit time. Nothing is backdated.

## Credentials

| Credential | Used by | Free tier |
| --- | --- | --- |
| **Google Gemini account** (`googlePalmApi`) — API key from [Google AI Studio](https://aistudio.google.com) | Google Gemini Chat Model | Free tier available; free-tier content may be used to improve Google products. About 15 requests per minute. |
| **GitHub account** (`githubApi`) — fine-grained personal access token with **Contents: Read and write** on the target repo only | Commit Markdown post to GitHub | Free for public repos. |

Credential IDs are empty in this export; pick your own credentials after import.

## Setup

1. Import `workflow-batch-gemini.json` (n8n: **… → Import from File**).
2. Attach the Gemini and GitHub credentials above.
3. In **Commit Markdown post to GitHub**, set **Owner** and **Repository** to your blog repo (default here: `wayphantomme/ai-content-engine-demo`, branch `main`).
4. Optionally edit the topics and `publishDate` values in **Batch plan: 10 topics with scheduled dates**.
5. Click **Execute workflow** once and wait until all 10 commits finish.

## Customization

- **Use Claude:** swap the **Google Gemini Chat Model** sub-node for an **Anthropic Chat Model**. The chain, parser, Markdown builder and GitHub node stay the same. Update the `model` frontmatter line in **Build Markdown file** to the Claude model name. Anthropic has no free tier.
- Change the topic count, slugs or dates in the batch plan Code node.

## Files

- `workflow-batch-gemini.json` — the batch workflow (8 working nodes + 3 sticky notes, one Manual Trigger).
