---
name: youtube-video-seo
description: YouTube video SEO for any channel and any niche — long-form videos and Shorts. Claude writes search-friendly titles, descriptions, tags and thumbnail briefs, plans end screens and cards, runs an upload checklist, then reviews CTR and watch time at 7 and 28 days and fixes what is weak. Works for tutorials, reviews, vlogs, how-to, business, education and kids' learning alike. Use when the user asks to optimise a YouTube title, description, tags or thumbnail, prepare a video for upload, improve discoverability, or work out why a video is not getting views.
---

# YouTube Video SEO

## When to use

Use this skill when the user asks to write or improve a YouTube video title, description, tags or thumbnail, prepare a video for upload, plan search keywords, add end screens or cards, check why a video has low views, or improve a channel's discoverability. It covers long-form videos and Shorts in any niche — tutorials, product reviews, vlogs, how-to, business, cooking, fitness, education, kids' learning, and more.

Do not use it to make the video itself, to buy views or subscribers, or to promise a video will go viral. If the user asks for guaranteed views, subscribers or monetisation, say plainly that no one can guarantee those — SEO improves discoverability, it does not promise results.

## Who does what

Claude runs every step — keyword research, title, description, tags, thumbnail brief, end screens and cards, upload checklist, performance review. The owner is involved only at these points:

1. **Decisions only the owner can make** — video topic, niche and audience, main keyword, thumbnail photo/frame, links for the description. Claude drafts everything; the owner supplies facts and approves.
2. **Accounts, sign-ins and money** — signing in to YouTube Studio, uploading, audience setting, paying for anything. These happen on the owner's own device. Claude never handles passwords or payment credentials.
3. **Approval gates** — the owner approves the exact title, description, tags and thumbnail before anything is published. Nothing uploads without that approval.

Honest exceptions: Claude has no built-in YouTube connection — it works through the owner's YouTube Studio (browser, owner's sign-in) or files the owner shares, and never invents a login. Claude writes the thumbnail brief (subject, text, colours, layout); the image comes from a frame, photo or design the owner makes or approves, and must show what the video actually contains.

## Hard limits — state them honestly

- **No guaranteed views, subscribers or monetisation.** Never write "guaranteed views / viral / monetisation" in a title, description, thumbnail or pitch.
- **No credentials in the skill.** Never put a password, API key, token or bank detail in a skill file, chat or repo.
- **Approval gates are mandatory.** A changed title or thumbnail needs fresh approval.
- **Never invent facts about the video.** Topic, claims, results, links and what's shown must come from the owner or the video itself. Missing fact = ask, don't fill it in.
- **No misleading titles, thumbnails or tags.** They must match what's in the video. No clickbait the video doesn't deliver, no unrelated trending keyword.
- **No keyword stuffing.** Keyword naturally once in the title, once or twice in the description, varied related tags.
- **No bought views, subscribers or engagement.** They don't count toward real watch time and can get the channel penalised.
- **Copyright:** thumbnails, music and clips must be the owner's own or licensed. Never take another channel's thumbnail or clip.

## Kids' content — only if the video is made for children

Most channels skip this section. If (and only if) the video is made for children:

- It **must** be marked "made for kids" in YouTube Studio. That turns off comments, personalised ads and some features — YouTube's rule, not a choice. Never write metadata that tries to get around it, and never collect children's personal information.
- Parents search skill + audience ("animal sounds for kids", "learn colors for toddlers") — build the keyword that way.
- Worked example: Bunny Sounds (@BunnySoundsKids), a live kids' learning channel where every video teaches something (sounds, animals, colors, numbers, letters), long-form 16:9 plus 60-second 9:16 Shorts. Its Episode 1, "Count 1 to 10 for Kids with Bunny | Numbers", is used as the kids example in the templates. It is one example niche, not the frame for other channels — a tutorial, review or vlog channel follows the same workflow with its own niche, audience and voice.

## The rules in short (the checker enforces these)

Run every title / description / tags set through `scripts/check_seo.py` before the approval gate:

| Rule | Target |
|---|---|
| Title length | Under 60 characters where possible; never over 100 (YouTube's limit) |
| Main keyword in the title | Yes — near the start |
| Main keyword in the description | Yes — in the first 2 lines |
| Description length | At least 100 characters; 200–400 is good for most videos |
| Tags | 5–15 tags; total under 500 characters; no duplicates, no stuffing |
| Hashtags | 2–3 maximum, in the description |
| Thumbnail text (brief) | 3–5 words maximum, readable at small size |
| Audience setting | "Made for kids" only for kids' videos; otherwise not made for kids |

Score 80+ passes. Below 80 must be fixed before the approval gate.

## Workflow

### Step 1 — Brief (decisions first, no writing before this)

Collect and write down, in `templates/upload-checklist.md`:

1. **Niche and audience:** what the channel is about and who watches (e.g. Shopify tutorials for beginners; home cooking for busy parents; toddlers aged 2–4 with a parent). This drives every later choice.
2. Video type: long-form (16:9) or Short (60 s, portrait 9:16).
3. Topic and promise: what the viewer gets — learns, sees, decides or feels. One clear promise per video.
4. Main keyword: the exact phrase that viewer would search. One per video (Step 2).
5. What is actually in the video, in order — timestamps and description must match it.
6. Thumbnail source: which frame/photo, who makes it.
7. Links for the description — only links the owner gave.
8. Playlist the video belongs to.

Do not start Step 3 until the owner confirms the brief. A missing niche/audience or main keyword is a blocker, not something to guess.

### Step 2 — Keywords (one main, a few supporting)

1. Start from what the viewer types into YouTube search, not what the creator calls the video. Tutorial viewers search the task ("how to set up shopify payments"); review viewers search product + verdict ("iphone 17 review", "best budget microphone 2026" — only use a year if the video is genuinely current); vlog viewers search place/topic + vlog; parents search skill + "for kids".
2. Pick **one main keyword** — the phrase the title and first 2 description lines are built around.
3. Pick **3–5 supporting keywords**: close variations and related phrases for the description and tags. Don't repeat the main keyword as every tag.
4. Check truth: if the video doesn't actually deliver that phrase, pick a different keyword.
5. Keep a running list of the channel's recurring keywords and reuse them so the channel builds around the same topics — never force one onto a video it doesn't fit.
6. Shorts: same rule, shorter title, keyword in the first few words (titles get cut off in the feed).

### Step 3 — Title (keyword-first, curiosity + clarity, under 60 characters)

1. **Keyword first** — at or near the start, visible in search results.
2. **Under 60 characters where possible**, never over 100. Count and report the count.
3. **Curiosity + clarity together** — clear what the viewer gets, plus a reason to click (question, number, result, tension). Never curiosity without clarity.
4. **One idea per title.**
5. **Channel voice** — match the niche: plain and trustworthy for tutorials/reviews, personal for vlogs, simple words a parent reads aloud for kids. No ALL CAPS, max one exclamation mark, at most one emoji if it fits the channel style.
6. **Shorts titles shorter and punchier** than long-form.
7. Write **3 title options**, score each with `scripts/check_seo.py`, owner picks at the gate.

Before / after examples across niches (character counts include spaces):

| # | Before (weak) | Why weak | After (fixed) | Chars |
|---|---|---|---|---|
| 1 | My new video!!! | No keyword, no topic | Shopify Payments Setup for Beginners \| Step by Step | 51 |
| 2 | How to design a Shopify store — full tutorial for beginners step by step 2026 | Over 60, year-stuffed, keyword buried | Shopify Store Design for Beginners \| Full Tutorial | 50 |
| 3 | Unboxing and first impressions and honest review of the new microphone I bought | Stuffed, over 60, no verdict | Best Budget Microphone? Honest Review & Sound Test | 50 |
| 4 | Travel vlog part 7 | Means nothing to a new viewer | 48 Hours in Istanbul \| Food, Bazaars & Bosphorus | 48 |
| 5 | Easy recipe | Too broad, nobody finds it | 15-Minute Chicken Biryani \| Easy Weeknight Recipe | 49 |
| 6 | Workout | Single word, no promise | 20-Minute Home Workout \| No Equipment, Full Body | 48 |
| 7 | Fun video for kids!!! | No keyword, vague | Animal Sounds for Kids \| Cow, Lion & Duck with Bunny | 52 |
| 8 | Counting numbers 1 2 3 4 5 6 7 8 9 10 fun learning video | Stuffed, over 60, unreadable | Count 1 to 10 for Kids \| Fun Numbers with Bunny | 47 |

Use `templates/title-formulas.md` — pick the formula that fits the niche, fill it with the real keyword.

### Step 4 — Description (first 2 lines carry keyword + promise)

1. **Lines 1–2:** main keyword in the first sentence + one sentence on what the viewer gets. E.g. tutorial: "Set up Shopify payments step by step — by the end your store can take card payments." Review: verdict up front. Vlog: where and what happens. Kids: what the child learns.
2. **What the video covers (2–4 sentences)** — only what's actually in it.
3. **Timestamps/chapters (long-form only):** `0:00` format, checked against the real video, first at `0:00`, at least 3, at least 10 seconds apart. Shorts get none.
4. **Links:** channel, playlist, then owner-approved links only.
5. **Hashtags: 2–3 maximum** at the end — channel hashtags plus one topic hashtag.
6. **Length:** 100+ characters; 200–400 good for most. Write for a viewer scanning quickly.

Use `templates/description-long-form.md` / `templates/description-shorts.md`. Fill every bracket — no placeholder is ever published.

### Step 5 — Tags

1. **5–15 tags**, total under 500 characters (YouTube's limit; checker reports it).
2. Order: main keyword first, then supporting keywords, then the channel's recurring tags (topics the channel always covers — reuse across videos so YouTube learns the channel). Shorts may add one Shorts tag; never tag long-form as a Short or vice versa.
3. **No stuffing:** no near-duplicate tags, no tag for a topic the video doesn't cover, no single common word alone ("video", "fun", "tutorial").
4. Run through `scripts/check_seo.py` — it flags duplicates and over-limit totals.

### Step 6 — Thumbnail (one clear subject, big text, high contrast)

1. **One clear subject** — the product, result, place, face or character the video is about. Never crowd it.
2. **3–5 words maximum**, readable at phone/search size. Test shrunk. E.g. "Payments Setup — Done", "Honest Verdict", "48 Hours in Istanbul", "Count 1 to 10!".
3. **High contrast** — bright subject on plain/dark background or dark text on bright. A white subject on white disappears.
4. **Consistent channel style** — same layout, colours, font, subject position, so viewers recognise the channel at a glance. Don't redesign every video.
5. **Must match the video** — product/place/number shown must appear in it. No fake surprise, no "You won't believe…" the video doesn't deliver.
6. **Long-form:** custom 1280x720 thumbnail; it heavily decides the click — spend real time. **Shorts:** YouTube uses a frame; pick a clear, unblurred frame in Studio and make the first 1–2 seconds already show the subject.
7. Check beside 3–4 older channel thumbnails: belongs? readable? truthful? Fix before the gate if not.

### Step 7 — End screens and cards (long-form)

1. **End screens in the last 20 seconds only**, max 2 elements: next video in the same series/topic (most valuable), plus subscribe button or playlist. YouTube content only, never an outside site or unrelated topic. Mention it in the closing line so it's expected.
2. **Cards: 1–2**, at the moment the viewer would want the linked video. None in the first 30 seconds.
3. **Shorts:** no end screens/cards — last 2–3 seconds point to the next video in words/voiceover; description links the playlist.
4. Every link must go to a video/playlist that exists — check before upload.

### Step 8 — Upload checklist + approval gate

Complete `templates/upload-checklist.md`, then stop for owner approval of exact title, description, tags, thumbnail/frame. Checklist, every video:

- [ ] Title keyword-first, under 60 chars, count reported, owner picked 1 of 3
- [ ] Description keyword + promise in first 2 lines, timestamps checked (long-form), approved links only, 2–3 hashtags
- [ ] Tags 5–15, under 500 chars total, no duplicates/stuffing, main keyword first
- [ ] Thumbnail one subject, 3–5 words, high contrast, consistent, truthful (Shorts: best frame, opening shows subject)
- [ ] Playlist, language, audience setting correct ("made for kids" only for kids' videos)
- [ ] End screen last 20 s + 1–2 cards, links checked (long-form)
- [ ] Visibility exactly as owner chose; publish/schedule time if scheduled
- [ ] `scripts/check_seo.py` on final set, score 80+

Upload on the owner's device/sign-in, paste approved text exactly (don't reword at upload), then open the live page and verify title, first 2 description lines, thumbnail, playlist, end screen. Record the live URL.

### Step 9 — Review at 7 and 28 days, fix what's weak

Don't judge after 1 day. Check:

1. **CTR** — share who saw the thumbnail and clicked. Small channel: ~2–4% ordinary, 4%+ good. Compare with the channel's own videos, not big channels.
2. **Average view duration / watch time** — e.g. 2+ minutes on a 4-minute video is strong. Watch time matters more than views alone.
3. **Traffic sources** — Search means SEO is working; Suggested/Browse means it fits beside other videos; Shorts feed is its own thing.

| What you see | Usually means | Change |
|---|---|---|
| Low CTR, watch time fine | Thumbnail/title not winning the click; video is good | Thumbnail first (clearer subject, bigger text, contrast), then another title from Step 3's options. One change at a time. |
| CTR fine, viewers leave early | Opening doesn't deliver the title's promise, or slow start | Don't touch thumbnail. Fix next video's opening: promise + subject in first 10 seconds, cut slow intros. Correct any over-promise in title/thumbnail. |
| Both low | Topic/title/keyword mismatch with viewer demand | Don't re-upload. Note topic as weak, recheck Step 2 keyword, pick a different topic next. |
| Mostly Search traffic | Keyword is right | Keep the pattern, link the series with end screens/playlists. |
| Mostly Suggested/Browse | Fits beside other videos; keyword brings little search | Verify keyword is in title + first 2 lines; if yes, lean into Suggested with same-series videos. |
| Short gets views, long-form doesn't | Shorts viewers don't auto-convert | Link Short to matching long-form in description/closing line; make long-form on same topic. |

Change **one thing at a time**, wait 7 days to judge. Never re-upload the same video to chase a number (resets history). Record every change, date, CTR and view duration before/after. Never present one video's numbers as proof of monetisation — Partner Program (1,000 subscribers + 4,000 public watch hours in 12 months) is a whole-channel target, not a promise.

## How to run one video's SEO

1. Brief in `templates/upload-checklist.md`, owner confirms (Step 1).
2. Main + supporting keywords (Step 2).
3. 3 titles from `templates/title-formulas.md`, scored (Step 3).
4. Description + tags from templates (Steps 4–5).
5. Thumbnail brief, end screen/card plan (Steps 6–7).
6. Checker until 80+ (Step 8).
7. Owner approval gate, upload on owner's device, verify live, review at 7/28 days (Steps 8–9).
