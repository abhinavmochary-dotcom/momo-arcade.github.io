# MOMO ARCADE (by MOMO GAMER)
**PLAY • EXPLORE • DOMINATE**

GitHub Pages-ready release of **MOMO ARCADE** preserving the dark-and-orange UI, categories, shelves, favorites, recently played, star ratings, fullscreen play, touch controls, and owner portal.

## Release to GitHub Pages
1. Create a new **Public** repository on GitHub (e.g., `momo-arcade`).
2. Upload `index.html`, `.nojekyll`, and `.github/workflows/deploy.yml` (or extract `momo-arcade-github-v3.zip` and push to `main`).
3. In **Settings → Pages**, set **Source** to **GitHub Actions**.
4. Your site will publish at `https://<your-username>.github.io/momo-arcade/`.

## Owner Portal & Storage Notes
- Default demo Owner PIN is `MOMO2026` (verified client-side via SHA-256 for static GitHub Pages use).
- Catalog edits, `.html` game uploads, favorites, ratings, and contact messages persist in browser `localStorage`.
- Optional: set `window.MOMO_API_BASE = 'https://your-backend.example.com'` before loading the app if you also run `server.js` externally.
