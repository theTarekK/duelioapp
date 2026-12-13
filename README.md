# duelioapp.com

Marketing site for **Duelio** — static HTML/CSS/JS, no build step, hosted on GitHub Pages
at https://duelioapp.com/.

Built from the **real app assets** — the Duelio icon, the Bungee/Nunito fonts, the
red/blue/gold "duel" palette, and the actual iMessage catalog preview clips.

## Structure

```
index.html          — landscape landing page: gameplay phone, live catalog,
                      online matchmaking, and platform availability
privacy/index.html  — privacy policy   → https://duelioapp.com/privacy/
terms/index.html    — EULA / terms     → https://duelioapp.com/terms/
support/index.html  — support + FAQ    → https://duelioapp.com/support/
imessage-games/index.html — how to play in Messages → https://duelioapp.com/imessage-games/
robots.txt          — crawler access and sitemap discovery
sitemap.xml         — canonical public pages for search engines
404.html            — custom 404
assets/site.css     — shared design system (self-hosted Bungee + Nunito)
assets/home.css     — compact, full-width homepage and responsive catalog
assets/site.js      — catalog data, lazy video loader, hero chat, hex-tech canvas
assets/img/         — duelio-logo.png (the app icon) + favicon/apple-touch sizes
assets/fonts/       — Bungee-Regular + Nunito weights, lifted from the app
assets/videos/      — current H.264 previews, native posters, and source manifest
CNAME               — custom-domain marker for GitHub Pages (duelioapp.com)
.nojekyll           — tells Pages to serve files as-is
```

## The catalog & its videos

The homepage follows the Duelio 1.7 catalog order: **Sports, Racing & Cards →
Test Your Knowledge → Think It Through → Classics → Other Games**. The catalog
shows 32 native titles and two builder launchers. Word Tiles remains indexed under
Think It Through. Categories can collapse, and Other Games stays open.

`SECTIONS` in `assets/site.js` owns the homepage catalog. Game tiles link to their
entries in `/games/`, and builder tiles link to the shop. Ascension and IQ Test
appear under Test Your Knowledge. Ascension has local Pass & Play and asynchronous
iMessage modes. IQ Test has local, online and iMessage modes. 2 Truths & 1 Lie
is exclusive to Messages. Pool and Darts cycle all five of their mode clips.

`assets/videos/catalog-manifest.json` records the preview videos, native source
paths, SHA-256 hashes, and matching posters.
The videos are full-length H.264 conversions of the bundled HEVC clips, using
`avconvert --preset Preset640x480 --source in.mp4 --output out.mp4 --replace`.
The native `*-poster.png` files stay visible while clips load or are paused.

Videos load near the viewport, play muted and inline, and release their decoder
when offscreen or when the tab is hidden. Reduced-motion preferences keep
the previews on their static posters. Failed
requests remain retryable. Refresh the video/poster cache version in `site.js`
and the stylesheet/script versions in HTML when updating the catalog.

## Deploying (one-time setup)

1. Create a **public** GitHub repo (e.g. `duelioapp.com`).
2. Push this folder to it:
   ```sh
   git remote add origin git@github.com:<your-username>/duelioapp.com.git
   git push -u origin main
   ```
3. In the repo: **Settings → Pages → Source: Deploy from a branch → `main` / root**.
4. Still in Pages settings, set **Custom domain** to `duelioapp.com` (the CNAME file
   already matches).
5. At your domain registrar, add DNS records:
   - Apex `duelioapp.com` — four **A** records:
     `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `www` — **CNAME** record → `<your-username>.github.io`
6. Back in Pages settings, tick **Enforce HTTPS** once the certificate is issued
   (can take up to an hour after DNS propagates).

Every later update is just commit + push.

## Search appearance

The homepage, game collection, support page, and iMessage guide have distinct,
descriptive titles and summaries. Keep iMessage wording natural and consistent
with visible content; don't add repeated keywords or unsupported game counts.
The homepage includes WebSite, publisher, and app structured data. Canonical URLs
consolidate alternate entry paths such as game query links into the main pages.
Add new public content pages to `sitemap.xml`; invitation URLs and error pages
are intentionally excluded. There is no local build step.

After publishing, submit `https://duelioapp.com/sitemap.xml` in Google Search
Console and request indexing for the homepage, `/games/`, and `/imessage-games/`.
Google chooses the displayed title and snippet and must recrawl before changes
appear; these metadata changes do not guarantee a search position.

## App Store link

The landing page links to Apple ID `6792538416` from its navigation, hero, and
platform-availability panel. Keep all three URLs in sync if the listing changes.

## Refreshing assets from the app

- **Logo/icon:** `DuelioAppResources/AppAssets.xcassets/AppIcon.appiconset/appcover.png` →
  `assets/img/duelio-logo.png` (regenerate favicon sizes with `sips -Z 64 …`).
- **Fonts:** `Duelio/Resources/Fonts/{Bungee,Nunito}/…` → `assets/fonts/`.
- **Videos:** `DuelioSharedResources/Resources/MessageTilePreviews/*.mp4` → transcode to H.264 (above)
  → `assets/videos/`.
- **Colours** live in `:root` at the top of `assets/site.css`, sampled from the icon.

## Before launch checklist

- [ ] Confirm the **Cloudflare DPA** is executed on the account — Privacy §7's Standard
      Contractual Clauses paragraph is the one unverified claim in the policy.
- [ ] Have a lawyer read `/privacy/` and `/terms/` before submission.
- [ ] App Store Connect URLs:
      privacy policy → `https://duelioapp.com/privacy/`
      support → `https://duelioapp.com/support/`
      marketing → `https://duelioapp.com/`
- [ ] If the policy or EULA text ever changes, change it in **three places together**:
      this site, `PRIVACY.md`/`EULA.md` in the app repo, and
      `Duelio/Shared/Settings/DuelioLegalBody.swift` — and bump the effective date in all.
