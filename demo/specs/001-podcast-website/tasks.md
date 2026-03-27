# Tasks: Modern Podcast Website

**Input**: Design documents from `/specs/001-podcast-website/`
**Prerequisites**: plan.md (required), spec.md (required), research.md, data-model.md, contracts/

**Tests**: Not explicitly requested — test tasks are omitted.

**Organization**: Tasks are grouped by user story to enable independent implementation and testing of each story.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., US1, US2, US3)
- Include exact file paths in descriptions

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Initialize Next.js project, configure tooling, establish design system

- [ ] T001 Initialize Next.js 14 project with TypeScript and App Router in project root (package.json, tsconfig.json, next.config.js with `output: 'export'`)
- [ ] T002 [P] Create global CSS design tokens (dark theme color palette, typography scale, spacing scale, border radius) in src/styles/globals.css
- [ ] T003 [P] Configure ESLint and Prettier with Next.js recommended rules in .eslintrc.json and .prettierrc
- [ ] T004 [P] Create project directory structure: src/app/, src/components/layout/, src/components/episodes/, src/components/faq/, src/components/ui/, src/data/, src/styles/components/, public/audio/, public/images/

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Shared data, layout components, and navigation that ALL user stories depend on

**⚠️ CRITICAL**: No user story work can begin until this phase is complete

- [ ] T005 Define Episode TypeScript type and create mock data array with 20 episodes (numbers 1–20, weekly dates, 25–60 min durations, Episode 20 as featured) in src/data/episodes.ts
- [ ] T006 [P] Define Podcast, Host, and SocialLink TypeScript types and create mock podcast metadata (name, tagline, description, host bio, social links) in src/data/podcast.ts
- [ ] T007 [P] Define FAQItem TypeScript type and create 6+ mock FAQ entries (release schedule, subscribing, topic suggestions, etc.) in src/data/faq.ts
- [ ] T008 Implement Header component with desktop horizontal nav (Home, Episodes, About, FAQ links) and active page indicator using `aria-current="page"` in src/components/layout/Header.tsx and src/styles/components/Header.module.css
- [ ] T009 Implement MobileMenu component with hamburger toggle, slide-in overlay, focus trap, Escape-to-close, and backdrop click-to-close in src/components/layout/MobileMenu.tsx and src/styles/components/MobileMenu.module.css
- [ ] T010 Implement Footer component with copyright and social links in src/components/layout/Footer.tsx and src/styles/components/Footer.module.css
- [ ] T011 Create root layout combining Header and Footer as persistent wrapper for all pages in src/app/layout.tsx

**Checkpoint**: Foundation ready — shared layout renders with working responsive navigation, all mock data available

---

## Phase 3: User Story 5 - Seamless Navigation (Priority: P1) 🎯 MVP

**Goal**: Visitors can move between all 4 pages using consistent, responsive navigation

**Independent Test**: Navigate between all four pages at desktop and mobile viewports; verify nav is present, active page is indicated, and mobile menu opens/closes correctly

### Implementation for User Story 5

- [ ] T012 [US5] Create Landing page placeholder in src/app/page.tsx (renders page title within root layout)
- [ ] T013 [P] [US5] Create Episodes page placeholder in src/app/episodes/page.tsx
- [ ] T014 [P] [US5] Create About page placeholder in src/app/about/page.tsx
- [ ] T015 [P] [US5] Create FAQ page placeholder in src/app/faq/page.tsx
- [ ] T016 [US5] Create custom 404 page with styled message and link back to Home in src/app/not-found.tsx and src/styles/components/NotFound.module.css
- [ ] T017 [US5] Verify navigation between all 4 pages works, active state highlights correctly, mobile menu toggles, and 404 page renders for unknown routes

**Checkpoint**: All 4 pages exist with working navigation. Site is navigable end-to-end at all viewports.

---

## Phase 4: User Story 1 - Discover via Landing Page (Priority: P1)

**Goal**: First-time visitors see podcast branding, featured episode, and latest episodes on the landing page

**Independent Test**: Load home URL; verify podcast name, tagline, featured episode (Episode 20) with play action, 3 latest episodes section, and CTA to Episodes page

### Implementation for User Story 1

- [ ] T018 [US1] Implement AudioPlayer component with custom play/pause, seekable progress bar, volume slider, time display, and "Audio unavailable" fallback wrapping a hidden `<audio>` element in src/components/episodes/AudioPlayer.tsx and src/styles/components/AudioPlayer.module.css
- [ ] T019 [US1] Implement FeaturedEpisode component displaying episode title, description, and embedded AudioPlayer in a visually prominent card in src/components/episodes/FeaturedEpisode.tsx and src/styles/components/FeaturedEpisode.module.css
- [ ] T020 [US1] Build Landing page hero section with podcast name, tagline, and FeaturedEpisode (Episode 20); add "Latest Episodes" section showing Episodes 17–19 as small cards with a "Browse All Episodes" CTA link in src/app/page.tsx and src/styles/components/Landing.module.css
- [ ] T021 [P] [US1] Add placeholder audio file(s) to public/audio/ and podcast artwork image to public/images/

**Checkpoint**: Landing page is complete — visitors see branding, play the featured episode, browse latest episodes, and navigate to full catalog.

---

## Phase 5: User Story 2 - Browse and Play Episodes (Priority: P1)

**Goal**: Visitors can browse all 20 episodes and expand any one to see details and play audio

**Independent Test**: Navigate to Episodes page; verify 20 episodes listed newest-first; click an episode to expand it with full details and AudioPlayer; click another to collapse the first

### Implementation for User Story 2

- [ ] T022 [US2] Implement EpisodeCard component showing title, episode number, date, duration in collapsed state and full description + AudioPlayer in expanded state, using `<details>`/`<summary>` in src/components/episodes/EpisodeCard.tsx and src/styles/components/EpisodeCard.module.css
- [ ] T023 [US2] Implement EpisodeList component rendering all episodes via EpisodeCard with single-open accordion state management (closing others when one opens) in src/components/episodes/EpisodeList.tsx and src/styles/components/EpisodeList.module.css
- [ ] T024 [US2] Build Episodes page importing episode data and rendering EpisodeList in reverse chronological order in src/app/episodes/page.tsx and src/styles/components/Episodes.module.css

**Checkpoint**: Episodes page is complete — all 20 episodes browsable, expandable one at a time, with working audio playback.

---

## Phase 6: User Story 3 - Learn About the Podcast (Priority: P2)

**Goal**: Visitors see the podcast mission, host information, and social links on the About page

**Independent Test**: Navigate to About page; verify mission statement, show description, host name, photo placeholder, bio, and social links are displayed

### Implementation for User Story 3

- [ ] T025 [US3] Implement SocialLinks component rendering a list of external links with platform labels and `rel="noopener noreferrer"` in src/components/ui/SocialLinks.tsx and src/styles/components/SocialLinks.module.css
- [ ] T026 [US3] Build About page with podcast mission statement, show description, host section (name, photo placeholder via next/image, bio), and SocialLinks in src/app/about/page.tsx and src/styles/components/About.module.css
- [ ] T027 [P] [US3] Add host photo placeholder image to public/images/

**Checkpoint**: About page is complete — visitors can learn about the podcast and find social/contact links.

---

## Phase 7: User Story 4 - FAQ Page (Priority: P2)

**Goal**: Visitors can browse and expand FAQ items in an accordion

**Independent Test**: Navigate to FAQ page; verify 6+ questions displayed; click a question to expand its answer; click another to collapse the first

### Implementation for User Story 4

- [ ] T028 [US4] Implement Accordion component using `<details>`/`<summary>` with JS enhancement for single-open behavior, keyboard accessible (Enter/Space to toggle) in src/components/faq/Accordion.tsx and src/styles/components/Accordion.module.css
- [ ] T029 [US4] Build FAQ page importing FAQ data and rendering Accordion in src/app/faq/page.tsx and src/styles/components/FAQ.module.css

**Checkpoint**: FAQ page is complete — visitors can browse and expand/collapse questions independently.

---

## Phase 8: Polish & Cross-Cutting Concerns

**Purpose**: Visual refinement, accessibility, responsiveness, and build verification

- [ ] T030 [P] Add smooth CSS transitions for accordion expand/collapse animations on EpisodeCard and Accordion components
- [ ] T031 [P] Add responsive refinements: verify and adjust all pages at 320px, 768px, 1024px, 1920px viewport widths; fix any layout breaks
- [ ] T032 [P] Run accessibility audit on all pages: verify semantic HTML, ARIA attributes, keyboard navigation, color contrast (WCAG 2.1 AA), and focus management
- [ ] T033 [P] Add meta tags (title, description, Open Graph) to each page for SEO and social sharing in src/app/layout.tsx and individual page files
- [ ] T034 Perform full static build (`npm run build`), verify the `out/` directory contains all pages, serve locally and smoke-test all user flows
- [ ] T035 Run quickstart.md validation — follow all steps in specs/001-podcast-website/quickstart.md and verify they work end to end

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies — start immediately
- **Foundational (Phase 2)**: Depends on Phase 1 completion — BLOCKS all user stories
- **User Story 5 / Navigation (Phase 3)**: Depends on Phase 2 — creates page placeholders that other stories fill in
- **User Stories 1, 2, 3, 4 (Phases 4–7)**: Depend on Phase 3 (pages exist with navigation)
  - US1 (Landing) and US2 (Episodes) share AudioPlayer — US1 builds it, US2 reuses it
  - US3 (About) and US4 (FAQ) are fully independent of each other and of US1/US2
- **Polish (Phase 8)**: Depends on all user stories being complete

### User Story Dependencies

- **US5 (Navigation)**: First — creates the page skeleton all others fill
- **US1 (Landing)**: After US5 — builds AudioPlayer used by US2
- **US2 (Episodes)**: After US1 — reuses AudioPlayer component
- **US3 (About)**: After US5 — independent of US1/US2, can parallel with US4
- **US4 (FAQ)**: After US5 — independent of US1/US2/US3, can parallel with US3

### Parallel Opportunities

**Within Phase 2** (after T005):
- T006, T007 can run in parallel (independent data files)

**Within Phase 3**:
- T013, T014, T015 can run in parallel (independent page placeholders)

**After Phase 4 (US1) completes**:
- US2 can start (needs AudioPlayer from US1)
- US3 and US4 can start in parallel (independent of each other)

**Within Phase 8**:
- T030, T031, T032, T033 can all run in parallel

---

## Parallel Example: Phase 2 (Foundational)

```bash
# After T005 completes (Episode types/data), launch in parallel:
Task T006: "Define Podcast/Host types and mock data in src/data/podcast.ts"
Task T007: "Define FAQItem type and mock data in src/data/faq.ts"

# After T008 completes (Header), T009 can start (MobileMenu depends on Header structure)
# T010 (Footer) can run in parallel with T008/T009
```

## Parallel Example: Phases 6 & 7

```bash
# After Phase 3 (Navigation) completes, launch in parallel:
Task T025–T027: "User Story 3 (About page)"
Task T028–T029: "User Story 4 (FAQ page)"
```

---

## Implementation Strategy

### MVP First (Navigation + Landing Page)

1. Complete Phase 1: Setup
2. Complete Phase 2: Foundational (data + layout)
3. Complete Phase 3: Navigation (US5) — site is navigable
4. Complete Phase 4: Landing Page (US1) — featured episode playable
5. **STOP and VALIDATE**: Site has branding, featured episode, and working navigation
6. Deploy/demo if ready

### Incremental Delivery

1. Setup + Foundational → skeleton ready
2. Add Navigation (US5) → all pages accessible → Deploy
3. Add Landing (US1) → hero + featured episode → Deploy
4. Add Episodes (US2) → full catalog browsable → Deploy
5. Add About (US3) + FAQ (US4) in parallel → content complete → Deploy
6. Polish → accessibility, transitions, meta tags → Final deploy

---

## Notes

- [P] tasks = different files, no dependencies
- [Story] label maps task to specific user story for traceability
- Each user story is independently completable and testable after Phase 3
- Commit after each task or logical group
- Stop at any checkpoint to validate the story independently
- AudioPlayer is built in US1 and reused by US2 — this is the only cross-story component dependency
