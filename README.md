# Like Father, Like Sons — Splash Page

A single-page site promoting the feature film *Like Father, Like Sons* (an Idu House production) and driving donations to the Givebutter campaign.

- **Live page:** `index.html` — a complete, zero-dependency single file. All CSS is inline; all eight stills are embedded as base64. Fonts load from Google Fonts with a system-serif fallback. Total weight ~1.1 MB.
- **`og-image.png`** — the 1200×630 link-preview card, referenced by the Open Graph / Twitter meta tags in `<head>`.

## Deploy (Netlify — recommended)

Option A from the technical brief: standalone host + subdomain linked from iduhouse.com.

**Drag-and-drop (fastest):**
1. Go to https://app.netlify.com/drop
2. Drag this whole `lfls-splash` folder onto the page.
3. You get a live URL instantly (e.g. `random-name.netlify.app`).

**Or via CLI:**
```bash
npm i -g netlify-cli
cd lfls-splash
netlify deploy --prod --dir .
```

### Custom domain: lfls.iduhouse.com
1. In Netlify: Site settings → Domain management → add `lfls.iduhouse.com`.
2. In Squarespace: Settings → Domains → DNS Settings → add a **CNAME** record for `lfls` pointing at your Netlify site (`<your-site>.netlify.app`).
3. Netlify provisions HTTPS automatically once DNS resolves.

> The meta tags (`og:url`, `og:image`, `canonical`) are hardcoded to `https://lfls.iduhouse.com/`. If you deploy to a different final domain, find-and-replace that string in `index.html`.

## Launch checklist (from the technical brief)

- [x] Campaign URL wired in 5 places — `https://live.givebutter.com/c/like-father-like-sons`
- [x] `$75,000` goal displayed
- [x] `og:image` / `og:url` / Twitter card wired to `og-image.png`
- [ ] **Verify a test donation completes** at the Givebutter link in a private window; prefer a shorter `givebutter.com/...` share link if available (find-and-replace all 5).
- [ ] Confirm BAVC Media tax language against the signed fiscal sponsorship agreement.
- [ ] Deploy; wire `lfls.iduhouse.com` CNAME; confirm HTTPS.
- [ ] Add the link/button to iduhouse.com nav and every social bio.
- [ ] Test the share card via a real text message and an Instagram DM.
- [ ] Swap the static goal bar for the Givebutter **Goal Bar widget** (live totals); test a $5 donation end to end.
- [ ] Replace the teaser video placeholder with the real embed when *"Like Father"* is out of post.
- [ ] Mobile pass on a real phone: hero legibility, sticky bar, tier cards, tap targets.

## Notes
- All five donate links share one URL, so a single find-and-replace updates them.
- Social captions and the asset pack live in the original `LFLS Pitch/Splash + Social/` folder.
