---
id: 5
date: 2026-12-06
tool: Gemini
model: Gemini
stage: testing
---
## Prompt summary
Create and execute a structured test suite covering language switching, responsive layout at 375px and 1440px, HTTPS transport, accessibility tags, and manual peer testing.

## Exact prompt
Provide a complete test plan and `docs/tests.csv` mapping all acceptance criteria (`AC-01` to `AC-06`) plus responsive (`375px` and `1440px`), security/privacy, HTTPS, and manual peer verification tests.

## Complete response
Generated a 12-case test matrix (`T-01` through `T-12`) covering every acceptance criterion, mobile horizontal overflow checks at `375px`, desktop rendering at `1440px`, PII/secret scanning, HTTPS/Console verification, and peer walkthrough testing.

## Output used
Executed all 12 checks against the live InfinityFree deployment in desktop and mobile DevTools modes and with a peer tester, recording results in `docs/tests.csv` and `docs/04_testing.md`.

## Problems found
Confirmed that the mobile menu button needed `data-testid="menu"` for automated mobile navigation tests and verified zero horizontal scrollbar at `375px` width.

## Changes made
Recorded `PASS` status and evidence references across `T-01` to `T-12` in `docs/tests.csv`.

## Verification sources
- `docs/tests.csv`
- `docs/04_testing.md`
- `docs/evidence/`