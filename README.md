# Blackout Perimeter

Tactical night-outpost zombie tower defense game built with standalone HTML5 Canvas, dynamic searchlight cones, shifting night weather, 5 upgradeable turret classes (Mk I–III) with 4 targeting modes, 7 zombie classes including bosses, and 4 commander abilities.

## Files
- `index.html` — Game markup, canvas engine, procedural Web Audio SFX, safe career record migration, and live update checker
- `styles.css` — Standalone CSS with mobile safe-area insets (no CDN needed)
- `_headers` — HTTP `Cache-Control` rules for **Cloudflare Pages** / **Netlify**
- `version.json` — Version manifest checked on load & resume so players see a safe refresh banner
- `manifest.json` & `icon.svg` — PWA support ("Add to Home Screen" on iOS & Android)
- `.github/workflows/pages.yml` — Automatic GitHub Pages deploy on every push to `main`

## Hosting
### GitHub Pages (automatic)
- Enabled via **Settings → Pages → Source: GitHub Actions**.
- Every push to `main` publishes automatically to `https://w0ck3t.github.io/blackout-perimeter/`.

### Optional: Cloudflare Pages (instant cache revalidation)
1. Sign in to Cloudflare Dashboard → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
2. Pick `W0CK3T/blackout-perimeter` and use:
   - Framework preset: **None**
   - Build command: *(leave empty)*
   - Build output directory: `/`
3. Click **Save and Deploy**. Every push to `main` updates automatically with `_headers` cache control.

## Publishing an Update Safely
1. Edit `index.html` (and `styles.css` if styling changed).
2. If you changed `styles.css`, bump `?v=1.0.0` in `index.html` (e.g., `?v=1.0.1`).
3. Bump `"version"` in `version.json` and `APP_VERSION` in `index.html` to match.
4. **Never rename `SAVE_KEY` (`blackout_perimeter_v1`)** — add new fields inside `defaultCareer()` and handle changes inside `migrateSave()` so existing player records stay intact forever.
5. Commit and push to `main`. The live URL updates automatically.
