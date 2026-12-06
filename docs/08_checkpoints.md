# Supervision checkpoints

## 01 Requirements
- Defined target audience, goals, scope, constraints, risks, exclusions, and two iterations (`8 FR`, `6 NFR`, `6 US` with acceptance criteria) in `docs/01_requirements.md` and `docs/requirements.csv`.
- Established strict privacy rules excluding PII, credentials, ads, and analytics in `docs/02_content_privacy.md`.

## 02 Design
- Structured portfolio sections, navigation, `kk`/`ru`/`en` localization flow, and architectural trade-offs in `docs/03_design.md`.
- Placed architecture/wireframe diagrams in `docs/diagrams/` and documented third-party licenses in `LICENSES.md`.

## 03 Prototype
- Implemented responsive trilingual portfolio (`index.html`, `main.js`, `content.js`, styling) with `data-testid`, `data-section`, dynamic `<html lang>`, and `alt` attributes.
- Configured Vite with `base: './'` and built production bundle into `dist/`.

## 04 Quality
- Ran test cases `T-01` through `T-12` in `docs/tests.csv` and `docs/04_testing.md` covering localization, `375px`/`1440px` viewports, HTTPS, privacy/secrets, and peer walkthrough.
- Recorded AI exchanges (`ai/exchange-01.md` through `ai/exchange-06.md`) and completed the agentic review table (`docs/05_ai_review.md`).

## 05 Launch
- Deployed `dist/` to `https://akzhanotarbayevaassignment.ifree.page` over HTTPS and documented launch details in `docs/06_deployment.md` and `submission/04_Demo.txt`.
- Populated `submission.json`, assembled `submission/` deliverables (`01_Report.pdf`, `02_Source.txt`, `03_AI_Evidence.pdf`, `04_Demo.txt`, `05_presentation.pptx`), and prepared Git tag `v1.0`.