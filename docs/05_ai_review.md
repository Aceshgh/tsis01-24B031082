# AI workflow and agentic review

## Context given to the agent
Provided the TSIS #01 Submission Guide rules, required repository structure (`tsis01-<StudentID>`), automated browser check markers (`data-testid`, `data-section`, `<html lang>`, HTTPS), privacy exclusions (no phone, address, IIN, grades, documents, trackers, or paid services), and Akzhan Otarbayev's KBTU/Gymnasium/Unity/hackathon/orchestra profile.

## Review findings

| ID | Suggestion | Decision | Reason | Evidence (commit, file, test) |
| --- | --- | --- | --- | --- |
| R-01 | Configure `base: './'` in Vite for static hosting | accepted | Ensures CSS/JS/image assets load cleanly from InfinityFree `htdocs` | `src/`, `docs/06_deployment.md`, `T-10` |
| R-02 | Add `data-testid`, `data-section`, `<html lang>` updates, and `alt` attributes | accepted | Satisfies automated browser checks and accessibility standards | `src/index.html`, `docs/04_testing.md`, `T-01`–`T-06`, `T-11` |
| R-03 | Keep deployment strictly static with zero trackers and zero paid tools | accepted | Meets zero-budget and privacy-first requirements | `submission.json`, `docs/02_content_privacy.md`, `T-09` |
| R-04 | Initial generated section copy and default metadata | corrected | Updated copy to reflect KBTU Computing Engineering, Gymnasium No. 38, Unity 3D, hackathons, and KBTU orchestra | `src/`, `docs/01_requirements.md`, `T-04`, `T-05` |
| R-05 | Add a contact form and third-party analytics script | rejected | Violates privacy minimalism and no-tracking rules without adding value | `docs/02_content_privacy.md`, `NFR-05`, `NFR-06` |