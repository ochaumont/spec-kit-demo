# Research: Modern Podcast Website

**Feature**: 001-podcast-website | **Date**: 2026-03-27

## R1: Next.js Static Export Configuration

**Decision**: Use Next.js 14 App Router with `output: 'export'` in `next.config.js`.

**Rationale**: Static export produces a directory of HTML/CSS/JS files with no Node.js server required, satisfying the constitution's Static-First principle. App Router provides file-based routing that maps directly to the 4-page structure. Static export is a first-class Next.js feature with full support for the App Router.

**Alternatives considered**:
- Astro: Excellent for static sites, but user specifically requested Next.js.
- Plain HTML/CSS: Simpler, but lacks component reuse and would require manual routing. 20 episodes of repeated markup would be error-prone.
- Vite + React: Viable but Next.js provides routing, static export, and image optimization out of the box.

**Key configuration**:
- `next.config.js`: `output: 'export'`, `images: { unoptimized: true }` (no server for image optimization in static export — use pre-sized images instead).
- No `getServerSideProps` or API routes — only static-compatible patterns.

## R2: Styling Approach

**Decision**: CSS Modules for component styles + a single `globals.css` for design tokens (custom properties), resets, and typography.

**Rationale**: CSS Modules are built into Next.js with zero configuration. They provide scoped class names avoiding collisions, work with static export, and add no runtime overhead. A global CSS custom properties file establishes the design system (colors, spacing, font sizes) referenced by all modules.

**Alternatives considered**:
- Tailwind CSS: Powerful but adds a build dependency and utility-class verbosity. Constitution principle II (Simplicity) favors fewer dependencies.
- styled-components / Emotion: Require runtime JS for styling, conflicting with Progressive Enhancement principle.
- Sass/SCSS: Adds a preprocessor dependency. CSS custom properties cover the needed variable/theming features natively.

**Design tokens** (globals.css):
- Color palette: Dark theme with high-contrast accents (deep navy/charcoal background, vibrant accent for CTAs)
- Typography: System font stack with a display font for headings (loaded via `next/font`)
- Spacing scale: 4px base unit (4, 8, 12, 16, 24, 32, 48, 64, 96)
- Border radius: Subtle rounding (4px cards, 8px buttons)

## R3: Audio Playback for Static Site

**Decision**: Use the native HTML `<audio>` element with a custom-styled controls UI built in React.

**Rationale**: The native `<audio>` element handles all codec/playback concerns across browsers. A custom UI wrapper provides the sleek design required by FR-014 while keeping the actual `<audio>` element accessible (hidden but present for screen readers). Placeholder `.mp3` files (short silent clips or public-domain audio) serve as mock content.

**Alternatives considered**:
- Third-party audio libraries (howler.js, react-player): Add dependencies without clear benefit for basic play/pause/seek/volume.
- Native `<audio controls>`: Functional but browser-default styling clashes with the sleek design requirement.

**Implementation notes**:
- AudioPlayer component wraps a hidden `<audio>` element
- Custom UI: play/pause button, progress bar (range input or click-to-seek), volume slider, current time / duration display
- Graceful fallback: if audio fails to load, display "Audio unavailable" message (edge case from spec)

## R4: Accordion Pattern for Episodes & FAQ

**Decision**: Use the native HTML `<details>` / `<summary>` elements, enhanced with JS for single-open behavior and smooth transitions.

**Rationale**: `<details>`/`<summary>` provides expand/collapse without any JS, satisfying Progressive Enhancement. Core content is accessible even with JS disabled. JS enhancement adds: closing other items when one opens (single-open accordion per spec), and smooth height transitions for a polished feel.

**Alternatives considered**:
- Pure JS accordion (div + onClick): Works but loses no-JS fallback and requires manual ARIA attributes.
- Third-party accordion library: Unnecessary dependency for a well-understood pattern.

## R5: Responsive Navigation

**Decision**: Desktop shows a horizontal nav bar with links. Mobile (< 768px) shows a hamburger button that toggles a slide-in or dropdown menu overlay.

**Rationale**: This is the standard responsive nav pattern that users expect. The nav links are rendered in HTML for all viewports (Progressive Enhancement). JS only controls the show/hide toggle on mobile. CSS handles the layout shift via media queries.

**Implementation notes**:
- Header component contains both desktop nav and MobileMenu
- MobileMenu: `aria-expanded`, focus trap when open, close on Escape key
- Active page indicated via `aria-current="page"` and a visual underline/highlight

## R6: Mocked Episode Data Strategy

**Decision**: Define all 20 episodes as a TypeScript array in `src/data/episodes.ts`. Each episode object contains all fields from the data model. The featured episode is Episode 20 (latest).

**Rationale**: Embedding data as TS constants means zero runtime fetching, full type safety, and easy modification. The data file acts as a single source of truth imported by any page or component that needs episode information.

**Implementation notes**:
- Episode dates span roughly 20 weeks (one per week), with Episode 20 dated most recently
- Durations range from 25 to 60 minutes
- Titles and descriptions are realistic but fictional, covering technology & culture topics
- A `featured` boolean flag identifies Episode 20
