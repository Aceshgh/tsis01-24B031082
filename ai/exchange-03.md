---
id: 3
date: 2026-12-06
tool: Gemini
model: Gemini
stage: refactoring
---
## Prompt summary
Audit repository files (`index.html`, `README.md`, `AGENTS.md`, `LICENSES.md`) for privacy compliance, required automated test markers, and clean asset references.

## Exact prompt
Review `index.html` and repository documentation to add all required TSIS #01 `data-testid` and `data-section` attributes, ensure no sensitive personal data (phone, address, IIN, grades, documents, credentials) is exposed, and document third-party assets.

## Complete response
Supplied updated `index.html` with `data-testid="lang-kk"`, `data-testid="lang-ru"`, `data-testid="lang-en"`, `data-testid="menu"`, and `data-section` tags, plus privacy verification steps and `LICENSES.md` entries.

## Output used
Applied all `data-testid` and `data-section` attributes to `index.html` and populated `LICENSES.md` and `docs/02_content_privacy.md`.

## Problems found
Initial HTML had `year` hardcoded as `2025` in the footer and missing `data-section` markers required by the automated browser script.

## Changes made
Updated footer year to `2026`, added all required `data-section` attributes, verified `alt` text on the portrait image, and confirmed zero PII or credentials in files.

## Verification sources
- `src/index.html`
- `LICENSES.md`
- `docs/02_content_privacy.md`
- `docs/tests.csv` (`T-09`, `T-11`)