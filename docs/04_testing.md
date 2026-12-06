# Testing, security and quality

## Automated checks
Browser and DOM checks (`T-01` through `T-11` in `docs/tests.csv`) verify:
- Language buttons (`data-testid="lang-kk"`, `data-testid="lang-ru"`, `data-testid="lang-en"`) and mobile menu button (`data-testid="menu"`).
- Section attributes (`data-section="intro"`, `education`, `projects`, `activities`, `plans`, `contact`, `privacy`) and `<html lang>` updates (`kk`, `ru`, `en`).
- Responsive layout without horizontal overflow at `375px` mobile width and proper layout at `1440px` desktop width.
- UTF-8 encoding, Kazakh diacritic rendering (`ә, і, ң, ғ, ү, ұ, қ, ө, һ`), `<meta name="viewport">`, `<title>`, and `<img>` `alt` attributes.
- HTTPS loading without mixed-content or broken asset errors.

## Manual user testing
Conducted a manual walkthrough (`T-12`) with a peer on desktop and mobile views to verify readability, section navigation, language switching (`KZ`/`RU`/`EN`), and GitHub link behavior.

## Defects and corrections
- **Root-relative `/assets/` paths in Vite build:** Fixed by setting `base: './'` in `vite.config.js`, rebuilding `dist/`, and uploading `dist/` contents to `htdocs`.
- **Missing test/section attributes and footer year:** Added `data-testid` and `data-section` markers in `index.html`, wired `<html lang>` updates, and updated footer year to `2026`.
- **Subdomain DNS cache delay on initial Wi-Fi:** Verified reachability across networks and documented up to 72-hour DNS propagation behavior.

## HTTPS, input validation, secrets, authentication, failure handling, backup
- **HTTPS:** Served over `https://akzhanotarbayevaassignment.ifree.page` with relative `./` asset paths so resources load securely.
- **Input validation & authentication:** The portfolio has no login/authentication flow and no backend form submission endpoint, eliminating server-side input injection risk.
- **Secrets & PII:** Audited repository files and Git commits to ensure zero passwords, API keys, tokens, phone numbers, home addresses, IINs, grades, or documents are present.
- **Failure handling & backup:** Fallback initials/styling handle missing media gracefully, while the Git repository (`tsis01-24B031082`, tag `v1.0`) and `dist/` build serve as versioned backups.