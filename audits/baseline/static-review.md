# Phase 3 — Manual source review

Reviewed `libguides/`, `subsites/`, and `libguides/libguides-2-custom-js.js` directly against the plan's manual-review checklist (scanners can't catch these). Scanned-tool findings are in `audits/baseline/`; this file covers what only reading the source catches.

| Item | Finding |
|---|---|
| Focus management (routes/modals) | N/A — this is a traditional multi-page site with no client-side routing and no modal dialogs. Dropdown/disclosure focus is handled in `libguides-2-custom-js.js`: Escape returns focus to the trigger (confirmed live for the system nav, see `audits/baseline/home.json`). |
| `aria-live` / status announcements (4.1.3) | No `aria-live`, `role="status"`, or `role="alert"` anywhere in `libguides/` or `subsites/`. Reviewed every dynamic-looking component (audience selector, nav toggles) — none actually update in-page content without a full navigation, so there's currently nothing on this site that *needs* a live region. Not a gap, just nothing to flag. |
| Click handlers with no keyboard equivalent | Every `onclick` in the repo (`libguides/libguides-5-homepage-content.html` — stale reference file, see below; `subsites/*/header.html`'s `toggleSubNav`/`toggleSubDropdown`) is attached to a real `<button type="button">`, which is natively keyboard-operable. No div/span pseudo-buttons found. |
| Autoplaying media / motion (2.2.2) | None — no `<video>`, `autoplay`, `<marquee>`, or infinite CSS animations found. |
| Timeouts (2.2.1) | The only `setTimeout`/`setInterval` usage is the dropdown hover-close delay in `libguides-2-custom-js.js` — not a session/content time limit, not a WCAG 2.2.1 concern. |
| `<html lang>` (3.1.1) | Not set in any repo file — confirmed this is LibGuides-platform-rendered (`lang="en"`, verified live in the Oct baseline audit). Correctly out of scope for this repo's code. |
| Unique `<title>` per page (2.4.2) | Not hardcoded anywhere in the repo — platform-generated per guide, confirmed distinct and descriptive on the 3 live pages checked this pass. Out of scope for this repo's code. |
| Skip link / landmarks (2.4.1) | Confirmed correct, no regression: `libguides-3-header-html.html` and `libguides-4-footer-html.html` both carry explicit comments (QA-005) pointing to the real `#s-lg-public-skiplink` target, not the old nonexistent `#main-content`. Matches the "Verified" status already recorded in `docs/qa/2026-10-19-remediation-log.md`. |
| `autocomplete` on personal-data inputs (1.3.5) | No personal-data input fields exist anywhere in this redesign's code (the Contact page is static text, not a form; OneSearch's one input is a non-identifying search query, which 1.3.5 doesn't apply to). Nothing to fix. |

## Additional finding: stale reference file has a dead, already-fixed bug

`libguides/libguides-5-homepage-content.html` line 85 still has `onclick="doSearch()"` — the exact bug fixed under docs/qa QA-001 (`doSearch` is scoped inside a closure, unreachable from an inline `onclick`). This file is explicitly documented (`CLAUDE.md`) as **not a paste target**, a reference-only copy that "is not updated automatically when the box files change... it already has once." This is exactly that drift happening again: QA-001's fix landed in the real paste target (`libguides-5-box1-hero.html`, confirmed fixed and live) but was never mirrored into this reference file. Not a live defect, but worth a one-line fix in Phase 5 per the repo's own stated policy, so a future reader doesn't mistake this file for current.
