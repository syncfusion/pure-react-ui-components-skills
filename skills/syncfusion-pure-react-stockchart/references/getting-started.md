# Getting Started Reference

Use this reference for the minimum Pure React Stock Chart setup. Start with one local OHLC data source and one `StockChartSeries`, confirm the chart renders, then add periods, the toolbar, indicators, trendlines, drawing tools, or events only as needed.

## Install packages

```bash
npm install @syncfusion/react-stockchart @syncfusion/react-base
```

`@syncfusion/react-stockchart` declares these runtime dependencies: `@syncfusion/react-base`, `@syncfusion/react-buttons`, `@syncfusion/react-calendars`, `@syncfusion/react-charts`, `@syncfusion/react-data`, `@syncfusion/react-navigations`, `@syncfusion/react-rangenavigator`, `@syncfusion/react-svg-tooltip`, `@syncfusion/pdf-export`, and `@syncfusion/excel-export`. A normal install pulls them in. Install `@syncfusion/react-data` explicitly only when the application imports `DataManager` or `Query` itself.

Do not mix `@syncfusion/react-stockchart` with the older `@syncfusion/ej2-react-charts` stock chart in the same sample.

## Import the theme stylesheet

The toolbar, period selector, date range picker, and menus reuse Syncfusion Pure React components, so import the base theme once in the application entry point or global stylesheet:

```tsx
import "@syncfusion/react-base/styles/material.css";
```

The chart colors themselves come from the `theme` prop (`Material`, `MaterialDark`, `Tailwind`, `TailwindDark`, `Bootstrap`, `BootstrapDark`). Keep the stylesheet and the `theme` prop in the same family. See [styling-and-theming.md](./styling-and-theming.md).

## Minimum stock chart

A stock chart needs `StockChart`, `StockChartSeriesCollection`, and at least one `StockChartSeries`. The first series is the primary financial series: the Range Navigator, trendlines, indicators, volume, and the period selector all work from it.

```tsx
import {
  StockChart,
  StockChartSeries,
  StockChartSeriesCollection,
} from "@syncfusion/react-stockchart";

const stockData = [
  { date: new Date(2024, 0, 2), open: 185.2, high: 188.4, low: 184.1, close: 187.6, volume: 51200000 },
  { date: new Date(2024, 0, 3), open: 187.6, high: 189.9, low: 186.3, close: 188.2, volume: 47800000 },
  { date: new Date(2024, 0, 4), open: 188.2, high: 190.1, low: 186.9, close: 187.1, volume: 49300000 },
  { date: new Date(2024, 0, 5), open: 187.1, high: 188.0, low: 184.8, close: 185.9, volume: 55100000 },
  { date: new Date(2024, 0, 8), open: 185.9, high: 189.2, low: 185.0, close: 188.8, volume: 46400000 },
];

export default function App() {
  return (
    <StockChart id="stockChart" width="100%" height="600px">
      <StockChartSeriesCollection>
        <StockChartSeries
          name="Price"
          type="Candle"
          dataSource={stockData}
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

Rules that apply to every first chart:

- Give the chart a height. `height="600px"` or a percentage inside a container with a fixed height. A chart with no height can render as empty space.
- Map fields to the data keys. `open`, `high`, `low`, `close`, and `volume` default to the field names `'open'`, `'high'`, `'low'`, `'close'`, and `'volume'`; `xField` has no default and must name the date field.
- Provide `Date` objects (or values that `new Date()` parses reliably) in `xField`, in ascending order.
- Keep the data array reference stable between renders (`useMemo` or module scope). A new array on every render makes the chart re-process the data.

## Add period buttons

`StockChartPeriods` and `StockChartPeriod` add the period selector (1M, 3M, YTD, All, and so on). This is the pattern used by the shipped Default sample.

```tsx
import {
  StockChart,
  StockChartPeriod,
  StockChartPeriods,
  StockChartSeries,
  StockChartSeriesCollection,
} from "@syncfusion/react-stockchart";

export function ChartWithPeriods({ data }: { data: Array<{ date: Date; open: number; high: number; low: number; close: number; volume: number }> }) {
  return (
    <StockChart id="stockChart" width="100%" height="600px">
      <StockChartSeriesCollection>
        <StockChartSeries name="Price" type="Candle" dataSource={data} xField="date"
          open="open" high="high" low="low" close="close" volume="volume" />
      </StockChartSeriesCollection>
      <StockChartPeriods>
        <StockChartPeriod text="1M" intervalType="Months" interval={1} />
        <StockChartPeriod text="3M" intervalType="Months" interval={3} />
        <StockChartPeriod text="6M" intervalType="Months" interval={6} />
        <StockChartPeriod text="YTD" intervalType="YTD" />
        <StockChartPeriod text="1Y" intervalType="Years" interval={1} />
        <StockChartPeriod text="All" intervalType="All" selected={true} />
      </StockChartPeriods>
    </StockChart>
  );
}
```

More on periods, the standalone `PeriodSelector`, and overflow modes: [period-selector.md](./period-selector.md).

## Built-in surfaces and how to configure them

The Range Navigator, the top toolbar, the legend, and the drawing tools are on by default (`enable: true` / `visible: true` in the package defaults). The `*Settings` children do not add these surfaces; they change them. Turn one off by declaring its settings child with `enable={false}` (`visible={false}` for the legend):

```tsx
import {
  StockChart,
  StockChartDrawingToolSettings,
  StockChartRangeNavigatorSettings,
  StockChartSeries,
  StockChartSeriesCollection,
  StockChartToolbarSettings,
} from "@syncfusion/react-stockchart";

<StockChart width="100%" height="600px">
  <StockChartSeriesCollection>
    <StockChartSeries type="Candle" dataSource={data} xField="date" open="open" high="high" low="low" close="close" volume="volume" />
  </StockChartSeriesCollection>
  <StockChartRangeNavigatorSettings height="70px" seriesType="Line" />
  <StockChartToolbarSettings enableExport={false} />
  <StockChartDrawingToolSettings enable={false} />
</StockChart>
```

The tooltip is the exception: `StockChartTooltipSettings` / `StockChartTooltip` defaults to `enable: false`, so declare it with `enable` to turn it on. Exact props: [range-navigator.md](./range-navigator.md), [toolbar.md](./toolbar.md), [drawing-tool.md](./drawing-tool.md), [legend-and-data-table.md](./legend-and-data-table.md), [interactivity.md](./interactivity.md).

## Imports and where each symbol comes from

| Need | Import from |
| --- | --- |
| `StockChart`, every `StockChart*` child, `PeriodSelector`, `DrawingTool`, event and enum types | `@syncfusion/react-stockchart` |
| `Provider` (locale, RTL), `registerLicense` | `@syncfusion/react-base` |
| `DataManager`, `Query` (remote data) | `@syncfusion/react-data` |
| `PdfPageOrientation` for PDF export | `@syncfusion/pdf-export` |

Also see [registering-license-keys.md](./registering-license-keys.md).

## Component families at a glance

| Family | Root | Purpose |
| --- | --- | --- |
| Stock Chart | `StockChart` | Financial series, indicators, trendlines, range navigator, toolbar, legend, data table, drawings |
| Period selector | `PeriodSelector` | Standalone period buttons for a custom layout (see [period-selector.md](./period-selector.md)) |
| Drawing tool | `DrawingTool`, `DrawingToolbar`, `DrawingIcon` | Standalone drawing layer and toolbar (see [drawing-tool.md](./drawing-tool.md)) |

Full hierarchy and what is not supported: [overview.md](./overview.md).

## Common mistakes

| Mistake | Fix |
| --- | --- |
| Using `Chart` / `ChartSeries` from `@syncfusion/react-charts` for a stock chart | Use `StockChart` / `StockChartSeries` from `@syncfusion/react-stockchart` |
| Using `yField` | Financial series use `open`, `high`, `low`, `close`, and `volume` field names; `yField` does not exist on `StockChartSeries` |
| Using `type="Column"`, `"Area"`, `"Pie"` | `StockChartSeriesType` supports only `Line`, `Spline`, `Hilo`, `HiloOpenClose`, `Candle` |
| Using `onPointClick`, `onZoomEnd`, `onClick` | StockChart event props have no `on` prefix: `pointClick`, `zoomComplete`, `mouseClick`, `rangeChange`, and so on. See [events.md](./events.md) |
| Passing date strings in unsorted order | Use `Date` objects sorted ascending |
| No `height` | Set `height` on `StockChart` or give its container a fixed height |

## See also

- [overview.md](./overview.md)
- [series-types.md](./series-types.md)
- [data-binding.md](./data-binding.md)
- [troubleshooting.md](./troubleshooting.md)
