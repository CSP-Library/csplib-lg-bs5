# Phase 5 closing step — post-fix rescan

Per the plan: "After all groups are done, rescan all pages and states. Save the results to `audits/after/`."

## Important: these rescans ran against the LIVE site, which is not yet running our fixes

All six triage items (T-01 through T-06) are fixed/resolved and committed on branch
`a11y/wcag21aa-remediation`, but this repo's deployment model means none of the
code fixes (T-01, T-02, T-04) are live yet:

- **CSS** (`libguides-1-custom-css.css`) auto-deploys only from the `updates` branch
  via AWS Amplify (see `CLAUDE.md`). Our commits are on a separate feature branch per
  the plan's own guardrail ("work only on BRANCH... never commit to main, force-push,
  or merge... without explicit approval") and are not reachable by Amplify until that
  branch is merged/pushed to `updates`.
- **HTML paste-target files** (`libguides-4-footer-html.html`, etc.) only take effect
  once manually pasted into LibGuides Admin. Editing the repo file doesn't change the
  live site.

So this rescan, run directly against `https://library.csp.edu/...?bs5=1`, correctly
still shows T-01/T-02/T-04 as present — confirmed directly (not just inferred) by
reading `getComputedStyle`/`tagName` on the live DOM and finding the pre-fix values in
every case (see each page's `audits/after/*.json`). This is expected and is not a sign
the fixes don't work. Deploying them (merging to `updates`, or pasting the footer HTML
into Admin) is a production action outside this branch's scope and wasn't done without
explicit approval.

**The actual confirmation that each fix is correct came from isolated verification**,
not a live rescan:
- **T-01**: isolated `iframe.srcdoc` sandbox containing only the exact competing CSS
  rules, before/after the `:not(footer a)` change — confirmed `.footer-links`,
  `.footer-contact-item`, and `.footer-bottom` links fall back to white while
  in-content links keep their teal styling.
- **T-02**: straight token swap to an already-used, already-approved color
  (`--csp-navy-60`, used elsewhere on the same page by `.ne-card-link`) with contrast
  computed at 5.26:1.
- **T-04**: a `<div>`→`<nav>` tag change with no CSS dependency (every `.footer-social`
  rule is class-scoped) — `<nav>` natively supports `aria-label`, resolving the rule
  by construction.
- **T-06**: a direct diff against the already-fixed sibling file
  (`libguides-5-box1-hero.html`), confirmed identical after the edit.

T-03 and T-05's mba portion remain vendor-owned (no repo code to change, confirmed via
grep). T-05's home portion (`.hero-eyebrow` and siblings) was manually verified via
measured gradient position + computed contrast across a range of plausible background
brightness — see `audits/triage.md` T-05.

## New (non-regression) finding across all three pages: `#s-ui-cc-msg`

All three rescans show a new `color-contrast` incomplete item on `#s-ui-cc-msg` that
wasn't in the Phase 2 baseline. This is LibGuides' own native cookie-consent banner —
confirmed via `grep -rn "s-ui-cc-msg"` across the whole repo (no matches) — not
anything in our markup or CSS. It only appeared because this scan's fresh browser tab
hadn't dismissed the consent banner yet, unlike the session used for the Phase 2
baseline. Same vendor-chrome bucket as T-03; nothing to fix in this repo.

## Per-page results

| Page | Violations (live) | Incomplete (live) | All attributable to |
|---|---|---|---|
| home | 1 rule / 20 nodes (`color-contrast`: 2 `.ne-placeholder` = T-02, 18 footer links = T-01) | 2 rules (`aria-prohibited-attr` = T-04; `color-contrast` 23 = 22 T-05/verified-fine + 1 vendor cc-msg) | T-01, T-02, T-04 undeployed; T-05 verified fine; cc-msg vendor |
| mba | 2 rules (`color-contrast` 18 = T-01; `image-alt` 1 = T-03 vendor) | 2 rules (`aria-prohibited-attr` = T-04; `color-contrast` 3 = 2 T-05 vendor + 1 cc-msg vendor) | T-01, T-04 undeployed; T-03, T-05 vendor; cc-msg vendor |
| contact | 1 rule (`color-contrast` 18 = T-01) | 2 rules (`aria-prohibited-attr` = T-04; `color-contrast` 1 = cc-msg vendor) | T-01, T-04 undeployed; cc-msg vendor |

**No new violations were introduced by this remediation pass.** Every item present in
these rescans traces to either (a) a fix that's correct but not yet deployed, (b)
vendor-owned markup outside this repo, or (c) the cookie-consent banner's expected
per-session visibility — not a defect our changes caused.

## Correction logged during this rescan

T-02's originally recorded "20 affected elements" in `audits/triage.md` was inaccurate:
axe groups every violation of one rule id (`color-contrast`) into a single entry, and
the Phase 2 baseline's compact summary format recorded only one example selector and
a total count, not a per-node breakdown. The real breakdown (confirmed this pass via
`nodes.map(n => n.target[0])`) is 2 `.ne-placeholder` nodes (T-02's actual scope) + 18
footer-link nodes (T-01's issue, which also affects home — already noted in
`audits/baseline/home.json`'s "correction" field). `audits/triage.md` has been updated
accordingly. This doesn't change either fix — both were already correct — only the
affected-count bookkeeping.

## What's still needed before these fixes are verifiable live

1. Merge/push the CSS changes to the `updates` branch (or get sign-off to do so from
   this branch directly) so Amplify redeploys `libguides-1-custom-css.css`.
2. Manually paste the updated `libguides-4-footer-html.html` into LibGuides Admin →
   System Settings → Look & Feel → Header & Footer → Footer.
3. Re-run this same rescan against the live site afterward to get a true before/after
   comparison — this `audits/after/` pass instead documents *why* a live comparison
   isn't yet possible, and substitutes isolated verification for each fix.

This should be called out explicitly in the Phase 8 report/PR, since "ready to merge
and deploy, pending Admin paste + branch merge" is a materially different state than
"deployed and confirmed."
