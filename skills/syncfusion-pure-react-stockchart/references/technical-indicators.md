# Technical Indicators Reference

Technical indicators are calculated from the primary (first) series of the Stock Chart. Declare them with `StockChartIndicators` and `StockChartIndicator`, or let users add them from the toolbar Indicators menu. Each indicator type can appear once.

## Required component hierarchy

`StockChartIndicator` goes inside `StockChartIndicators`, and the group goes directly under `StockChart`.

```tsx
import {
  StockChart,
  StockChartIndicator,
  StockChartIndicators,
  StockChartSeries,
  StockChartSeriesCollection,
} from '@syncfusion/react-stockchart';
import type { JSX } from 'react';

interface Bar { date: Date; open: number; high: number; low: number; close: number; volume: number; }

const data: Bar[] = Array.from({ length: 120 }, (_: unknown, i: number): Bar => ({
  date: new Date(2025, 0, i + 1),
  open: 100 + i * 0.2, high: 104 + i * 0.2, low: 98 + i * 0.2, close: 102 + Math.sin(i / 5) * 4 + i * 0.2,
  volume: 1000 + i * 10,
}));

export default function App(): JSX.Element {
  return (
    <StockChart width="100%" height="560px">
      <StockChartSeriesCollection>
        <StockChartSeries type="Candle" dataSource={data} xField="date" open="open" high="high" low="low" close="close" volume="volume" />
      </StockChartSeriesCollection>
      <StockChartIndicators>
        <StockChartIndicator type="Sma" period={20} fill="#2563eb" />
        <StockChartIndicator type="Rsi" period={14} />
      </StockChartIndicators>
    </StockChart>
  );
}
```

`StockChartIndicator` without `type` is ignored. A second indicator of the same `type` is ignored (the first declaration wins).

## Indicator types

`StockChartIndicatorType` accepts exactly: `AccumulationDistribution`, `Atr`, `Ema`, `Sma`, `Tma`, `Momentum`, `Macd`, `Rsi`, `Stochastic`, `BollingerBands`.

| Type | Pane | Series drawn | Props it uses |
|---|---|---|---|
| `Sma` | Price (overlay) | SMA | `period`, `field`, `fill`, `width` |
| `Ema` | Price (overlay) | EMA | `period`, `field`, `fill`, `width` |
| `Tma` | Price (overlay) | TMA | `period`, `field`, `fill`, `width` |
| `BollingerBands` | Price (overlay) | middle, upper, lower | `period`, `standardDeviation`, `field`, `bandColor`, `upperLine`, `lowerLine`, `periodLine` |
| `Atr` | Separate | ATR | `period`, `fill`, `width` |
| `Rsi` | Separate | RSI | `period`, `field`, `overBought`, `overSold`, `showZones`, `upperLine`, `lowerLine`, `periodLine`, `fill` |
| `Momentum` | Separate | Momentum | `period`, `field`, `fill`, `width` (reference level 100) |
| `Stochastic` | Separate | %K, %D | `period`, `kPeriod`, `dPeriod`, `overBought`, `overSold`, `showZones`, `upperLine`, `lowerLine`, `periodLine` |
| `Macd` | Separate | MACD, Signal, Histogram | `fastPeriod`, `slowPeriod`, `period`, `macdType`, `macdLine`, `macdPositiveColor`, `macdNegativeColor` |
| `AccumulationDistribution` | Separate | A/D | `fill`, `width` (needs `volume`) |

Overlay indicators (`Sma`, `Ema`, `Tma`, `BollingerBands`) draw on the price pane. All other types get their own pane below the price pane, with their own axis. Pane height is shared: 25% for one pane, 20% each for two, and `floor(60 / count)` percent each for three or more.

## `StockChartIndicator` props

| Prop | Type | Default | Notes |
|---|---|---|---|
| `type` | `StockChartIndicatorType` | none (required in practice) | Indicator to draw. |
| `period` | `number` | `14` (`20` for `BollingerBands`) | Look-back period. For `Macd` it is the signal period. Rounded and clamped to at least 1. |
| `kPeriod` | `number` | `14` | Stochastic %K smoothing. |
| `dPeriod` | `number` | `3` | Stochastic %D smoothing. |
| `fastPeriod` | `number` | `26` | MACD long EMA period. |
| `slowPeriod` | `number` | `12` | MACD short EMA period. |
| `overBought` | `number` | `80` | Upper threshold of `Rsi` and `Stochastic`. |
| `overSold` | `number` | `20` | Lower threshold of `Rsi` and `Stochastic`. |
| `standardDeviation` | `number` | `2` | Band multiplier of `BollingerBands`. |
| `macdType` | `StockChartMacdType` | `'Both'` | `'Line'`, `'Histogram'` or `'Both'`. |
| `bandColor` | `string` | `'rgba(211,211,211,0.25)'` | Fill of the Bollinger range area. |
| `showZones` | `boolean` | `true` | Over-bought and over-sold zones. |
| `field` | `StockChartFinancialField` | `'Close'` | `'Open'`, `'High'`, `'Low'` or `'Close'` used as the input price. |
| `fill` | `string` | `''` | Line color. Empty uses the theme color. |
| `width` | `number` | `1` | Line width in pixels. |
| `upperLine` | `StockChartBorderProps` | `{ color: '#000', width: 1, dashArray: '' }` per source JSDoc | Upper threshold line style. |
| `lowerLine` | `StockChartBorderProps` | same as `upperLine` | Lower threshold line style. |
| `periodLine` | `StockChartBorderProps` | same as `upperLine` | Center or signal line style. |
| `macdLine` | `StockChartBorderProps` | `{ color: '#ff9933', width: 2 }` | MACD line style. |
| `macdPositiveColor` | `string` | `'#2ecd71'` | Positive histogram bars. |
| `macdNegativeColor` | `string` | `'#e74c3d'` | Negative histogram bars. |
| `accessibility` | `StockChartAccessibilityProps` | `{ ariaLabel: '', focusable: true, tabIndex: 0, role: '' }` | `ariaLabel`, `role`, `focusable`, `tabIndex`. |

`StockChartBorderProps` has `color`, `width` and `dashArray`. The JSDoc of `upperLine`, `lowerLine` and `periodLine` also lists `type` and `length` in the default object, but `StockChartBorderProps` does not declare them. Use only `color`, `width` and `dashArray`.

The MACD defaults are as documented: `fastPeriod` 26 is the long EMA and `slowPeriod` 12 is the short EMA. The chart requires `slowPeriod <= fastPeriod`; otherwise the MACD outputs stay empty.

## Calculation notes

These come from `StockChartIndicatorMath.ts`. Values before the warm-up period are `null` and are not drawn.

| Indicator | Calculation |
|---|---|
| `Sma` | Rolling mean of the `field` over `period` bars. First value at bar `period`. |
| `Ema` | Seeded with the SMA of the first `period` bars, then `(price - previous) * 2 / (period + 1) + previous`. |
| `Tma` | Average of the last `period` SMA values. Early SMA values use the bars available so far. |
| `BollingerBands` | Middle is the SMA. Upper and lower are `middle ± standardDeviation * σ` where σ is the population deviation over the window. |
| `Atr` | True range is `max(high - low, \|high - previous close\|, \|low - previous close\|)`. Wilder smoothing after the first `period` bars. Needs more than `period` bars. |
| `Rsi` | Wilder-smoothed gains and losses. First value at index `period`. A flat window with no loss gives 100, or 50 if there was no gain either. Levels are `overSold` and `overBought`. |
| `Momentum` | `close / close[period bars ago] * 100`. Reference level is 100. |
| `Stochastic` | Raw value is `(close - lowestLow) / (highestHigh - lowestLow) * 100` over `period` bars, with 50 for a flat window. %K averages the raw values over `kPeriod`, %D averages %K over `dPeriod`. Both are rounded to 2 decimals. Needs at least `period + kPeriod` bars. |
| `Macd` | MACD is `EMA(slowPeriod) - EMA(fastPeriod)` per the source expression, signal is an EMA of the MACD line over `period`, histogram is MACD minus signal. Needs more than `fastPeriod + period` bars. Reference level is 0. |
| `AccumulationDistribution` | Running sum of `((close - low) - (high - close)) / (high - low) * volume`. Values appear only when the data has more bars than `period` (14 by default). |

`Atr`, `Stochastic` and `AccumulationDistribution` use high, low and close of each bar, so `field` has no effect on them. Short data sets produce no output for the indicators with a minimum bar count.

## Toolbar indicator menu

The top toolbar has an Indicators menu with checkboxes, grouped as "Overlays" (`Sma`, `Ema`, `Tma`, `BollingerBands`) and "Separate panes" (the rest), plus "Remove all indicators". The button shows the active count.

| Control | Prop | Default |
|---|---|---|
| Show the menu | `StockChartToolbarSettings.enableIndicatorSelector` | `true` |
| Types offered | `StockChartToolbarSettings.indicatorTypes` | all ten types |
| Show the toolbar | `StockChartToolbarSettings.enable` | `true` |

```tsx
<StockChartToolbarSettings indicatorTypes={['Sma', 'Ema', 'Rsi', 'Macd']} />
```

## Add and remove events

The root `indicatorChange` event fires when the toolbar adds or removes an indicator, and once per indicator when "Remove all indicators" runs.

| Arg field | Type | Notes |
|---|---|---|
| `name` | `'indicatorChange'` | |
| `cancel` | `boolean` | Set to `true` to reject the change. |
| `action` | `'Add' \| 'Remove'` | `StockChartIndicatorChangeAction`. |
| `indicator` | `StockChartIndicatorType` | Indicator being added or removed. |
| `indicators` | `StockChartIndicatorType[]` | List that will be active after the change. You may edit it. |

### Controlled and uncontrolled behavior

- Without a `StockChartIndicators` group, the toolbar manages the active list itself.
- With a `StockChartIndicators` group (even an empty one), the declared children are the active list. A toolbar action does not change the chart; it only raises `indicatorChange`. Apply `args.indicators` to your state to accept it.

```tsx
import { useState, type JSX } from 'react';
import {
  StockChart, StockChartIndicator, StockChartIndicators, StockChartSeries, StockChartSeriesCollection,
  type StockChartIndicatorChangeEvent, type StockChartIndicatorType,
} from '@syncfusion/react-stockchart';

export function Controlled({ data }: { data: object[] }): JSX.Element {
  const [types, setTypes] = useState<StockChartIndicatorType[]>(['Ema']);
  return (
    <StockChart height="560px" indicatorChange={(args: StockChartIndicatorChangeEvent): void => setTypes(args.indicators)}>
      <StockChartSeriesCollection>
        <StockChartSeries type="Candle" dataSource={data} xField="date" open="open" high="high" low="low" close="close" volume="volume" />
      </StockChartSeriesCollection>
      <StockChartIndicators>
        {types.map((t: StockChartIndicatorType): JSX.Element => <StockChartIndicator key={t} type={t} />)}
      </StockChartIndicators>
    </StockChart>
  );
}
```

## Gradients on indicators

A `StockChartLinearGradient` or `StockChartRadialGradient` can be a child of `StockChartIndicator`. It holds `StockChartGradientColorStop` children. See [chart-elements.md](chart-elements.md#gradients).

```tsx
<StockChartIndicator type="BollingerBands" period={20} standardDeviation={2}>
  <StockChartLinearGradient x1={0} y1={0} x2={0} y2={1}>
    <StockChartGradientColorStop offset={0} color="#2563eb" opacity={0.6} />
    <StockChartGradientColorStop offset={100} color="#2563eb" opacity={0.1} />
  </StockChartLinearGradient>
</StockChartIndicator>
```

## Examples

MACD with histogram only and custom colors:

```tsx
<StockChartIndicators>
  <StockChartIndicator type="Macd" fastPeriod={26} slowPeriod={12} period={9} macdType="Histogram"
    macdPositiveColor="#16a34a" macdNegativeColor="#dc2626" />
</StockChartIndicators>
```

Stochastic with custom thresholds and threshold line styles:

```tsx
<StockChartIndicator type="Stochastic" period={14} kPeriod={3} dPeriod={3} overBought={75} overSold={25}
  upperLine={{ color: '#dc2626', width: 1, dashArray: '4,3' }} lowerLine={{ color: '#16a34a', width: 1, dashArray: '4,3' }} />
```

## Common mistakes

- Declaring two indicators of the same `type`. Only the first is used.
- Omitting `type`. The indicator is ignored.
- Expecting `StockChartIndicator` to take a data source. Indicators always read the primary series; the legend, tooltip and panes use the same values.
- Declaring a `StockChartIndicators` group and then expecting the toolbar to add indicators without updating state.
- Setting `slowPeriod` greater than `fastPeriod` for `Macd`. Nothing is drawn.
- Expecting `AccumulationDistribution` to work without a `volume` field on the series.
- Using indicator names from other packages (`ChartIndicator`, `StockChartIndicatorCollection`). Use `StockChartIndicators`.

## See also

- [trendlines.md](trendlines.md)
- [legend-and-data-table.md](legend-and-data-table.md) for indicator entries in the legend
- [chart-elements.md](chart-elements.md)
