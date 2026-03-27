# Quickstart: Modern Podcast Website

**Feature**: 001-podcast-website | **Date**: 2026-03-27

## Prerequisites

- Node.js 20 LTS
- npm 10+

## Setup

```bash
# Install dependencies
npm install

# Run development server
npm run dev
```

The site will be available at `http://localhost:3000`.

## Build & Export

```bash
# Generate static export
npm run build

# The static site is output to the `out/` directory
# Serve locally to verify:
npx serve out
```

## Project Commands

| Command | Description |
|---------|-------------|
| `npm run dev` | Start Next.js dev server with hot reload |
| `npm run build` | Build and export static site to `out/` |
| `npm run lint` | Run ESLint |
| `npm test` | Run Jest component tests |
| `npm run test:e2e` | Run Playwright end-to-end tests |

## Key Directories

| Path | Purpose |
|------|---------|
| `src/app/` | Next.js App Router pages |
| `src/components/` | Reusable UI components |
| `src/data/` | Mocked episode, podcast, and FAQ data |
| `src/styles/` | Global CSS and CSS Modules |
| `public/audio/` | Placeholder audio files |
| `public/images/` | Podcast artwork and host photo |
| `tests/` | E2E and component tests |

## Adding/Modifying Episodes

Edit `src/data/episodes.ts`. Each episode is an object in the array. To change the featured episode, set `featured: true` on the desired episode and `featured: false` on all others.

## Design Tokens

Global design tokens (colors, spacing, typography) are defined as CSS custom properties in `src/styles/globals.css`. Modify these to change the site's visual theme.
