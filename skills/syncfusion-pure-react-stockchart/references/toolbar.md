# Toolbar Reference

`StockChart` renders a top toolbar with the period selector, date range picker, series type, trendline and indicator menus, export/print and a data table button. Configure it with `StockChartToolbarSettings`, a settings component placed directly inside `StockChart`. It renders nothing itself.

## Basic usage

```tsx
import {
  StockChart,
  StockChartSeries,
  StockChartSeriesCollection,
  StockChartToolbarSettings,
} from '@syncfusion/react-stockchart';

const data = [
  { date: new Date(2024, 0, 2), open: 100, high: 105, low: 98, close: 103, volume: 1200 },
  { date: new Date(2024, 0, 3), open: 103, high: 108, low: 101, close: 107, volume: 1500 },
];

export default function App() {
  return (
    <StockChart id="toolbar-stock" width="100%" height="520px">
      <StockChartSeriesCollection>
        <StockChartSeries name="ACME" type="Candle" dataSource={data}
          xField="date" open="open" high="high" low="low" close="close" volume="volume" />
      </StockChartSeriesCollection>
      <StockChartToolbarSettings
        enable={true}
        tools={['SeriesType', 'Indicators', 'Export']}
        exportTypes={['PNG', 'PDF', 'CSV']}
      />
    </StockChart>
  );
}
```

With no `StockChartToolbarSettings`, the toolbar is shown with all tools (`enable` defaults to `true`).

## StockChartToolbarSettings props

| Prop | Type | Default | Notes |
|------|------|---------|-------|
| `enable` | `boolean` | `true` | `false` removes the whole toolbar. |
| `tools` | `StockChartTopToolbarToolType[]` | all eight tools | Which tools render. An empty array renders none. |
| `enablePeriodSelector` | `boolean` | `true` | Period buttons. |
| `enableDateRangePicker` | `boolean` | `true` | Date range picker. |
| `enableSeriesTypeSelector` | `boolean` | `true` | Series type menu. |
| `enableTrendlineSelector` | `boolean` | `true` | Trendline menu. |
| `enableIndicatorSelector` | `boolean` | `true` | Indicators menu. |
| `enableExport` | `boolean` | `true` | Export formats in the Export menu. |
| `enablePrint` | `boolean` | `true` | Print command. |
| `overflowMode` | `StockChartOverflowMode` | `'Scrollable'` | How period buttons behave when they do not fit: `'Scrollable' \| 'Popup' \| 'MultiRow' \| 'Extended'`. |
| `seriesTypes` | `StockChartSeriesType[]` | `['Line', 'Spline', 'Hilo', 'HiloOpenClose', 'Candle']` | Choices in the series type menu. |
| `trendlineTypes` | `StockChartTrendlineType[]` | `['None', 'Linear', 'Exponential', 'Logarithmic', 'Polynomial', 'Power', 'MovingAverage']` | Choices in the trendline menu. |
| `indicatorTypes` | `StockChartIndicatorType[]` | `['AccumulationDistribution', 'Atr', 'BollingerBands', 'Ema', 'Macd', 'Momentum', 'Rsi', 'Sma', 'Stochastic', 'Tma']` | Choices in the indicators menu. |
| `exportTypes` | `StockChartExportType[]` | `['PNG', 'JPEG', 'SVG', 'PDF', 'XLSX', 'CSV']` | Formats offered by Export. `'JPG'` is also valid. |
| `dateFormat` | `string` | `'MMM d, y'` | Date format of the date range picker. |

## Tools

`StockChartTopToolbarToolType` is `'DataTable' | 'PeriodSelector' | 'DateRangePicker' | 'SeriesType' | 'Trendline' | 'Indicators' | 'Export' | 'Print'`.

A tool is rendered only when it is listed in `tools` (or `tools` is omitted) AND its `enableXxx` flag is `true`:

| Tool | Flag | Behaviour |
|------|------|-----------|
| `DataTable` | `StockChartDataTableSettings.enable` (default `true`) | "Table" button that opens the data table dialog. See below. |
| `PeriodSelector` | `enablePeriodSelector` | Period buttons built from `StockChartPeriods`. See [period-selector.md](period-selector.md). |
| `DateRangePicker` | `enableDateRangePicker` | Choose a custom start and end day within the data range. |
| `SeriesType` | `enableSeriesTypeSelector` | Radio menu of `seriesTypes`. Raises `seriesTypeChange`. |
| `Trendline` | `enableTrendlineSelector` | Radio menu of `trendlineTypes`. Raises `trendlineChange`. |
| `Indicators` | `enableIndicatorSelector` | Checkbox menu of `indicatorTypes` with a clear option. Raises `indicatorChange`. |
| `Export`, `Print` | `enableExport`, `enablePrint` | One combined menu. See [print-and-export.md](print-and-export.md). |

Rules verified in source:

- Unknown or duplicate names in `tools` are ignored.
- The order in `tools` does not reorder the toolbar. The layout is fixed: Trendline, Indicators, Series type and Period selector on the left; a flexible spacer; Date range picker, Export/Print menu and Table on the right.
- Menus are disabled while the chart has no valid data.
- When `showExport` is false but Print is shown, the menu is labelled Print (and the reverse).

## Alignment

There is no alignment prop for the top toolbar. Tools are grouped left and right as described above. For right-to-left layout wrap the chart in the `Provider` from `@syncfusion/react-base` with `dir="rtl"`; the toolbar follows it.

## Hiding tools

```tsx
{/* Hide the whole toolbar */}
<StockChartToolbarSettings enable={false} />

{/* Keep only period buttons */}
<StockChartToolbarSettings tools={['PeriodSelector']} />

{/* Same result with flags */}
<StockChartToolbarSettings
  enableDateRangePicker={false}
  enableSeriesTypeSelector={false}
  enableTrendlineSelector={false}
  enableIndicatorSelector={false}
  enableExport={false}
  enablePrint={false}
/>

{/* Empty array renders no tools */}
<StockChartToolbarSettings tools={[]} />
```

## Customizing menu contents

Limit the choices in each menu with the type arrays:

```tsx
<StockChartToolbarSettings
  seriesTypes={['Line', 'Candle']}
  trendlineTypes={['None', 'Linear', 'MovingAverage']}
  indicatorTypes={['Sma', 'Ema', 'Rsi', 'Macd']}
  exportTypes={['PNG', 'PDF']}
  dateFormat="yyyy-MM-dd"
  overflowMode="Popup"
/>
```

The toolbar menu component (`ToolbarMenu`, menu item types `'radio' | 'checkbox' | 'action'`) is internal and not exported. Custom toolbar items are not supported on the StockChart top toolbar. To build your own period toolbar, use the standalone `PeriodSelector` ([period-selector.md](period-selector.md)) and set `enable={false}` on `StockChartToolbarSettings`.

React to the menus with chart events:

```tsx
<StockChart
  seriesTypeChange={(args) => { if (args.type === 'Hilo') { args.cancel = true; } }}
  trendlineChange={(args) => console.log(args.previousType, args.type)}
  indicatorChange={(args) => console.log(args.action, args.indicator, args.indicators)}
  periodChange={(args) => console.log(args.period?.text, args.start, args.end)}
>
  {/* ... */}
</StockChart>
```

Each of these args has `cancel`; set it to `true` to reject the change.

## Data table

The `DataTable` tool opens a modal grid of the visible range. Configure it with `StockChartDataTableSettings`:

| Prop | Default |
|------|---------|
| `enable` | `true` (controls whether the toolbar button is available) |
| `title` | `'Data Table'` |
| `columns` | `['Date', 'Open', 'High', 'Low', 'Close', 'Volume', 'Change', 'ChangePercent']` |
| `sortDirection` | `'Descending'` (initial sort of Date) |
| `allowSorting`, `allowFiltering`, `allowSearching`, `allowResizing`, `allowReordering`, `showColumnChooser`, `enableStickyHeader`, `enableVirtualization`, `allowSelection`, `allowCopy`, `allowExport` | `true` |
| `syncSelection` | `true` (row selection syncs with chart point selection; raises `pointSelect` with source `'DataTable'`) |
| `height` | `360` (pixels) |
| `priceFormat` | `{ maximumFractionDigits: 2 }` |

```tsx
<StockChartDataTableSettings title="ACME prices" columns={['Date', 'Close', 'Volume']} allowExport={false} />
```

Import `StockChartDataTableSettings` from `@syncfusion/react-stockchart`.

## Common mistakes

- Listing a tool in `tools` while its `enableXxx` flag is `false`: the tool stays hidden.
- Expecting `tools` order to reorder buttons.
- Setting `enable={false}` on the toolbar and still expecting period buttons: use the standalone `PeriodSelector` instead.
- Using `StockChartToolbarSettings` as a wrapper: it takes no children.

## See also

- [period-selector.md](period-selector.md)
- [print-and-export.md](print-and-export.md)
- [interactivity.md](interactivity.md)
- [range-navigator.md](range-navigator.md)
