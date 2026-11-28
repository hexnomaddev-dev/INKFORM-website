# INKFORM Official Website (Static Local Build)

Lightweight, responsive, three-page static website for the **INKFORM** Android application, built to match the app's exact palette (`#F5F2E9` cream, `#FFFEFA` paper, `#5C6A51` sage, `#292B27` ink, `#B4552D` terracotta), typography (`Literata` + `Inter`), and offline-first privacy architecture.

## File Structure

- `index.html` — Product introduction, real Android screenshot, 11 creative effects showcase, and voluntary Ko-fi support section.
- `privacy.html` — Privacy Policy grounded directly in `AndroidManifest.xml` and `AppPreferences.kt`.
- `legal.html` — Terms of Use, MIT core vs. proprietary app licensing boundary, third-party open-source attributions, and developer contact.
- `styles.css` — Responsive light/dark theme stylesheet with `prefers-reduced-motion` and keyboard focus support.
- `assets/` — Exact 1:1 `inkform-mark.svg` emblem, genuine Android screenshot, bundled red deer stag sample, and rendered INKFORM effect samples.

## Before You Publish — Placeholders & Legal Review Checklist

Search for `[PLACEHOLDER:` across `privacy.html` and `legal.html` and replace:
1. `[PLACEHOLDER: Effective Date]` (in `privacy.html` and `legal.html`).
2. `[PLACEHOLDER: privacy/support email]` / `[PLACEHOLDER: support@yourdomain.com]`.
3. `[PLACEHOLDER: Legal Entity / Location]` and governing-law / consumer-rights clause in `legal.html`.
4. `[PLACEHOLDER: Google Play Store URL once published]` in `legal.html` (and optionally add a Play Store CTA button in `index.html` once live).
5. Confirm whether you intend to keep `android:allowBackup="true"` in `AndroidManifest.xml` (currently disclosed in `privacy.html` Section 3).
6. Note on Google Fonts: `index.html`, `privacy.html`, and `legal.html` load `Literata` and `Inter` from `fonts.googleapis.com`. If you want zero third-party requests even on the website itself, self-host the `.woff2` font files in `assets/fonts/` and remove the Google Fonts `<link>` tags.

## Manual GitHub Pages Deployment

All internal links and asset paths are relative (`./index.html`, `./styles.css`, `./assets/...`), so the site works cleanly at both a root domain (`https://username.github.io/`) and a repository subpath (`https://username.github.io/inkform-site/`).

1. Create a GitHub repository (or use a `docs/` folder in an existing repository).
2. Copy the contents of `inkform-website/` into the repository root (or `docs/`).
3. Commit and push to GitHub:
   ```bash
   git init
   git add .
   git commit -m "Initial INKFORM static website"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<your-repo>.git
   git push -u origin main
   ```
4. In GitHub, open **Settings → Pages**:
   - **Source**: Deploy from a branch.
   - **Branch**: `main` and `/ (root)` (or `/docs` if placed in `docs/`).
   - Click **Save** and wait 1–2 minutes for GitHub Pages to publish.
5. Verify on desktop and mobile that all three pages (`index.html`, `privacy.html`, `legal.html`) load with working relative links and images.
