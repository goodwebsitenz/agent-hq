# One login left — Bing Webmaster Tools

**Written 10 December 2026 · Official Reviews.net**
**Updated tonight: the YouTube half of this page is done and moved to its own sheet.**

Phone verification is through, so custom thumbnails are unlocked and I'm handling those.
What is still open here needs your Microsoft account, nothing else.

---

## Bing Webmaster Tools — why it matters

Bing had **zero** pages from the site indexed (checked 10 Dec). ChatGPT Search and Copilot
retrieve from Bing's index, so being absent there means the site can't be recommended no matter
how good the page is. IndexNow is already pushing every new URL; Webmaster Tools is how we
*see* what Bing does with them — crawl errors, queries, clicks.

### Route A — the fast one, recommended (2 minutes)

1. Open **https://www.bing.com/webmasters**
2. Sign in with any Microsoft account (a fresh one is fine, it does not have to be the Google one).
3. Click **Import from Google Search Console**.
4. Approve the Google permission screen and pick **officialreviews.net**.

It copies the verification and the sitemap across automatically. Nothing to send me.

### Route B — manual, only if Route A does not list the site

1. In Bing Webmaster Tools: **Add site** → `https://officialreviews.net/` → **Add**.
2. On the verification screen choose **Meta tag** (not XML file, not DNS).
3. Bing shows something like:

   ```html
   <meta name="msvalidate.01" content="0123456789ABCDEF0123456789ABCDEF" />
   ```

4. **Send me only the long code** (the `0123456789ABC…` part). SiteSEO has a dedicated Bing
   verification field, so I place it and you just click **Verify**.

---

## After that

I confirm the sitemap shows **Success** and, a few days later, report how many pages Bing has
actually indexed against the 16 in the sitemap.

## What I'm already running without you

- **IndexNow** — every new article pings Bing the moment it publishes (25 URLs, 202 accepted).
- **Sitemap** — healthy, self-updating on every edit.
- **Video embeds** — every review video sits inside its article, lazy-loaded.
- **Daily pipeline** — one product a day, split in two jobs: article at 02:00, video at 03:00.
  Videos now go **public at upload** and embed in the same run, so nothing sits private.

## What actually moves traffic long-term

Neither is a settings toggle, so neither is on the checklist above:

1. **Volume** — 58 products left, one a day.
2. **Links** — the site is weeks old with none. Everything else here is groundwork that pays off
   *once* those are happening.
