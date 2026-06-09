# Key Levels Suite v1 (Pine Script)

A futures-focused TradingView indicator that plots practical key levels as
right-edge line + label markers, with optional merging of near-duplicate levels.

Current-period high/low (day/week/month) are **live** — they update intraday as
new extremes print. Previous-period values are confirmed/fixed, and "open"
levels are fixed the moment their period begins.

## Levels

**Day**
- Day High / Low — live, current day *(optional)*
- Day Open (Globex / chart daily open)
- NY / RTH Open (open of the `0930-1600` session)
- Previous Day High / Low
- Previous Day Close
- Previous Day EQ (midpoint) *(optional)*
- Previous Day Open *(optional)*

**Week**
- Week High / Low — live, current week
- Week Open / EQ *(optional)*

**Month**
- Month High / Low — live, current month
- Month Open / EQ *(optional)*

**H4**
- H4 Open (current 4H bar, fixed at bar start)
- Previous H4 High / Low
- Previous H4 Close
- Previous H4 EQ *(optional)*
- H4 close countdown (top-right)

**Initial Balance (IB)**
- IB High / Low — range of the first N minutes of RTH (default 60), live during
  the window then frozen
- IB Midpoint *(optional)*

**ADR Projection**
- ADR High = today's low + ADR
- ADR Low  = today's high − ADR
- ADR = average of the last N completed daily ranges (default 14, today excluded)

**pRTH VWAP (previous RTH session VWAP + σ bands)**
- `pRTH VWAP`, `±1σ`, `±2σ`, `±3σ` — the RTH-session VWAP and its volume-weighted
  standard-deviation bands, captured at the RTH **close** and projected as fixed
  levels through the next session (HLC3 source).
- Built from RTH bars only (the overnight is ignored), so it complements an
  ETH/full-day VWAP rather than duplicating it.
- Has its own selectable color and is **excluded from level merging**, so it
  stays visually distinct from the key levels.

## Notes

- **Intraday charts only** for the NY/RTH open, Initial Balance, and pRTH VWAP
  (session/volume derived). Day/Week/Month and H4 levels work on any timeframe.
- pRTH VWAP needs an instrument with **real volume** (futures are fine; cash
  indices with no volume won't compute it). It's calculated on the chart's
  timeframe, so the exact value shifts slightly between resolutions.
- Day/Week/Month and ADR levels follow the symbol's session setting (ETH vs RTH)
  on your chart, so set the chart session to match the ranges you want.
- The countdown uses `lookahead_on` on `time_close` — the documented, safe way
  to read the current bar's close time for a countdown (no price lookahead).

## File

- `KeyLevelsSuiteV1.pine`

## Usage

1. Open the TradingView Pine Editor.
2. Paste the contents of `KeyLevelsSuiteV1.pine`.
3. Save and add to chart.
4. Toggle modules in `Controls`, then tune each level group, `Initial Balance`,
   `ADR Projection`, `Appearance`, and `Colors` in settings.
