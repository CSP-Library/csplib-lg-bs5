# Phase 6 — Interaction checks

Manual checks beyond what axe-core can scan for, per the plan's Phase 6 scope
(keyboard/focus, reflow/zoom, non-text contrast, content-on-hover, orientation,
label-in-name, form errors/status messages). Run against the live post-deploy site
(home/mba/contact) with the same Chrome + JS injection approach used throughout, since
no Playwright MCP server is registered in this environment (see `audits/stack.md`).
The three local harness pages (CIC/Writing/Tutoring previews) are out of scope here
too, per the same earlier decision to skip automated work against them (no local
server permission in this sandbox).

## 1.3.4 Orientation — PASS

`grep -rn "orientation"` across `libguides/` finds nothing. No CSS/JS locks the page to
a single orientation.

## 2.1.1 / 2.1.2 / 2.4.3 / 2.4.7 Keyboard & focus — PASS

- Desktop nav dropdown: opens on Enter, `aria-expanded` toggles correctly, closes on
  Escape with focus returning to the trigger (re-confirmed; same mechanism verified in
  Phase 2's `home.json` interactionChecks).
- Focus-visible spot check across `.csp-nav-link`, hero search button, `.hero-alt-link`,
  `.footer-links a`, `.footer-admin`, and `.more-card` (the actual focusable element —
  see note below): all show a clear 2px outline on focus, color chosen appropriately
  per surface (`#101010` on light backgrounds, gold/teal/navy variants on dark
  surfaces per the `:focus-visible` rules at CSS lines ~462-525).
- Note: an initial check of `.more-card-link` found no focus indicator at all, which
  looked like a real bug — but that class is a `<span>` (the "Explore →" label inside
  the card), never itself focusable. The actual interactive element is the whole
  `.more-card` anchor, which does get a visible outline. False alarm, caught by
  checking `el.matches(':focus-visible')` after `.focus()` rather than trusting the
  first selector guess.

## 1.4.13 Content on hover or focus — PASS

Tested the desktop nav dropdown (hover-triggered):
- **Dismissible**: Escape closes it (confirmed in Phase 2).
- **Hoverable**: moving the pointer from the trigger into the open panel keeps it open
  (confirmed via `computer.hover` into the panel body, then checking `is-open` class).
- **Persistent**: stays open for 3+ seconds of continuous hover, no auto-dismiss timer.
  Checked `libguides-2-custom-js.js`'s dropdown controller directly — the only
  `setTimeout` involved is a 120ms close-delay *after* `mouseleave` (a flicker-prevention
  debounce, cleared via `clearTimeout` if the pointer re-enters), not a timed auto-close
  while still hovered/focused.

## 2.5.3 Label in Name — PASS

Checked every `<a>`/`<button>` with visible text on home (101 elements), mba (100),
and contact (80): visible text is contained in the accessible name in every case, no
mismatches found.

## 1.4.11 Non-text contrast — FOUND AND FIXED (T-07)

See `audits/triage.md` T-07. Three UI components (`.csp-btn-ghost`, `.csp-sub-toggle`,
`body.s-lg-guide-body .btn-outline-secondary`) relied solely on a `--csp-navy-20`
border (1.89:1 against white) to show their clickable boundary, under the 3:1 floor.
Not caught by any axe scan (non-text UI contrast isn't part of axe's default
`color-contrast` rule). Fixed by bumping to `--csp-navy-40` (3.31:1).

## 1.4.12 Text spacing — PASS

Injected the standard WCAG 1.4.12 override (line-height 1.5, letter-spacing .12em,
word-spacing .16em, paragraph margin 2em) on the home page and checked for:
- Clipped content (`overflow: hidden` elements whose `scrollHeight` now exceeds
  `clientHeight`): only `.hero` itself, by 7px (~1%) — this is the absolutely-positioned
  background/overlay layers that always fill the container via `inset: 0`, not actual
  text being cut off. Confirmed visually via screenshot: hero heading text reflows and
  displays fully, no clipping.
- Overlapping text elements: 2 false positives, both from the LibGuides-native
  `#s-ui-cc-msg` cookie-consent banner (a fixed-position vendor overlay that sits on
  top of whatever's behind it by design, confirmed via parent-chain check) coincidentally
  over the hero's `.hero-alt-link` row at this scroll position — unrelated to text
  spacing, same "docked over content" behavior it would have regardless of spacing
  settings, and not in this repo.
- No other overlaps found among the page's 125 checked text-bearing elements.

## 1.4.4 / 1.4.10 Zoom and reflow — PARTIAL, needs human verification (tooling gap)

Could not get a true rendered test here:
- `resize_window` doesn't actually change `window.innerWidth` in this sandbox (already
  documented in `audits/stack.md`/`home.json` from Phase 2 — re-confirmed, not re-tested
  again this pass).
- `document.documentElement.style.zoom` (a non-standard CSS zoom hack) doesn't reflow
  the layout viewport the way real browser zoom (Ctrl/Cmd +) does — `window.innerWidth`
  and `scrollWidth` were unaffected, so it's not a usable proxy here.

**What was checked instead (static/code-level)**: confirmed the responsive breakpoints
exist and use `min-width`/`max-width` media queries (not fixed pixel layouts) that
collapse every grid to a single column well before typical narrow-viewport widths —
footer/popular/more/news-events/services grids all go to `1fr` at ≤600-767px, main nav
collapses to mobile at ≤991.98px, `.hero-inner`/`.compare-wrap` use `max-width` (not
fixed `width`), and the one two-column layout (`.compare-wrap`, Bootstrap `.row/.col-md-6`)
stacks below 768px by Bootstrap's own grid behavior. This is the right architecture for
1.4.4/1.4.10, but doesn't substitute for seeing it actually render at 320px CSS width
or 200% zoom on a real browser/device — **flagging this for human verification**,
consistent with the same gap already noted for the 320-390px mobile-viewport check in
Phase 2.

## 3.3.1 / 3.3.3 Error identification & suggestion — N/A

No custom form with client-side validation exists in this repo. The only form is the
hero OneSearch search (`#heroSearchForm`), which submits to the vendor Primo search
page rather than validating/displaying errors itself — already exercised in Phase 2
(empty submit stays safely on the homepage, no console errors; query submit navigates
to the vendor results page). The only other `<form>` found on any scanned page is
LibGuides' own native guide-search widget (`#s-lg-guide-search-form`), out of scope.

## 4.1.3 Status messages — N/A

`grep -rn "aria-live|role=\"status\"|role=\"alert\""` across `libguides/` and `subsites/`
finds nothing — consistent with `audits/baseline/static-review.md`'s Phase 3 finding
("no aria-live needed"). No dynamic status messages are generated client-side that
would need one.

## Summary

| Check | Result |
|---|---|
| 1.3.4 Orientation | Pass |
| 2.1.1/2.1.2/2.4.3/2.4.7 Keyboard & focus | Pass |
| 1.4.13 Content on hover/focus | Pass |
| 2.5.3 Label in name | Pass |
| 1.4.11 Non-text contrast | **Found + fixed (T-07)** |
| 1.4.12 Text spacing | Pass |
| 1.4.4/1.4.10 Zoom/reflow | Architecture checked, needs human device verification |
| 3.3.1/3.3.3 Form errors | N/A — no custom form |
| 4.1.3 Status messages | N/A — none exist |
