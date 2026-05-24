# Doorbell 🔔

A single-page doorbell app. Big red button → random sound (bell, cat, cow, foghorn, dog, duck, rooster, knock, boing, trumpet). All sounds are synthesized in-browser with the Web Audio API, so there are **no audio files to host** — it's pure static HTML.

## Run locally

Just open `index.html` in a browser, or serve it:

```sh
npx serve .
```

## Deploy to Vercel

It's a static site with no build step. From this folder:

```sh
npx vercel        # preview deploy
npx vercel --prod # production
```

Or push to a Git repo and import it in the Vercel dashboard — no framework/build settings needed (Vercel serves `index.html` directly).
