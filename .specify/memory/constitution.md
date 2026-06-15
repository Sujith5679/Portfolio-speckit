<!--
Sync Impact Report
- Version change: 1.0.0 → 2.0.0
- Bump rationale: MAJOR — Principle I (Simplicity First) is backward-incompatibly redefined: a React build step is now explicitly permitted/required. Introduction of a build pipeline is a breaking governance change for a project that was previously mandated to be build-step-free.
- Modified principles:
  - I. Simplicity First → Simplicity Within a React Stack (redefined; build step now allowed for React, otherwise unchanged in spirit)
  - II. Semantic HTML → unchanged in name, clarified to reference JSX output
  - III. Accessibility (WCAG 2.1 AA) → unchanged in name, expanded with React lifecycle / jsx-a11y guidance
  - V. Maintainable Styling with Theming → renamed to "Theming & Styling Modularity" and expanded to cover CSS Modules / var(--token) interplay
- Added sections / principles:
  - VI. Component Composition & Reusability (new)
  - VII. Migration Parity (new)
  - VIII. Minimal Dependencies (new)
  - IX. Hooks-First React (new)
  - New Technical Constraints section entries (Vite as build tool, React 18+ baseline, no Redux/MUI/etc. by default)
- Removed sections: none
- Templates requiring updates: none required (templates remain template-agnostic; the Constitution Check gate in plan-template.md will reflect new principles automatically when run)
- Deferred items: none
-->

# portfolio Constitution

## Core Principles

### I. Simplicity Within a React Stack
The portfolio MUST be implemented as a React single-page application. A build
step (Vite is the default) IS permitted and required to bundle the React app, but
the toolchain MUST stay minimal: no meta-frameworks (Next.js, Remix), no state
libraries (Redux, Zustand, MobX) unless a spec justifies them, no CSS-in-JS
runtime (styled-components, Emotion), and no UI kits (Material UI, Chakra, Ant
Design). The dependency graph MUST remain flat and reviewable — every entry in
`package.json` MUST trace to a feature spec or this constitution.

### II. Semantic HTML
Markup MUST use semantic HTML5 elements (`<header>`, `<nav>`, `<main>`, `<section>`,
`<article>`, `<footer>`, etc.) appropriate to each region of the page. JSX MUST
emit these tags directly; `<div>` and `<span>` MUST NOT be used where a semantic
element exists. The page MUST remain usable with JavaScript disabled for content
presentation: anchor links MUST resolve to in-page sections, and React MUST
degrade gracefully (server-rendered HTML is preferred where feasible; otherwise
the initial route MUST render meaningful content in a single hydration pass).
Document language MUST be declared on `<html lang="en">` and section headings MUST
be hierarchical (`<h1>` once per page, then `<h2>`/`<h3>` in order).

### III. Accessibility (WCAG 2.1 AA)
All interactive elements MUST be keyboard reachable with a visible focus indicator.
Color contrast MUST meet WCAG 2.1 AA ratios (4.5:1 normal text, 3:1 large text
and UI components). All images MUST have `alt` attributes describing content or
marked decorative with `alt=""`. The mobile navigation toggler MUST expose its
expanded/collapsed state via `aria-expanded` and MUST be operable with `Enter`
and `Space`. Form controls MUST have associated `<label>` elements. In React,
this means: `jsx-a11y` lint rules MUST pass with zero warnings, `useEffect`
cleanup MUST release focus traps, and conditional rendering MUST NOT remove
focused elements from the DOM.

### IV. Responsive Design
The layout MUST be usable across viewport widths from 320px to 1920px without
horizontal scrollbars. Layout MUST be implemented primarily with CSS Grid and
Flexbox; absolute positioning MUST NOT be used for primary layout. Breakpoints
MUST be defined with mobile-first media queries. The aside navigation on small
screens MUST collapse into a togglable drawer that does not trap focus and can
be dismissed with the `Escape` key. Responsive rules MUST live in component
stylesheets (CSS Modules), not in inline styles.

### V. Theming & Styling Modularity
The color palette MUST be driven by CSS custom properties defined in a single
theme file (e.g. `src/styles/theme.css` or `css/skins/color-N.css` carried over
from v1) so the active theme can be swapped at runtime by toggling class names
on `<html>` or `<body>`. Hard-coded hex/rgb color values inside component CSS
Modules MUST be replaced with `var(--token)` references. Styling MUST be split
into one CSS Module per component (e.g. `Component.module.css`) co-located with
the component file; global stylesheets are reserved for resets, theme tokens,
and Font Awesome / font imports. Adding a new theme MUST require only a new
`color-N.css` file and a theme-switcher code path; no component changes.

### VI. Component Composition & Reusability
UI MUST be decomposed into reusable, single-purpose React components. A
component MUST do one thing well: a `Section` is not a `SectionWithTitle`,
buttons are reusable `Button` variants, and nav items share a `NavItem`
component. Props MUST be typed (PropTypes or TypeScript types) and the public
API of each component MUST be documented in a JSDoc block. A feature MUST NOT
introduce a new component if an existing one can be parameterized to fit. New
components live in `src/components/<ComponentName>/` with a co-located CSS
Module and a barrel `index.js` re-export.

### VII. Migration Parity
The React migration MUST be a behavior-preserving rewrite: every section,
interaction, animation, and visual style present in the v1 vanilla site MUST
exist in the React app at the end of the migration. Visual diff against the
v1 site (or the `migrations/parity-checklist.md` derived from this principle)
MUST be a release gate. A user with a v1 link, saved bookmark, or copy of the
legacy `index.html` MUST see the same content, sections, navigation, and
themes. Breaking changes are permitted only when explicitly listed in a
deprecation notice within a spec and accompanied by a redirect or shim.

### VIII. Minimal Dependencies
Every runtime and dev dependency MUST be justified in the feature spec that
introduced it. The total `dependencies` count in `package.json` SHOULD stay
under 10. The total `devDependencies` count SHOULD stay under 15. Adding a
dependency that duplicates functionality already present (e.g. a date library
when `Intl` suffices, a router when one route suffices, lodash when ES2020
covers the use case) is prohibited. The migration's approved default set is:
`react`, `react-dom`, and Font Awesome (carried over from v1); everything else
requires a spec-level justification.

### IX. Hooks-First React
React components MUST be implemented as function components using Hooks. Class
components are prohibited in new code. State MUST be managed with `useState`
or `useReducer`; side effects MUST be expressed with `useEffect` (with explicit
dependency arrays and cleanup); cross-component state MUST use Context, not
prop drilling beyond two levels. Custom Hooks MUST be extracted when the same
stateful logic appears in two or more components and MUST live in
`src/hooks/use<Name>.js` with a JSDoc block.

### X. Styling Modularity
Each React component MUST have its styles in a co-located `*.module.css` file
imported as `styles` and applied via `className={styles.foo}`. Global
stylesheets are reserved for resets, CSS custom-property tokens, and
third-party font/icon imports. Inline `style={{...}}` props MUST be limited to
dynamic values that cannot be expressed in CSS (e.g. computed transforms, real
positioning driven by JS-measured values) and MUST be reviewed case-by-case.

## Technical Constraints

- **Language/Version**: JavaScript ES2020+ baseline (no TypeScript by default
  for the initial migration; adding TypeScript requires its own spec and a
  decision recorded here). React 18.x or 19.x. JSX MUST be compiled by Vite.
- **Build Tool**: Vite (the default). Switching to webpack, Parcel, or any
  other bundler requires a spec justifying the deviation.
- **Primary Dependencies**: `react`, `react-dom`, Font Awesome 6.x via CDN or
  npm package. No other runtime libraries by default.
- **Storage**: None required. If localStorage is used (e.g. to persist theme
  choice), it MUST be wrapped in a try/catch to handle disabled-storage
  environments.
- **Testing**: Manual visual verification across the supported viewport range
  is the floor. Adding Vitest + React Testing Library is encouraged for new
  components but is NOT mandated by the constitution.
- **Target Platform**: Modern evergreen browsers (Chrome, Edge, Firefox,
  Safari current major versions). Internet Explorer is explicitly out of scope.
- **Project Type**: Single-page React application (no backend, no SSR unless
  a spec demands it).
- **Performance Goals**: First Contentful Paint under 1.5s on a 4G connection;
  total transferred JS (excluding CDN/font assets) under 200KB gzipped; route
  transitions MUST NOT block input for more than 100ms.
- **Constraints**: Total page weight (HTML + CSS + JS) MUST remain under
  500KB gzipped. No tracking scripts, no analytics, no third-party fonts
  beyond the existing system font stack and Font Awesome.

## Development Workflow

- **Source Layout**: New code lives under `src/` with this structure:
  `src/components/<Name>/` (one folder per component, containing
  `<Name>.jsx`, `<Name>.module.css`, optional `index.js` barrel),
  `src/sections/<Name>/` (page-level sections composed of components),
  `src/hooks/use<Name>.js`, `src/styles/` (global tokens, resets, theme
  files), `src/assets/` (images and icons). The legacy `index.html`, `css/`,
  `js/`, and `images/` directories at the root MUST be removed only after the
  React build is verified to deliver the same output, and MUST be referenced
  in `migrations/parity-checklist.md` for visual diff.
- **Component Pattern**: A new component is a folder: `<Name>.jsx` (the
  component itself), `<Name>.module.css` (its styles), `index.js` (barrel
  re-export). Props MUST be documented with JSDoc. Default export is the
  component; named exports are allowed for subcomponents.
- **Hooks Pattern**: A custom Hook lives in `src/hooks/use<Name>.js` and is
  the default export. Hooks MUST NOT be placed inside component files.
- **JavaScript**: All `.jsx` / `.js` files MUST be loaded through Vite. No
  global script tags in `index.html` other than the Font Awesome CDN link.
  Inline event handlers in JSX (`onClick={...}` is fine; `onclick="..."` in
  raw HTML is prohibited).
- **Review Checklist**: Every change MUST be reviewed against the Constitution
  Check before merge: function components only, co-located CSS Module, no new
  dependencies without spec justification, semantic HTML, keyboard
  accessibility, responsive layout, theme tokens used in place of literals.
- **Commit Hygiene**: Each commit SHOULD address one logical change (one
  feature, one fix, one refactor, or one migrated section). Commit messages
  MUST use the imperative mood (`Migrate …`, `Add …`, `Fix …`, `Refactor …`).
  Migration commits SHOULD reference the parity-checklist item they satisfy
  (e.g. `Migrate aside navigation (#nav-parity)`).

## Governance

- This Constitution supersedes all other development practices for the
  portfolio. Where it conflicts with a template default, the Constitution
  wins.
- Amendments require: (1) a written proposal describing the change, (2) an
  updated Sync Impact Report, (3) a `MAJOR`/`MINOR`/`PATCH` version bump
  applied per the rules below.
- Versioning policy follows semantic versioning applied to the constitution
  itself:
  - **MAJOR** — removal or backward-incompatible redefinition of a principle
    (e.g. allowing a build step, dropping a hard constraint).
  - **MINOR** — addition of a new principle or materially expanded guidance.
  - **PATCH** — clarifications, typo fixes, non-semantic refinements.
- Compliance review: every spec/plan/tasks workflow MUST run a Constitution
  Check before producing artifacts. Violations MUST be listed in `Complexity
  Tracking` in the plan with justification and rejected simpler alternatives.
- Migration governance: while the v1→React migration is in progress, every
  spec MUST include a "Parity" section that maps each feature back to the v1
  behavior it replaces. When the parity checklist is fully checked off, the
  v1 source directories MAY be deleted in a single commit titled
  `chore: remove v1 sources after parity verified`.
- Use this file (`.specify/memory/constitution.md`) as the runtime source of
  truth for all governance questions. The `README.md` is descriptive only and
  does not override this document.

**Version**: 2.0.0 | **Ratified**: 2026-06-15 | **Last Amended**: 2026-06-15
