# Key Levels Suite v1 (Pine Script)

A futures-focused TradingView indicator that plots **confirmed-only** key levels —
no intraday repainting. Previous-period values are fully closed, and "open"
levels are fixed the moment their period begins.

## Levels

**Day**
- Day Open (Globex / chart daily open)
- NY / RTH Open (open of the `0930-1600` session)
- Previous Day High / Low
- Previous Day Close
- Previous Day EQ (midpoint) *(optional)*
- Previous Day Open *(optional)*

**H4**
- H4 Open (current 4H bar, fixed at bar start)
- Previous H4 High / Low
- Previous H4 Close
- Previous H4 EQ *(optional)*
- H4 close countdown (top-right)

Levels render as short line + label markers off the right edge of the last bar,
with optional merging of near-duplicate levels.

## Notes

- **Intraday charts only** for the NY/RTH open (it's derived from the session).
  Daily and H4 levels work on any timeframe.
- Daily High/Low/Close follow the symbol's session setting (ETH vs RTH) on your
  chart, so set the chart session to match the prev-day levels you want.
- The countdown uses `lookahead_on` on `time_close` — the documented, safe way
  to read the current bar's close time for a countdown (no price lookahead).

## File

- `KeyLevelsSuiteV1.pine`

## Usage

1. Open the TradingView Pine Editor.
2. Paste the contents of `KeyLevelsSuiteV1.pine`.
3. Save and add to chart.
4. Tune `Day Levels`, `H4 Levels`, `Appearance`, and `Colors` in settings.
