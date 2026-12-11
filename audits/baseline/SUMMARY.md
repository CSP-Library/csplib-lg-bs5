# Phase 2 — Baseline scan summary

Scanned 2026-12-05, axe-core 4.14.1 (CDN-injected via Chrome, see `audits/stack.md` for methodology and its limits — rule-level summaries with one example selector per rule, not full per-node dumps). Tags: `wcag2a, wcag2aa, wcag21a, wcag21aa`.

Pages scanned: `audits/baseline/home.json`, `mba.json`, `contact.json` (see `audits/pages.json` for why these three and not more). `cic/home?bs5=1` logged as broken, not scanned. 404 out of scope. CIC/Writing/Tutoring local harnesses: manual review only, no axe run (see `audits/stack.md`).

## Totals by impact (violations only, across the 3 scanned pages)

| Impact | Count (rule×page occurrences) |
|---|---|
| critical | 1 |
| serious | 3 |
| moderate | 0 |
| minor | 0 |

## Totals by rule

| Rule | WCAG SC | Impact | Pages | Affected elements | Status |
|---|---|---|---|---|---|
| `color-contrast` (footer links) | 1.4.3 | serious | mba, contact | 18 each | **New regression**, same-day commit `24bdcd8` — root-caused, see `mba.json` |
| `color-contrast` (home placeholders) | 1.4.3 | serious | home | 20 | Pre-existing; relates to docs/qa QA-010 (news/events are dev placeholders) |
| `image-alt` | 1.1.1 | critical | mba | 1 | **New finding**, not in docs/qa baseline |

## Incomplete — needs human/manual review (per plan guardrails, never treated as pass or fail)

| Rule | WCAG SC | Impact | Pages | Affected | Why incomplete |
|---|---|---|---|---|---|
| `aria-prohibited-attr` | 4.1.2 | serious | home, mba, contact | 1 each (`.footer-social`) | `aria-label` on a `<div>` with no ARIA role — axe flags as needing a human check of intent, not auto-failable |
| `color-contrast` | 1.4.3 | serious | home | 22 (hero text) | Background is a pseudo-element or CSS gradient — axe can't auto-resolve the effective background color |
| `color-contrast` | 1.4.3 | serious | mba | 2 (`.onesearch-ra-promo`) | Same pseudo-element/gradient limitation |

## Cross-referenced against `docs/qa/2026-10-19-baseline-audit.md`

- **QA-001** (search button) — re-verified live this pass: submitting OneSearch with a query now reaches the real Primo results page with no console error. Fix confirmed working.
- **QA-002** (desktop dropdowns need a pointer) — re-verified live this pass: focusing the "Find Resources" trigger and pressing Enter now opens the panel (`aria-expanded` false→true), and Escape closes it and returns focus. Fix confirmed working.
- **QA-010** (news/events placeholders) — the `color-contrast` violation on `.ne-card` placeholder text (home page) is consistent with this already-tracked, still-open finding.
- **New findings this pass, not in the Oct baseline:** the footer-links contrast regression (root-caused to commit `24bdcd8`, today) and the `image-alt` violation on `.onesearch-ra-sprite` (mba page).
- Not re-verified this pass (out of this session's scope): QA-003 through QA-009, QA-011 through QA-020 — these either need the exact pages/states the original audit used, owner input, or aren't reachable with this session's tooling (e.g. QA-006's 320px reflow test — see "Known tooling gaps" below).

## Known tooling gaps (see `audits/stack.md` for full detail)

- `resize_window` did not change the actual rendered viewport in this session (`window.innerWidth` stayed at 1124 regardless of requested size) — mobile-viewport-dependent checks (320px reflow, 400% zoom, orientation) could not be run here. Carried into Phase 6 as needing human verification on a real narrow viewport/device.
- No Node/npx available, so `npx @axe-core/cli` (the plan's documented fallback) isn't runnable; axe-core was instead injected into the live page via a CDN `<script>` tag and run through Chrome.
