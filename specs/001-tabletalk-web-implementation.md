# 001 TableTalk Web Implementation Spec

## Objective
Define the implementation and maintenance contract for the TableTalk coming-soon presentation page in `/app`.

## Scope
### In Scope
- Responsive hero section with locked brand copy.
- Poster display from `app/assets/tabletalk-poster.png`.
- Supported-platform teaser in the hero section.
- Info-only call to action to `https://www.tabletalkpoker.com`.
- Phase-2 section placeholders in the same page for:
  - Overview
  - Features
  - Supported Platforms
  - How It Works
  - Setup and Download
  - FAQ

### Out of Scope
- Backend APIs.
- Waitlist or email capture.
- Analytics tooling.
- Authentication.
- Multi-page routing.

## Source of Truth
- Product/UX plan: `docs/plan.md`
- HTML structure: `app/index.html`
- Styling and responsive behavior: `app/styles.css`
- Runtime binding/animations: `app/main.js`
- Marketing copy data: `app/content.js`

## Content Contract (Exact Values)
- `brandName`: `TableTalk`
- `descriptor`: `Hands-Free Voice Poker Assistant`
- `tagline`: `Move Freely. Play Hands-Free.`
- `heroLine`: `Manage multiple online poker tables across platforms using voice commands, without staying at your desk.`
- Website CTA target: `https://www.tabletalkpoker.com`

## UX and Accessibility Requirements
- Use semantic landmarks (`header`, `main`, `section`, `footer`).
- Include meaningful poster `alt` text.
- Ensure visible keyboard focus for interactive elements.
- Ensure no horizontal overflow on 320px viewport.
- Preserve image aspect ratio and provide dimensions to avoid CLS.
- Keep heading order valid (`h1` once, then section headings).

## Implementation Tasks
1. `T001` App shell
- Keep `/app` as the only web root for this feature.
- Ensure `index.html` links to `styles.css` and `main.js`.

2. `T002` Coming-soon experience
- Maintain two-column desktop layout and stacked mobile layout.
- Keep hero copy bound from `app/content.js`.
- Keep poster and CTA visible without requiring scrolling on common desktop sizes.

3. `T003` Visual direction
- Use poster-aligned blue/cyan palette with CSS variables.
- Keep subtle load animation and staggered bullet reveal.

4. `T004` Accessibility and QA
- Validate keyboard focus, contrast, and responsive behavior.
- Validate no console errors on first load.

5. `T005` Phase-2 scaffolding
- Preserve section placeholders and anchor ids for future expansion.
- Do not split into separate pages in this phase.

## Acceptance Criteria
1. `app/index.html` loads with no JavaScript console errors.
2. Brand, descriptor, tagline, and hero line are visible above the fold on desktop.
3. No horizontal scrollbar at 320px width.
4. Poster renders with correct aspect ratio and alt text.
5. CTA link opens `https://www.tabletalkpoker.com`.
6. Search over `app/` returns no `TableNinja` references.
7. Placeholder sections with ids `overview`, `features`, `platforms`, `how-it-works`, `setup`, and `faq` exist.

## Verification Commands
```powershell
python -m http.server 5500
```
Then open `http://localhost:5500/app/` and verify criteria manually.

```powershell
rg -n "TableNinja|tableninja" app
```

## Task and Commit Mapping
- Commit immediately after creating/approving this spec (constitution rule).
- Then commit after each completed task (`T001` to `T005`).
- Use commit message rules in `templates/git-commit-message.md`.
- Add simple plain-language updates to `changelog.md` for each task batch.

## Non-Goals and Constraints
- Do not add a framework or backend.
- Do not change locked messaging without updating `docs/plan.md` first.
- Keep implementation simple and maintainable.
