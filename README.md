# Investment Props

Rental property go/no-go analysis for Matt + Brendan. VT primary, NH/ME alternates.

## Deal Engine

`deal-engine.html` is the whole tool: one self-contained file, no install, no server, works offline. Double-click it.

- Enter one property's numbers, get: go/no-go verdict, financing matrix (3 scenarios), LTR vs STR side by side, break-even nights (blended and peak-season-only), stress test for a normal bad year, max offer price (solved against criteria + stress), and the Matt/Brendan capital and cash-flow split.
- Saved scenarios line up automatically in the Compare table: one row per candidate property, verdict to max offer, side by side.
- STR numbers count toward the verdict ONLY after the town confirms legality in writing.
- Buy criteria (min cash cushion, min cash-on-cash) are inputs: set them once with Brendan, then let the tool enforce them.
- Scenarios save to the browser's localStorage. That is browser-bound: use Export for backup, Import to restore.

## Self-test

Open `deal-engine.html?selftest=1` to run 32 built-in math assertions (mortgage payment, NOI, break-even, capital gates, verdict thresholds, stress transforms, max-offer solver, partnership split) against independent arithmetic. Run it after ANY edit to the file. All green = the math is intact.

## Rules of the model

- Cash flow only. Appreciation never counts as return.
- All inputs are manual, sourced via `market-research.md` (one copy per candidate town). No number without a source.
- No tax or legal advice lives here. CPA and town clerk own those.
