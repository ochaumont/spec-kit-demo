# UI Contracts: Modern Podcast Website

**Feature**: 001-podcast-website | **Date**: 2026-03-27

This project is a static website with no external API. The contracts below define the component interfaces — the props each component accepts and the behavior it guarantees.

## Page Contracts

### Landing Page (`/`)

**Renders**: Hero section with podcast branding + FeaturedEpisode + LatestEpisodes (3 items) + CTA to Episodes page.

**Data source**: Imports from `src/data/episodes.ts` and `src/data/podcast.ts`.

### Episodes Page (`/episodes`)

**Renders**: Full list of 20 episodes in reverse chronological order using EpisodeList → EpisodeCard components. One episode expandable at a time.

**Data source**: Imports from `src/data/episodes.ts`.

### About Page (`/about`)

**Renders**: Podcast mission, description, host bio with photo placeholder, social links.

**Data source**: Imports from `src/data/podcast.ts`.

### FAQ Page (`/faq`)

**Renders**: Accordion list of 6+ FAQ items. One expandable at a time.

**Data source**: Imports from `src/data/faq.ts`.

### 404 Page

**Renders**: Styled error message with link back to Home. Uses root layout (nav + footer).

## Component Contracts

### Header

| Prop | Type | Description |
|------|------|-------------|
| — | — | No props. Reads current path for active link indicator. |

**Behavior**: Renders horizontal nav on desktop (≥ 768px), hamburger + MobileMenu on mobile (< 768px). Active page has `aria-current="page"`.

### MobileMenu

| Prop | Type | Description |
|------|------|-------------|
| isOpen | boolean | Whether the menu overlay is visible |
| onClose | () => void | Callback to close the menu |

**Behavior**: Slide-in overlay with nav links. Closes on link click, Escape key, or backdrop click. Traps focus when open.

### Footer

| Prop | Type | Description |
|------|------|-------------|
| — | — | No props. Renders copyright + optional social links. |

### FeaturedEpisode

| Prop | Type | Description |
|------|------|-------------|
| episode | Episode | The featured episode object |

**Behavior**: Renders large card with episode title, description, and embedded AudioPlayer. Visually prominent styling.

### EpisodeList

| Prop | Type | Description |
|------|------|-------------|
| episodes | Episode[] | Array of all episodes |

**Behavior**: Renders episodes as EpisodeCard items. Manages accordion state — only one expanded at a time.

### EpisodeCard

| Prop | Type | Description |
|------|------|-------------|
| episode | Episode | The episode to display |
| isExpanded | boolean | Whether this card shows full detail |
| onToggle | () => void | Callback when card is clicked to expand/collapse |

**Behavior**: Collapsed: shows title, episode number, date, duration. Expanded: additionally shows full description and AudioPlayer.

### AudioPlayer

| Prop | Type | Description |
|------|------|-------------|
| src | string | Path to audio file |
| title | string | Episode title for accessibility label |

**Behavior**: Custom-styled wrapper around `<audio>`. Controls: play/pause, progress bar (seekable), volume slider, time display (current / total). Shows "Audio unavailable" if source fails to load.

### Accordion

| Prop | Type | Description |
|------|------|-------------|
| items | FAQItem[] | Array of question-answer pairs |

**Behavior**: Renders `<details>`/`<summary>` elements. JS enhancement ensures single-open behavior. Keyboard accessible (Enter/Space to toggle).

### SocialLinks

| Prop | Type | Description |
|------|------|-------------|
| links | SocialLink[] | Array of platform/url/label objects |

**Behavior**: Renders a list of external links with platform icons (or text labels as fallback). Opens in new tab with `rel="noopener noreferrer"`.
