# WCAG 2.1 AA audit & remediation — final report

**Branch:** `a11y/wcag21aa-remediation` (forked from `updates`)
**Standard:** WCAG 2.1 AA (axe tags `wcag2a`/`wcag2aa`/`wcag21a`/`wcag21aa` only — no
`wcag22aa`/best-practice rules)
**Pages in scope:** `bs5home` (home), `mba`, `about/contact`, all with `?bs5=1`; plus
three subsite preview harnesses (CIC, Writing Center, Tutoring Support) for
manual/code review only, per an early scoping decision (no local server permission in
this sandbox — see "Tooling adaptations" below)
**Dates:** 2026-12-05

## Summary

Seven issues found and triaged (T-01 through T-07). Six are fixed; one (T-03) is
vendor-owned with nothing in this repo to change. All code fixes are deployed and
confirmed live, except T-07's companion CI-gate work, which is still only on this
branch (see "What's in this PR" below).

| # | Issue | WCAG SC | Status |
|---|---|---|---|
| T-01 | Footer links regression: teal-on-navy (2.78:1) instead of white (~5.1:1), a same-day CSS specificity bug | 1.4.3 | **Fixed, deployed, confirmed live** |
| T-02 | Homepage news/events placeholder text contrast (3.01:1) | 1.4.3 | **Fixed, deployed, confirmed live** |
| T-03 | Missing alt text on OneSearch Research Assistant promo sprite | 1.1.1 | Vendor-owned (LibGuides/Ex Libris) — not in this repo |
| T-04 | `aria-label` on a `<div>` with no ARIA role (footer social links) | 4.1.2 | **Fixed, deployed, confirmed live** |
| T-05 | Hero + "More at the Library" card text over a gradient/photo background axe couldn't auto-resolve | 1.4.3 | **Manually verified safe, no fix needed** |
| T-06 | Stale reference file had the pre-fix QA-001 search-button bug | N/A (doc hygiene) | **Fixed** (not a live paste target) |
| T-07 | Three UI components' clickable boundary relied on a border under the 3:1 non-text-contrast floor | 1.4.11 | **Fixed, deployed, confirmed live** |

Full detail, root-cause analysis, and verification method for each item is in
`audits/triage.md`.

## What's in this PR

Everything above except T-07 is already merged into `updates` (pushed directly during
this engagement, at the user's explicit direction, since Amplify only deploys that
branch — see "Deployment model" below). This PR's actual diff is the piece that
hadn't been pushed yet:

- **Phase 7's CI regression gate** — `.pa11yci`, `.github/workflows/a11y.yml`, and a
  new homepage harness (`audits/harness/home.html`), so future PRs touching
  `libguides/`/`subsites/` get an automated WCAG check. See `audits/ci-gate.md` for
  what it covers and what's still unverified (no Node in this sandbox to actually run
  it).
- This report.

Merging this PR does not change the live site — the CI gate is tooling, and T-07
(the one code fix also bundled here) is already deployed; this PR just brings the
branch's history in sync with what's already live, plus adds the CI gate.

## Deployment model (why most fixes already merged mid-engagement)

This is a static asset repo with no build step (see `CLAUDE.md`) — CSS auto-deploys
only from the `updates` branch via AWS Amplify, and HTML paste-target files
(header/footer/box content) need a manual paste into LibGuides Admin. Neither happens
from a feature branch. The plan originally assumed fixes would stay isolated on this
branch until a single closing PR, but that would have meant Phase 5's "rescan and
confirm" step could never show a true live before/after — so at the user's explicit
direction, each code fix (T-01, T-02, T-04, T-07) was pushed straight to `updates`
(a clean fast-forward each time, confirmed with the user before/at each step) as it
landed, and the corresponding HTML paste was done by the user directly in Admin. Every
fix was then re-verified live via a fresh axe scan and/or direct `getComputedStyle`/
`tagName` checks — see `audits/after/`.

## Tooling adaptations

No `playwright`/`a11y` MCP servers were registered in this environment, and this
sandbox has no Node/npm/npx and no permission to start a local server or push directly
to the deploy branch in every case. Adapted methodology, documented as it happened:

- **axe-core**: injected via CDN `<script>` tag directly into live Chrome tabs and run
  with `axe.run()`, rather than the `@axe-core/cli`/Playwright-MCP approach the plan
  assumed. Results saved in a compact custom JSON format (rule id/impact/WCAG
  tag/help/affected count/one example selector) rather than axe's full raw dump, to
  fit this session's tool output-size limits — see `audits/stack.md`.
- **Local harnesses**: the three subsite preview pages and the new homepage harness
  are self-contained static pages that assemble the repo's real files at runtime via
  same-origin `fetch()`. Starting a local static server to actually load them was
  blocked in this sandbox both times it was tried; they're verified by confirming
  every referenced file path exists, and (where possible) by loading them via their
  live Amplify URL instead.
- **`package.json`/`.htmlvalidate.json`/`.pa11yci`/the GitHub Actions workflow**: all
  written based on documented tool behavior, none of it run in this sandbox (no
  Node). **Treat the first real CI run as this tooling's own validation, not just a
  content check.**

## Cross-reference with the existing manual audit (`docs/qa/`)

Per the user's instruction to use the Oct 19 audit as a baseline and cross-reference
findings: QA-001 (search button) and QA-002 (desktop dropdowns) were re-verified as
fixed and live. QA-003 (teal contrast), QA-004 (footer text faintness — a *different*
issue than T-01, already fixed), and QA-005 (skip/back-to-top targets) are unchanged
and still correct. QA-006 through QA-020 were not re-assessed — out of this pass's
3-page scope. **`docs/qa/2026-10-19-remediation-log.md`'s status register has not been
updated with today's re-verification dates** — worth doing as a follow-up so that
register stays the single source of truth.

## Phase 6 interaction checks

Keyboard/focus order, focus-visible indicators, hover-dropdown dismissible/hoverable/
persistent, label-in-name, text-spacing reflow, and orientation all passed. Form
errors/status messages are N/A (no custom form with client-side validation exists in
this repo). Zoom-to-200%/reflow-at-320px could not get a true rendered test in this
sandbox (`resize_window` doesn't change `window.innerWidth`, and a CSS `zoom` hack
doesn't reflow the layout the way real browser zoom does) — the responsive
architecture was checked instead (proper `min`/`max-width` breakpoints, no fixed-width
layouts), but **this needs human verification on a real device/browser** before
calling 1.4.4/1.4.10 fully confirmed. Full writeup in `audits/interaction-checks.md`.

## Known follow-ups (not blocking this PR)

1. **Human-verify zoom/reflow** (1.4.4, 1.4.10) on a real device — this sandbox
   couldn't render it.
2. **Watch the CI gate's first real run** — confirm `pa11y-ci`'s axe runner is
   actually scoped to WCAG2A/AA/2.1A/AA and not pulling in out-of-scope rules; adjust
   `.pa11yci` if needed.
3. **Update `docs/qa/2026-10-19-remediation-log.md`**'s status register with today's
   re-verification dates for QA-001 through QA-005.
4. **T-02's content-level resolution** (QA-010: real News/Events content replacing the
   placeholders) is a content-owner decision, unaffected by this pass's color fix.
5. **T-06** only touched a non-paste-target reference file — confirm it stays in sync
   if `libguides-5-box1-hero.html`'s hero search form changes again in the future.

## Guardrails followed

Every fix stayed at the component/template level, used only existing/approved design
tokens (no new colors), preferred native HTML over ARIA (T-04's `<nav>`, T-06's
`<form>`), never added `aria-*`/`role`/`tabindex` to silence a scanner, never
disabled/excluded an axe or linter rule, and never touched `main`, brand tokens,
third-party embeds, or vendor/content-managed markup without flagging it as
needs-owner instead (T-03, T-05's vendor portion, QA-010's content follow-up).
