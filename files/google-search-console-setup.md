# Google Search Console — setup for officialreviews.net

**Why you are doing this:** Search Console is the only way to see which pages Google has
indexed, which queries they appear for, and what position they hold. Without it we publish
blind — and Google is where nearly all the traffic will come from.

**Time: about 3 minutes. You never touch the website.**
I put the verification tag in; you only fetch the tag and press one button.

---

## Before you start

Use the Google account you **already have** — the one you use for YouTube.
Do **not** create a new account: one Google account can own both healthadvisory.co.nz and
officialreviews.net as separate properties.

You will never be asked for your password by me, and you should not send it.

---

## The steps

**1.** Open this in a browser:

    https://search.google.com/search-console/welcome

**2.** Sign in with that Google account if it asks.

**3.** Where it says **Add property**, choose the **URL prefix** box (the left one —
not "Domain"). Type exactly:

    https://officialreviews.net/

Then press **Continue**.

**4.** It shows a verification panel. Choose the **HTML tag** method
(it is normally already selected). You will see a line that looks like this:

    <meta name="google-site-verification" content="XXXXXXXXXXXX-XXXXXXXXXXXXXXX" />

**5.** Copy that **whole line** and send it to me here. That is the only thing I need.

**6.** I will paste it into the site's `header.php` next to the Bing tag and tell you
it is in place. Then come back to that same panel and press **Verify**.

It should say **Ownership verified**.

---

## What happens after you press Verify

I take it from there, through Google's API — you do not need to do any of this:

- Submit the sitemap (`post-sitemap1.xml`, `page-sitemap1.xml`) so all 7 live articles
  get queued for crawling
- Request indexing for the pages that matter first
- Pull impressions, click and average-position data by API from then on, the same way
  I already pull Bing data

---

## If something goes wrong

- **"Verification failed"** — usually the tag is not live yet, or a cache is serving the
  old page. Tell me; I purge the cache and we press Verify again.
- **It insists on the "Domain" property type** — stop and tell me. Domain-type
  verification needs a DNS record at Spaceship instead of a tag, and I will give you
  that record to paste.
- **You are asked to confirm you own the site by another method** (DNS, file upload) —
  tell me which one it offers and I will handle the site side.

---

## Reference

- Bing Webmaster Tools for this domain is **already verified** (2 December 2026) — the
  meta tag is in `colormag-pro/header.php`. A ColorMag Pro theme update will wipe it;
  re-check with `curl -s https://officialreviews.net/ | grep -c msvalidate`.
- Bing has **not yet crawled** any page on the site. Verification only grants permission;
  crawling and indexing follow on their own over days to weeks.
