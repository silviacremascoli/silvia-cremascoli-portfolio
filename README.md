# Silvia Cremascoli | Front-End Developer Portfolio

A modern personal portfolio website built to showcase my front-end development work, technical skills, and professional profile.

## About me

This portfolio reflects my combination of:

- clean and maintainable front-end code
- attention to visual detail and user experience
- accessibility-first development for inclusive digital experiences
- strong communication skills from previous professional experience
- curiosity for learning modern web technologies

## Why this project exists

This portfolio serves as a digital CV and a showcase of the work I have built across multiple projects. It is designed to help recruiters and hiring managers quickly understand:

- my technical strengths
- the type of projects I enjoy building
- my design sensibility and problem-solving approach
- my commitment to building accessibility-friendly websites and applications
- how to get in touch for opportunities or collaborations

## Portfolio highlights

- Professional introduction and personal branding
- Responsive design optimized for desktop and mobile
- Accessibility-friendly interfaces designed with usability in mind
- Showcase of multiple front-end projects and case studies
- Skills and tools section highlighting my technical stack
- Contact page for hiring or collaboration inquiries

## Key technologies

- HTML5
- CSS3 / SASS
- JavaScript
- Astro
- Bootstrap 5
- Core UI Library
- React.js
- Vue.js
- TypeScript
- Twig templates
- REST APIs
- Storybook
- Git and GitHub

## Project structure

- `src/pages/` — the home, work, and contact pages (`index.astro`, `work.astro`, `contact.astro`)
- `src/layouts/Layout.astro` — shared `<head>`, global styles, navigation, footer, and client script
- `src/components/` — reusable pieces: `Nav`, `Footer`, `Curve` (section dividers), `ContactCta`, and the semantic text components `Heading`, `Paragraph`, `Subtitle`, `Caption`
- `src/data/` — projects, skills, and languages rendered by the pages
- `src/scripts/nav.js` — hide-on-scroll behavior for the navigation bar
- `src/styles/portfolio.scss` — Sass entry point; `_*.scss` partials hold the modular styles
- `public/assets/images/` — project screenshots, logos, and portrait assets, served as-is
- `astro.config.mjs` — Astro configuration
- `netlify.toml` — Netlify build and caching configuration

## Featured work

The project includes examples of work across different stack combinations, including:

- Storybook component library
- Personal portfolio builds
- Personal finance application
- Weather application
- Dictionary application
- World clock application
- Travel landing page

These projects demonstrate my ability to work with reusable UI components, APIs, responsive layouts, and clean front-end architecture.

## Component library

The project installs the [Core UI Library](https://github.com/silviacremascoli/core-ui-library) from GitHub (`github:silviacremascoli/core-ui-library#main`); its `prepare` script builds the package during `npm install`. Its stylesheet is imported site-wide from `src/layouts/Layout.astro`. Pages use library components for buttons, icons, and layout (`Button`, `Icon`, `Container`, `Row`, `Col` from `core-ui-library/vue`), while text goes through the local semantic components (`Heading`, `Paragraph`, `Subtitle`, `Caption`) in `src/components/` — thin wrappers around the library's `Typography`, with the library's type scale aligned to the portfolio design via scoped overrides in `src/styles/_base.scss`.

## Case study: the Core UI Library's impact

Baseline for all "before" numbers: commit `b95bc1d`, the parent of `433cf5e` — the first commit that added `core-ui-library` to `package.json`. "After" is the current `HEAD`. Before-state figures were read from git at the baseline commit; after-state figures come from the working tree and the `dist/` build output.

### Code length

| hand-written lines | before | after |
|---|---|---|
| SCSS | 950 | 488 |
| HTML / Astro components | 612 | 712 |
| JavaScript | 405 | 166 |
| **total** | **1,967** | **1,366** |

The markup count stays similar, but its nature changed: navigation and footer markup, previously duplicated across all three static HTML pages, now lives once in `Layout.astro`, `Nav.astro`, and `Footer.astro`, and the semantic text components are 14–17-line wrappers around the library's `Typography`. The repo also dropped the vendored Bootstrap source tree (746 files, ~160k lines, deleted in `c531509`) — the framework is now an npm dependency, not checked-in code.

### Code maintenance

- 13 source files import from `core-ui-library`, using 9 components (`Button`, `Icon`, `Container`, `Row`, `Col`, `Typography`, `Label`, `Input`, `Select`, `Textarea`)
- 302 usages of 130 distinct `cui-*` utility classes (spacing, flex, alignment) — layout tweaks are declarative class changes instead of new SCSS
- library updates are one-line dependency bumps (13 library-related commits so far — currently pinned at v0.4.1, e.g. the `feat(package-lock): update core-ui-library` series)
- redundant local code was deleted once the library covered it (`58a8f41` removed unused mixins); `src/styles/_base.scss` now only aligns the library's type scale to the portfolio theme
- migration trail worth citing: `4ce199d` (buttons/icons), `96481f4` (margin classes), `6f8715f` (Container/Grid layout), `4166370` (contact form), `6109b49` (semantic text components)

### Performance

| payload | before (static site, no build step) | after (Astro build, `dist/`) |
|---|---|---|
| CSS | `bootstrap.min.css` 233 KB raw / 31 KB gzip + `portfolio.css` 15 KB / 3 KB gzip | one hashed bundle: 507 KB raw / 61 KB gzip (Bootstrap + Font Awesome + AOS + library 23 KB gzip + portfolio Sass) |
| JS | `bootstrap.bundle.min.js` 24 KB gzip + ~4 KB custom scripts | per-page minified, hashed chunks |
| images | PNG screenshots, unoptimized | hashed `.webp` variants via Astro's `Image` component |
| caching | no fingerprinted assets | hashed filenames on every asset |

Honest assessment: raw CSS/JS bytes are higher now because the Vue runtime and the full library stylesheet ship in the bundle. The measurable wins are cacheable hashed filenames, per-page code splitting, minification, WebP images, and zero vendored framework code.

## Run locally

Install dependencies and start the Astro development server from the project root (Node.js 22.23.4 or newer is required):

```bash
npm install
npm run dev
```

Astro prints the local URL in the terminal (`http://localhost:4321` by default). To create and preview a production build:

```bash
npm run build
npm run preview
```

## Styles and assets

Astro bundles Bootstrap, AOS, Font Awesome, the Core UI Library styles, and the portfolio Sass locally, so no CDN links are needed. The production site is written to `dist/`.

Internal links use Astro's `ClientRouter` for client-side page transitions, including a fallback animation in browsers without native cross-document view transitions. The contact form opts out so Netlify receives a normal form submission.

## License

This project is open-source and intended to showcase personal work and professional experience.

---

Built with passion for user-centered design and modern front-end development.
