# TableTalk Presentation Website Plan

## Summary
Build a static presentation site for **TableTalk** in two phases, with all implementation files under `/app`:
1. Launch a polished **Coming Soon** page now.
2. Expand it later into a full product presentation experience.

## Locked Messaging
- Brand: `TableTalk`
- Descriptor: `Hands-Free Voice Poker Assistant`
- Tagline: `Move Freely. Play Hands-Free.`
- Hero line: `Manage multiple online poker tables across platforms using voice commands, without staying at your desk.`

## Scope
### Phase 1
- One responsive landing page
- Poster shown on page
- Info-only CTA (no form/data capture)
- Link to `https://www.tabletalkpoker.com`

### Phase 2
- Expand same page with sections:
  - Overview
  - Features
  - Supported Platforms
  - How It Works
  - Setup/Download
  - FAQ

## Public Interfaces / Structure
- Route: `/` (single-page site)
- Stack: static `HTML/CSS/JS`
- Hosting: generic static host
- Content config in `app/content.js`

## Folder/File Layout
- `docs/plan.md`
- `app/index.html`
- `app/styles.css`
- `app/main.js`
- `app/content.js`
- `app/assets/tabletalk-poster.png`
- `app/assets/favicon.svg`

## Implementation Steps
1. **T001: App Skeleton**
- Create `/app` and wire HTML/CSS/JS.
- Add semantic structure and content object.

2. **T002: Coming Soon UI**
- Desktop two-column layout (copy + poster).
- Mobile stacked layout.
- Apply locked messaging and website link.

3. **T003: Visual Design**
- Poster-aligned palette via CSS variables.
- Background depth (gradient/glow).
- Light entrance animations.

4. **T004: Accessibility + QA**
- Poster alt text.
- Keyboard-focus states.
- Responsive checks (320, 768, 1024, 1440).
- Prevent image layout shift.

5. **T005: Phase-2 Ready Structure**
- Add section anchors/placeholders in same `/app` page.
- Keep copy-driven structure so extension is additive, not a rewrite.

## Test Cases
1. Page renders with no console errors.
2. Brand/descriptor/tagline/hero are visible above fold.
3. Mobile has no horizontal scroll.
4. Poster loads with correct aspect and alt text.
5. Link to `https://www.tabletalkpoker.com` works and is keyboard-accessible.
6. No `TableNinja` references appear on the public page.

## Workflow Constraints
- Task-based commits (`T001`, `T002`, etc.).
- Commit format from `templates/git-commit-message.md`.
- Update `changelog.md` in simple language per constitution.
- Read `plan.md` before each new feature increment.

## Assumptions
- Keep brand as `TableTalk` (no rename).
- Descriptor clarifies purpose.
- No backend/data collection in Phase 1.
- Poster asset is approved for web presentation.
