# Stock Chart Series Types

`StockChartSeries` declares the financial series of a `StockChart`. Five series types are supported: `Line`, `Spline`, `Hilo`, `HiloOpenClose` and `Candle`. Every series reads time and price fields from the same record, and the first series is the primary series that the toolbar, range navigator, trendlines and indicators work on.

## Basic usage

```tsx
import { StockChart, StockChartSeries, StockChartSeriesCollection } from '@syncfusion/react-stockchart';

interface Bar { date: Date; open: number; high: number; low: number; close: number; volume: number; }

const bars: Bar[] = [
    { date: new Date(2026, 0, 5), open: 100, high: 105, low: 98, close: 103, volume: 12000 },
    { date: new Date(2026, 0, 6), open: 103, high: 108, low: 101, close: 102, volume: 15000 },
    { date: new Date(2026, 0, 7), open: 102, high: 107, low: 100, close: 106, volume: 9000 }
];

export default function App() {
    return (
        <StockChart id="stock" width="100%" height="480px">
            <StockChartSeriesCollection>
                <StockChartSeries name="ACME" type="Candle" dataSource={bars} xField="date"
                    open="open" high="high" low="low" close="close" volume="volume" />
            </StockChartSeriesCollection>
        </StockChart>
    );
}
```

`StockChartSeries` must be a child of `StockChartSeriesCollection`. Samples import from `../src/stock-chart`; applications import from `@syncfusion/react-stockchart`.

## Supported types

`StockChartSeriesType` is a string-literal union. `type` defaults to `'Candle'`.

| Type | Draws | Fields used |
|---|---|---|
| `Line` | Close price as a line | `xField`, `close` |
| `Spline` | Close price as a smooth curve | `xField`, `close` |
| `Hilo` | A high-low line per bar | `xField`, `high`, `low` |
| `HiloOpenClose` | A high-low line with open and close ticks | `xField`, `open`, `high`, `low`, `close` |
| `Candle` | A candlestick per bar | `xField`, `open`, `high`, `low`, `close` |

Not supported: `Area`, `Column`, `Bar`, `Scatter`, `Pie`, `Renko`, `HeikinAshi`, `Waterfall` and every other `@syncfusion/react-charts` series type. There is no `ChartSeries` component here. `StockChartNavigatorSeriesType` (`Line`, `Area`, `StepLine`) applies only to the range navigator overview (`StockChartRangeNavigatorSettings.seriesType`, default `'Area'`), not to the main series.

## Field mappings

| Prop | Default | Meaning |
|---|---|---|
| `xField` | `''` in the JSDoc; the code falls back to `'x'` | Field holding the bar time |
| `open` | `'open'` | Opening price field |
| `high` | `'high'` | Highest price field |
| `low` | `'low'` | Lowest price field |
| `close` | `'close'` | Closing price field |
| `volume` | `'volume'` | Volume field |

Rows are repaired rather than rejected (see [data-binding.md](data-binding.md)):

- A row with no valid time or no valid close is dropped.
- A missing open becomes the close.
- High and low are widened to include open and close.
- An invalid volume becomes `0`.

So a line-only series needs just `xField` and `close`:

```tsx
<StockChartSeries name="Benchmark" type="Line" dataSource={bars} xField="date" close="close" />
```

## Styling props

| Prop | Type | Default | Notes |
|---|---|---|---|
| `fill` | `string \| null` | `''` | Stroke color; for candle-type series the rising-bar fill |
| `bullFillColor` | `string \| null` | `''` | Fill for bars where close is above open |
| `bearFillColor` | `string \| null` | `''` | Fill for bars where close is below open |
| `width` | `number` | `1` | Stroke width in pixels |
| `opacity` | `number` | `1` | `0` to `1` |
| `dashArray` | `string` | `''` | Dash-and-gap pattern; empty is solid |
| `border` | `StockChartBorderProps` | `{ color: '', width: 0 }` | Border around candle shapes |
| `zOrder` | `number` | `0` | Higher values draw above lower values |
| `visible` | `boolean` | `true` | Hides the series without removing it |
| `animation` | `StockChartAnimationProps` | `{ enable: true, duration: 1000, delay: 0 }` | Reveal and update animation |
| `enableTooltip` | `boolean` | `true` | Whether the series contributes a tooltip entry |
| `tooltipMappingName` | `string` | `''` | Record field shown instead of the series name in tooltips |
| `showNearestTooltip` | `boolean` | `false` | Per-series override of `tooltip.showNearestTooltip` |
| `name` | `string` | `'Price'` for the primary series | Duplicate names get a trailing space appended; unnamed later series are `'Series N'` |

```tsx
<StockChartSeries name="ACME" type="Candle" dataSource={bars} xField="date"
    open="open" high="high" low="low" close="close" volume="volume"
    bullFillColor="#0A8F4D" bearFillColor="#D32F2F"
    border={{ color: '#333333', width: 1 }}
    animation={{ enable: true, duration: 600 }} />
```

The renderer applies the series `fill` to `Line` and `Spline` series only when that type is active; for candle-type series use `bullFillColor` and `bearFillColor`.

## Volume

`volume` is a data field mapping, not a series type or an indicator (`StockChartIndicatorType` has no volume member). The mapped volume is shown in the legend (`StockChartLegendSettings.showVolume`, `volumeFormat`), tooltip, data table and export. The openspec notes that whether separate volume bars are drawn was not verified in a browser; do not promise a volume pane. Check the rendered chart before documenting one to a user.

## Multiple series and comparison series

Add more `StockChartSeries` children to the same collection.

```tsx
<StockChartSeriesCollection>
    <StockChartSeries name="ACME" type="Candle" dataSource={acme} xField="date"
        open="open" high="high" low="low" close="close" volume="volume" />
    <StockChartSeries name="Index" type="Line" fill="#6750A4" dataSource={index} xField="date"
        open="open" high="high" low="low" close="close" volume="volume" />
</StockChartSeriesCollection>
```

Rules verified in source:

- The first series is the primary series. The range navigator overview, trendlines and technical indicators are bound to it.
- Later series are comparison series. The legend lists them (`showComparisons`) with their percentage change from the first visible point, and, with legend visibility toggling enabled, users can hide them.
- Each later series keeps its own `type` if declared; otherwise it uses the current primary series type.
- The primary series type is controlled by the chart state, so toolbar changes apply to the first series.
- To plot a series on a separate scale, give it `yAxisName` (and optionally `xAxisName`) that matches a `StockChartAxis` `name`. See [axes.md](axes.md). A series without `yAxisName`, or with `'primaryYAxis'`, uses the primary price axis.
- On the primary price axis, `scaleMode: 'Percentage'` transforms values; a series on its own named axis keeps its raw values.

## Switching the series type

The toolbar has a series-type selector, enabled by default. Control it through `StockChartToolbarSettings`:

| Prop | Default |
|---|---|
| `enableSeriesTypeSelector` | `true` |
| `seriesTypes` | `['Line', 'Spline', 'Hilo', 'HiloOpenClose', 'Candle']` |
| `tools` | `['DataTable', 'PeriodSelector', 'DateRangePicker', 'SeriesType', 'Trendline', 'Indicators', 'Export', 'Print']` |

```tsx
import {
    StockChart, StockChartSeries, StockChartSeriesCollection, StockChartToolbarSettings,
    type StockChartSeriesTypeChangeEvent
} from '@syncfusion/react-stockchart';

<StockChart id="stock" seriesTypeChange={(args: StockChartSeriesTypeChangeEvent): void => {
    if (args.type === 'Spline') { args.cancel = true; }
}}>
    <StockChartSeriesCollection>
        <StockChartSeries type="Candle" dataSource={bars} xField="date" />
    </StockChartSeriesCollection>
    <StockChartToolbarSettings seriesTypes={['Line', 'Candle']} />
</StockChart>
```

`seriesTypeChange` receives `{ name, cancel, previousType, type }`; set `cancel` to reject the change. Changing the declared `type` prop later syncs the chart to the new value. Hide the selector with `enableSeriesTypeSelector={false}` or `<StockChartToolbarSettings enable={false} />`.

## Limitations compared with Chart

- Only the five types above. No area, column, bar, scatter, stacked, range, polar or pie series.
- Series are financial: data is time-based, one record per bar.
- Series-level `marker`, data labels and trendlines are children of `StockChartSeries` (`StockChartMarker`, `StockChartDataLabel`, `StockChartTrendlines`). Using markers or trendlines turns off display aggregation of bars (see [real-time-data.md](real-time-data.md)).
- Series appearance is limited to the props above. There is no per-point `pointColorMapping`.

## Common mistakes

- Using `type="Area"`, `"Column"` or `"Bar"`: not valid `StockChartSeriesType` values.
- Importing `ChartSeries` from `@syncfusion/react-charts` into a StockChart.
- Declaring `StockChartSeries` outside `StockChartSeriesCollection`.
- Expecting the second series to follow the toolbar type switch. Only the primary series type is controlled by the toolbar.
- Setting only `fill` on a candle series and expecting bear bars to change. Use `bearFillColor`.

## See also

- [data-binding.md](data-binding.md)
- [axes.md](axes.md)
- [real-time-data.md](real-time-data.md)
