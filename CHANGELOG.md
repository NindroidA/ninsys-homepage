# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.3.17] - 2026-12-28

### Changed

- `renovate.json` switches Renovate on itself (`"mode": "full"`). The shared
  rules no longer do that, because they reached repos that never asked for it.

## [2.3.16] - 2026-12-28

### Changed

- **Renovate can work here now.** Its shared rules moved to the public
  `NindroidA/renovate-config`, because Renovate can't read a private preset from
  a public repo. That's why it never opened a PR. Bun, GitHub Actions and Biome
  updates merge and deploy by themselves when CI is green. Updates inside a
  package's version range come once a month in one `bun.lock` refresh, which
  waits for a person.
- `bunfig.toml`: `bun install` skips releases younger than 3 days.
- React, lucide-react and Biome use `~` ranges, so a `bun.lock` refresh can't
  bring in the versions that 2.3.15 held back. Renovate proposes those in their
  own PRs. Installed versions don't change.

## [2.3.15] - 2026-12-27

### Changed

- **In-range dependency updates**, lockfile-only: framer-motion 13.1.1 →
  13.5.1, TanStack Query 5.101.0 → 5.108.9, tailwind-merge 3.4.0 → 3.7.3,
  tailwindcss 4.3.0 → 4.3.5, vite 8.3.8 → 8.4.5, `@vitejs/plugin-react` 6.1.0 →
  6.4.0, postcss 8.5.29 → 8.5.35 and `@types/bun` 1.3.4 → 1.3.13.
- Held back: React 19.3.1 can show stale context values after a Suspense
  fallback reappears (facebook/react#38474) and adds 8 kB gzipped to every page.
  lucide-react 1.96 redraws 5 icons the site uses. Biome 2.6 needs formatting
  changes in this repo first.

### Fixed

- The skill vials on `/about` no longer log an invalid SVG path error to the
  console while they load (fixed in framer-motion).

## [2.3.14] - 2026-12-27

### Security

- **vite 8.3.4 → 8.3.8 and react-router-dom 7.18.4 → 7.18.8**, a lockfile-only
  bump inside the existing ranges that clears all 3 `bun audit` findings.
  - vite: GHSA-p4f5-76q4-ffq7 (critical), remote code execution through a dev
    server that's reachable from the network. `vite.config.ts` sets
    `host: true`, so `bun run dev` was exposed to the LAN. The built site isn't
    affected. Run `bun install` in every clone to get the fix.
  - react-router: GHSA-2rq8-3rm6-2w8f and GHSA-qhgm-jj2j-75wj (high). Both are
    in server rendering and data loading, which this SPA doesn't use.

## [2.3.13] - 2026-11-16

### Added

- **Admin edits the Hosted shelf.** `/admin/hosted` adds, edits and deletes
  entries (name, description, live or building, links, icon, stack tags,
  visibility), on top of reordering and hiding them. Links must be full
  http(s) URLs; deleting takes a second click. Changes save to the API like
  the rest of the site config. (#98)

## [2.3.12] - 2026-11-16

### Changed

- **The site config is saved in the API, for every visitor.** Section order
  and visibility and the Hosted shelf come from ninsys-api's `GET /v2/config`
  and save with `PUT /v2/config` (ninsys-api 2.20.7), instead of living in one
  browser's localStorage. The homepage waits for the config before it shows
  those sections, so a hidden section never flashes in: a returning visitor's
  cached copy shows at once, and anyone else waits at most 1.5s. With no saved
  config, or no answer, it shows the defaults. Admin says whether each change
  saved, with a Retry. (#98)
- Reset on the Site Config page resets only the sections. "Reset site config"
  in Utilities resets the sections and the Hosted shelf, and takes a second
  click.
- `src/assets/hostedProjects.ts` now only holds the defaults: the first save
  copies them into the API, and the shelf is managed from admin after that.

## [2.3.11] - 2026-11-16

### Added

- **The API's status has a degraded state.** ninsys-api answers `/health`
  with `degraded` when it is up but its own database isn't, and the homepage
  showed that as offline. It now gets an amber dot and a "Degraded" label in
  System Status and on the admin Overview and Services pages. `healthy` is
  still online; anything else, or no answer, is still offline. (#99, from #92)
- Only healthy services count as online: a degraded API reads "3 online,
  1 degraded" in the status summary, 3/4 on the rack and 3 in the hero. The
  home-lab rack shows its degraded look when any service is offline or
  degraded.
- **A GitHub card in Explore**, after Projects and About Me, opens
  github.com/NindroidA in a new tab. The cards sit three across from 768px;
  narrower, GitHub takes its own row under the other two. (#99)

### Changed

- **The Projects page has Current and Notable sections** instead of the
  All/Current/Completed filter buttons. Each keeps the admin order and only
  shows up when it has projects; with no projects at all, the page says so
  and links to GitHub. In the editor, projects reorder within their section.
  (#99)
- **"Completed" projects are called "Notable"** wherever the site shows the
  category: the project cards, the editor's category picker, the admin
  Overview and Projects pages, and the Projects card in Explore. The API
  value is still `completed`.
- External Explore cards say "Visit" instead of "Launch", like the Hosted
  shelf, and tell screen readers they open in a new tab.

## [2.3.10] - 2026-10-20

### Security

- **vite 8.2.2 → 8.3.4** (rolldown 1.2.6 → 1.2.14 with it), a lockfile-only
  bump inside the existing `^8` range. It clears three launch-editor advisories
  in vite 8.2.0–8.2.3: GHSA-587h-7wmj-h5pm (high), GHSA-698v-4r3x-3vcv and
  GHSA-r825-w8mm-5pxw (moderate). They affect the dev server's
  open-in-editor endpoint, not the built site. `bun audit` is clean again. (#103)

## [2.3.9] - 2026-10-06

### Changed

- **The Docker image builds with Bun 1.3.13**, the version in `packageManager`
  and `ci.yml`. It used `oven/bun:1-alpine`, which follows the newest Bun 1.x,
  so production could build with a different Bun than CI tested. Bump all
  three together. (#96)
- **Renovate keeps those three in step.** A `bun` group in `renovate.json`
  updates them in one PR; patch and minor bumps automerge on green CI, since
  that PR's CI already runs the new Bun.

### Fixed

- **The PNG and ICO icons from 2.3.1 had no `Cache-Control`.** `favicon.ico`,
  `apple-touch-icon.png`, `icon-192.png` and `icon-512.png` fell through to
  `location /`, so they got Cloudflare's 4-hour default instead of the one day
  nginx gives `favicon.svg`. They now share that rule.

## [2.3.8] - 2026-10-05

### Security

- **source-map-js 1.2.1 → 1.2.2** for the copy under `@tailwindcss/node`
  (GHSA-68fv-2mgg-jv7q, high: an event-loop denial of service through indexed
  source-map section offsets). It only runs at build time, inside PostCSS and
  Tailwind. `bun audit` is clean again. (#94)

## [2.3.7] - 2026-10-05

### Changed

- **The homepage no longer needs framer-motion to render.** The hero, the
  Status, Hosted and Explore sections, the status cards' stagger and the
  guest-view banner now use one CSS `rise-in` keyframe with the same offsets,
  durations and delays. The admin login dialog keeps its motion animations
  but loads on first open. Together with the chunking fix in 2.3.5, the 41 kB
  (gzip) `motion` chunk only loads on pages and dialogs that use it. (#90)
- These entrances now respect `prefers-reduced-motion`: with reduced motion
  the content shows in place instead of sliding in.

## [2.3.6] - 2026-10-05

### Changed

- **Loading states use the antenna mark.** A new `BrandLoader` (the mark in
  its idle pulse over a soft violet glow, with a `// loading` caption and a
  blinking cursor) replaces the spinners in the route fallbacks and in the
  Projects and About page loads. Screen readers get a plain "Loading" status.
  (#88)

### Added

- **A pre-mount splash.** `index.html` shows the antenna, arcs pulsing, while
  the JavaScript bundle loads. It waits 350ms before fading in, so fast loads
  never flash it, and React replaces it on its first render.

## [2.3.5] - 2026-10-05

### Changed

- **The Status section's WebGL server rack is now the animated home-lab
  rack** from the brand kit: the isometric layer cube over a faint isometric
  floor, with the antenna as a small accent seated in a socket at the back
  left of the top. Its three LEDs sit flat on the front panel with soft glows
  (power steady, status breathing, and rose when a service is offline).
  - **Boot**, when it scrolls into view (about 4s): the layers stack, the LEDs
    light and the antenna boots with the navbar logo's keyframes. Then comes a
    power-on pulse. The antenna flashes, the signal runs down through the rack, and the
    rack hops while its glow blooms and the LEDs flash. The base lets out a
    flare, three shockwaves, a flash across the floor grid and streaks of
    light along it.
  - **Idle**, a 6s cycle: the antenna pings, the signal branches across traces
    on the top and drops down both sides, fanning into short twigs that light
    their end nodes and blinking the activity LED on the way. Then it leaves
    as a ripple across the floor. The rack hovers over its
    breathing glow, and a sheen crosses the top every few seconds.
  - The panel is a night sky: a slow aurora and twinkling stars instead of the
    page's dot texture.
  - The loop pauses while the rack is off screen, and
    `prefers-reduced-motion` gets the still picture. (#86)

### Removed

- three.js, `@react-three/fiber` and `@react-three/drei`, with the 963 kB
  (259 kB gzip) `three` chunk that desktops rendering the 3D rack downloaded,
  and the admin Site Config "3D server rack" toggle.

### Fixed

- **A failed lighting download crashed the whole homepage.** The 3D rack's
  drei `<Environment preset="studio" />` fetched an HDRI from raw.githack.com
  at runtime. When that request failed (an outage, a content blocker, a
  firewall), the error reached the app's error boundary, and desktops that
  render the 3D rack showed "Something went wrong" instead of the site. The
  new rack fetches nothing.
- **React was bundled inside the `motion` chunk**, so every page preloaded
  framer-motion's chunk even where nothing used it. Rolldown's deprecated
  `manualChunks` pulls a group's dependencies into it; `vite.config.ts` now
  uses `codeSplitting` groups with priorities, so React and Vite's preload
  helper always land in `react-vendor` and `motion` holds only motion.

## [2.3.4] - 2026-10-05

### Added

- **Unit tests, run with Bun's built-in test runner.** `bun test` (or
  `bun run test`) covers the pure logic: the `cn` class merger, the icon
  lookups behind the admin pickers, the API origin switch, API error
  messages, uptime formatting and the System Status mapping, and the
  reconciliation that brings a site config saved in `localStorage` by an
  older build up to date. CI runs it right after installing dependencies.
  `reconcile`, `describeError`, `formatUptime` and `fetchServices` are now
  exported for the tests; their behaviour is unchanged. (#85)

### Changed

- **`tsconfig.json` loads Bun's types explicitly.** TypeScript 6 no longer
  includes every installed `@types` package, so `"types": ["bun"]` is what
  lets the tests' `bun:test` imports typecheck. `@types/bun` was already a
  dev dependency; nothing new is installed. (#85)
- **The docs match the repo again.** `CLAUDE.md` now says what the site is,
  how it's laid out, how changes are tested and what not to touch. The
  README lists Vite 8 and the CI steps as they run (`bun test`,
  `bunx biome ci --error-on-warnings .`, `bun run build`), and `TODO.md`
  moves the PNG icons from #77 and the tests to Done. (#85)

## [2.3.3] - 2026-10-05

### Security

- **Cleared all 22 `bun audit` findings (12 high, 10 moderate)** with in-range
  updates: react-router-dom 7.10.1 → 7.18.4, postcss 8.5.6 → 8.5.29, and the
  transitive fflate copies under drei and `@types/three` → 0.6.11 and 0.8.3.
  Most of the react-router advisories need server rendering, which this SPA
  doesn't use, and postcss only runs at build time. GitHub's dependency graph
  reads only `package.json` here, not `bun.lock`, so Dependabot never raised
  alerts for these. (#83)

## [2.3.2] - 2026-10-02

### Changed

- **Dependency updates come from Renovate instead of Dependabot.** Dependabot's
  `npm_and_yarn` job failed on main because it can't update `bun.lock` (#74).
  `renovate.json` extends the shared repo-ops preset and carries over what
  `.github/dependabot.yml` did: the `dev-dependencies`, `react` and `three`
  groups (`@types/react` and `@types/three` now ship with their packages
  instead of in the dev group), and no major PRs for tailwindcss, typescript,
  vite, `@vitejs/plugin-react` or lucide-react until one is requested from the
  Dependency Dashboard. Dependabot alerts are a repo setting and stay on.

### Added

- `CLAUDE.md` and `.github/pull_request_template.md` from the repo-ops
  onboarding templates.

## [2.3.1] - 2026-10-01

### Added

- **The antenna brand mark.** New `AntennaMark` and `Logo` components in
  `src/components/ui/`: the antenna as an inline SVG with a boot → idle
  animation that plays once per page load and stays static under
  `prefers-reduced-motion`, plus horizontal and compact lockups sized by the
  parent font-size. The navbar's "NS" monogram is now the horizontal lockup
  (compact "NinSys" below `sm`), and the homepage title shows the antenna next
  to the wordmark. (#78, #79)
- **Antenna favicon and app icons.** A pixel-exact 16×16 `favicon.svg`,
  `favicon.ico` (16/32/48), `apple-touch-icon.png`, and 192/512 PNG app icons
  in `site.webmanifest` (512 also as `maskable`). (#77)

### Changed

- The homepage title is a step smaller on tablets (60 → 56px at `sm`,
  72 → 68px at `md`; 72px again from `lg`), so the wider logo lockup stays on
  one line at 640px and 768px.

### Fixed

- **Cloudflare kept serving the old favicon after the new icons deployed.**
  nginx gives `favicon.svg` a one-day `Cache-Control`, so Cloudflare answered
  with its cached Sep 25 copy and browsers, which prefer the SVG icon, kept
  showing the old one. The icon links in `index.html` and `site.webmanifest`
  now carry a `?v=` version, which is a new cache key; bump it whenever the
  icon files change.

## [2.3.0] - 2026-08-26

### Fixed

- **The brand fonts were not loading in production.** `index.html` linked
  fonts.googleapis.com, but the CSP served in front of the site allows neither
  `fonts.googleapis.com` (style-src) nor `fonts.gstatic.com` (font-src), so the
  stylesheet was refused and no `@font-face` ever registered — measured on the
  live site as zero loaded families. Space Grotesk, the display face behind the
  wordmark and every heading, was absent entirely and the site rendered in
  system fallbacks. All three families are now self-hosted; they are variable
  fonts, so six files cover every weight and `unicode-range` keeps a typical
  visitor to the ~100 kB latin subset.
- **Click-outside-to-close never worked in any of the six modals.** The backdrop
  carried the handler, but the centring wrapper is a sibling at an equal or
  higher z-index covering the same area, so it swallowed every click. The
  wrapper now dismisses on its own clicks only.
- The 404 route is marked `noindex`. The SPA fallback answers 200 for every
  unknown URL, so it was an indexable soft 404.
- nginx: the four security headers were declared only at server level while both
  cache locations declared their own `add_header`, and nginx resets header
  inheritance whenever a level declares any — so they were missing from every
  HTML and asset response. Also scoped the one-year immutable cache to hashed
  `/assets/` output (it was matching by extension and pinning unhashed `public/`
  files), gave `site.webmanifest` its correct MIME type, removed duplicate
  `Cache-Control` headers, hid the nginx version, and dropped an unreachable
  `error_page 404`.

### Changed

- Vite 7 → 8 (Rolldown is now the default bundler) and `@vitejs/plugin-react`
  5 → 6. Both build hooks the homepage's critical JS depends on still apply, and
  the 3D device gate was re-verified: phones still never fetch the three chunk.
  Build time drops from ~7s to ~750ms.
- framer-motion 12 → 13. Its only breaking change — removal of the optional
  `@emotion/is-prop-valid` dependency — does not apply here.
- Bun is now 1.3.13 in package.json and CI. CI had been pinned to 1.2.17 while
  the production image builds on `oven/bun:1-alpine`, so CI was the only place
  running a Bun a year behind what ships.
- Biome warnings went from 95 to 0, and CI now runs
  `biome ci --error-on-warnings` so the backlog cannot silently refill.
- Config drift: `tsconfig.json` referenced a `tailwind.config.js` that Tailwind 4
  deleted, `tsconfig.node.json` was orphaned, the web manifest's colours matched
  nothing in the app, `robots.txt` allowed `/admin`, and `biome.json` carried a
  CSS-only override that could never fire.

## [2.2.0] - 2026-08-26

### Fixed

**Hero background canvas**
- Cursor reach was offset by the scroll position. The canvas is absolutely positioned inside the hero, but pointer events stored raw viewport coordinates and compared them against canvas-local node positions, so once the page scrolled the highlight trailed the cursor by exactly `scrollY`. Pointer coordinates are now mapped through the canvas origin.
- The highlight no longer freezes in place when the pointer leaves the page.
- Motion speed tracked display refresh rate. Node drift, the binary drizzle's rise and lifetime, and its spawn odds were all per-frame with no delta time, so the scene ran at visibly different speeds on 30/60/120/144Hz displays — a 4.8× span. Motion is now scaled by a delta-time step normalised to 60fps and clamped at ~100ms.

**Mobile layout**
- The site was laid out at desktop scale and merely shrunk; unprefixed Tailwind values meant a 390px phone got the same paddings, type and gaps as a 1440px desktop. Base-breakpoint values are now phone-sized with the previous values moved to `sm:`/`md:`. Homepage height dropped 31% (5693px → 3922px on an iPhone 14 viewport); Projects dropped 31%.
- The hero reserved a full `min-h-screen` for ~260px of content, and `100vh` overshoots iOS Safari's visible viewport. Now `min-h-[78svh]` on phones.
- The hero eyebrow overflowed its container and wrapped to two lines, stranding the blinking cursor.
- Modals sized themselves with `vh`, which on iOS Safari measures against the chrome-hidden viewport and hid the Save/Cancel row behind the toolbar. Now `dvh`.
- `GuestViewBanner` was `fixed top-0` and overlapped the sticky navbar, covering the Home and Projects icons.
- The Projects admin control row had no `flex-wrap` and overflowed in edit mode.
- The rack poster's orbiting nodes used a hardcoded 80px radius and flew outside the frame once it shrank.

**Correctness**
- The shared `Button` was keyboard-dead: `onClick` sat on an inner `motion.div`, and keyboard activation dispatches its click on the `<button>` itself, which never reaches a descendant handler. Enter and Space did nothing on every `Button` in the app.
- `Button`'s variant union said `"outline-solid"` while the variants map keyed on `"outline"` — a Tailwind v3→v4 codemod artifact that rewrote the string literal as if it were a utility class, so the declared variant emitted `"undefined"` into `className`.
- Reordering projects while a filter was active wrote the filtered subset over the whole query cache and sent a partial id list to the server, dropping the hidden projects.
- `request()` called `response.json()` unconditionally, so a `204 No Content` threw and reported failure for deletes and reorders the server had already applied.
- Token expiry was evaluated once on mount and a 401 never logged the user out, so an expired tab stayed "authenticated" while every mutation silently failed.
- `ErrorBoundary` existed but was never mounted, so any render throw blanked the page.

**Accessibility**
- None of the six modals exposed `role="dialog"`, trapped focus, or restored focus on close, and five could not be closed with Escape. Added a shared `useModalA11y` hook and wired it into all six, along with `aria-modal`, `aria-labelledby`, label/control associations, and accessible names for icon-only buttons. Biome warnings dropped from 95 to 58.

### Added

- `/admin` is now reachable from the UI. It previously had no link anywhere in the app — logging in from the footer left you authenticated on the public page with no route forward. Login now navigates to the panel, the navbar gains an Admin entry while signed in (hidden in guest view), and the footer gets a direct button.
- The Vite dev server binds to all interfaces, so it is reachable when the repo is worked on from a headless machine over SSH.

### Changed

- Documentation resynced with reality: `README.md` and `.github/copilot-instructions.md` described Vite 5, Tailwind 3, ESLint + Prettier and the retired `/terminal` and `/railways` routes.
- `.coderabbit.yaml` steered reviews toward `src/components/shared/ui`, the older primitive kit, rather than the current `src/components/ui`.

### Removed

- The `dev` branch and `auto-pr.yml`. Nothing had flowed through `dev` since January 2026 — every PR from #10 onward went feature-branch → `main` — but the workflow still fired on pushes to it. `dev` was fully contained in `main`, so no history was lost.

## [2.1.0] - 2026-06-05

### Added

**Admin panel** (parts 1–3)
- Panel shell at `/admin` with Overview and Services pages
- `SiteConfig` control plane and an admin Site Config page, letting homepage sections be reordered and hidden (currently persisted per-browser in localStorage; awaiting a `GET`/`PUT /v2/config` endpoint)
- Admin Hosted, Projects and Utilities pages

### Changed

- Shared TOTP input between the login modal and the admin login page
- Locked the 3D rack camera and reworded the hero tagline
- Dependency migrations, each in its own PR: lucide-react 0.577 → 1.x (replacing removed brand icons), Vite 5.4 → 7.3 with `@vitejs/plugin-react` 4 → 5, and Tailwind CSS 3.4 → 4.x (CSS-first config — `tailwind.config.js` is gone, tokens now live in `src/index.css`)

## [2.0.0] - 2026-06-05

### Added

**Design v2 — "terminal-noir"**
- Redesigned homepage hero with the constellation canvas background
- Glass design system (`GlassPanel`) and relocation of the 3D rack into the status section
- Hosted shelf for self-hosted and in-progress projects
- Projects and About pages restyled onto the glass system
- Open Graph image and an on-brand 404 page

### Changed

- Adopted TanStack Query for the data layer
- Replaced ESLint + Prettier with Biome
- Consolidated on a single Bun lockfile; retired the terminal and railways features to `src/_archive/`
- Split Cogworks into bot + dashboard, reclassified Pluginator as a web app, and wired up live statuses
- Performance, mobile, SEO and accessibility passes; TypeScript 6

## [1.5.0] - 2026-01-20

### Added

**API Migration**
- Updated production API base URL from `nindroidsystems.com` to `api.nindroidsystems.com`
- Migrated all API endpoint paths from `/api/*` to `/v2/*` for the new API version

**Systems Status Page**
- Added "Cogworks" web dashboard as a "Coming Soon" service card
- Added "Pluginator" plugin management platform as a "Coming Soon" service card
- Added purple "Coming Soon" status badge to status config
- Removed Govee smart lights integration from service status

**Project Cards - Icon Selection**
- Added optional `icon` field to Project type for custom icons
- Project cards now display selected icon or default folder icon
- Icons displayed with purple gradient background

**Project Edit Modal Improvements**
- Added technology dropdown with 40+ common tech options (React, TypeScript, Node.js, etc.)
- Changed date format from YYYY-MM to "Month Year" with separate dropdowns
- Added "Use repo created date" toggle when importing from GitHub
- Technologies can be searched and selected from dropdown or typed manually
- Category badges now display with capitalization

**Avatar Upload with Preview**
- Added file upload option for avatars (supports images up to 2MB)
- Added real-time preview of avatar (URL or uploaded file)
- Toggle between URL input and file upload modes
- Base64 encoding for uploaded images
- Clear/remove avatar button

**Skills Section (SkillVial) Improvements**
- Removed percentage text display from skill vials
- Added gradient fill to liquid (bottom-to-top color gradient per level)
- Improved wave animation with smoother sine wave motion
- Enhanced cork styling with realistic wood texture and grain lines
- Added bubble pop effect animation on hover (5 bubbles with pop effect)
- Improved glass reflection and highlight effects

### Changed
- All modals now use consistent styling (backdrop blur, borders, padding, z-index hierarchy)
- Status cards show proper labels for all statuses including "Coming Soon"

### Fixed
- Modal styling consistency across all modal components
- Technology dropdown closes on selection or escape key

---

## [1.4.2] - 2025-12-29

### Added

**Documentation & Copilot Prep**
- Comprehensive README.md update
- Added MIT LICENSE
- Created `.github/copilot-instructions.md` for GitHub Copilot code review guidance
- Added JSDoc documentation to key hooks and components:
  - `useProjects` hook with interface documentation
  - `useGitHubRepos` hook with interface documentation
  - `ProjectEditModal` component interfaces
  - `GitHubImportModal` component interfaces and language colors constant
  - `NinsysAPI` class and key methods

**GitHub Actions**
- Added `auto-draft-pr.yml` workflow to auto-create draft PRs when pushing to `dev` branch

---

## [1.4.1] - 2025-12-28

### Fixed

**Projects Page - Import Flow**
- GitHub import now properly opens edit modal first, creating project only on save
- Import detection uses exact repo path matching instead of partial string matching
- Removed "already imported" false positives (e.g., "react" no longer matches "my-react-app")
- Deleted projects no longer show as "Already Imported" in GitHub import modal

**Projects Page - Modal Improvements**
- Added z-index hierarchy to prevent modal stacking issues (GitHub > Edit > Delete)
- Fixed modal navigation: import now closes GitHub modal before opening edit modal
- Added error display in ProjectEditModal for failed save operations
- Save button no longer requires technologies (allows saving with empty tech list)
- Import modal shows "Import & Create" button text for clarity

**Projects Page - Data Persistence**
- Added optimistic update rollback for project reordering (reverts on API failure)
- Rollback works for both drag-and-drop and up/down button reordering

**GitHub Import Modal**
- Added language-specific colors matching GitHub's actual language colors
- Shows star count for all repos (including 0 stars)
- Pre-populates form with repo data: title (Title Case), description, language + topics as technologies
- Clears search when modal closes

**About Page - Skills Editor**
- Added slider UI for editing skill proficiency levels
- Fixed skill vials not rendering when level was invalid (now defaults to 'intermediate')
- Added cork-style stopper to skill vial SVG for potion aesthetic
- Added CSS styling for range slider thumb appearance

**API & Authentication**
- Fixed sessionStorage key mismatch (auth_token vs ninsys_auth_token)
- Fixed Content-Type header being lost in API requests due to spread order bug

### Changed
- ProjectEditModal now accepts `initialData` prop for pre-filling from GitHub imports
- GitHubImportModal `onImport` now passes full `GitHubRepo` object instead of just name
- Removed unused `importing` state from useGitHubRepos hook usage

---

## [1.4.0] - 2025-12-28

### Added

**Admin Authentication System**
- Site-wide TOTP authentication via AuthContext
- Subtle login button on homepage (near footer)
- Login modal with 6-digit TOTP input
- Guest View Mode - hide admin UI without logging out (Discord-style)
- Persistent amber "Viewing as Guest" banner
- Session management with auto-expiry

**Projects Page Editor**
- Visual drag-and-drop interface for reordering projects
- Touch-friendly up/down buttons for mobile reordering
- Add/edit/delete project functionality
- GitHub repository import feature
- Project edit modal with full form fields
- Delete confirmation modal with mobile-responsive positioning

**About Me Page Builder**
- Visual page builder with draggable sections
- Touch-friendly up/down buttons for section reordering
- Profile editor (name, tagline, bio, avatar, social links)
- Section types: Skills, Interests, Experience, Education
- Skill proficiency vials with animated liquid effect
- Section edit modals with type-specific forms

**Three.js Optimization**
- Lazy loading for 3D Canvas
- Loading skeleton (ServerRackLoader) while 3D initializes
- Fade-in animation when ready

**Terminal Integration**
- Site authentication syncs with terminal
- `viewguest` command to toggle guest view
- Updated login/logout behavior based on site auth state
- Terminal version bumped to 1.2.0

**API Helpers**
- Retry wrapper with exponential backoff
- Safe fetch with fallback values
- React ErrorBoundary component

**Local UI Component Library**
- Created local shared UI components replacing deprecated @nindroidsystems/ui
- Badge, Button, Card, Grid, Section, FloatingElements components

### Changed
- Footer now includes "Buy Me a Coffee" link
- Removed ping display from Cogworks service card
- Updated CLAUDE.md with new project structure
- Fixed animation patterns (changed whileInView to animate for consistent page load behavior)
- Fixed ServiceStatus empty stats container rendering

### Dependencies Added
- @dnd-kit/core
- @dnd-kit/sortable
- @dnd-kit/utilities

## [1.3.0]

_Release date not recorded; the entry was back-filled during the v1.4.2 docs pass._

### Added
- Docker containerization with GHCR deployment
- GitHub Actions workflow for automated builds

### Fixed
- Various code quality issues
- Dependency updates

## [1.2.2] - Previous

- Development updates
- See git history for details
