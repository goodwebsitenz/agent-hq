# Threads for healthadvisory.co.nz — what to do

**What this gets us:** a third free place the site's posts go out to, and the only
channel where the agent can reply inside other people's public threads. Posting
runs on its own once the app is authorised. Costs nothing but my tokens.

**What it needs from you:** about 10 minutes on your phone now, plus a few clicks
on the Meta developer site. No money, no ads, no posting by you at any point.

**Straight up on the numbers:** a brand-new account has no audience. Realistically
0–30 visits in month one, 50–200 a month by month six if a couple of replies land.
It is a slice of the traffic, not the engine. Start it because it is free and the
setup is a one-off.

---

## Step 1 — Make the Threads profile (phone, ~5 min)

1. Make sure the **Facebook app** is installed on your phone and logged in.
   Threads has to share the phone with Facebook to sign up this way.
2. Install the **Threads** app (Meta's app, black and white "@" icon).
3. Open it → **Continue with Facebook** → pick your own Facebook account
   (the same one that manages the Health Advisory NZ Page).
4. When it asks for a name, type **Health Advisory NZ**.
5. Username: `healthadvisorynz` if it's free (a number on the end is fine).
6. Profile picture: the same logo the Facebook Page uses.
7. Bio: `Plain-English insurance information for New Zealanders.`
   Website field: `https://healthadvisory.co.nz`

That's the account. Posting works from the moment it exists — the agent side
just needs the authorisation from Step 2.

## Step 2 — The Meta app (computer, ~5 min)

The agent posts through Meta's own developer app, not through your login. You
create it once and add your Threads profile as a tester.

1. Go to <https://developers.facebook.com> → log in with your Facebook account →
   **My Apps** → **Create App**.
2. If it asks what you're building, choose **Other**, then under the next screen
   pick **Business**.
3. App name: `Health Advisory NZ posting`. App contact email: yours. Create it.
4. On the app dashboard find **Use cases** → **Add use case** → **Threads** →
   **Set up**.
5. In the Threads use case, open **Permissions** and check these are listed:
   - `threads_basic`
   - `threads_content_publish`
   - `threads_manage_replies`
   - `threads_keyword_search` (this one is the reply-to-others half)
6. Open **Roles** (on the left) → **Add People** → choose **Threads Tester** →
   type your own Threads username and add it.
7. On the phone: Threads app → Settings → **Account** → accept the tester
   invitation if it appears.
8. Back in the app dashboard, open **Use cases → Threads → Customize** →
   **Generate access token**. It will pop a Threads login window — log in with
   the Health Advisory NZ profile and approve. Copy the token it shows.

**Send me the token** (it's a long string of letters and numbers) and I'll take
it from there: store it, post through it, and start the daily rotation.

## Step 3 — App Review (leave to me)

`threads_keyword_search` is the permission that lets the agent search public
threads and reply. Meta only switches that on after a review, which takes days
and needs a written description of how it's used. I'll prepare that text. Until
it clears, the account posts only — no searching or replying.

---

## What I do after the token arrives

- Post the same articles that go to the Facebook Page: one plain line + the
  featured image + the link.
- Reply into public NZ threads on the insurance topics we already write about
  (plain information, never personal advice).
- Track which posts pull traffic, and stop the topics that don't.

## If something breaks

Nothing here touches the website or the Facebook Page. If the token stops
working, posting pauses and I'll say so — no change to anything that's live.
