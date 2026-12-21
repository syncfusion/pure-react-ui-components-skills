---
name: syncfusion-pure-react-stockchart
description: Build interactive financial charts with the Syncfusion Pure React package @syncfusion/react-stockchart (StockChart, PeriodSelector, DrawingTool). Covers candle, hilo, hilo-open-close, line and spline financial series, volume, technical indicators (SMA, EMA, TMA, MACD, RSI, Stochastic, Bollinger Bands, ATR, Momentum, Accumulation Distribution), trendlines, period selector, range navigator, top toolbar, legend, data table, crosshair, tooltip, zoom/pan, drawing tools (trend lines, Fibonacci, channels, shapes, annotations), event markers, local/remote data binding, live updating feeds, accessibility and keyboard navigation, theming, RTL/localization, and image/PDF/Excel/CSV export and print. Use whenever the user mentions Syncfusion stock chart, @syncfusion/react-stockchart, StockChart, financial/candlestick charts in React, technical analysis, or chart drawing tools.
metadata:
  author: "Syncfusion Inc"
  version: "36.1.28"
---

# React Stock Chart Implementation Skill

**Build interactive, production-grade React financial charts with Syncfusion components.**

This skill is a routing hub for stock chart implementation: setup, the component model, series and data, indicators and trendlines, period and range controls, drawing tools, interactivity, accessibility, styling, live data, export, and troubleshooting. Read only the references the current request needs; detailed patterns, API shape, and validation rules live in those references.

## Scope Covered by This Skill

This skill is aligned to the features implemented in the `@syncfusion/react-stockchart` source (`src/stock-chart`, `src/period-selector`, `src/drawing-tool`):

- Getting started, component model, root props and ref API, events
- Financial series: Candle, Hilo, HiloOpenClose, Line, Spline; volume; bull/bear colors; multiple series
- Local and remote (`DataManager`) data binding, live and streaming updates, large-data performance
- Axes: date-time, numeric, category, logarithmic; price scale modes (Regular, Percentage, Logarithmic); multiple axes; strip lines
- Ten technical indicators and seven trendline types, including gradients on indicators and trendlines
- Period selector (inside `StockChart` and standalone `PeriodSelector`), Range Navigator, top toolbar and its menus, date range picker
- Legend (compact and detailed, pinning), data table (sort, filter, search, export)
- Tooltip, crosshair, zoom and pan, highlight, point selection, data labels, markers, series labels, last value labels, annotations, event markers
- Drawing tools: 82 drawing types, magnet and snapping, undo/redo, persistence, standalone `DrawingTool`, programmatic drawing helpers
- Themes, layout, accessibility, keyboard navigation, globalization, RTL
- PNG/JPEG/SVG/PDF image export, XLSX/CSV data export, printing

When a request maps to one of those areas, prefer the corresponding reference and the package-provided component hierarchy over custom drawing logic.

---

## Quick Start

### Install Dependencies

```bash
npm install @syncfusion/react-stockchart @syncfusion/react-base
```

### Import CSS

```tsx
import "@syncfusion/react-base/styles/material.css";
```

### Create a Stock Chart

```tsx
import {
  StockChart,
  StockChartSeriesCollection,
  StockChartSeries,
} from "@syncfusion/react-stockchart";

const data = [
  { date: new Date(2024, 0, 2), open: 185.2, high: 188.4, low: 184.1, close: 187.6, volume: 51200000 },
  { date: new Date(2024, 0, 3), open: 187.6, high: 189.9, low: 186.3, close: 188.2, volume: 47800000 },
];

export default function App() {
  return (
    <StockChart width="100%" height="600px">
      <StockChartSeriesCollection>
        <StockChartSeries
          name="Price"
          type="Candle"
          dataSource={data}
          xField="date"
          open="open"
          high="high"
          low="low"
          close="close"
          volume="volume"
        />
      </StockChartSeriesCollection>
    </StockChart>
  );
}
```

The first `StockChartSeries` is the primary series. The Range Navigator, toolbar, legend, and drawing tools are on by default. Do not build candles, indicators, or period buttons with SVG, Canvas, or manual math.

Full setup walkthrough, period buttons, and the built-in surfaces: [getting-started.md](./references/getting-started.md).

---

## Reference Routing

| Request topic | Read first |
| --- | --- |
| Setup, basic stock chart | [getting-started.md](./references/getting-started.md) |
| Component model, hierarchy, supported vs unsupported | [overview.md](./references/overview.md) |
| Every root prop, ref API, enum literals | [stockchart-props.md](./references/stockchart-props.md) |
| Series types, volume, colors, comparison series | [series-types.md](./references/series-types.md) |
| Data binding (local, React state, `DataManager`, dates) | [data-binding.md](./references/data-binding.md) |
| Live feeds, streaming ticks, performance | [real-time-data.md](./references/real-time-data.md) |
| Axes, scale modes, labels, strip lines, multiple axes | [axes.md](./references/axes.md) |
| SMA, EMA, MACD, RSI, Bollinger Bands, and other indicators | [technical-indicators.md](./references/technical-indicators.md) |
| Trendlines (linear, polynomial, moving average, ...) | [trendlines.md](./references/trendlines.md) |
| Titles, annotations, labels, markers, gradients, event markers | [chart-elements.md](./references/chart-elements.md) |
| Legend and data table | [legend-and-data-table.md](./references/legend-and-data-table.md) |
| Tooltip, crosshair, zoom, pan, highlight, point selection | [interactivity.md](./references/interactivity.md) |
| Top toolbar and menus | [toolbar.md](./references/toolbar.md) |
| Range Navigator | [range-navigator.md](./references/range-navigator.md) |
| Period buttons, standalone `PeriodSelector` | [period-selector.md](./references/period-selector.md) |
| Drawing tools (index) | [drawing-tool.md](./references/drawing-tool.md) |
| Drawing tool catalog, model helpers, persistence | [tool-catalog.md](./references/drawing-tool/tool-catalog.md), [model-and-helpers.md](./references/drawing-tool/model-and-helpers.md), [persistence-and-state.md](./references/drawing-tool/persistence-and-state.md) |
| Event callback props and signatures | [events.md](./references/events.md) |
| Themes, palettes, visual customization | [styling-and-theming.md](./references/styling-and-theming.md) |
| Sizing, responsive layout, panes | [layout-and-sizing.md](./references/layout-and-sizing.md) |
| Print, image/PDF export, Excel/CSV export | [print-and-export.md](./references/print-and-export.md) |
| Localization, RTL | [globalization-and-rtl.md](./references/globalization-and-rtl.md) |
| WCAG/ARIA, screen readers, focus | [accessibility.md](./references/accessibility.md) |
| Keyboard behavior | [keyboard-navigation.md](./references/keyboard-navigation.md) |
| Controlled range, composition, large data, testing | [advanced-patterns.md](./references/advanced-patterns.md) |
| Errors, nothing renders, diagnostics | [troubleshooting.md](./references/troubleshooting.md) |
| Register a license key | [registering-license-keys.md](./references/registering-license-keys.md) |

When a routed reference is an index, read only the linked nested reference matching the requested feature. Do not load unrelated references.

---

## Feature Selector by Use Case

| Use case | Use | Why |
| --- | --- | --- |
| OHLC price action | `Candle` series | Shows open, high, low, close with bull/bear color |
| Range of prices without body | `Hilo`, `HiloOpenClose` | Compact high/low (and open/close ticks) |
| Closing price trend | `Line`, `Spline` | Uses the close field |
| Momentum and overbought/oversold | `Rsi`, `Stochastic`, `Macd`, `Momentum` indicators | Separate-pane oscillators |
| Trend and smoothing | `Sma`, `Ema`, `Tma`, `BollingerBands` indicators | Drawn on the price pane |
| Volatility, volume flow | `Atr`, `AccumulationDistribution` indicators | Separate pane |
| Regression or forecast | Trendline (`Linear`, `Polynomial`, ...) | Fits the primary series |
| Fixed windows (1M, YTD, All) | `StockChartPeriods` | Period buttons drive the visible range |
| Manual chart analysis | Drawing tools | Trend lines, Fibonacci, channels, shapes |
| Column, bar, area, pie, scatter | Not a stock chart | Use `@syncfusion/react-charts` |

The exhaustive list of supported literals lives in [stockchart-props.md](./references/stockchart-props.md); series, indicator, and trendline specifics live in their own references.

---

## Verified Implementation Rules

These rules are enforced across every reference. Conform to them when generating code.

- Use the exact component names exported by `@syncfusion/react-stockchart`. Do not use `Chart`, `ChartSeries`, or other `Chart*` components from `@syncfusion/react-charts` inside `StockChart`.
- Always structure the series as `StockChart > StockChartSeriesCollection > StockChartSeries`. The first series is the primary series; indicators, trendlines, the navigator, and periods work from it.
- Map price fields with `xField`, `open`, `high`, `low`, `close`, and `volume`. `StockChartSeries` has no `yField`. `StockChartSeriesType` is limited to `Line`, `Spline`, `Hilo`, `HiloOpenClose`, and `Candle`.
- StockChart event props have no `on` prefix: `mouseMove`, `mouseClick`, `pointClick`, `zooming`, `zoomComplete`, `rangeChange`, `periodChange`, `seriesTypeChange`, `trendlineChange`, `indicatorChange`, `drawingStart`, `drawingChange`, `drawingComplete`, `drawingSelect`, `drawingRemove`, `resized`, `pointSelect`, `legendPinChange`, `tooltipRender`, `sharedTooltipRender`. Type handlers with the exported event types (`StockChartRangeChangeEvent`, `StockChartPeriodChangeEvent`, and so on).
- Declare chart elements as children of `StockChart`: titles, axes, indicators, annotations, crosshair, tooltip, zoom settings, highlight. Configure built-in surfaces (toolbar, Range Navigator, drawing tools, legend, data table, tooltip) through the `StockChart*Settings` children.
- Place axis configuration (`StockChartAxisLabel`, `StockChartAxisTitle`, `StockChartMajorGridLines`, `StockChartMinorGridLines`, `StockChartMajorTickLines`, `StockChartMinorTickLines`, `StockChartStripLines`) inside `StockChartPrimaryXAxis` / `StockChartPrimaryYAxis` / `StockChartAxis`.
- Define extra axes with `StockChartAxes` > `StockChartAxis`, give each a unique `name`, and map a series with `xAxisName` / `yAxisName`.
- Nest `StockChartDataLabel` inside `StockChartMarker`; nest `StockChartTrendline` inside `StockChartTrendlines`; gradients (`StockChartLinearGradient` / `StockChartRadialGradient` with `StockChartGradientColorStop`) go inside the series, marker, trendline, indicator, or tooltip they style.
- Declare each indicator `type` at most once, and each singleton child (title, crosshair, tooltip, zoom settings) at most once. Duplicates are ignored without an error.
- Export with the ref: `ref.current?.export(type, fileName, orientation?, header?, footer?)` where `type` is `PNG`, `JPEG`, `JPG`, `SVG`, `PDF`, `XLSX`, or `CSV`; print with `ref.current?.print()`.
- Keep the data array reference stable (`useMemo`, state, or module scope) and sorted ascending by date; use new array references when updating React state.
- Get locale and RTL from `Provider` in `@syncfusion/react-base` (`locale`, `dir="rtl"`); the `locale` prop sets the chart locale.
- Before finalizing any generated sample, verify every imported symbol is used, every component is exported by `@syncfusion/react-stockchart`, and the tree matches the verified parent/child hierarchy.

---

## Workflow

1. **Confirm it is a stock chart** — Financial OHLC/price data over time. For other chart types use `@syncfusion/react-charts`. See [overview.md](./references/overview.md).
2. **Prepare data** — Array of objects with a `Date` field and `open/high/low/close(/volume)` numbers, sorted ascending. See [data-binding.md](./references/data-binding.md).
3. **Create a basic chart** — Use the template in [getting-started.md](./references/getting-started.md); choose a series type from [series-types.md](./references/series-types.md).
4. **Add analysis** — Indicators, trendlines, periods, navigator, toolbar, drawings per their references; wire events per [events.md](./references/events.md).
5. **Add interactivity** — Tooltip, crosshair, zoom, selection per [interactivity.md](./references/interactivity.md).
6. **Style and theme** — Theme, colors, and sizing per [styling-and-theming.md](./references/styling-and-theming.md) and [layout-and-sizing.md](./references/layout-and-sizing.md).
7. **Accessibility** — `accessibility` prop, focus outline, keyboard support per [accessibility.md](./references/accessibility.md) and [keyboard-navigation.md](./references/keyboard-navigation.md); locales and RTL via [globalization-and-rtl.md](./references/globalization-and-rtl.md).
8. **Optimize for live or large data** — [real-time-data.md](./references/real-time-data.md) and [advanced-patterns.md](./references/advanced-patterns.md).
9. **Export and ship** — [print-and-export.md](./references/print-and-export.md); when something breaks, walk [troubleshooting.md](./references/troubleshooting.md).

---

## Validation Checklist for Generated Samples

- Use package-exported components only; do not invent custom SVG or HTML chart primitives.
- Use `StockChart`, not `Chart`, for candlestick/financial requests; use `Chart` / `PieChart` from `@syncfusion/react-charts` only for non-financial chart types.
- Bind data on `StockChartSeries.dataSource` with `xField`, `open`, `high`, `low`, `close`, and `volume` matching the data keys.
- Avoid manual geometry, indicator math, or coordinate calculations when the package supports the feature.
- Keep component nesting declarative and consistent with [overview.md](./references/overview.md).
- Match props, event names, and enum literals to the documented API shape; do not carry over `Chart` props (`onPointClick`, `yField`, `ChartTooltip`).
- Keep the sample minimal for basic requests; expand only when the user asks for more features.

---

## Best Practices Checklist

- Base theme CSS imported (`@syncfusion/react-base/styles/material.css`) and `theme` prop in the same family
- Chart has an explicit `height` or a fixed-height container
- Data sorted ascending, `Date` objects in `xField`, stable array reference
- Live feeds bounded and updates batched; animation off for very large or fast-updating data
- Tooltip, crosshair, legend, keyboard navigation, and color contrast (WCAG AA) verified
- Error handling around remote data; production license key configured

---

## When to Use Each Reference

| Stage | Read |
| --- | --- |
| Just starting | `getting-started.md` + `overview.md` |
| Binding data | `data-binding.md` + `series-types.md` |
| Technical analysis | `technical-indicators.md` + `trendlines.md` + `drawing-tool.md` |
| Controls (periods, range, toolbar) | `period-selector.md` + `range-navigator.md` + `toolbar.md` |
| Making it interactive | `interactivity.md` + `events.md` |
| Styling and layout | `styling-and-theming.md` + `layout-and-sizing.md` |
| Accessibility | `accessibility.md` + `keyboard-navigation.md` |
| Performance issues | `real-time-data.md` + `advanced-patterns.md` |
| Something broken | `troubleshooting.md` |
| Localization / RTL | `globalization-and-rtl.md` |
| Print or export | `print-and-export.md` |
| Register a license key | `registering-license-keys.md` |

---
