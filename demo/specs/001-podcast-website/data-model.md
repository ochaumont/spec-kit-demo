# Data Model: Modern Podcast Website

**Feature**: 001-podcast-website | **Date**: 2026-03-27

## Entities

### Episode

Represents a single podcast episode. 20 instances, all defined as embedded mock data.

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| id | number | Unique, 1–20 | Episode number, used for ordering |
| title | string | Required, max 120 chars | Episode title |
| shortDescription | string | Required, max 200 chars | Brief summary shown in episode lists |
| fullDescription | string | Required | Full episode description shown in detail/expanded view |
| publishDate | string (ISO date) | Required, format YYYY-MM-DD | Mocked publish date |
| duration | string | Required, format "MM:SS" | Episode length (25–60 min range) |
| durationSeconds | number | Required | Duration in seconds for audio player progress calculations |
| audioSrc | string | Required | Path to placeholder audio file in `/public/audio/` |
| featured | boolean | Exactly one `true` across all episodes | Marks the featured episode (Episode 20) |

**Ordering**: Displayed newest-first (descending by `id`).

**Relationships**: None (episodes are standalone).

### Podcast

Singleton metadata for the overall show. One instance, embedded.

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| name | string | Required | Podcast name |
| tagline | string | Required, max 100 chars | Short tagline for landing page hero |
| description | string | Required | Full description for the About page |
| coverImage | string | Required | Path to podcast artwork in `/public/images/` |

### Host

Represents the podcast host. One instance (single host per spec assumptions).

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| name | string | Required | Host's display name |
| bio | string | Required | Short biography |
| photo | string | Required | Path to host photo placeholder in `/public/images/` |
| socialLinks | SocialLink[] | At least 1 | Placeholder social media links |

### SocialLink

A social media or contact link for the host or podcast.

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| platform | string | Required | Platform name (e.g., "Twitter", "LinkedIn", "Email") |
| url | string | Required | Placeholder URL |
| label | string | Required | Accessible link text |

### FAQItem

A single question-and-answer pair. At least 6 instances, embedded.

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| id | number | Unique | For keying in lists and accordion state |
| question | string | Required | The question text |
| answer | string | Required | The answer text |

## State Transitions

### AudioPlayer State

```
Idle → Playing → Paused → Playing → ...
                       ↘ Idle (episode ends or user navigates away)
```

- **Idle**: No audio loaded or playback complete. Controls show play button, progress at 0.
- **Playing**: Audio is actively playing. Controls show pause button, progress advancing.
- **Paused**: Audio paused at current position. Controls show play button, progress frozen.

### Accordion State (Episodes & FAQ)

```
All Collapsed → One Expanded → Different One Expanded (previous collapses)
                             → Same One Clicked (collapses back to All Collapsed)
```

- Only one item expanded at a time per the spec acceptance scenarios.
