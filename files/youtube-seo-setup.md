# YouTube SEO — the two clicks only you can do

Channel: **Official Reviews** @officialreviewsnet (`UCiJkk0NSEsIyB9xScXwNy5A`)
Signed-in account must be **Eshbn84@gmail.com** (the channel owner).

Why these two: without #1 every video wears an auto-grabbed frame that is unreadable at
search-result size, and without #2 there are no transcripts — YouTube's own speech
recognition mangles "ProDentim", "BioDynamix" and "Smart Water Box".

---

## 1. Phone verification — unlocks custom thumbnails

Do this on your **phone** (verification is account-level, any device works).

1. Open **https://www.youtube.com/verify**
2. Country: **New Zealand (+64)**
3. Choose **Text message (SMS)** or voice call, enter your number
4. Enter the 6-digit code
5. Tap **Verify**

Result: custom thumbnails unlock — usually straight away, sometimes a few minutes.
Then I generate all three thumbnails from the video frames.

---

## 2. Google consent — unlocks captions / true transcripts

This one must be done in **Chrome on the PC**, not on your phone. The OAuth callback
returns to `localhost:8765` on this machine, so a phone browser cannot complete it.

1. I open the consent tab on the desktop (ask me to re-open it if it is closed)
2. Pick **Eshbn84@gmail.com**
3. Google shows *"Google hasn't verified this app"* → **Advanced** → **Go to official-reviews (unsafe)**
4. Both permission boxes are already ticked → **Continue** → **Allow**
5. It must end on **"Done - authorised. You can close this tab."**

Result: the token gains `youtube.force-ssl`, which is what `captions.insert` and
`comments.insert` require. I then upload a hand-timed SRT for every video built from the
exact script, and pin a comment with the article link.

---

## What I do once both are done

1. Verify the token holds the new scope, and that captions/list no longer 403s
2. Three custom thumbnails — 1280×720, generated from the video frames, under 2 MB
3. Hand-timed SRT per video, uploaded, `en`, name "English (Official Reviews)"
4. Retitle with the freshness + intent tokens the ranking pages use:
   - `Smart Water Box Review 2026: $39 Plan vs $145 Build`
   - `ProDentim Review 2026: Does the 3.5 Billion Bacteria Claim Hold?`
   - `Joint Genesis Review 2026: Why the 2-Bottle Pack Is the Bad Buy`
5. Pin a comment with the review link on each video
6. Add a 1080×1920 vertical Shorts export to the 03:00 job as a third output
7. Fold hashtags, captions and the thumbnail step into the daily video job so no future
   upload ships without them

## Already done, no action needed

- Hashtags added to all three descriptions (`#ProDentim #OralProbiotic #DentalHealth`,
  `#JointGenesis #JointHealth #JointSupplement`, `#SmartWaterBox #WaterFromAir #OffGridWater`)
- Channel About text, channel keywords and default language filled in (all were empty)
- Videos publish **public at upload** and embed into the article in the same run

## Known caveat

The OAuth app is still in **Testing** mode, so the refresh token expires every 7 days. When it
does, the 03:00 job fails with "refresh failed" and needs this consent redone. Publishing the
app to Production (sensitive-scope verification, officialreviews.net privacy page as the
policy URL) removes that expiry — worth doing once the channel has content behind it.
