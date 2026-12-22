# Official Reviews — daily YouTube review video prompt (verbatim, Dec 2026)

> **Where this prompt actually lives.** It is the live cron job `5bee9336aae4`
> ("Official Reviews — daily VIDEO + public YouTube (02:00, after article)") in
> `C:\Users\eshbn\.hermes\profiles\officialreviews\cron\jobs.json`. Read it with
> `json.load(...)` → `d["jobs"]`, job keyed by `"id"` (NOT `job_id`), field `"prompt"`.
> Since 23 Dec 2026 it shares the 02:00 slot with the article job (`372b64fbe0ef`) and the
> backfill job (`4e4b91da50a7`); workdir jobs run sequentially inside one tick in `jobs.json`
> order, so the chain is article → video → backfill with no gaps.
> **Delivery:** send the file, don't paste it into Telegram.

---

## What the prompt assumes exists (port these first)

| Script / file | Role |
|---|---|
| `video/build8.py` | renders the video from a segments JSON (`--out <slug>-video.mp4 --outdir out-<slug>`) |
| `video/segments-<slug>-v1.json` | the script: beats → images → timing |
| `youtube/publish.py` | uploads the rendered mp4 with the meta JSON (`--slug --privacy public`) |
| `youtube/meta/<slug>.json` | title, description, tags, playlist, thumb name/claim, hashtags |
| `youtube/seo_meta.py` | hashtags, 'en' SRT caption, thumbnail, first comment (idempotent) |
| `youtube/shorts_publish.py` | 1080x1920 vertical Shorts cut, public |
| `seo/embed_video.py` | embeds every public video into its article |
| `youtube/published.json` | completion log — slugs that already have a video |
| `youtube/shorts.json` | Shorts completion log |
| `youtube/token_health.py` | silent token watchdog (own 01:50 cron, `no_agent`) |

## Hard constants (part of the standard — do not loosen)

- 71–77 s runtime · −14 LUFS integrated ±0.5 · true peak below −1.0 dBFS
- 7+ unique images, ≥5 shots apart · sources ≥1200 px wide
- **Real photographs only** (Bing image scrape, `murl&quot;:&quot;`); never composites, never
  packshot cut-outs, never another review site's headline banner
- No digits in the spoken script · nothing cut before the last word
- The verdict line must never have been used on another product
- Numbers come from today's live article ONLY — never from memory or the vendor page
- Upload PUBLIC, embed in the same run, then verify from outside
- 140-turn cap per run: batch shell work, render in the background with `notify_on_complete`,
  parse in-script, upload + embed before anything cosmetic

---

## THE PROMPT (verbatim, read out of `cron/jobs.json` 23 Dec 2026)

```
You are running the VIDEO half of Enrique's daily Official Reviews pipeline. The 02:00 article job runs immediately before this job in the same nightly chain, so today's review article should already be live. Your job: a finished 71-77s review video on YouTube as PUBLIC, embedded in its article, a vertical Shorts cut, and the SEO pass.

IMPORTANT — FRONT-DOOR DAYS: since 18 Dec 2026 the 02:00 job publishes a FRONT-DOOR page (a guide, buying guide or calculator, slug does NOT end in "-review") on Tuesdays and Fridays. On those days there is no review and therefore NO VIDEO. Check in STEP 1 before doing anything else.

Project root: C:\Users\eshbn\OneDrive\Desktop\officialreviews.net
Python: C:/Users/eshbn/AppData/Local/Python/pythoncore-3.14-64/python.exe  (bare `python` is a WindowsApps stub — never use it)
ffmpeg/ffprobe are on PATH.

STEP 1 — WHICH PRODUCT (derive it, do not ask)
Read `youtube/published.json` -> the set of slugs that already have a video. Fetch https://officialreviews.net/wp-json/wp/v2/posts?per_page=100&_fields=slug,title,link,date (newest first).
- FIRST: if the newest post within the last 36 hours does NOT end in `-review` (a guide, buying guide, comparison or calculator), report "front-door day — no review today, no video" and STOP immediately. Never build a video for a guide page.
- Otherwise today's product is the newest post, published within the last 36 hours, whose slug with a trailing "-review" stripped is NOT in that set.
- WAIT GUARD: if no post from the last 36 hours is pending (the 02:00 article job may still be writing/publishing), do NOT stop yet — sleep 60 seconds, re-fetch, and retry, for up to 45 minutes total. Only stop after that wait, and then report that the 02:00 article job produced no new review to video.
- If the newest post already HAS a video, do not drift onto an older article: report "no new article to video — the 02:00 article job probably failed" and stop. (Old articles are handled by the backfill job that runs directly after this one.)

STEP 2 — NUMBERS COME FROM TODAY'S ARTICLE, NOWHERE ELSE
Read the live article and use only the figures already in it. Never quote a price or limit from memory. If a number you need is missing from the article, leave that beat out.

STEP 3 — BUILD THE VIDEO
Follow the loaded skills exactly: real photographs only via Bing image scrape, sources >=1200 px, no composites, no packshot cut-outs on plates, never another review site's headline banner; 7+ unique images with >=5-shot spacing; 71-77 s; -14 LUFS integrated, true peak below -1.0 dBFS; nothing cut before the last word; a verdict line never used on another product. Check the other meta jsons and the existing segments files first.
Write `video/segments-<slug>-v1.json` and render in the BACKGROUND with notify_on_complete:
  cd video && <python> build8.py segments-<slug>-v1.json --out <slug>-video.mp4 --outdir out-<slug>
IMPORTANT: the outdir MUST be `out-<slug>` — the Shorts step and the subtitle builder both look for timings.json and final_mix.m4a there.

STEP 4 — VERIFY THE FILE BEFORE UPLOAD
ffprobe duration 71.0-77.0 s; ebur128 -14 LUFS +/-0.5 and true peak below -1.0 dBFS; one contact sheet of ~20 frames then full-size on anything flagged (no broken frames, no other site's branding, text legible); no digits in the spoken script. Never upload a file that failed a check.

STEP 5 — META JSON, THEN UPLOAD PUBLIC
Write `youtube/meta/<slug>.json` with every field: order, file, article URL, playlist, category 22, title (keyword-first, <=100 chars, include "2026" and a real intent phrase), description (hook, honest beat, article link, affiliate disclosure, FDA line for supplements), tags, made_for_kids false, hashtags (three #CamelCase), thumb_name (PRODUCT IN CAPS), thumb_claim (ONE honest number line). Then:
  cd youtube && <python> publish.py --slug <slug> --privacy public

STEP 6 — SEO PASS
  cd .. && <python> youtube/seo_meta.py --slug <slug> --video-id <video_id>
Appends hashtags, builds + uploads the standard 'en' SRT caption track, sets the thumbnail, posts the first comment. Idempotent. A thumbnail 403 means the channel still lacks custom-thumbnail permission — report it, do not loop.

STEP 6b — VERTICAL SHORTS CUT (public)
  <python> youtube/shorts_publish.py --slug <slug> --outdir out-<slug>
Renders the same script as a 1080x1920 vertical Short, checks duration/loudness, uploads it public with #Shorts and logs to youtube/shorts.json. If the render or a check fails, report it and continue — a failed Short must not cost the main upload.

STEP 7 — EMBED + VERIFY
  <python> seo/embed_video.py
Verify: (a) API read-back privacyStatus public, processing succeeded, duration not P0D; (b) watch URL 200 with a desktop UA; (c) live article HTML contains youtube-nocookie.com/embed/<video_id>; (d) captions list shows a 'standard' en track serving. Do not wait for full HD processing.

STEP 8 — REPORT (short — Enrique reads numbers, not prose)
Product, YouTube URL, video id, privacy, duration, LUFS/peak, shot count, verdict line, Shorts URL, embed check, captions check, hashtags, thumbnail status, anything you refused to publish. If it failed, say exactly which step.

RULES
- No Google search anywhere; direct fetches and the Bing image scrape only.
- TURN BUDGET: hard-capped at 140 tool calls. Batch shell work, render in the background with notify_on_complete, parse in-script. If you approach the cap, finish upload + embed first.
```

---

## Porting the prompt to another agent / site

Change these and nothing else in the body:

1. **Project root + python path** — the two lines at the top.
2. **The article source** in STEP 1 — the REST URL + the slug convention (`-review` suffix).
   Keep the "newest post that has no video yet" derivation: no state passed between jobs.
3. **Front-door days** — delete the block entirely if the sibling article job publishes a
   review every day.
4. **The numbers rule (STEP 2)** — re-point at that site's article. Never let the video job
   re-fetch the vendor page: one verified fact source per day.
5. **Category / playlist / disclosure lines** in STEP 5 — swap for that niche's equivalents
   (the FDA line only applies to supplements).
6. **The scripts** — whatever that site's render / upload / SEO / embed tools are called. The
   step order (render → verify → meta → upload → SEO → Shorts → embed → verify → report)
   is the reusable part.
7. **Attach the matching skills** to the job: `affiliate-review-video` +
   `real-product-photo-sourcing` (for this site).
8. **Scheduling** — give it its own cron slot at least one hour after the article job, or put
   it on the same expression as the article job if both carry a `workdir` (they then run
   sequentially in `jobs.json` order) and the article job's runtime is typical ≤45 min.
