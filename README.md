# Match Lab

A tiny app that scores your dating profile, rates a match's compatibility, and hands you openers — for **any** app (Hinge, Aisle, Tinder, Bumble, anything). It works by you typing in what's visible on a profile, so it needs no access to the app itself: nothing is scraped, no account is touched, nothing is liked or messaged for you.

## Live app

**https://pythonvishal705aiml.github.io/match-lab/**

Open that on your phone, then:
- **Android / Chrome:** tap the **Install as app** button (or menu ⋮ → *Add to Home screen*).
- **iPhone / Safari:** **Share** → **Add to Home Screen**.

It then runs offline like a normal app, with its own icon. All your data stays in that browser on that device.

## Other ways to run it

- **`match-lab-standalone.html`** — the whole app in one file. Email / WhatsApp it to yourself, open it on your phone, then *Add to Home Screen*. No hosting needed; runs fully offline.
- **Any static host** — keep the whole folder together (`index.html`, `manifest.webmanifest`, `sw.js`, and the `icon*` / `favicon*` / `apple-touch-icon` image files). Drag it onto [app.netlify.com/drop](https://app.netlify.com/drop) for an instant alternate URL. `match-lab-standalone.html` is self-contained and does not need the others.

## What it does

- **My profile** — score out of 100 (photos / bio / prompts / completeness) with specific fixes and a local-angle tip. Saved on your device so it's there next time.
- **Rate match** — enter a match's visible bio, interests, age, and (if the app shows it) distance. Get a compatibility dial, the reasons behind it, shared interests, and four opener styles you can copy.
- **Data** — distance weighting (off by default, since Hinge/Aisle hide distance), your logged-match summary, and a one-tap wipe.

## Honest limits

- Compatibility uses interests, bio substance, and prompts only — it never guesses sensitive traits.
- Hinge and Aisle hide distance, so on those the score leans on compatibility. Distance weighting is useful only on apps that display km.
- This is a calculator, not an automation tool. You decide who to like, match, or message — every time.

## Updating it later

Edit the files, then from this folder:

```
git add -A
git commit -m "your change"
git push
```

GitHub Pages redeploys in ~30 seconds. Because the service worker caches assets, bump `CACHE = 'matchlab-vN'` in `sw.js` whenever you change `index.html` so returning visitors get the new version.
