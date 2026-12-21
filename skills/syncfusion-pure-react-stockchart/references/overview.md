# Stock Chart Overview

`@syncfusion/react-stockchart` is the Pure React financial chart package. It combines a financial Cartesian chart, a Range Navigator, a top toolbar, a period selector, technical indicators, trendlines, a legend, a data table, and a drawing tool layer behind one root component. This reference explains the component model so generated code uses the right components, the right nesting, and only supported features.

## Three entry points

| Entry point | Exports | Use it for |
| --- | --- | --- |
| Stock Chart | `StockChart`, `IStockChart`, all `StockChart*` children, `print`, `exportStockChart` | The full financial chart (almost every request) |
| Period selector | `PeriodSelector` | Period buttons rendered outside a `StockChart` |
| Drawing tool | `DrawingTool`, `DrawingToolbar`, `DrawingIcon`, plus the model, layout, history, snapping, and tool helpers | A reusable drawing layer; the same drawings are available inside `StockChart` through `StockChartDrawingToolSettings` |

All three are exported from the package root `@syncfusion/react-stockchart`.

## Declarative model

`StockChart` is configured by child components. The children render nothing themselves; they register their props with the root, which resolves them into one configuration. Consequences:

- Children must be rendered inside `StockChart` (directly or inside their documented parent). A child placed outside is not picked up.
- Singletons (one `StockChartTitle`, one `StockChartCrosshair`, one `StockChartTooltip`, one marker per series, and so on) use the first declaration if you declare two; the duplicate is ignored without a visible error.
- Only one indicator per `type` is used (`StockChartIndicator type="Sma"` twice keeps the first).
- Invalid declarations do not throw; the chart keeps rendering with what it could resolve. When an option "does nothing", check nesting and spelling first.

## Component hierarchy

```text
StockChart                                  root; props: size, theme, locale, symbol, events, ...
  StockChartSeriesCollection
    StockChartSeries                        first = primary financial series
      StockChartMarker
        StockChartDataLabel
        StockChartLinearGradient | StockChartRadialGradient
          StockChartGradientColorStop
      StockChartSeriesLabel
      StockChartLastValueLabel
      StockChartLinearGradient | StockChartRadialGradient
      StockChartTrendlines
        StockChartTrendline
          StockChartLinearGradient | StockChartRadialGradient
  StockChartPeriods
    StockChartPeriod
  StockChartTitle, StockChartSubtitle
  StockChartArea
  StockChartPrimaryXAxis, StockChartPrimaryYAxis
    StockChartAxisLabel, StockChartAxisTitle
    StockChartMajorGridLines, StockChartMinorGridLines
    StockChartMajorTickLines, StockChartMinorTickLines
    StockChartCrosshairTooltip
    StockChartStripLines > StockChartStripLine
  StockChartAxes
    StockChartAxis                          extra axes; same children as primary axes
  StockChartIndicators
    StockChartIndicator                     optional gradient child
  StockChartAnnotations
    StockChartAnnotation
  StockChartCrosshair
    StockChartCrosshairTooltip
  StockChartTooltip                         optional gradient child
  StockChartZoomSettings
  StockChartHighlight
  StockChartToolbarSettings
  StockChartRangeNavigatorSettings
  StockChartDrawingToolSettings
  StockChartDataTableSettings
  StockChartLegendSettings
  StockChartTooltipSettings
```

The exact accepted parent for each child is defined by the registration code in `src/stock-chart/hooks/resolveChartChildren.ts`. Confirm nesting there when in doubt. Names ending in `Settings` configure built-in surfaces; the rest declare chart elements.

## What each surface does

| Surface | Default | Configure with | Reference |
| --- | --- | --- | --- |
| Financial series | one primary series (type `Candle`) | `StockChartSeries` | [series-types.md](./series-types.md) |
| Volume | `volume` field of the series (default field name `'volume'`) | `StockChartSeries volume` | [series-types.md](./series-types.md) |
| Axes | date-time X, numeric price Y | `StockChartPrimaryXAxis`, `StockChartPrimaryYAxis`, `StockChartAxes` | [axes.md](./axes.md) |
| Period selector | default periods when none declared | `StockChartPeriods` | [period-selector.md](./period-selector.md) |
| Range Navigator | on | `StockChartRangeNavigatorSettings` | [range-navigator.md](./range-navigator.md) |
| Top toolbar | on | `StockChartToolbarSettings` | [toolbar.md](./toolbar.md) |
| Indicators | none until declared or picked from the toolbar | `StockChartIndicators` | [technical-indicators.md](./technical-indicators.md) |
| Trendlines | none until declared or picked from the toolbar | `StockChartTrendlines` | [trendlines.md](./trendlines.md) |
| Legend | on | `StockChartLegendSettings` | [legend-and-data-table.md](./legend-and-data-table.md) |
| Data table | opened from the toolbar | `StockChartDataTableSettings` | [legend-and-data-table.md](./legend-and-data-table.md) |
| Tooltip | off | `StockChartTooltip` / `StockChartTooltipSettings` | [interactivity.md](./interactivity.md) |
| Crosshair, zoom, highlight | see reference | `StockChartCrosshair`, `StockChartZoomSettings`, `StockChartHighlight` | [interactivity.md](./interactivity.md) |
| Drawing tools | on | `StockChartDrawingToolSettings` | [drawing-tool.md](./drawing-tool.md) |
| Titles, annotations, labels, markers, event markers | none | see reference | [chart-elements.md](./chart-elements.md) |
| Export and print | toolbar tools plus ref methods | `ref.export()`, `ref.print()` | [print-and-export.md](./print-and-export.md) |

## Supported versus not supported

`StockChart` is a financial chart, not a general Cartesian chart. Do not generate these, and tell the user the supported alternative.

| Request | Status | Alternative |
| --- | --- | --- |
| Column, bar, area, scatter, pie, donut, or other non-financial series on `StockChart` | Not supported: `StockChartSeriesType` is `Line`, `Spline`, `Hilo`, `HiloOpenClose`, `Candle` | Use `@syncfusion/react-charts` (`Chart`, `PieChart`) for those chart types |
| `ChartSeries`, `ChartPrimaryXAxis`, or other `Chart*` components inside `StockChart` | Not supported | Use the `StockChart*` equivalents |
| Chart-style `on*` event props (`onPointClick`, `onZoomEnd`) | Not supported | Use `pointClick`, `zoomComplete`, and the other names in [events.md](./events.md) |
| `yField` / `size` mappings | Not supported on `StockChartSeries` | Map `open`, `high`, `low`, `close`, `volume` |
| Indicator types outside the ten listed in `StockChartIndicatorType` | Not supported | See [technical-indicators.md](./technical-indicators.md) |
| Trendline types outside the seven in `StockChartTrendlineType` | Not supported | See [trendlines.md](./trendlines.md) |

## Dependency map

The package composes other Syncfusion Pure React packages: `@syncfusion/react-charts` (Cartesian rendering and shared event types such as `ChartMouseEvent`, `PointClickEvent`, `ZoomStartEvent`, `ZoomEndEvent`), `@syncfusion/react-rangenavigator`, `@syncfusion/react-buttons`, `@syncfusion/react-calendars` (date range picker), `@syncfusion/react-navigations`, `@syncfusion/react-data` (`DataManager`, `Query`), `@syncfusion/react-svg-tooltip`, and `@syncfusion/pdf-export` / `@syncfusion/excel-export` (export). Application code imports only from `@syncfusion/react-stockchart` unless the table in [getting-started.md](./getting-started.md) says otherwise.

## Choosing a reference

| Request | Read |
| --- | --- |
| First chart, setup | [getting-started.md](./getting-started.md) |
| Every root prop, ref API, enum values | [stockchart-props.md](./stockchart-props.md) |
| Data shape, remote data, live feed | [data-binding.md](./data-binding.md), [real-time-data.md](./real-time-data.md) |
| Indicators, trendlines | [technical-indicators.md](./technical-indicators.md), [trendlines.md](./trendlines.md) |
| Drawings | [drawing-tool.md](./drawing-tool.md) |

## See also

- [stockchart-props.md](./stockchart-props.md)
- [advanced-patterns.md](./advanced-patterns.md)
