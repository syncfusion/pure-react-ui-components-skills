# Trendlines Reference

A trendline fits a model to a series, smooths short-term movement, or extends the fit past the data. In the Stock Chart, trendlines are declared on a series with `StockChartTrendlines` and `StockChartTrendline`, or chosen by the user from the toolbar Trendline menu.

## Required component hierarchy

Place `StockChartTrendline` inside `StockChartTrendlines`, and place that group inside the owning `StockChartSeries`.

```tsx
import {
  StockChart,
  StockChartSeries,
  StockChartSeriesCollection,
  StockChartTrendline,
  StockChartTrendlines,
} from '@syncfusion/react-stockchart';
import type { JSX } from 'react';

interface Bar { date: Date; open: number; high: number; low: number; close: number; volume: number; }

const data: Bar[] = Array.from({ length: 90 }, (_: unknown, i: number): Bar => ({
  date: new Date(2025, 0, i + 1),
  open: 100 + i * 0.3, high: 105 + i * 0.3, low: 97 + i * 0.3, close: 102 + Math.sin(i / 6) * 3 + i * 0.3,
  volume: 2000 + i * 5,
}));

export default function App(): JSX.Element {
  return (
    <StockChart width="100%" height="520px">
      <StockChartSeriesCollection>
        <StockChartSeries type="Candle" dataSource={data} xField="date" open="open" high="high" low="low" close="close" volume="volume">
          <StockChartTrendlines>
            <StockChartTrendline type="Linear" name="Linear trend" forwardForecast={5} />
          </StockChartTrendlines>
        </StockChartSeries>
      </StockChartSeriesCollection>
    </StockChart>
  );
}
```

Do not place `StockChartTrendline` directly under `StockChart` or `StockChartSeries` without the `StockChartTrendlines` group. Do not use `ChartTrendline` or `ChartTrendlineCollection` from the Chart package.

## Trendline types

`StockChartTrendlineType` accepts exactly: `None`, `Linear`, `Exponential`, `Logarithmic`, `Polynomial`, `Power`, `MovingAverage`. The default of `StockChartTrendline.type` is `'Linear'`. `None` hides the trendline (`visible` defaults to `false` for `None`).

The trendline is calculated for the series it is declared on. The toolbar menu always works on the first (primary) series.

## `StockChartTrendline` props

| Prop | Type | Default | Notes |
|---|---|---|---|
| `type` | `StockChartTrendlineType` | `'Linear'` | Fit model. |
| `name` | `string` | `''` | Name shown in the tooltip and legend. |
| `period` | `number` | `2` | Points per average. Used by `MovingAverage`. |
| `polynomialOrder` | `number` | `2` | Degree for `Polynomial`. |
| `forwardForecast` | `number` | `0` | Source-point intervals to extend after the last point. |
| `backwardForecast` | `number` | `0` | Source-point intervals to extend before the first point. |
| `intercept` | `number` | `null` | Fixed Y-intercept for `Linear`. |
| `stroke` | `string` | `''` | Line color. Empty uses the theme trendline color. |
| `width` | `number` | `2` | Line width in pixels. |
| `dashArray` | `string` | `''` | Dash pattern, for example `'5,3'`. |
| `opacity` | `number` | `1` | `0` to `1`. |
| `visible` | `boolean` | `true`, except `false` when `type` is `'None'` | |
| `enableTooltip` | `boolean` | `true` | Whether the trendline adds a tooltip entry. |
| `animation` | `StockChartAnimationProps` | `{ enable: true, duration: 1000, delay: 0 }` | |
| `legendShape` | `StockChartTrendlineLegendShape` | `'SeriesType'` | Legend marker shape. |
| `accessibility` | `StockChartAccessibilityProps` | `{ ariaLabel: '', focusable: true, tabIndex: 0, role: '' }` | |

`StockChartTrendlineLegendShape` values: `Circle`, `Rectangle`, `Triangle`, `Diamond`, `Cross`, `HorizontalLine`, `VerticalLine`, `Pentagon`, `InvertedTriangle`, `SeriesType`, `Image`.

Props left unset keep the defaults of the underlying chart. Use `stroke` for the color; there is no `fill` or `color` prop on a trendline.

## Types and the props they use

| Type | Props that matter |
|---|---|
| `Linear` | `intercept`, `forwardForecast`, `backwardForecast` |
| `Exponential` | `forwardForecast`, `backwardForecast` |
| `Logarithmic` | `forwardForecast`, `backwardForecast` |
| `Polynomial` | `polynomialOrder`, `forwardForecast`, `backwardForecast` |
| `Power` | `forwardForecast`, `backwardForecast` |
| `MovingAverage` | `period` |

`Power` is drawn by the Stock Chart itself, not by the underlying chart. It fits against the bar ordinal and draws a curve of at most 256 points, because a fit on epoch-millisecond x values overflows on short (intraday) ranges. For a declared `Power` trendline the Stock Chart uses `name`, `stroke`, `width` and `visible`. Other props such as `forwardForecast`, `dashArray` and `opacity` are not applied to the drawn `Power` curve, and it adds no tooltip entry.

## Styling

```tsx
<StockChartTrendlines>
  <StockChartTrendline type="Polynomial" polynomialOrder={3} name="Cubic fit" stroke="#9333ea" width={2}
    dashArray="6,4" opacity={0.9} legendShape="HorizontalLine" />
  <StockChartTrendline type="MovingAverage" period={10} name="10-bar average" stroke="#ea580c" />
</StockChartTrendlines>
```

Several trendlines can be declared in one group. A gradient (`StockChartLinearGradient` or `StockChartRadialGradient` with `StockChartGradientColorStop` children) can be a child of a trendline; see [chart-elements.md](chart-elements.md#gradients).

## Toolbar trendline menu

The toolbar has a Trendline menu with one radio item per type.

| Control | Prop | Default |
|---|---|---|
| Show the menu | `StockChartToolbarSettings.enableTrendlineSelector` | `true` |
| Types offered | `StockChartToolbarSettings.trendlineTypes` | `['None', 'Linear', 'Exponential', 'Logarithmic', 'Polynomial', 'Power', 'MovingAverage']` |

```tsx
<StockChartToolbarSettings trendlineTypes={['None', 'Linear', 'MovingAverage']} />
```

The toolbar starts with `None`. When the primary series declares a `StockChartTrendlines` group, the type of its first trendline is the controlled value, and the declared trendlines are drawn instead of the toolbar one. When no trendline is declared, the toolbar choice draws one trendline on the primary series with theme styling and a default name such as "Linear trendline" or "Moving Average".

The toolbar trendline uses the default `period` and `polynomialOrder` of the underlying chart; it has no forecast. Declare a `StockChartTrendline` to control those.

## Change events

The root `trendlineChange` event fires when the toolbar selects a different type.

| Arg field | Type | Notes |
|---|---|---|
| `name` | `'trendlineChange'` | |
| `cancel` | `boolean` | Set `true` to reject the change. |
| `previousType` | `StockChartTrendlineType` | Type before the change. |
| `type` | `StockChartTrendlineType` | Proposed type. |

```tsx
<StockChart
  trendlineChange={(args: StockChartTrendlineChangeEvent): void => {
    if (args.type === 'Power') { args.cancel = true; }
  }}
>
  {/* children */}
</StockChart>
```

Import the event type with `import type { StockChartTrendlineChangeEvent } from '@syncfusion/react-stockchart';`. The event does not fire when the same type is selected again.

## Limitations

- Trendlines require the series data to be raw; data aggregation (merged bars) is disabled while a trendline is active.
- There is no `ChartTrendlineCollection`, `ChartTrendline` or a `trendline` prop on the series. Use the group and child components above.
- `StockChartTrendlineType` includes `None`, which the Chart package's trendline type does not.

## Common mistakes

- Using `type="Moving Average"` or `"movingAverage"`. Use `MovingAverage`.
- Setting `polynomialOrder` on a type other than `Polynomial`; it has no effect.
- Setting `period` for `Linear` or `Exponential`; only `MovingAverage` uses it.
- Expecting the toolbar menu to restyle a declared trendline. The menu reads the declared first trendline's `type` as its value; declared trendlines keep their own props. If you need the menu to change a declared type, update it from `trendlineChange` (this follow-up behavior is inferred from `useControllable`, not tested here).
- Declaring the trendline on a non-primary series and expecting the toolbar to affect it.

## See also

- [technical-indicators.md](technical-indicators.md)
- [chart-elements.md](chart-elements.md)
- [legend-and-data-table.md](legend-and-data-table.md)
