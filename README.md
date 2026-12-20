# A Service Manager 2.0 — Website

Static marketing site for the app. No build step needed.

## Files

- `index.html` — home page: hero banner, Google Play download button, screenshots, features,
  plans, FAQ, download CTA.
- `privacy.html` — Privacy Policy (effective 20 December 2026).
- `terms.html` — Terms of Service (effective 20 December 2026).
- `delete-account.html` — account deletion instructions (for Google Play listing).
- `assets/logo.png` — app logo.
- `screenshots/` — Play Store screenshots (1080 × 1920).

## Before publishing

1. Replace the Play Store link if needed:
   `https://play.google.com/store/apps/details?id=com.nithu.aservicemanager.v2`
2. Deploy this folder as a static site (Netlify, Vercel, GitHub Pages, Cloudflare Pages, etc.).
   - Netlify/Vercel: publish directory = `website`
   - Add your custom domain and HTTPS.
3. Use these URLs in Play Console where required:
   - Privacy Policy: `https://<your-domain>/privacy.html`
   - Account deletion: `https://<your-domain>/delete-account.html`
   - Website: `https://<your-domain>/`
4. Copy `privacy.html` / `terms.html` back to the app legal assets if you edit them later so
   in-app and web copies stay identical.
