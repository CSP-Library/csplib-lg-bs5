# Phase 5 closing step — post-fix rescan (POST-DEPLOY)

Per the plan: "After all groups are done, rescan all pages and states. Save the results to `audits/after/`."

## Deployment confirmed live

The CSS fix was pushed to the `updates` branch (Amplify redeployed it within moments)
and the updated `libguides-4-footer-html.html` was pasted into LibGuides Admin. Both
confirmed directly via `getComputedStyle`/`tagName` on the live DOM before rescanning:

- `.footer-social` is now `<nav>` (T-04)
- `.footer-links a` computed color is `rgba(255,255,255,.55)` — white (T-01)
- `.ne-placeholder` computed color is `rgb(74,104,137)` / `#4A6889` — `--csp-navy-60` (T-02)

## Result: all three code fixes are confirmed resolved on the live site

| Page | Violations | Incomplete (all accounted for) |
|---|---|---|
| home | **0** | 1 rule, 23 nodes: 1 vendor (`#s-ui-cc-msg`) + 22 manually-verified-fine (hero text + "More at the Library" card text, T-05) |
| mba | 1 (`image-alt` — T-03, vendor, unchanged) | 1 rule, 3 nodes: 1 vendor cc-msg + 2 vendor `.onesearch-ra-promo` (T-05/T-03) |
| contact | **0** | 1 rule, 1 node: vendor cc-msg only |

T-01 and T-04 no longer appear anywhere, on any page, in either violations or
incomplete. T-02 no longer appears in violations. Nothing new or unexplained remains
on any page — every remaining item is either vendor-owned (confirmed via grep: not in
this repo) or already manually verified safe.

## T-05 correction made during this pass

While re-verifying the home page's 22-element "incomplete" group post-deploy, I found
it wasn't only `.hero-eyebrow` and hero siblings as originally recorded — it also
includes the "More at the Library" section's `.more-card-tag`/`-title`/`-link` text
(3 cards × 3 elements = 9 nodes), which hadn't been checked in the earlier T-05 pass.
That section uses a different overlay (`.more-card-overlay`, `linear-gradient(to top,
rgba(0,30,60,.9) 0%, rgba(0,30,60,.4) 60%, rgba(0,30,60,.1) 100%)`) with a notably
lower-opacity band where the card text sits (~39-47% up from the card bottom, opacity
≈.5-.6) than the hero's .80-.90 band — a tighter margin worth checking on its own
terms rather than assuming the hero's analysis covered it. Verified via zoomed
screenshots of all three live card photos (CIC, Archives, IT Help Desk) — all clearly
legible, no washed-out areas — plus computed contrast at that opacity range against
moderately bright photo tones (5.4-7.6:1 gold, 8.4-11.7:1 white), clearing 4.5:1.
Full writeup in `audits/triage.md` T-05.

## Remaining non-regression item: `#s-ui-cc-msg`

LibGuides' own native cookie-consent banner, confirmed via `grep -rn "s-ui-cc-msg"`
across the whole repo (no matches). Appears only because this scan session's browser
tab hadn't dismissed it yet. Not in this repo, nothing to fix.

## Phase 5 is complete

All six triage items are resolved and confirmed:
- T-01 — fixed, deployed, confirmed live (0 violations)
- T-02 — fixed, deployed, confirmed live (0 violations)
- T-03 — vendor, no repo change
- T-04 — fixed, deployed, confirmed live (no longer even "incomplete")
- T-05 — manually verified, no code fix needed (hero + more-card groups both covered)
- T-06 — reference file synced (doc-only, not a live paste target)

No new violations were introduced by this remediation pass.
