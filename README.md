# INKFORM official website

Existing GitHub Pages repository: https://github.com/hexnomaddev-dev/INKFORM-website
Default branch: main. Public base: https://hexnomaddev-dev.github.io/INKFORM-website/

The static pages retain the existing styles.css, responsive menu, Inter/Literata Google Fonts and assets.
Privacy and Terms are synchronized from the Android legal assets (effective 29 November 2026, version 1.0).
The application processes images locally. Cloud-backed providers, sharing, external apps and website hosting/font providers are distinct external services; no developer verification backend is active.

## Owner deployment (not performed by the coding agent)

From this existing checkout, review before staging:

```powershell
git status --short
git diff --check
git diff -- index.html privacy.html legal.html README.md
git add -- index.html privacy.html legal.html README.md
git commit -m "Align INKFORM legal pages and developer contact with Android"
git push origin main
```

Do not initialize another repository or force-push. Confirm GitHub Pages uses this repository's intended branch/root or existing deployment workflow. After the deployment succeeds, verify /INKFORM-website/, /INKFORM-website/privacy.html and /INKFORM-website/legal.html on the public site, including mobile navigation and contact links. Local verification is not proof of public publication.
