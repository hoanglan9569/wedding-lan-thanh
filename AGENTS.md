# Wedding Lan Thanh: Agent Guidelines

## Overview and Deployment
Hoang Lan & Tran Kim Thanh (29.11.2026) invitation. Vite 8, TS 7, WASM motion core (no GSAP/Lenis). Pastel pink roses on pearl white, Vietnamese typography, mobile.
- Public: https://lanthanh.pages.dev (Cloudflare Pages), admin.html, Worker backend lanthanh-rsvp.hoanglan9569.workers.dev (KV).
- Guest links: https://lanthanh.pages.dev/moi.html (?to=, ?guest=, ?name=). Vite entry (moi.html + src/moi/), localStorage list; gate `bun run check:moi [url]`.
- Link previews: functions/_middleware.ts sets og:url, canonical, description; Messenger opens og:url. Names: src/modules/guest-name.ts. Clear cache: Sharing Debugger 'Scrape Again'.

## Commands
Run with Bun:
- dev / build / preview: Vite dev (5273), build, preview dist/ (4173).
- typecheck / optimize / optimize:art: Types; WebP/LQIP or downscale art.
- shots / check:motion [url]: Visual regression, motion gate.
- sync:core / perf <old> <new>: Copy wasm runtime to src/vendor/motion-core; compare builds.
- deploy / rsvp:list / rsvp:deploy: Pages via Wrangler; KV RSVP keys, Worker.

## Content Locations
- Fixed copy: index.html (invitations, schedule, footer). Pair shows role and name; card keeps parents, Ut Nam / Truong Nu.
- Dynamic data: src/data/wedding.ts (couple, addresses, photos, schedule, music).
- Design tokens: src/styles/base.css (:root). Palette: --accent (#8c4459), --accent-2, --rose-mist, --paper-pearl, rose gold --gold, --line-gold (no green).
- Art cutouts: out/auto-warband-art/tools/wedding-rose-cutout.py writes assets-src/art/*.webp, icons.

## Animation Architecture
- WASM computes tweens, scroll tracks, smooth scroll, tilt damping, countdown, petal rain.
- Source: repos/wasm-motion-core (Rust + TS). Never edit src/vendor/motion-core; sync:core.
- Modules: reveal.ts, tracks.ts, scroll.ts, hero.ts, intro.ts, decor.ts, countdown.ts, petals.ts.
- Core gate: Start after loadCore in src/main.ts; without core, html.no-motion reveals all (never hide initial in CSS).
- Ken Burns zoom: CSS keyframe animation, not a tween (keeps loop idle).

## Constraints
- Stylesheets: Under 500 lines each. Split before exceeding.
- Cascade in src/main.ts: base.css, components.css, intro.css, lightbox.css, sections.css, sections-couple.css, sections-info.css, ornaments.css.

## QA Gate
Run bun run preview (4173) and bun scripts/shots.ts:
- Overflow: 0 px horizontal on desktop (1440x900) and mobile (iPhone 13).
- Errors / reveals: 0 console errors/exceptions, 0 elements faded (< 0.9) after warm-up.
- Contrast: WCAG >= 6:1. ink-3 <= #6d525a on pearl paper (fails at #7a5f67).
- Diacritics: Canvas metrics report "đủ dấu" for stacked and sub-base marks.
- Motion: bun run check:motion passes on preview and live (desktop/mobile, WebKit, reduced motion); wheel reaches footer.

## Pitfalls to Avoid
- 23 pitfalls (fonts and diacritics, smooth scroll, WebKit, watercolor art, reveals, wasm exports, music, autoplay,
  touch and audio unlock, [hidden]): `references/pitfalls.md`. Read it before changing CSS, scroll, intro or audio.
- Owner rule kept here too: never add Chinese characters or cultural symbols (he rejected 囍).
- Never gate wheel/touchmove to work around autoplay; mute persists only on an explicit user click.
