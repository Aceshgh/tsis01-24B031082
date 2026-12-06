# Requirements baseline

## Target audience
Recruiters, hackathon and game-jam teammates, university peers, and collaborators in game development and software engineering.

## User goals
- Quickly understand Akzhan Otarbayev's academic background at KBTU and secondary education at Kazakh-Russian Gymnasium No. 38.
- Review experience and interests in Unity 3D game development, hackathons, and music in the KBTU orchestra.
- Switch the interface language seamlessly between Kazakh (`kk`), Russian (`ru`), and English (`en`).
- Reach the author via GitHub (`https://github.com/Aceshgh`) and see a clear privacy notice.

## Scope
- Single-page responsive portfolio site with sections for Hero/Intro, About, Education, Projects, Music & Extracurriculars, Future Plans, Contact, and Privacy.
- Client-side localization (`kk`, `ru`, `en`) in UTF-8 with dynamic `<html lang>` updates.
- Static deployment over HTTPS on InfinityFree (`https://akzhanotarbayevaassignment.ifree.page`) and release tag `v1.0` in GitHub repository `tsis01-24B031082`.

## Constraints
- Zero budget: free tier hosting and free development tools only.
- Static client-side architecture with no paid APIs, backend server, or database.
- All public URLs must use HTTPS, and pages must render cleanly on both mobile (`375px`) and desktop (`1440px`) viewports without horizontal overflow.

## Risks
- Newly registered `.ifree.page` subdomains may take up to 72 hours to propagate across DNS resolvers or be cached locally.
- Root-relative `/assets/` paths in Vite builds can fail on static hosting unless `base: './'` is configured.
- Accidental inclusion of personal data, secrets, or unverified AI claims in repository files or commit history.

## Exclusions
- No phone number, home/street address, IIN, GPA/grades, personal identity documents, or private credentials.
- No third-party analytics, ad networks, tracking cookies, or paid subscriptions.
- No login/authentication system or server-side form processing.

## Backlog and iterations
- **Iteration 1 (Core layout, localization & responsiveness):** Built semantic page structure, `kk`/`ru`/`en` localization dictionary in UTF-8, `<html lang>` switching, and mobile/desktop responsiveness (`375px` and `1440px`).
- **Iteration 2 (Testability, HTTPS & privacy polish):** Added `data-testid` (`lang-kk`, `lang-ru`, `lang-en`, `menu`) and `data-section` attributes, verified `alt` text and HTTPS delivery, documented privacy and licensing, and prepared release `v1.0`.