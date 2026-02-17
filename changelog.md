# Changelog

## 2026-02-17
- Added a new `/app` folder for the TableTalk website.
- Built a coming-soon page with the poster, brand message, and website link.
- Added future section placeholders for overview, features, platforms, how it works, setup, and FAQ.
- Added `docs/plan.md` with the full two-phase website plan.
- Added `specs/001-tabletalk-web-implementation.md` to define how the app should be implemented and validated.
- Added `specs/002-tabletalk-docker-containerization.md` to define Docker + Nginx container setup on `25009:80`.
- Implemented spec `001` checks and tuned short-desktop layout so CTA and poster remain visible on common desktop heights.
- Fixed local `file://` loading by switching from ES module scripts to classic script tags.
- Simplified the site into a single modern coming-soon page with only essential copy and the poster.
- Removed unused JavaScript files to keep the page fully static and minimal.
- Replaced the URL text with a large gradient "COMING SOON" placeholder.
- Added a poker-table visual above the title and adjusted "COMING SOON" so it stays on one line.
- Removed the added image again and changed the large gradient text to "POKER".
- Centered the final large "POKER" text.
- Swapped the two label texts: top pill is now "POKER" and large gradient text is "COMING SOON".
- Removed the top label and changed the main gradient text to two lines: "POKER TOOL" and "COMING SOON".
- Increased vertical spacing in the left content column for a more open layout.
- Added a subtle animated glow effect around the card border.
- Fixed the border animation so the glow stays on the card edge and no longer washes across the page.
- Increased border animation intensity with faster motion and a stronger edge flare.
- Added a subtle animated aurora drift effect to the page background with reduced-motion fallback.
- Increased background aurora motion and brightness so the animation is clearly visible.
- Rebuilt the background animation using a dedicated aurora layer for reliable visible motion across browsers.
- Added Docker container support with Nginx, health check endpoint, and port mapping `25009:80`.
