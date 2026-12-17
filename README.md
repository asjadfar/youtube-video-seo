# YouTube Video SEO Skill

A free Claude skill for YouTube video SEO — long-form videos and Shorts, for **any channel and any niche**: tutorials, product reviews, vlogs, how-to, business, cooking, fitness, education, kids' learning, and more.

Claude handles the work end to end — keywords, titles, descriptions, tags, thumbnail brief, end screens and cards, upload checklist, and the 7/28-day performance review — with the owner involved only for decisions, accounts/sign-ins, and approval gates. Nothing is published until the owner approves the exact title, description, tags and thumbnail.

## What it does

Takes one video from brief to published-and-reviewed in one repeatable workflow:

1. **Brief** — niche and audience first, then video type, topic/promise, main keyword, what is actually in the video, playlist, thumbnail source, links.
2. **Keywords** — one main keyword per video (the phrase that niche's viewers actually search), plus 3–5 supporting keywords, all true of the video.
3. **Title** — keyword-first, curiosity + clarity, under 60 characters where possible, 3 options with before/after examples across niches (tutorial, review, vlog, recipe, workout, kids).
4. **Description** — keyword + promise in the first 2 lines, what the video covers, timestamps/chapters for long-form, approved links, 2–3 hashtags maximum.
5. **Tags** — 5–15 tags, main keyword first, total under 500 characters, no duplicates, no stuffing.
6. **Thumbnail** — one clear subject, 3–5 words of big readable text, high contrast, consistent channel style; different guidance for long-form vs Shorts.
7. **End screens and cards** — last 20 seconds, next video in the same series, 1–2 cards, links checked.
8. **Upload checklist + approval gate** — nothing uploads until the owner approves the exact final versions.
9. **Performance review** — CTR, average view duration / watch time, and traffic sources at 7 and 28 days, with what to change when CTR is low vs when watch time is low.

A built-in checker (`scripts/check_seo.py`) scores every title/description/tags set 0–100; 80+ passes.

## Who it's for

Any creator who wants a video found: a tutorial channel whose viewers search the task, a reviewer whose viewers search product + verdict, a vlogger, a cooking/fitness/business channel, or a kids' learning channel (made-for-kids rules are covered in their own section, applied only to kids' videos). The brief starts with your niche and audience, so the keyword, title voice and examples adapt to your channel — you don't read past another niche's rules.

## Example channel

The workflow is proven on a live channel and the templates carry worked examples from several niches, including:

- **Tutorial example** — "Shopify Payments Setup for Beginners | Step by Step" (title options, description, Shorts cut).
- **Kids' learning example** — Bunny Sounds (https://www.youtube.com/@BunnySoundsKids), a live channel where every video teaches something (sounds, animals, colors, numbers, letters), long-form 16:9 plus 60-second 9:16 Shorts. Episode 1, "Count 1 to 10 for Kids with Bunny | Numbers", is the worked kids example. It's one example niche, not the frame for other channels.

Built by Asjad Farooq, Shopify Store Designer.

## Files

```
youtube-video-seo/
├── README.md                                  # this file
└── youtube-video-seo/
    ├── SKILL.md                               # the Claude skill — the workflow itself
    ├── scripts/
    │   └── check_seo.py                       # scores a title / description / tags set (0–100, pass is 80+)
    └── templates/
        ├── title-formulas.md                  # 8 title formulas by niche, with worked examples
        ├── description-long-form.md           # description template + tutorial & kids examples
        ├── description-shorts.md              # Shorts description template + examples
        └── upload-checklist.md                # brief + upload checklist + approval gate + review
```

## Setup

### 1. Get the brief first

Fill in `templates/upload-checklist.md` (Step 1 of `SKILL.md`): niche, audience, video type, topic/promise, main keyword, what is in the video, playlist, thumbnail source, links. Do not start writing until the owner confirms the brief.

### 2. Score every set before the approval gate

```bash
python3 youtube-video-seo/scripts/check_seo.py seo.json
```

```json
{
  "title": "Shopify Payments Setup for Beginners | Step by Step",
  "keyword": "shopify payments setup",
  "description": "Shopify payments setup for beginners, step by step — by the end of this video your store can take card payments.\n\nIn this video we turn on Shopify Payments, add your payout bank account, and run a test order.\n\n#ShopifyTutorial #ShopifyForBeginners #EcommerceTips",
  "tags": ["shopify payments setup", "shopify payments for beginners", "how to set up shopify payments", "shopify tutorial", "shopify for beginners"]
}
```

Fix everything below 80 before the approval gate.

### 3. Upload on the owner's device

Uploading happens in YouTube Studio on the owner's device, with the owner's sign-in. Claude prepares everything; the owner applies it. Never paste a password or credential into a skill file, chat, or repo.

### 4. Use in Claude

Copy the `youtube-video-seo/` folder into a Claude skills directory, or point Claude at `youtube-video-seo/SKILL.md`. Then ask, for example: "Optimise my Shopify payments tutorial using the youtube-video-seo skill. Niche: Shopify tutorials for beginners. Main keyword: shopify payments setup." Or for any niche: "Use the youtube-video-seo skill on my new video — niche, audience and topic are…"

## Honest limits — read before using

- **No guaranteed views, subscribers or monetisation.** SEO improves discoverability; it does not promise views, watch hours, or Partner Program acceptance.
- **No direct YouTube connection.** Uploads/settings go through YouTube Studio on the owner's device.
- **No credentials in the skill.** Logins and payments stay on the owner's device.
- **Approval gate is mandatory.** A changed title/thumbnail needs fresh approval.
- **Never invent facts about the video.** Missing facts are asked, not guessed.
- **Made-for-kids rules (kids' videos only).** Children's videos must be marked "made for kids" — YouTube's rule, not a choice.
- **No misleading metadata, no keyword stuffing, no bought views/subscribers.**

## Price

Free. Use it, share it, adapt it to your niche.
