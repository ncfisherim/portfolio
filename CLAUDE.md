# ProjectAlpha — Portfolio Website

Personal portfolio site. Two goals: (1) ship a real, deeply customizable portfolio fast,
(2) use it as an exercise in finishing a project end-to-end with Claude Code.

@AGENTS.md

## Stack
- Astro (static output) + Tailwind CSS v4 (`src/styles/global.css`, imported in `src/layouts/Layout.astro`)
- Hosting: Vercel, auto-deploys from GitHub `main` (Vercel CLI not installed; not needed)
- Domain: https://www.nathanfisher.space (bought via Vercel, Vercel DNS; apex redirects to www)
- Windows machine; Node 26, npm

## Commands
- `npm run dev` — local dev server (http://localhost:4321)
- `npm run build` — production build to `dist/`; run before every commit
- `npm run og` — regenerate `public/og.png` + `public/apple-touch-icon.png` from `scripts/og-image.html` (headless Edge)

## Conventions
- Every page uses `src/layouts/Layout.astro`
- Content (projects, bio, links) lives in data/content files, not hardcoded in markup, so it's editable without touching components
- Keep it hand-owned code: no page builders or heavy themes
- Design tokens (fonts, colors, light/dark) live in `@theme` in `src/styles/global.css`
- Privacy: never publish the phone number.
- Photos: `src/assets/photos/<entry-id>/`, referenced from `media` in site.ts, rendered with astro:assets <Image> (lazy, responsive WebP). Before committing a photo: view it, strip EXIF/GPS and resize with sharp (originals go to gitignored `_originals/`). Never publish third-party figures or face-database images — `src/assets/photos/research/` is gitignored for that reason until replaced with Nathan's own screenshots. PDFs are gitignored except `public/nathan-fisher-resume.pdf` (phone-free copy, linked from nav + Contact) — check any replacement PDF for a phone number before committing
- Commit after each working step with a clear message

## Phases
- [x] Phase 0 — Foundation: scaffold, git, GitHub repo, Vercel deploy of a placeholder
- [x] Phase 1 — Content & structure: content pulled from resume into `src/data/site.ts`
- [x] Phase 2 — Design (v2, "n = 1"): site as a small experiment — see Design below
- [x] Phase 3 — Build: single-page minimalist v1 (hero, about, work, experience, writing, toolkit, contact)
- [x] Phase 4 — Polish: sitemap, robots, canonical, OG image, JSON-LD, a11y, self-hosted fonts — Lighthouse 100/100/100/100
- [~] Phase 5 — Launch: domain live; analytics + final review pending

## Design (v3)
Lab-grey + hunter-green minimalism (accent was kite orange until Dec 21; tag `before-green`); the name is the hero. History: v2 had a reaction-time "study" and an intro paragraph — both removed by Nathan as too gimmicky / wordy. Don't reintroduce them.
- Hero (`src/components/Hero.astro`): the name, centered in the first screen, with one muted role line under it (`profile.role` in site.ts, "Clinical Research · Data Analysis · Human-Subjects Studies"; kite dots; stacked on phones). Added at Nathan's request after a recruiter review — it's a single line, not the removed intro paragraph. It hangs absolutely below the name so the name stays centered, and fades out early in the scroll.
  - Wind: gusts sweep left→right as waves of font weight (Newsreader wght 300–800, base 340). Cursor acts as wind; on phones a finger does too, including while scrolling (uses touchstart/touchmove, since pointer events get cancelled once a scroll starts). Pointer effect stays live while p < 0.7. Fast scroll kicks up a gust. Paused off-screen / hidden tab.
  - Particles: canvas of faint wind streaks (a few green) drifting left→right behind the name at a steady per-streak speed; they wrap from the right edge back to the left. Gusts are shared with the letters but only STRETCH streaks (+ small forward surge) — never change their drift speed, which made them clump on phones. Pointer scatters them. Fade out as the name docks.
  - Bursts: click (desktop) or tap (phone; detected from touchstart/touchend with <12px movement and <350ms, so scrolls never fire one) anywhere in the hero → a ring of sparks + shockwave on nearby streaks + weight pulse on nearby letters. Links/buttons (scroll cue) excluded. Site-wide cursors (global.css, chosen Dec 21 from 5 options): "sleek" — a slim notched dart in two green facets (kite seen edge-on) and a matching slim pointing hand (short index finger up, solid hunter green), both with a thin light outline for dark pages.
  - Morph: on scroll the name scales linearly into the fixed header slot `[data-header-name]` and cross-fades into it at the end (pixel-aligned).
  - `prefers-reduced-motion`: no wind, no particles, no scaling (cross-fade only).
  - Performance rule: in the frame loop and scroll handler, do ALL layout reads (scrollY, getBoundingClientRect, offsetLeft) first, then style writes. Reading after writing forced ~1s of reflow before this was fixed.
  - Docking reads the name's live left edge (it is centered and its width changes with weight) — keep that, or docking drifts.
  - Scroll cue: a down arrow in a circle (muted outline; green on hover) floating up and down at the bottom of the hero (replaced the "see my work" label), links to #research, fades out on scroll. Bob is off under reduced motion.
- Palette: lab-grey paper `#ecebe7`, one hunter-green accent (`--color-kite` #355e3b graphics, `--color-kite-ink` #2d5233 text; dark mode uses lighter greens #5b9a66 / #82b98b so they read on near-black; the token names keep "kite"). Light/dark follows the OS until the visitor flips the header switch (after Résumé): that sets `data-theme` on `<html>` and saves it in localStorage (`theme`); flipping back to the OS setting clears the save. A head inline script in Layout.astro applies it before paint (no flash). Dark tokens appear twice in global.css (media query + `[data-theme="dark"]`): change both. The switch dispatches `themechange` so the hero canvas re-reads colors. Switch = kite knob, sun disc → crescent moon; in an outlined pill from 640px, knob only on phones (header had ~8px spare at 360px; phone nav gaps were tightened and 14px nav text starts at 440px so the docked name stays on one line from 360px).
- Entry rows: title (+ org) | years | +. No descriptor column — Nathan removed it (Dec 4) to give titles and text the room; `kind` stays in site.ts but isn't rendered. A kite-green "wind streak" hangs in the margin just left of each title (`.entry [data-title]::before` in global.css; shorter on phones, whose margin is 1rem) and stretches on hover/open — a gust, echoing the hero streaks.
- Section headings (Research Experience, Work Experience, Skills, Contact) are kite-ink with a 2px kite rule — 2px, not 1px: a 1px rule on a half-pixel blurs to grey on standard-DPI screens. Entry titles stay ink.
- Type (Dec 18): Newsreader serif (name, headings, summaries, skills; variable wght 200–800 + opsz) + Instrument Sans (UI/body) + IBM Plex Mono only for real data (years, stats). Replaced Funnel Display/Sans — a serif made it feel less template-y. Tag `before-serif` = last Funnel version. No decorative uppercase mono labels.
- Motif: the `+` — Index expand control (+ → ×), accent on the home-screen icon.
- Favicon (`public/favicon.svg`): custom "wind-blown N" path (thin left stem → heavy right stem), on a 4-unit grid for crisp 16px; ink on light tabs, paper on dark tabs via an in-SVG media query. Home-screen icon = same N on lab grey + green + (`scripts/og-image.html`, `npm run og`).
- Skill hover slide (lg+, mouse, not reduced motion): hovering a skill whose evidence is in the left column and off screen slides that column (translateY, wrapper has overflow-y: clip) so the heading of the section holding the first evidence phrase lines up with the Skills heading (nudged further if the phrase would fall below the fold). It slides unless that heading and the phrase are both already on screen, so the whole section shows — Nathan preferred this to aligning the phrase with the cursor; glides back on leave/scroll; click resets it before jumping, then hovers are ignored for 5s (the page scrolls under a still pointer, which would otherwise sweep across other skills). Measure the column's live translate (DOMMatrix m42), not the target offset, or skill-to-skill moves misalign.
- Header nav: kite-ink `.navlink` (global.css); from 640px padded with a tint on hover and 16px; Résumé is an outlined button. Phones keep the small size — no room.
- Layout: page max width `max-w-7xl` (header and main). From lg (1024px) two EQUAL columns, so the divide (where the rail tint starts) is the window's center — Research, Work, Projects on the left (`data-main-col`, the column the skill-hover slide moves); Education and Skills (`compact`: two columns of groups) on the right. Skills is sticky (top 5rem) when the window is ≥700px tall, so it stays beside the experience as you scroll. Below lg the column wrappers are `display: contents` and `order-*` classes keep phones at Research → Work → Education → Projects → Skills. Contact full width below. Tag `before-two-column` marks the last one-column version.
- Calmer scroll (Dec 4, "1 + 3"): the right column (`.rail`) sits on a slightly darker grey (`--color-rail`) running to the window's right edge, lg+ only, a strip, not a card. Its content is dimmed (opacity .45) while you read the left, and comes up to full on hover, keyboard focus inside, or once Contact is in view (`data-reached`). Mouse/trackpad only (`hover: hover`). Tried first and swapped out: entries drifting in from the left on scroll ("1 + 2", commit 250dd7f). Tag `before-scroll-calm` = before both.
- Structure: Hero → Research Experience → Work Experience → Education → Projects (all `Index.astro`, expandable `<details>`; entries pick a list via `section` in site.ts; every entry starts open so recruiters never have to click — `open: false` on an entry collapses it; ` · ` in `org` breaks onto a new line on phones; an entry with nothing to reveal — no points/media/stats/link/tools/citation — renders as a plain row with no +, its summary under the title; the paper's `citation` sits at the bottom of the research entry, first author bolded) → Skills (grouped; each skill links to its proof entries via `proof` ids, and a jump highlights its `evidence` phrases inside those entries — phrases must match entry text word-for-word; one gust on scroll-in) → Contact (with copy button).
- Avoid template tropes: numbered section labels, tag pills, cards/bento, gradients, dark-only.
