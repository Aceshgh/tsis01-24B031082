# Agent instructions

## Scope
Assist with maintaining and verifying the trilingual (`kk`, `ru`, `en`) personal portfolio (`tsis01-24B031082`) for Akzhan Otarbayev while preserving the static zero-budget architecture and strict privacy rules.

## Commands
- Install dependencies: `npm install`
- Build static bundle: `npm run build`
- Create and push release tag: `git tag v1.0 && git push origin v1.0`

## Conventions
- Keep all copy in UTF-8 across Kazakh (`kk`), Russian (`ru`), and English (`en`), and update `<html lang>` dynamically when switching languages.
- Preserve automated grading markers: `data-testid` (`lang-kk`, `lang-ru`, `lang-en`, `menu`) and `data-section` (`intro`, `education`, `projects`, `activities`, `plans`, `contact`, `privacy`).
- Configure `base: './'` in Vite when building for static hosting (`htdocs`) so relative asset paths load properly.
- Record AI exchanges in `ai/exchange-01.md` through `ai/exchange-06.md` and keep `submission/` deliverables aligned with `docs/` and `ai/`.

## Acceptance criteria
- All functional and non-functional requirements (`FR-01`–`FR-08`, `NFR-01`–`NFR-06`) and test cases (`T-01`–`T-12`) pass on `1440px` desktop and `375px` mobile viewports with zero horizontal overflow.
- All five files in `submission/` (`01_Report.pdf`, `02_Source.txt`, `03_AI_Evidence.pdf`, `04_Demo.txt`, `05_presentation.pptx`) and `submission.json` are present and complete.

- Public repository: no secrets or private data.
- All hosting platforms, URLs and assets use HTTPS.