# Implementation Plan: Modern Podcast Website

**Branch**: `001-podcast-website` | **Date**: 2026-03-27 | **Spec**: [spec.md](spec.md)
**Input**: Feature specification from `/specs/001-podcast-website/spec.md`

## Summary

Build a modern, visually striking podcast website as a statically exported Next.js site. The site has 4 pages (Landing, Episodes, About, FAQ) with 20 mocked episodes, inline audio playback, accordion UI patterns, and a responsive layout optimized for mobile through desktop. All data is embedded — no database, no external feeds.

## Technical Context

**Language/Version**: TypeScript 5.x on Node.js 20 LTS
**Primary Dependencies**: Next.js 14 (App Router, static export), CSS Modules (styling)
**Storage**: N/A — all data embedded as TypeScript constants
**Testing**: Playwright (end-to-end), Jest + React Testing Library (component)
**Target Platform**: Static web (CDN-hosted), all modern browsers (Chrome, Firefox, Safari, Edge last 2 versions)
**Project Type**: Static web application
**Performance Goals**: All pages load under 3 seconds on broadband; Lighthouse performance score ≥ 90
**Constraints**: Static export only (`output: 'export'`); no server-side runtime; total bundle < 500KB gzipped
**Scale/Scope**: 4 pages, 20 episodes, single host, ~15 components

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Status | Notes |
|-----------|--------|-------|
| I. Static-First | **PASS** | Next.js `output: 'export'` produces static HTML/CSS/JS. No server runtime. |
| II. Simplicity | **PASS (with note)** | Next.js is justified: provides file-based routing, static export, image optimization, and component model. No additional UI framework (no Tailwind, no component library). CSS Modules keep styling minimal. |
| III. Accessibility | **PASS** | Spec requires WCAG 2.1 AA (SC-006). Semantic HTML, keyboard navigation, and ARIA attributes will be enforced. |
| IV. Performance | **PASS** | Static export enables CDN delivery. Code splitting is automatic. Images use `next/image` for lazy loading and modern formats. |
| V. Progressive Enhancement | **PASS (with note)** | Core content (episode list, about, FAQ text) renders as static HTML without JS. Audio playback and accordion interactions require JS — this is acceptable as these are enhancements over the base content. |

**Quality Standards**:
- Valid HTML via semantic JSX components
- CSS Modules enforce consistent naming (scoped by default)
- Images use `next/image` with alt text and WebP output
- All internal links verified by build and E2E tests
- Responsive design verified at 320px, 768px, 1024px, 1920px

**Gate result**: All principles satisfied. No violations requiring justification.

## Project Structure

### Documentation (this feature)

```text
specs/001-podcast-website/
├── plan.md              # This file
├── research.md          # Phase 0 output
├── data-model.md        # Phase 1 output
├── quickstart.md        # Phase 1 output
├── contracts/           # Phase 1 output
└── tasks.md             # Phase 2 output (/speckit.tasks)
```

### Source Code (repository root)

```text
src/
├── app/
│   ├── layout.tsx           # Root layout (nav + footer)
│   ├── page.tsx             # Landing page
│   ├── episodes/
│   │   └── page.tsx         # Episodes listing
│   ├── about/
│   │   └── page.tsx         # About page
│   ├── faq/
│   │   └── page.tsx         # FAQ page
│   └── not-found.tsx        # Custom 404
├── components/
│   ├── layout/
│   │   ├── Header.tsx       # Navigation bar
│   │   ├── Footer.tsx       # Site footer
│   │   └── MobileMenu.tsx   # Collapsible mobile nav
│   ├── episodes/
│   │   ├── FeaturedEpisode.tsx
│   │   ├── EpisodeCard.tsx
│   │   ├── EpisodeList.tsx
│   │   └── AudioPlayer.tsx
│   ├── faq/
│   │   └── Accordion.tsx
│   └── ui/
│       └── SocialLinks.tsx
├── data/
│   ├── episodes.ts          # 20 mocked episodes
│   ├── podcast.ts           # Podcast metadata & host info
│   └── faq.ts               # FAQ items
└── styles/
    ├── globals.css           # CSS custom properties, resets, typography
    └── components/           # CSS Modules per component

public/
├── audio/                    # Placeholder audio files
└── images/                   # Host photo placeholder, podcast artwork

tests/
├── e2e/                      # Playwright tests
└── components/               # Jest + RTL unit tests
```

**Structure Decision**: Single Next.js project using the App Router. No backend — all data is co-located in `src/data/`. CSS Modules for component-scoped styling with global custom properties for the design system (colors, typography, spacing).

## Complexity Tracking

No constitution violations. Table not applicable.
