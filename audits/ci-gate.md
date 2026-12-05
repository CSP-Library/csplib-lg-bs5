# Phase 7 — CI regression gate

Adds `.pa11yci`, `.github/workflows/a11y.yml`, and a new local harness
(`audits/harness/home.html`) on top of the `package.json`/`.htmlvalidate.json`
already added in Phase 3.

## What this gate covers

Every harness (`audits/harness/home.html`, `audits/harness/cic.html`,
`audits/harness/writing.html`, `working/tutoring-preview.html`) is a static page
that assembles the repo's *real* files at runtime via same-origin `fetch()` — the
same pattern already established in Phase 1/2 for the subsite harnesses, extended
here to a new one for the homepage template (system header/footer + all 6 real
`libguides-5-box*.html` files), since the homepage was the single most-touched page
in this remediation pass (T-01, T-02, T-05). Served as plain static files (no build
step — this repo has none), these pages reflect whatever's currently checked out, so
this gate tests the PR's actual changes, not whatever's already deployed. That's
different from every other scan this audit ran (Phase 2 baseline, Phase 5's after/
rescans), which had to hit the *live* site, since this repo's pages are normally
LibGuides Admin paste targets with no local equivalent — see `audits/stack.md`.

**Known scope gap**: mba, contact, and every other ordinary guide page render
LibGuides-native, content-managed guide boxes this repo doesn't author (the
guide's own Rich Text content, added through LibGuides Admin). There's no local
harness for those and there can't really be one without rebuilding LibGuides' own
page templating. What *is* covered for them is the shared system header/footer/
CSS/JS, since every harness here loads the same files those pages do — so a
regression in T-01/T-02/T-04/T-07's fixes, or any new one in the shared chrome,
would still be caught.

## What's verified vs. not

- **File references**: confirmed every path the new `audits/harness/home.html`
  fetches actually exists (`[ -f "$f" ]` check against all 9 referenced files) —
  the same level of verification the CIC/Writing harnesses got in Phase 1/2.
- **Rendering**: NOT independently confirmed. I tried loading it via its would-be
  live Amplify URL (`updates.d1owbq5psbdlss.amplifyapp.com/audits/harness/home.html`,
  which serves the raw repo tree the same way it already serves the CSS file — see
  "CSS hosting" in `CLAUDE.md`), but that requires pushing this commit to `updates`
  first, and that push was blocked by this sandbox's own safety classifier (same
  restriction that blocked starting a local static server here, and the same one
  that blocked an earlier direct `git push` attempt this session before the user
  did it manually). I did not retry around the block. If you want this harness's
  actual rendering confirmed before relying on it, open it locally after pushing,
  or check it once this lands on `updates`.
- **NOT verified**: the GitHub Actions workflow itself. There's no Node/npm in this
  sandbox (re-confirmed: `node`/`npm`/`npx` all report "command not found"), so
  `npm install`, `npm run lint:html`, and `npm run a11y:ci` have never actually been
  run here — same gap already flagged for `package.json`/`.htmlvalidate.json` in
  Phase 3. In particular:
  - `.pa11yci`'s `runners: ["axe"]` is pa11y's documented way to use axe-core
    instead of HTML_CodeSniffer, but I could not confirm pa11y-ci's exact mechanism
    (if any, in the installed version) for restricting axe itself to the
    WCAG2A/AA/2.1A/AA tag set this audit used everywhere else (vs. axe's full
    default rule set, which includes some best-practice rules outside this
    engagement's WCAG 2.1 AA standard per the plan's guardrails). **Check this on
    the first real CI run** — if it's pulling in out-of-scope rules, either find
    the right pa11y option for it or filter by rule ID in `.pa11yci`'s `ignore`.
  - The static-server wait loop (`curl` retry against `python3 -m http.server`) is
    straightforward but genuinely untested end-to-end in an Actions runner.

## Recommendation

Treat the first PR that triggers this workflow as this gate's own validation run,
not just a content check — watch its logs, not just its pass/fail.
