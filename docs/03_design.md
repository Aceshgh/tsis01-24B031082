# Design

## Sitemap and wireframes
Single-page portfolio structured into sequential sections accessible from the top navigation bar and anchor links:
1. Header (brand mark, navigation links, `KZ`/`RU`/`EN` switcher, mobile menu button)
2. Hero / Intro (`#home`, `data-section="intro"`)
3. About (`#about`)
4. Education (`#education`, `data-section="education"`)
5. Experience & Projects (`#projects`, `data-section="projects"`)
6. Music & Extracurriculars (`#music`, `data-section="activities"`)
7. Future Plans (`#plans`, `data-section="plans"`)
8. Contact & Privacy (`#contact`, `data-section="contact"`; privacy card `data-section="privacy"`)
9. Footer

Wireframe and layout references are stored in `docs/diagrams/`.

## UML diagrams
Component and language-switching flow diagrams are stored in `docs/diagrams/` (`architecture-flow.md` / diagram assets) illustrating static build output (`dist/`), `content.js` dictionary lookup, DOM updates, and InfinityFree static hosting.

## Architecture and page structure
Built as a static web application using semantic HTML5, Tailwind CSS utility classes, `content.js` localization strings, and `main.js` interaction logic, bundled via Vite into `dist/` and deployed to InfinityFree `htdocs`.

## Navigation
Desktop horizontal navigation bar and responsive mobile menu drawer (`data-testid="menu"`) with smooth anchor scrolling to each portfolio section and a skip-to-content link for accessibility.

## Language switching
Language switcher buttons (`data-testid="lang-kk"`, `data-testid="lang-ru"`, `data-testid="lang-en"`) update localized text nodes in UTF-8 and set `document.documentElement.lang` to `kk`, `ru`, or `en`.

## Storage
No server database or remote backend storage is used. Localization data lives in `content.js`, and optional client-side language preference (if stored) stays strictly local in the browser without external tracking.

## Design decisions and trade-offs
- **Client-side dictionary (`content.js`) vs. external translation API:** Chosen for instant switching across `kk`, `ru`, and `en`, zero API cost, and offline/static reliability; trade-off is updating strings requires editing source files and rebuilding `dist/`.
- **Static Vite bundle on InfinityFree vs. dynamic server/paid hosting:** Chosen to meet zero-cost constraints and avoid backend maintenance; trade-off is manual upload of built assets into `htdocs` and potential DNS propagation delays on new subdomains.

## Reused components
- Tailwind CSS dark theme styling (`night` and `lime` palette) and responsive card/timeline patterns.
- Google Fonts (`Manrope`, `Space Grotesk`) and standard SVG icons documented in `LICENSES.md`.