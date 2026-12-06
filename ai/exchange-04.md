---
id: 4
date: 2026-12-06
tool: Gemini
model: Gemini
stage: debugging
---
## Prompt summary
Diagnose why the deployed site on InfinityFree (`akzhanotarbayevassignment.ifree.page`) initially failed to resolve in one network and loaded without CSS/JS styling after upload.

## Exact prompt
The site is uploaded to `htdocs` on InfinityFree (`akzhanotarbayevassignment.ifree.page`), but it did not open on my main Wi-Fi and when it opened on another network it had no CSS or JavaScript styling. How do I fix the asset paths and build configuration?

## Complete response
Explained that newly registered InfinityFree subdomains experience local DNS propagation/caching delays (up to 72 hours), and identified that Vite's default `/assets/...` root-relative paths break unless `base: './'` is set in `vite.config.js` and the built `dist/` folder contents are uploaded directly into `htdocs`.

## Output used
Configured `base: './'` in `vite.config.js`, ran `npm install` and `npm run build` inside the `project/` folder, and uploaded the compiled `dist/` files (`index.html`, `assets/`, and portrait image) into `htdocs`.

## Problems found
1. Commands were initially run in the parent wrapper directory instead of `project/`.
2. Vite output used absolute `/assets/` paths before `base: './'` was added.
3. Local ISP DNS cached the unpropagated subdomain.

## Changes made
Set `base: './'` in `vite.config.js`, rebuilt `dist/`, re-uploaded to `htdocs`, and verified full styling and script execution over HTTPS.

## Verification sources
- `docs/06_deployment.md`
- `docs/tests.csv` (`T-10`)