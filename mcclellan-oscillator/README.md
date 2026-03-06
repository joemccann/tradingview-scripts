# McClellan Oscillator

The McClellan Oscillator is a market breadth indicator developed by Sherman and Marian McClellan in 1969. It measures the difference between a 19-day and 39-day exponential moving average (EMA) of advancing minus declining stocks on an exchange. A positive reading indicates bullish momentum (more stocks advancing than declining), while a negative reading signals bearish sentiment. Readings above +70 suggest overbought conditions, and readings below -70 indicate oversold conditions. It is commonly used for short-term and intermediate-term market timing and can highlight shifts in market momentum not visible from price movements alone.

## Files

- `mcclellan_oscillator.pine` — Main indicator (Pine Script v6)
- `mcclellan_oscillator_test.pine` — Validation test suite (Pine Script v6)

## Usage

1. Open TradingView and navigate to the Pine Editor
2. Copy the contents of `mcclellan_oscillator.pine` into the editor
3. Click **Add to Chart**
4. Apply to any chart — breadth data is fetched independently via `request.security()`

### Configuration

- **Exchange**: NYSE (default) or NASDAQ, with custom ticker override
- **Ratio-Adjusted**: Normalizes net advances as a percentage of total issues (recommended)
- **Data Timeframe**: Defaults to Daily — the standard for breadth data
- **Fast/Slow EMA**: 19/39 periods (matching the original 10%/5% smoothing constants)
- **Signal Line**: 9-period EMA of the oscillator with MACD-style histogram
- **Levels**: Overbought (±70) and extreme (±100) thresholds

### Chart Elements

- **Green/Red line** — McClellan Oscillator (green when positive, red when negative)
- **Orange line** — Signal line (9-period EMA of oscillator)
- **Histogram bars** — Difference between oscillator and signal line (4-state coloring: strong/weak bull/bear)
- **▲ Green triangle (bottom)** — Oscillator crossed above zero (bullish zero-line cross)
- **▼ Red triangle (top)** — Oscillator crossed below zero (bearish zero-line cross)
- **● Orange circle (bottom)** — Oscillator crossed above signal line (bullish signal cross)
- **● Orange circle (top)** — Oscillator crossed below signal line (bearish signal cross)
- **Dashed lines** — Overbought (+70) and Oversold (−70) thresholds
- **Dotted lines** — Extreme Overbought (+100) and Extreme Oversold (−100) thresholds
- **Background tint** — Highlights when oscillator enters extreme territory

A toggle-able legend is displayed in the bottom-left corner of the chart (Settings → Visual → Show Legend).

### Alerts

- Zero-line crossovers (bullish/bearish)
- Signal-line crossovers
- Overbought/oversold entries
- Breadth thrust detection

## Running Tests

1. Copy `mcclellan_oscillator_test.pine` into a separate Pine Editor tab
2. Add it to the same chart as the main indicator
3. A dashboard table appears in the top-right showing pass/fail results for 8 validation tests
4. The plot overlay compares the reference oscillator (solid blue) against a manual EMA calculation (orange circles) — they should track identically after the 100-bar warm-up period
