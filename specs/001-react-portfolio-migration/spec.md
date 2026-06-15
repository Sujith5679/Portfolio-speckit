# Feature Specification: React + Vite Portfolio Migration

**Feature Branch**: `[001-react-portfolio-migration]`
**Created**: 2026-06-15
**Status**: Draft
**Input**: Reverse-engineer the existing vanilla HTML/CSS/JS portfolio and rebuild it as a React + Vite single-page application that preserves current UI, content, and behavior while introducing reusable components, separated data, and modular styling.

---

## 1. Existing System Analysis (Reverse-Engineering Notes)

### 1.1 Repository Inventory (current state)

| Path | Purpose | Notes |
|------|---------|-------|
| `index.html` | Single-page document with all sections inline | All five sections live in one file, ~265 lines |
| `css/style.css` | Main stylesheet, design tokens, layout, sections | Uses CSS custom properties for theming + dark mode |
| `css/style-switcher.css` | Floating theme picker UI | Position-fixed panel, hidden by default |
| `css/skins/color-1.css` … `color-5.css` | Five accent-color themes, each defines `--skin-color` | One default link + five `alternate-style` togglable links |
| `js/script.js` | Navigation, section switching, typing animation init, mobile nav toggler | 60 lines, plain DOM APIs |
| `js/style-switcher.js` | Theme picker toggle, theme switching, dark/light toggle, auto-hide on scroll | 45 lines, plain DOM APIs |
| `images/` | (referenced) | `pic.jpg` is referenced by the Home section but the directory is missing from the repo — known gap |
| `README.md` | "a simple portfolio using html css and js." | Author-intent only |

### 1.2 Section Inventory (current `index.html`)

| # | Section ID | Visible Title | Content Summary | Components Embedded |
|---|------------|---------------|-----------------|---------------------|
| 1 | `home` | (Hero) | Greeting, animated typing roles, intro paragraph, "Download Resume" button, profile photo | Hero copy, animated `typing` text, button, profile image |
| 2 | `about` | About me | "Hello World! I'm Sujith" + 3 paragraphs, personal info table (7 items), Education timeline (3 entries), Experience timeline (1 entry), "Hire Me" CTA | `SectionTitle`, `AboutText`, `PersonalInfo`, `TimelineBox`/`TimelineItem` (used for Education + Experience) |
| 3 | `service` | Services | 6 service cards in a 3-column grid | `ServiceCard` (icon + title + description) |
| 4 | `portfolio` | Portfolio | Placeholder heading "Loading Awesomeness..." | Currently empty — migration MUST convert this to a real project grid sourced from data |
| 5 | `contact` | Contact Me | 4 contact info items, contact form (Name, Email, Subject, Message, Submit) | `ContactInfoItem`, `ContactForm` |

### 1.3 Global UI Patterns

- **Aside (left rail)**: Logo, 5 nav items, mobile nav-toggler. Persistent across the page.
- **Section switching**: All sections are `position: fixed`; only the `.active` section is `z-index: 2` with a `slideSection` animation. Inactive sections get `.back-section` for the previous section (z-index: 1).
- **Mobile (≤1199px)**: Aside collapses behind the toggler; tapping the toggler slides the aside in and slides the current section right; tapping a nav link auto-closes the aside.
- **Theme picker**: Fixed panel on the right edge with a cog button, a sun/moon button, and 5 color swatches. Toggling the cog reveals the panel; scrolling the page auto-hides the panel.
- **Theming**: 5 `color-N.css` stylesheets each define `--skin-color`. The active one has `disabled` removed; the others have `disabled="true"`. A `body.dark` class overrides `--bg-black-*` and `--text-black-*` tokens to dark mode values.
- **Animations**: Typed.js rotates through 3 roles in the home section (`"Web Designer"`, `"Web Developer"`, `"Android Developer"`, plus an empty leading string). Section transitions use a 1s slide-in animation.

### 1.4 Data Embedded in Markup (must be extracted to a data layer)

| Currently in | Becomes | Shape |
|--------------|---------|-------|
| Nav `<a>` tags | `navItems` array | `{ id, href, label, icon }` |
| Personal info table | `personalInfo` array | `{ label, value }` |
| Education timeline | `education` array | `{ start, end, title, institution }` |
| Experience timeline | `experience` array | `{ start, end, title, organization }` |
| Service cards | `services` array | `{ icon, title, description }` |
| (none) | `projects` array (NEW) | `{ id, title, description, image, tags, links }` — this content currently doesn't exist and is marked TBD in §1.5 |
| Contact info items | `contactInfo` array | `{ icon, label, value, href? }` |
| Profile hero copy | `hero` object | `{ greeting, name, roles[], intro, resumeUrl }` |
| About copy | `about` object | `{ title, paragraphs[] }` |
| Form fields | `formFields` array | `{ name, label, type, placeholder, required }` |
| Color themes | `themes` array | `{ id, label, cssVar, swatch }` |

### 1.5 Known Gaps and Out-of-Scope Items

- **`images/pic.jpg` is missing** from the repo. The migration MUST render a placeholder avatar when the image is absent, and the spec records this as a P1 acceptance item.
- **Portfolio section is a placeholder** ("Loading Awesomeness..."). The migration MUST replace it with a real project grid backed by data, with the initial dataset empty/seed-able.
- **Contact form is non-functional in v1** — the SMTP script in `index.html` has hardcoded credentials and is not wired to form fields. The React version MUST NOT include the SMTP credential; it MUST render a fully-typed, validated form and submit handler with the actual delivery mechanism marked [NEEDS CLARIFICATION] (see §5).
- **Hardcoded personal info** (Birthday, Age, Email, Degree, Phone, City) is placeholder text (`DD/MM/YR`, `XX`, `XXXX`, `XXX`, `###########`, `xxxxx`). The migration MUST surface these as editable data and the spec records them as [NEEDS CLARIFICATION] only for the *real* values, not for the data model.

### 1.6 External Runtime Dependencies in v1

| Dependency | Source | Migration Decision |
|------------|--------|-------------------|
| `Font Awesome 6.1.1` | cdnjs CDN (CSS) | **Keep** (per constitution VIII); load via `react-icons/fa` OR via CDN `<link>` in `index.html` — recorded as [NEEDS CLARIFICATION] |
| `Typed.js 2.0.12` | cdnjs CDN (JS) | **Replace** with a custom `useTypingEffect` Hook (constitution IX: no unnecessary deps) |
| `smtpjs.com/v3/smtp.js` | CDN (JS) | **Remove** the legacy SMTP block; form handler uses React state + a future backend (see §5) |
| `Google Fonts: Poppins` | Google CDN | **Keep** via `@import` in the global theme stylesheet |

---

## 2. User Scenarios & Testing

### User Story 1 — Browse the Portfolio (Priority: P1) 🎯 MVP
A visitor lands on the homepage, sees the hero with a typing animation, the profile photo, and the "Download Resume" button. The visitor clicks any nav item (Home, About, Services, Portfolio, Contact) and the corresponding section animates in. The visitor scrolls or uses the keyboard to navigate between sections.

**Why this priority**: This is the entire purpose of the site. If a visitor cannot browse and switch sections, nothing else matters.

**Independent Test**: Open the deployed site; confirm Home is visible on load; click each nav link and verify the corresponding section is the only one with `z-index: 2` and that the slide-in animation runs once.

**Acceptance Scenarios**:
1. **Given** the page is loaded, **When** no interaction has occurred, **Then** the Home section is visible and active, and the Home nav link carries the `active` class.
2. **Given** the user clicks the "About" nav link, **When** the click is processed, **Then** the About section slides in (1s animation), Home becomes the back-section, and the About nav link becomes active.
3. **Given** the user clicks any nav link on a viewport < 1200px, **When** the click is processed, **Then** the aside drawer closes and the requested section becomes active.
4. **Given** the user uses `Tab` to focus a nav link and presses `Enter`, **When** the keypress is processed, **Then** the same behavior as a mouse click occurs.
5. **Given** a section is active, **When** the user scrolls within it, **Then** section content scrolls inside the section; the aside does not move.

---

### User Story 2 — Switch Accent Theme (Priority: P1)
A visitor clicks the cog icon to open the theme picker and chooses one of the five accent colors. The skin color updates immediately across all components that use `var(--skin-color)`.

**Why this priority**: Theming is a flagship, visible feature of v1 and one of the top reasons this site is visually distinctive.

**Independent Test**: Click the cog, click a color swatch; verify the active swatch class is applied, the corresponding CSS variables resolve to the new value, and the choice persists for the rest of the session.

**Acceptance Scenarios**:
1. **Given** the page is loaded, **When** the user clicks the cog icon, **Then** the theme picker slides in from the right and the cog icon is in its `open` state.
2. **Given** the theme picker is open, **When** the user clicks a color swatch, **Then** within 100ms all skin-color-bound UI elements (active nav indicator, button backgrounds, section title underline, timeline dots, social icons in style switcher) display the new color.
3. **Given** the user scrolls the page, **When** a scroll event fires, **Then** an open theme picker is automatically closed.
4. **Given** a theme is selected, **When** the user navigates between sections, **Then** the chosen theme remains active.

---

### User Story 3 — Toggle Dark / Light Mode (Priority: P1)
A visitor clicks the moon/sun icon in the theme picker to switch between light and dark modes.

**Why this priority**: The dark mode is part of the design system and expected by returning visitors.

**Independent Test**: Click the moon/sun icon; verify `body.dark` toggles, the icon swaps from moon to sun (or vice versa), and the `--bg-black-*` / `--text-black-*` tokens resolve to dark values.

**Acceptance Scenarios**:
1. **Given** light mode is active, **When** the user clicks the moon icon, **Then** the icon switches to a sun, `body.dark` is added, and all background and text colors invert per the design tokens.
2. **Given** dark mode is active, **When** the user clicks the sun icon, **Then** the icon switches to a moon, `body.dark` is removed, and colors revert to the light values.
3. **Given** the page is reloaded in dark mode, **When** the page finishes loading, **Then** dark mode persists and the sun icon is shown (state is lost on reload — see NFR-009 for the persistence decision).

---

### User Story 4 — View the Services Grid (Priority: P1)
A visitor navigates to the Services section and sees a 3-column grid of six service cards, each with an icon, a title, and a short description.

**Why this priority**: Services is one of the five primary sections and visible immediately after About.

**Independent Test**: Navigate to the Services section; count six cards; confirm each card has a Font Awesome icon, a title, and a description; resize the viewport to < 768px and confirm the grid collapses to a single column.

**Acceptance Scenarios**:
1. **Given** the Services section is active, **When** the page renders, **Then** six service cards are displayed in a responsive grid.
2. **Given** the viewport is ≥ 992px, **When** the section renders, **Then** cards appear in 3 columns.
3. **Given** the viewport is < 768px, **When** the section renders, **Then** cards appear in 1 column and each card stretches to full width minus 15px padding on each side.
4. **Given** the user hovers a service card, **When** the hover state is active, **Then** the card scales or translates per the v1 hover style (preserved exactly).

---

### User Story 5 — Submit the Contact Form (Priority: P2)
A visitor navigates to the Contact section, fills in Name, Email, Subject, and Message, and clicks "Send Message". The form validates the input and either shows a success message or surfaces a validation error inline.

**Why this priority**: Contact is a primary section and a key conversion action, but it is functional even if the form's submit handler is a stub at MVP.

**Independent Test**: Submit an empty form; verify required-field errors appear. Submit a valid form; verify the success state. The actual message delivery mechanism is the [NEEDS CLARIFICATION] in §5.

**Acceptance Scenarios**:
1. **Given** the contact form is empty, **When** the user clicks "Send Message", **Then** inline validation messages appear on the Name, Email, and Message fields and the form does not submit.
2. **Given** the email field contains an invalid value, **When** the user blurs the field, **Then** an "invalid email" error is shown.
3. **Given** all fields are valid, **When** the user clicks "Send Message", **Then** the button enters a submitting state (disabled + label change), and on completion shows a success message inline.
4. **Given** a submission fails, **When** the error is reported, **Then** an inline error message is shown and the form remains editable.

---

### User Story 6 — View the Portfolio Projects Grid (Priority: P2)
A visitor navigates to the Portfolio section and sees a grid of project cards sourced from a data file. Each card displays a thumbnail, a title, a description, and tag chips.

**Why this priority**: The v1 placeholder is not viable; the migration MUST replace it with a real component. Marked P2 because no real project data exists in v1, so the section can be deployed with an empty/seeded state and the data file can be filled in later.

**Independent Test**: With the seed data in place, navigate to the Portfolio section and verify a 2- or 3-column grid of cards renders. With an empty data array, verify an empty-state message ("No projects yet — check back soon") is rendered.

**Acceptance Scenarios**:
1. **Given** at least one project exists in `data/projects.js`, **When** the Portfolio section becomes active, **Then** a responsive grid of project cards is rendered.
2. **Given** the `projects` array is empty, **When** the Portfolio section becomes active, **Then** an empty-state message is displayed in place of the grid.
3. **Given** a project card is focused, **When** the user presses `Enter`, **Then** if the project has a `liveUrl` or `repoUrl`, that link opens in a new tab.

---

### User Story 7 — Download the Resume (Priority: P3)
A visitor clicks the "Download Resume" button on the home section and the resume file is downloaded (or a placeholder PDF is served if no real resume is available).

**Why this priority**: The button is visible in v1; behavior is preserved in the migration. Marked P3 because the actual resume file is a content question (no resume file in the repo).

**Independent Test**: Click the button; verify a `download` attribute triggers with the configured filename and that the file URL responds 200 (or a 404 placeholder is shown gracefully if the file is absent).

**Acceptance Scenarios**:
1. **Given** `data.hero.resumeUrl` points to a real PDF, **When** the user clicks the button, **Then** the browser triggers a download.
2. **Given** the URL is missing or 404s, **When** the user clicks the button, **Then** an alert or inline message states that the resume is currently unavailable.

---

### Edge Cases

- **What happens when the profile image is missing?** Render an SVG placeholder with the user's initials, sized to match the v1 image's box.
- **What happens when `prefers-reduced-motion: reduce` is set?** Disable the slideSection animation, the typing animation cycle, and any hover-scale transitions. Sections should still switch but with no animation.
- **What happens when the viewport is exactly 1199px → 1200px?** The aside stops being a drawer and becomes a persistent left rail, and the nav toggler hides. This breakpoint MUST be a single source of truth in a CSS custom property or a documented media query.
- **What happens when localStorage is disabled?** Theme and dark-mode choices fall back to in-memory state; no crash, no error to the user.
- **What happens when the user resizes the window during a slide animation?** The animation completes; the active section remains active. The aside's `open` class is removed automatically at ≥1200px.
- **What happens when a project has a malformed URL?** `target="_blank"` + `rel="noopener noreferrer"` is applied, and a console warning is logged. The card still renders.
- **What happens when JavaScript is disabled?** The active Home section is the only one rendered (all others have `hidden` attribute); the rest of the layout is still readable.

---

## 3. Functional Requirements

### 3.1 Layout & Navigation
- **FR-001**: System MUST render five primary sections (Home, About, Services, Portfolio, Contact) inside a single-page layout, with a persistent left-rail navigation aside.
- **FR-002**: System MUST display the active section above all other sections (z-index: 2) and the previously-active section as a back-section (z-index: 1), and animate the new section with a 1s slide-in from the right.
- **FR-003**: System MUST allow visitors to switch sections by clicking a nav link, by keyboard activation (`Enter` or `Space` on a focused link), or by clicking the in-page "Hire Me" CTA.
- **FR-004**: System MUST collapse the aside into a slide-in drawer below 1200px and hide the nav-toggler at ≥1200px; tapping a nav link in drawer mode MUST auto-close the drawer.
- **FR-005**: System MUST render a placeholder avatar when the profile image URL does not resolve to a valid image.

### 3.2 Theming
- **FR-006**: System MUST expose a theme picker (cog icon) on the right edge of the viewport at top, with five color swatches and a dark/light toggle.
- **FR-007**: System MUST apply the chosen accent color by toggling `var(--skin-color)` across the active stylesheet; CSS Modules MUST reference `var(--skin-color)` and MUST NOT hard-code the color value.
- **FR-008**: System MUST close the theme picker automatically when the user scrolls the page.
- **FR-009**: System MUST toggle a `dark` class on the document root for dark mode, which overrides `--bg-black-*` and `--text-black-*` tokens.
- **FR-010**: System MUST support adding a sixth theme by adding a single CSS file and a single entry in the `themes` data array — no other code changes.

### 3.3 Sections
- **FR-011**: Home section MUST render a hero with a greeting, an animated rotating-roles element, an intro paragraph, a profile image (or placeholder), and a "Download Resume" button.
- **FR-012**: About section MUST render an "About me" title, three body paragraphs, a 7-row personal info table, an Education timeline (≥3 entries), an Experience timeline (≥1 entry), and a "Hire Me" CTA.
- **FR-013**: Services section MUST render a 3-column (desktop) responsive grid of six service cards, each with a Font Awesome icon, a title, and a short description.
- **FR-014**: Portfolio section MUST render a responsive grid of project cards sourced from `data/projects.js`; each card MUST show a thumbnail (or placeholder), a title, a short description, and tag chips; clicking a card's primary action MUST open the project URL in a new tab.
- **FR-015**: Contact section MUST render four contact-info items, a fully-typed contact form (Name, Email, Subject, Message), a Submit button, and inline validation + status messages.

### 3.4 Animations
- **FR-016**: System MUST run a typing animation on the home hero roles, cycling through the configured role list at ≤150ms per character with a 60–100ms backspace and looping.
- **FR-017**: System MUST disable all non-essential animations (slide-in, typing, hover-translate) when `prefers-reduced-motion: reduce` is set, except for opacity changes required for legibility.

### 3.5 Data Layer
- **FR-018**: All section content MUST be sourced from a `src/data/` module — no content hard-coded inside JSX.
- **FR-019**: The data module MUST export named constants for: `navItems`, `hero`, `about`, `personalInfo`, `education`, `experience`, `services`, `projects`, `contactInfo`, `formFields`, `themes`, `socialLinks`.
- **FR-020**: Each constant MUST be a plain JavaScript object or array with documented JSDoc types.

### 3.6 Form Behavior
- **FR-021**: The contact form MUST validate required fields (Name, Email, Message) and email format on blur and on submit; validation errors MUST be announced to assistive technology via `aria-live="polite"`.
- **FR-022**: The contact form MUST transition through `idle → submitting → success | error` states and reflect each state in the UI.
- **FR-023**: The contact form MUST NOT contain SMTP credentials, vendor JS, or any third-party form library in its bundle.

### 3.7 Accessibility
- **FR-024**: All interactive elements MUST be keyboard-reachable with a visible focus indicator (`:focus-visible` ring using `var(--skin-color)` at 2px offset).
- **FR-025**: The mobile nav toggler MUST set `aria-expanded` to reflect the open/closed state and `aria-controls` referencing the nav's `id`.
- **FR-026**: All form inputs MUST have associated `<label>` elements (visually hidden is acceptable).
- **FR-027**: All images MUST have `alt` text; decorative images MUST use `alt=""`.

### 3.8 Build & Tooling
- **FR-028**: The project MUST build with Vite and produce a static `dist/` deployable to any static host.
- **FR-029**: The dev server MUST support HMR (Hot Module Replacement) so the navigation, section, and theme changes are reflected without a full reload.
- **FR-030**: The build MUST produce an `index.html` that references hashed JS/CSS assets and loads Font Awesome either via CDN `<link>` in the document head or via the `react-icons/fa` package — implementation choice per [NEEDS CLARIFICATION] in §5.

---

## 4. Non-Functional Requirements

### 4.1 Performance
- **NFR-001**: First Contentful Paint (FCP) on a 4G connection MUST be under 1.5 seconds (per constitution §Technical Constraints).
- **NFR-002**: Total transferred JavaScript (excluding CDN libraries) MUST be under 200 KB gzipped.
- **NFR-003**: Total page weight (HTML + CSS + JS) MUST remain under 500 KB gzipped.

### 4.2 Maintainability
- **NFR-004**: Each React component MUST be a function component using Hooks (no class components).
- **NFR-005**: Each component MUST have a co-located `*.module.css` file; no global stylesheet rules except for resets, theme tokens, and Font Awesome imports.
- **NFR-006**: Component props MUST be documented with JSDoc blocks.
- **NFR-007**: A new theme MUST require only a new `color-N.css` file and a data array entry (per FR-010).
- **NFR-008**: A new section MUST require adding one folder under `src/sections/<Name>/` and one data entry, with no changes to existing components.

### 4.3 Accessibility
- **NFR-009**: Lighthouse Accessibility score MUST be ≥ 95 on the deployed build.
- **NFR-010**: All form errors MUST be associated with their fields via `aria-describedby`.
- **NFR-011**: Color contrast for body text, headings, and primary buttons MUST meet WCAG 2.1 AA in both light and dark modes.

### 4.4 Compatibility
- **NFR-012**: The app MUST work on the current and previous major versions of Chrome, Edge, Firefox, and Safari on desktop, and on iOS Safari and Android Chrome on mobile.
- **NFR-013**: The app MUST work without JavaScript for static content (initial HTML MUST contain the Home section's text content).

### 4.5 Reliability
- **NFR-014**: A missing profile image, a missing resume file, or a malformed project URL MUST NOT break the page.
- **NFR-015**: localStorage failures MUST be caught and degrade silently.

### 4.6 Security
- **NFR-016**: The bundle MUST NOT contain SMTP credentials, API tokens, or any other secrets from v1's inline script (it has hardcoded SMTP credentials that MUST NOT be carried over).
- **NFR-017**: All outbound links to external projects (e.g. Linktree, Twitter) MUST use `rel="noopener noreferrer"`.

### 4.7 Build & Dependencies
- **NFR-018**: The dependency footprint MUST stay within constitution §VIII: ≤10 runtime, ≤15 dev.
- **NFR-019**: `package.json` MUST list every dependency with a `purpose` field in a top-level `// comments` block, per the constitution's traceability rule.

---

## 5. Open Questions / [NEEDS CLARIFICATION]

> The following items are surfaced for the `/speckit.clarify` step. The spec is **not** blocked on them — defaults are documented in §6 (Assumptions).

1. **Icon library**: Should Font Awesome icons be loaded via the existing CDN `<link>` in `index.html` (zero `package.json` footprint) or via `react-icons/fa` (tree-shakeable JS imports, no external CSS)?  **Default**: `react-icons/fa` to align with constitution §VIII "no new dependencies without justification" — the alternative is keeping a CDN link, which is what v1 does.
2. **Contact form submission target**: The v1 form is non-functional (the SMTP credentials are placeholders). Where should the form POST to? Options: (a) a Vite dev serverless function stub, (b) Formspree / Web3Forms, (c) EmailJS, (d) keep the form UI only and open the user's mail client via `mailto:`.  **Default**: keep UI + `mailto:` fallback until a backend decision is made.
3. **Real personal info values**: The v1 site has placeholders (`DD/MM/YR`, `XX`, etc.). The data model will support real values; should the migration ship with the placeholders, or should the user provide the real values before merge?  **Default**: ship with placeholders, surface a single follow-up issue in the parity checklist.
4. **Portfolio project data**: The v1 site has no real projects. The migration MUST seed an empty `projects.js`; should the user provide a list of 3–6 projects (title, description, image, tags, links), or should the section ship empty with the data model in place?  **Default**: ship empty with the data model; the section will render the empty state from US-6 scenario 2.
5. **Reduced-motion typing**: When `prefers-reduced-motion: reduce` is set, should the typing animation be removed entirely or simply slowed to a single static role?  **Default**: remove the animation and display the first role statically.

---

## 6. Assumptions

- The user has stable internet on first visit to download Font Awesome and the Vite dev server. Offline operation is out of scope for v1.
- The portfolio is a personal site for a single author; multi-author support is out of scope.
- Deployment target is any static host (Netlify, Vercel, GitHub Pages, Cloudflare Pages). Server-side rendering is out of scope.
- The five-section layout and the order (Home → About → Services → Portfolio → Contact) are fixed.
- The `images/` directory will be created in `src/assets/images/` and the missing `pic.jpg` will be re-added by the user; the spec includes a placeholder avatar as the safe default.
- Dark mode and accent color selections do not persist across reloads in v1 (the v1 site doesn't persist them either); NFR-014 ensures no crash, but a future spec can add `localStorage` persistence.
- The "Hire Me" button and the form both route to the contact section, which is the v1 behavior; no separate landing page is required.

---

## 7. Component Hierarchy (Target React Tree)

```
<App>
├── <ThemeProvider>                    // context: activeTheme, mode ('light' | 'dark')
│   ├── <Layout>
│   │   ├── <Aside>
│   │   │   ├── <Logo />
│   │   │   ├── <NavToggler />        // visible < 1200px
│   │   │   └── <Nav>
│   │   │       └── <NavItem /> (×5, mapped from navItems data)
│   │   ├── <Main>
│   │   │   ├── <SectionSwitcher>     // tracks active section id
│   │   │   │   ├── <HomeSection id="home" />
│   │   │   │   │   ├── <Hero>
│   │   │   │   │   │   ├── <TypingAnimation text={...} />   // useTypingEffect hook
│   │   │   │   │   │   ├── <Button variant="primary" />
│   │   │   │   │   │   └── <ProfileImage />                 // fallback to <AvatarPlaceholder />
│   │   │   │   ├── <AboutSection id="about" />
│   │   │   │   │   ├── <SectionTitle>About me</SectionTitle>
│   │   │   │   │   ├── <AboutText />
│   │   │   │   │   ├── <PersonalInfo items={personalInfo} />
│   │   │   │   │   ├── <Timeline title="Education" items={education} />
│   │   │   │   │   ├── <Timeline title="Experience" items={experience} />
│   │   │   │   │   └── <HireMeButton />
│   │   │   │   ├── <ServicesSection id="service">
│   │   │   │   │   ├── <SectionTitle>Services</SectionTitle>
│   │   │   │   │   └── <ServiceGrid items={services}>
│   │   │   │   │       └── <ServiceCard /> (×6)
│   │   │   │   ├── <PortfolioSection id="portfolio">
│   │   │   │   │   ├── <SectionTitle>Portfolio</SectionTitle>
│   │   │   │   │   ├── <ProjectGrid items={projects}>
│   │   │   │   │   │   └── <ProjectCard /> (×N, or <EmptyState /> if N === 0)
│   │   │   │   └── <ContactSection id="contact">
│   │   │   │       ├── <SectionTitle>Contact Me</SectionTitle>
│   │   │   │       ├── <ContactInfoGrid items={contactInfo}>
│   │   │   │       │   └── <ContactInfoItem /> (×4)
│   │   │   │       └── <ContactForm fields={formFields} onSubmit={...} />
│   │   └── <StyleSwitcher>
│   │       ├── <StyleSwitcherToggler />
│   │       ├── <DayNightToggle />
│   │       └── <ColorPalette themes={themes} active={activeTheme} onChange={...} />
```

### Custom Hooks
- `useActiveSection(navItems)` — returns `[activeId, navigateTo(id)]` and handles keyboard activation, scroll-triggered auto-close, and back-section class management.
- `useTypingEffect(strings, options)` — returns the current substring; respects `prefers-reduced-motion`.
- `useTheme()` — returns `[themeId, mode, setTheme, toggleMode]` from `ThemeProvider` context; persists nothing in v1.
- `useFormState(initialValues, validators)` — returns `{ values, errors, status, handleChange, handleSubmit }`; reduced boilerplate for `ContactForm`.
- `useMediaQuery(query)` — returns boolean; used for the 1200px aside-collapse breakpoint.
- `useEscapeKey(handler)` — closes the aside drawer or the theme picker on `Escape`.

### Reusable Component Inventory (target list)
- `Button` — variants: `primary`, `ghost`, `icon-only`.
- `Section` — wraps `<section>` with the `.active`/`.back-section`/slide-in logic.
- `SectionTitle` — title with the underline accent.
- `Timeline` + `TimelineItem` — used by both Education and Experience.
- `Grid` — generic CSS-Grid wrapper with `minColumnWidth` prop.
- `Icon` — wraps Font Awesome icon name strings; picks from `react-icons/fa`.
- `AvatarPlaceholder` — SVG initials avatar, used as fallback.
- `EmptyState` — for empty Portfolio grid and missing resume.

---

## 8. Data Model

All data lives in `src/data/`. Each file exports a single named constant with a JSDoc typedef.

```js
// src/data/navigation.js
/** @typedef {{ id: string, href: string, label: string, icon: string }} NavItem */
/** @type {NavItem[]} */
export const navItems = [
  { id: 'home',      href: '#home',      label: 'Home',      icon: 'FaHome' },
  { id: 'about',     href: '#about',     label: 'About',     icon: 'FaUser' },
  { id: 'service',   href: '#service',   label: 'Service',   icon: 'FaList' },
  { id: 'portfolio', href: '#portfolio', label: 'Portfolio', icon: 'FaBriefcase' },
  { id: 'contact',   href: '#contact',   label: 'Contact',   icon: 'FaComments' }
];

// src/data/hero.js
/** @typedef {{ greeting: string, name: string, roles: string[], intro: string, resumeUrl: string|null, profileImage: string|null }} Hero */
/** @type {Hero} */
export const hero = {
  greeting: 'Hello, I am',
  name: 'Sujith',
  roles: ['Web Designer', 'Web Developer', 'Android Developer'],
  intro: "I'm a Web, UX/UI designer and also an Android and Web developer. Please have a seat, scroll down, and I'll get you a coffee.",
  resumeUrl: null,        // [NEEDS CLARIFICATION] real PDF path
  profileImage: null      // null triggers <AvatarPlaceholder />
};

// src/data/about.js
/** @typedef {{ label: string, value: string }} InfoItem */
/** @typedef {{ start: string, end: string, title: string, institution: string }} TimelineEntry */

/** @type {{ title: string, paragraphs: string[] }} */
export const about = {
  title: "Hello World! I'm Sujith",
  paragraphs: [
    'A Front-End developer from India...',
    'Technology leads, society follows...',
    "I'm exited to make the leap..."
  ]
};

/** @type {InfoItem[]} */
export const personalInfo = [
  { label: 'Birthday:', value: 'DD/MM/YR' },
  { label: 'Age:',      value: 'XX' },
  { label: 'Email:',    value: 'XXXX' },
  { label: 'Degree:',   value: 'XXX' },
  { label: 'Phone:',    value: '###########' },
  { label: 'City:',     value: 'xxxxx' },
  { label: 'Freelance:', value: 'Available' }
];

/** @type {TimelineEntry[]} */
export const education = [
  { start: '2021', end: '2025', title: 'BTech Computer Science Engineering and Business Systems', institution: 'Vellore Institute of Technology, Vellore' },
  { start: '2019', end: '2021', title: 'Senior Secondary Education', institution: 'Shrishti Vidhyashram, Vellore' },
  { start: '2008', end: '2019', title: 'Secondary Education',         institution: 'BMD Jain School, Vellore' }
];

/** @type {TimelineEntry[]} */
export const experience = [
  { start: '2021', end: 'Present', title: 'FreeLancer', organization: 'UpWork' }
];

// src/data/services.js
/** @typedef {{ icon: string, title: string, description: string }} Service */
/** @type {Service[]} */
export const services = [
  { icon: 'FaMobileAlt',  title: 'Android Development',  description: 'Android-Studio, Kotlin, Java' },
  { icon: 'FaLaptopCode', title: 'Web Development',      description: 'HTML, CSS, JavaScript' },
  { icon: 'FaPalette',    title: 'Web Design',           description: 'React Js, Tailwind CSS, Angular JS' },
  { icon: 'FaCode',       title: 'Programming Languages', description: 'Python, Java, C++' },
  { icon: 'FaSearch',     title: 'SEO',                  description: 'Search Engine Optimization' },
  { icon: 'FaBullhorn',   title: 'Others',               description: 'And Many More' }
];

// src/data/projects.js
/** @typedef {{ id: string, title: string, description: string, image: string|null, tags: string[], liveUrl?: string, repoUrl?: string }} Project */
/** @type {Project[]} */
export const projects = [];   // seed intentionally empty; populated per [NEEDS CLARIFICATION]

// src/data/contact.js
/** @typedef {{ icon: string, label: string, value: string, href?: string }} ContactItem */
/** @type {ContactItem[]} */
export const contactInfo = [
  { icon: 'FaLink',           label: 'Linktree', value: 'For More Info' },
  { icon: 'FaMapMarkerAlt',   label: 'Location', value: 'Tamil Nadu, India' },
  { icon: 'FaLink',           label: 'Email',    value: 'sujith5679@outlook.com', href: 'mailto:sujith5679@outlook.com' },
  { icon: 'FaFacebookMessenger', label: 'Twitter', value: '@sujith5679' }
];

/** @typedef {{ name: string, label: string, type: 'text'|'email'|'textarea', placeholder: string, required: boolean }} FormField */
/** @type {FormField[]} */
export const formFields = [
  { name: 'name',    label: 'Name',    type: 'text',     placeholder: 'Name',    required: true },
  { name: 'email',   label: 'Email',   type: 'email',    placeholder: 'Email',   required: true },
  { name: 'subject', label: 'Subject', type: 'text',     placeholder: 'Subject', required: false },
  { name: 'message', label: 'Message', type: 'textarea', placeholder: 'Message', required: true }
];

// src/data/themes.js
/** @typedef {{ id: string, label: string, cssFile: string, swatchHex: string, default?: boolean }} Theme */
/** @type {Theme[]} */
export const themes = [
  { id: 'color-1', label: 'Red',    cssFile: 'color-1.css', swatchHex: '#ec1839', default: true },
  { id: 'color-2', label: 'Orange', cssFile: 'color-2.css', swatchHex: '#fa5b0f' },
  { id: 'color-3', label: 'Green',  cssFile: 'color-3.css', swatchHex: '#37b182' },
  { id: 'color-4', label: 'Blue',   cssFile: 'color-4.css', swatchHex: '#1854b4' },
  { id: 'color-5', label: 'Pink',   cssFile: 'color-5.css', swatchHex: '#f021b2' }
];
```

### Data-to-Component Mapping (parity matrix)

| Data constant | Drives component(s) | v1 location | Migration result |
|--------------|---------------------|-------------|------------------|
| `navItems` | `<Nav>`, `<NavItem>` | inline `<ul>` in `index.html` | data-driven render |
| `hero` | `<Hero>`, `<TypingAnimation>` | inline `<section class="home">` | data-driven render |
| `about` + `personalInfo` + `education` + `experience` | `<AboutSection>`, `<PersonalInfo>`, `<Timeline>` (×2) | inline `<section class="about">` | data-driven render |
| `services` | `<ServicesSection>`, `<ServiceCard>` | inline `<section class="service">` | data-driven render |
| `projects` | `<PortfolioSection>`, `<ProjectCard>` | placeholder text | data-driven render (with empty state) |
| `contactInfo` + `formFields` | `<ContactSection>`, `<ContactInfoItem>`, `<ContactForm>` | inline `<section class="contact">` | data-driven render |
| `themes` | `<StyleSwitcher>`, `<ColorPalette>` | inline `<div class="style-switcher">` | data-driven render |

---

## 9. Acceptance Criteria

> Each criterion is technology-agnostic and verifiable. The numbered groups correspond to the user stories and NFRs above.

### AC-1: Browse (US-1)
- **AC-1.1**: On first paint, the Home section is visible and all other sections are hidden (no `active` class).
- **AC-1.2**: Clicking each of the five nav links switches the active section within 100ms of click and triggers a 1s slide-in animation.
- **AC-1.3**: At viewport width 1199px, the aside is a drawer; at 1200px, it is a persistent rail.
- **AC-1.4**: `Tab`-order through the nav reaches all five links; `Enter` activates the focused link.

### AC-2: Theme (US-2)
- **AC-2.1**: Five color swatches render; clicking each changes `--skin-color` so the active nav underline, primary button, and timeline dot adopt the new color.
- **AC-2.2**: Scrolling the page while the picker is open closes it.
- **AC-2.3**: The same theme remains active across all section changes.

### AC-3: Dark / Light (US-3)
- **AC-3.1**: The day/night toggle swaps the icon (moon ↔ sun) and the `body.dark` class.
- **AC-3.2**: All `--bg-black-*` and `--text-black-*` tokens resolve to dark values when `body.dark` is set, verified by computed-style assertions on a sample of 5 elements.

### AC-4: Services Grid (US-4)
- **AC-4.1**: Exactly six service cards render at ≥992px in three columns.
- **AC-4.2**: At <768px the grid is one column; cards are full-width minus padding.
- **AC-4.3**: Each card has a Font Awesome icon, a title, and a description; data is sourced from `services` array, not from JSX.

### AC-5: Contact Form (US-5)
- **AC-5.1**: Submitting an empty form shows inline errors for Name, Email, and Message.
- **AC-5.2**: Submitting with an invalid email shows an email-format error.
- **AC-5.3**: Submitting a valid form transitions the button to a submitting state and shows a success message inline.
- **AC-5.4**: No SMTP credentials or vendor JS appear in the production bundle (verified by string search of `dist/`).

### AC-6: Portfolio (US-6)
- **AC-6.1**: With `projects` non-empty, a responsive grid of project cards renders.
- **AC-6.2**: With `projects` empty, an `<EmptyState />` is shown instead of a grid.
- **AC-6.3**: Clicking a card's primary action opens the configured URL in a new tab with `rel="noopener noreferrer"`.

### AC-7: Resume (US-7)
- **AC-7.1**: When `hero.resumeUrl` is a valid URL, the button triggers a download.
- **AC-7.2**: When `hero.resumeUrl` is null/empty, the button is disabled with a tooltip or shows an alert explaining the resume is unavailable.

### AC-8: Reduced Motion
- **AC-8.1**: With `prefers-reduced-motion: reduce` set, the slide-in, typing, and hover-translate animations are disabled; sections still switch.

### AC-9: Performance
- **AC-9.1**: FCP on a simulated 4G connection (Lighthouse mobile) is under 1.5s.
- **AC-9.2**: Total gzipped JS (excluding CDN) is under 200KB.
- **AC-9.3**: Total gzipped page weight is under 500KB.

### AC-10: Accessibility
- **AC-10.1**: Lighthouse Accessibility score is ≥ 95.
- **AC-10.2**: All interactive elements have a visible focus indicator at 2px+ offset in the active accent color.
- **AC-10.3**: The mobile nav toggler exposes `aria-expanded` and `aria-controls`.

### AC-11: Security
- **AC-11.1**: The production bundle does not contain the strings `CD86EF881242FED79771D7FC2B385F4807B1`, `sujith5679g@gmailcom`, or `smtp.yourisp.com` (the leaked v1 credentials).
- **AC-11.2**: All external links use `rel="noopener noreferrer"`.

### AC-12: Build & Dependencies
- **AC-12.1**: `npm run build` produces a `dist/` directory with `index.html` and hashed assets.
- **AC-12.2**: `dist/index.html` works when served by `npx serve dist` (no console errors).
- **AC-12.3**: `package.json` has ≤10 runtime dependencies and ≤15 dev dependencies, each with a documented purpose.

### AC-13: Parity (Constitution Principle VII)
- **AC-13.1**: Every section, animation, and feature in v1 is present and behaves the same in the React build. A `migrations/parity-checklist.md` is created and fully checked off before the v1 sources are removed.
- **AC-13.2**: Visual diff: a side-by-side screenshot of v1's Home, About, Services, Portfolio, and Contact sections matches the React build within a 1% pixel-difference threshold (or a documented list of intentional deltas).

---

## 10. Out of Scope (v1 of the React app)

The following are explicitly deferred and MUST NOT block the migration:

- Persisting theme/dark-mode across reloads (no localStorage in v1).
- Multi-language support.
- A real backend for the contact form (UI only; `mailto:` fallback).
- Authentication, server-side rendering, or a CMS.
- Adding real project data (`projects.js` ships empty).
- Replacing Font Awesome with a different icon set.
- Adding a blog or a publications page.
- Tracking, analytics, or any third-party scripts.
