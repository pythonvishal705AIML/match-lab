# Match Lab

A tiny app that scores your dating profile, rates a match's compatibility, and hands you openers — for **any** app (Hinge, Aisle, Tinder, Bumble, anything). It works by you typing in what's visible on a profile, so it needs no access to the app itself: nothing is scraped, no account is touched, nothing is liked or messaged for you.

## Install on your phone

**Easiest (no hosting):** email/AirDrop `index.html` to your phone and open it. It runs fully offline. To pin it: browser menu → **Add to Home Screen**.

**As a real installable app (recommended):** host the 4 files on any static host, then open the URL on your phone and tap **Install as app** (Android/Chrome) or **Share → Add to Home Screen** (iPhone/Safari).

Free hosting options that need zero backend:
- **GitHub Pages** — push these files to a repo, enable Pages.
- **Netlify Drop** — drag the folder onto app.netlify.com/drop.

Files that must sit together: `index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg`.

## What it does

- **My profile** — score out of 100 (photos / bio / prompts / completeness) with specific fixes and a local-angle tip. Saved on your device so it's there next time.
- **Rate match** — enter a match's visible bio, interests, age, and (if the app shows it) distance. Get a compatibility dial, the reasons behind it, shared interests, and four opener styles you can copy.
- **Data** — distance weighting (off by default, since Hinge/Aisle hide distance), your logged-match summary, and a one-tap wipe.

## Honest limits

- Compatibility uses interests, bio substance, and prompts only — it never guesses sensitive traits.
- Hinge and Aisle hide distance, so on those the score leans on compatibility. Distance weighting is useful only on apps that display km.
- This is a calculator, not an automation tool. You decide who to like, match, or message — every time.
