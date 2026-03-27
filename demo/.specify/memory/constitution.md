# Static Web App Constitution

## Core Principles

### I. Static-First
All content is pre-built and served as static files (HTML, CSS, JavaScript). No server-side rendering or dynamic backends. Assets are generated at build time and served from a CDN or static file host.

### II. Simplicity
Keep the stack minimal. Avoid unnecessary abstractions, frameworks, or tooling. Every dependency must justify its inclusion. Prefer native browser APIs over libraries when practical.

### III. Accessibility
All pages must meet WCAG 2.1 AA compliance. Semantic HTML is required. Interactive elements must be keyboard-navigable and screen-reader friendly.

### IV. Performance
Pages must load fast on standard connections. Minimize asset sizes through compression, lazy loading, and efficient bundling. No render-blocking resources without justification.

### V. Progressive Enhancement
Core content and functionality must work without JavaScript. JavaScript enhances the experience but is not a hard dependency for basic usability.

## Quality Standards

- All HTML must be valid and pass W3C validation
- CSS follows a consistent naming convention
- Images include alt text and use modern formats (WebP/AVIF with fallbacks)
- Links are functional and do not result in 404 errors
- The site is responsive and usable across common viewport sizes (mobile, tablet, desktop)

## Development Workflow

- Changes are reviewed before merging to main
- The site builds successfully before any deploy
- Broken builds block deployment
- Content and markup changes are tested in a browser before commit

## Governance

This constitution defines the baseline standards for the project. Any deviation must be documented with a rationale. Amendments require team agreement and an updated version entry.

**Version**: 1.0.0 | **Ratified**: 2026-03-27 | **Last Amended**: 2026-03-27
