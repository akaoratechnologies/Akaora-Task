# Akaora Tasks - Pink Edition

Responsive, local-first single-page productivity website, recreated from the selected pink/kawaii design. The landing page is real HTML/CSS/JS, not a flattened screenshot. Illustration-only regions from the approved design are reused as artwork. The 15 supplied images and transparent sticker versions are included in `assets/` and accessible from Cute Gallery. Complex illustrated scenes use hand-guided masks; some original scene edges are retained.

## Run / deploy

- Extract the ZIP. Upload the contents (including index.html, style.css, app.js and assets/) to the root of a static hosting site, e.g. GitHub Pages.
- No npm install, build step, or backend is required. Use a browser over HTTP(S); file-based storage behavior varies between browsers.
- The separate standalone preview embeds assets. The ZIP is the preferred deployment version.
- App pages use hash routes, so direct links and Back/Forward work without server rewrite rules.
- Set `og:image` in index.html to the absolute public HTTPS URL of assets/social-preview.jpg when the actual domain is known; add canonical/og:url then. Test live link previews after deploying.

## Features

Task creation, editing, deletion, completion, three status boards, custom lists, priority and due dates, search, calendar, habit check-ins, in-app reminders, focus and break timers, notes, local profile, artwork gallery and avatar selection, starter templates, JSON export/import. The app starts with an empty workspace; the landing demo shows sample data.

## Data and limits

LocalStorage key: akaora-tasks-pink-v1. Browser-local data only; use export regularly. Import replaces the current workspace after confirmation. Profile is a local display name, not a real login. Reminders and focus timer operate while the app is open; no background push, real-time collaboration, payments or cloud authentication. The visible Collaboration feature is file export/import. The app has no paid subscription.

## Verification

Node syntax check passed. Chromium isolated self-contained preview tests passed for task creation, completion and status update, habits, timer, notes, calendar month changes, all 15 gallery entries, starter templates, simulated storage writes and 12 routes across 320, 390, 768, 1122 and 1440px widths (no horizontal document overflow or JS errors detected). Live site navigation was blocked by the test environment, so actual deployed persistence, clipboard/download behavior and live hosting remain unverified. The design is a close responsive recreation rather than a pixel-identical image at every viewport.

## V2 - Night theme and pinned headers

Use the moon/sun button in the website header or workspace header to switch between the original Pink light theme and deep-rose dark theme. Theme preference uses its own LocalStorage key (`akaora-tasks-pink-theme`) so existing task data remains compatible. Default is light. The landing navbar is fixed; workspace header stays pinned during scroll. Mobile navigation remains unchanged. All original image assets are preserved.

V2 verification: Node syntax check and isolated Chromium preview tests passed for 12 routes in both themes at 320, 390, 768, 1122 and 1440px, theme storage write/restoration with a simulated storage fixture, task creation and theme switching, fixed landing navbar and pinned workspace header. No horizontal page overflow or JS errors observed in those tests. Local-file navigation was blocked by browser policy; actual browser persistence and live hosting remain unverified.
