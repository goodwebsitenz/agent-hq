# Two logins, 5 minutes — what to do

**Written 10 December 2026 · Official Reviews.net**

Both of these need your account, not mine. Nothing else on the site is waiting on you.
Bing is already being fed by IndexNow; these two are for video click-through and for the
search data you can't otherwise see.

---

## 1. YouTube phone verification — unlocks custom thumbnails (90 seconds)

**Why:** the API refused the thumbnail upload on both videos with HTTP 403. Custom thumbnails
are an "intermediate feature" that a channel only gets after phone verification. Right now both
videos show an auto-picked frame from the video, which is the weakest possible thumbnail.

**Steps**

1. Open **https://www.youtube.com/verify** — make sure you are signed in as the Google account
   that owns the **Official Reviews** channel (not your personal one).
2. Choose **Phone number**.
3. Type your mobile number → **Get code**.
4. Enter the 6-digit code YouTube texts you → **Submit**.

**What it unlocks:** custom thumbnails, videos longer than 15 minutes, live streaming.

**Then tell me one line — "YouTube verified"** — and I run:

```
python seo/yt_thumb.py --all
```

That sets each video's thumbnail to the same 16:9 hero image used on its article. Takes seconds,
and I'll send you a screenshot of the result to check.

---

## 2. Bing Webmaster Tools — two routes, pick one

**Why:** Bing has **zero** pages from your site indexed (checked 10 Dec: `site:officialreviews.net`
returns no results). ChatGPT Search and Copilot retrieve from Bing's index, so being absent there
means you can't be recommended no matter how good the page is. IndexNow is already pushing your
URLs; Webmaster Tools is how you *see* what Bing does with them — crawl errors, queries, clicks.

### Route A — the fast one, recommended (2 minutes)

1. Open **https://www.bing.com/webmasters**
2. Sign in with any Microsoft account (a fresh one is fine, it doesn't have to be your Google one).
3. Click **Import from Google Search Console**.
4. Approve the Google permission screen and pick **officialreviews.net**.

It copies the verification and the sitemap across automatically. Nothing to send me.

### Route B — manual, only if Route A doesn't list the site

1. In Bing Webmaster Tools: **Add site** → enter `https://officialreviews.net/` → **Add**.
2. On the verification screen choose **Meta tag** (not XML file, not DNS).
3. Bing shows something like:

   ```html
   <meta name="msvalidate.01" content="0123456789ABCDEF0123456789ABCDEF" />
   ```

4. **Send me only the long code** (the `0123456789ABC…` part). SiteSEO has a dedicated Bing
   verification field, so I place it and you just click **Verify**.

---

## After each one is done

- **YouTube:** I upload both thumbnails with `seo/yt_thumb.py`, then send you the before/after.
- **Bing:** I confirm the sitemap shows **Success** and, a few days later, report back how many
  pages Bing has actually indexed versus the 16 in your sitemap.

## What I'm already running without you

- **IndexNow** — every new article pings Bing the moment it publishes (25 URLs submitted, 202 accepted).
- **Sitemap** — healthy, self-updating on every edit.
- **Video embeds** — both review videos now sit inside their articles, lazy-loaded.
- **Daily pipeline** — one product per day: article → video → private upload, promoted at 17:55.

## The two things that actually move traffic long-term

Neither is a settings toggle, so neither is in a checklist above:

1. **Volume** — 58 products left, one a day.
2. **Links** — the site is three weeks old with none. Everything else on this page is groundwork
   that pays off *once* those are happening.
