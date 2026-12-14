# Google Search Console for healthadvisory.co.nz — what to do

**What this gets us:** the only place Google shows which searches the site appears
for and at what position. Right now that number doesn't exist anywhere — Bing's
report only covers Bing, and Google is most of the NZ search market.

**What it costs:** nothing. Verification adds one `<meta>` tag to the homepage —
no analytics script, no tracking of visitors, no ads.

---

## You do this once (~5 minutes)

**1. Sign in to Google**
<https://search.google.com/search-console>
Any Google account works. A dedicated one for the site is cleaner.

**2. Add the property**
Click **Add property** → choose **URL prefix** → enter exactly:

```
https://healthadvisory.co.nz
```

www and http both 301 to this, so one property covers them.

**3. Choose the HTML tag method**
Google shows a line like:

```html
<meta name="google-site-verification" content="AbC123...xyz" />
```

Copy **only the code between the quotes** after `content=`.

**4. Paste it into WordPress**
Open <https://healthadvisory.co.nz/wp-admin/admin.php?page=wpseo_page_settings#/site-connections>

Yoast SEO → Settings → **Site connections** → the **Google** field → paste → **Save changes**.
(That field is empty right now — checked 9 Dec.)

**5. Verify**
Back in Search Console → **Verify**. It should pass straight away. If it fails,
flush WP Rocket's cache and retry once.

**6. Submit the sitemap**
Search Console left menu → **Sitemaps** → enter `sitemap_index.xml` → **Submit**.
It should report Success. (The sitemap is already live and already declared in
robots.txt — this step only speeds up new-post discovery.)

**7. Give the agent read access** — pick one:

- **Easier for you:** create the Google account for the site, then in Search Console
  → **Settings → Users and permissions → Add user**, add that address with **Full**
  permission, and send me the login. I read it from then on without you touching it.
- **No password sharing:** add your own account only. I then can't read it, so you'd
  have to paste the numbers whenever you want a read.

---

## What happens after

- Data starts landing within 24–48 hours; query positions need about two weeks of history.
- Once I have access, the weekly read becomes: Google queries and positions, Bing
  impressions and clicks, WP Statistics visitors — one report instead of two sources.

## To undo

Delete the code from the same Yoast Google field and save. The meta tag disappears
from the homepage; nothing else on the site changes.
