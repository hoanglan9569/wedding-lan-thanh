# Pitfalls to avoid

Moved verbatim from `AGENTS.md` (section Pitfalls to Avoid).

- Filter flattens preserve-3d: CSS filters on transform-style: preserve-3d collapse 3D; put drop-shadow on
  pseudo-elements.
- Clip-path flap contrast: Flap needs distinct shading or opening animation appears stationary.
- Cormorant Garamond diacritic loss: Drops acute over ê (ế -> ê); headings/serif must use Playfair Display.
- Serif digit 1 confusion: Serif 1 resembles I (29.11 -> 29.II); numbers, dates, countdowns use Be Vietnam Pro.
- Smooth scroll: Wheel-driven, desktop-only; overrides window.scrollTo. Warm-up dispatches wheel and calls
  window.__scroll.disable(). ResizeObserver on body clamps wheel target; never use re-measure event lists.
- WebKit smooth scroll: scrollTo stops short in WebKit with scroll-behavior: smooth; tests jump with behavior:
  'instant'.
- Redundant style writes: Rewriting identical transform/opacity triggers recalculation. Compare before writing.
- Wishes edge cache: GET /wishes cached 30s at edge; admin approvals take up to 30s without cache bust.
- Watercolor alpha: Soft alpha keeps WebP large; intro loads corner-sm, seal, wreath-sm; high-res under html.is-open.
- Watercolor straight cuts: Frame washes need horizontal CSS mask fade to hide straight cuts.
- Cultural symbols: Owner rejected 囍; never add Chinese characters or cultural symbols. Pair shows '&'; card shows
  'L&T'.
- Replaced element inset: inset: 0 never stretches canvas/img; petal canvas needs width/height 100% or buffer uses
  default 300x150 box.
- OS reduced motion: Owner PC reports prefers-reduced-motion; site ignores it deliberately (scroll.ts). Probes pass
  reducedMotion: null.
- Restored scroll on refresh: history.scrollRestoration = 'manual' and scroll to top while #intro exists, or
  envelope fades on scrolled page.
- Sealed wasm exports: Object.assign on instance exports throws; copy to fresh object, check dataset.engine === 'wasm'.
- Overlay reveals: prepareReveals() hides at boot, armReveals() arms later; never hide when arming.
- Cutout trim: trim on strong alpha (> 0.5) or motif sits off-axis; check with out/wedding-rose/centre-shot.ts.
- Music mute persistence: Persist mute to storage only on explicit user click, never in audio.play().catch(...)
  autoplay rejection handlers.
- Autoplay interaction preservation: Never disable or gate user interaction paths (wheel/touchmove) to work around
  autoplay; unlock <audio> silently on gestures and keep wheel/touchmove opening intact.
- Intro overlay swipe gesture: Without touch-action: none on a fixed fullscreen intro overlay, mobile browsers treat
  swipe as native scroll/overscroll and fire touchcancel instead of touchend.
- Mobile background audio pause: When a mobile tab goes to background, OS pauses <audio> directly; visibilitychange
  and pageshow must call startMusic() when audio.paused is true, never return early.
- Audio unlock on touch: audio.play() on touchscreen pointerdown fires before activation and sets audio.paused =
  false before rejecting, making !audio.paused guards skip touchend/click.
- Hidden attribute display override: display: grid/flex overrides browser [hidden] rule unless [hidden] { display:
  none !important; } is in reset.
