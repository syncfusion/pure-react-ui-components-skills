# Stock Chart Axes

A Stock Chart has a primary X axis (time) and a primary Y axis (price). Configure them with `StockChartPrimaryXAxis` and `StockChartPrimaryYAxis`. Add more axes with `StockChartAxes` and `StockChartAxis`, and attach a series to one by name. Axis styling (labels, title, grid lines, tick lines, strip lines) is declared as children of the axis.

Primary examples: `samples/axis/DateTimeAxis.tsx`, `NumericAxis.tsx`, `CategoryAxis.tsx`, `LogarithmicAxis.tsx`.

## Components

| Component | Purpose |
|---|---|
| `StockChartPrimaryXAxis` | Time axis (alias of `StockChartChildPrimaryXAxis`) |
| `StockChartPrimaryYAxis` | Price axis (alias of `StockChartChildPrimaryYAxis`) |
| `StockChartAxes` | Container for extra axes |
| `StockChartAxis` | One extra axis, identified by `name` |
| `StockChartAxisLabel`, `StockChartAxisTitle` | Label and title of the parent axis |
| `StockChartMajorGridLines`, `StockChartMinorGridLines` | Grid lines |
| `StockChartMajorTickLines`, `StockChartMinorTickLines` | Tick marks |
| `StockChartStripLines` / `StockChartStripLine` | Highlighted bands; the container is optional |
| `StockChartCrosshairTooltip` | Crosshair tooltip of the axis |

All are imported from `@syncfusion/react-stockchart`.

## Axis props (`StockChartAxisType`)

| Prop | Type | Default | Notes |
|---|---|---|---|
| `name` | `string` | `''` | Referenced by a series `xAxisName` / `yAxisName` |
| `valueType` | `'Double' \| 'DateTime' \| 'Category' \| 'Logarithmic'` | `'Double'` | |
| `intervalType` | `'Auto' \| 'Years' \| 'Months' \| 'Days' \| 'Hours' \| 'Minutes' \| 'Seconds'` | `'Auto'` | For `DateTime` axes |
| `skeleton` | `string` | `''` | Date/time label skeleton |
| `skeletonType` | `'Date' \| 'DateTime' \| 'Time'` | `'DateTime'` | |
| `minimum`, `maximum` | `number \| null` (`Date` also on time axes) | `null` | Axis bounds |
| `interval` | `number` | `null` | Distance between major labels |
| `desiredIntervals` | `number` | `null` | Target interval count |
| `rowIndex`, `columnIndex`, `span` | `number` | `0`, `0`, `1` | Layout cell |
| `opposedPosition` | `boolean` | `false` | Draw on the opposite side |
| `inverted` | `boolean` | `false` | Reverse direction |
| `visible` | `boolean` | `true` | |
| `labelFormat` | `string` | `''` | For example `'n0'` |
| `timeZone` | `string` | `'Local'` | IANA zone for time labels |
| `showSessions` | `boolean` | `false` | Session breaks |
| `showInactivityGaps` | `boolean` | `true` | See time scale below |
| `scaleMode` | `'Regular' \| 'Percentage' \| 'Logarithmic'` | `'Regular'` | Price axis |
| `autoScale` | `boolean` | `true` | Auto-fit visible price range |
| `invertScale` | `boolean` | `false` | Reverse the price axis |

`timeZone`, `showSessions` and `showInactivityGaps` are read from the primary X axis; `scaleMode`, `autoScale` and `invertScale` from the primary Y axis.

## Primary X axis: time zone, sessions, gaps

```tsx
import {
    StockChart, StockChartAxisTitle, StockChartMajorGridLines, StockChartPrimaryXAxis,
    StockChartSeries, StockChartSeriesCollection
} from '@syncfusion/react-stockchart';

<StockChart id="intraday" width="100%" height="480px">
    <StockChartSeriesCollection>
        <StockChartSeries type="Candle" dataSource={bars} xField="date" open="open" high="high" low="low" close="close" volume="volume" />
    </StockChartSeriesCollection>
    <StockChartPrimaryXAxis timeZone="America/New_York" showSessions={true} showInactivityGaps={false}>
        <StockChartMajorGridLines width={1} color="rgba(0,0,0,0.06)" />
        <StockChartAxisTitle text="Exchange time" />
    </StockChartPrimaryXAxis>
</StockChart>
```

Time scale mode:

- `showInactivityGaps={true}` (default): bars are placed in proportion to time, so weekends and closed hours appear as gaps.
- `showInactivityGaps={false}`: bars are placed by index, with no gaps.
- `StockChartTimeScaleMode` (`'time' | 'index'`) is the internal name of those two modes; there is no `timeScaleMode` prop.
- `showSessions` draws session boundaries; `timeZone` changes the zone used to format labels and sessions.

## Primary Y axis and scale mode

```tsx
<StockChartPrimaryYAxis scaleMode="Percentage" opposedPosition={true} labelFormat="n0">
    <StockChartAxisTitle text="Change" />
</StockChartPrimaryYAxis>
```

- `Regular`: raw prices.
- `Percentage`: percentage change from the first visible point, applied to the series on the primary price axis. A series on its own named axis keeps its values.
- `Logarithmic`: logarithmic price spacing. The chart falls back to `Regular` when any primary-series value is not positive.

## Extra axes and series association

Declare an axis under `StockChartAxes`, then reference its `name`. Samples use the primary axes with hidden labels and put an extra series on a named axis:

```tsx
import {
    StockChart, StockChartAxes, StockChartAxis, StockChartAxisLabel, StockChartAxisTitle,
    StockChartPrimaryXAxis, StockChartPrimaryYAxis, StockChartSeries, StockChartSeriesCollection
} from '@syncfusion/react-stockchart';

<StockChart id="multi" width="100%" height="480px">
    <StockChartSeriesCollection>
        <StockChartSeries name="Price" type="Candle" dataSource={bars} xField="date"
            open="open" high="high" low="low" close="close" volume="volume" />
        <StockChartSeries name="Close (log)" type="Line" dataSource={bars} xField="date" close="close"
            yAxisName="logAxis" fill="#6750A4" width={2} />
    </StockChartSeriesCollection>
    <StockChartAxes>
        <StockChartAxis name="logAxis" valueType="Logarithmic" minimum={1} maximum={10000}
            opposedPosition={true} labelFormat="n0">
            <StockChartAxisTitle text="Positive value (Logarithmic)" />
        </StockChartAxis>
    </StockChartAxes>
</StockChart>
```

- A series with no `yAxisName` (or `'primaryYAxis'`) uses the primary price axis; with no `xAxisName` it uses the primary X axis.
- `Double`: `NumericAxis.tsx` (`valueType="Double"`, `labelFormat="n0"`).
- `Logarithmic`: `LogarithmicAxis.tsx`; use positive `minimum` and `maximum`.
- `Category`: `CategoryAxis.tsx` uses `xAxisName="tradingDayCategory"` on a series, a `StockChartAxis valueType="Category"` and `desiredIntervals={8}`. The samples hide the primary axis labels (`<StockChartAxisLabel visible={false} />`) and set `showInactivityGaps={false}` so the named axis is the visible one.
- `DateTime`: the primary X axis is already a time axis; use `DateTimeAxis.tsx` for time zone, sessions and gaps.

## Labels

`StockChartAxisLabel` props (all optional):

| Prop | Type | Default |
|---|---|---|
| `visible` | `boolean` | `true` |
| `format` | `string` | `''` |
| `skeleton` | `string` | `''` |
| `position` | `'Inside' \| 'Outside'` | `'Outside'` |
| `placement` | `'BetweenTicks' \| 'OnTicks'` (category axes) | `'BetweenTicks'` |
| `edgeLabelPlacement` | `'Shift' \| 'Hide' \| 'None'` | `'Shift'` |
| `intersectAction` | `'None' \| 'Hide' \| 'Wrap' \| 'Trim' \| 'MultipleRows' \| 'Rotate45' \| 'Rotate90'` | `'Trim'` |
| `rotationAngle` | `number` | `0` |
| `padding` | `number` | `5` |
| `enableWrap`, `enableTrim` | `boolean` | `false`, `false` |
| `maxLabelWidth` | `number` | `34` |
| `align` | `'Left' \| 'Center' \| 'Right'` | `'Center'` |
| `color`, `fontFamily`, `fontSize`, `fontStyle`, `fontWeight`, `opacity` | | `''` and `1` |
| `formatter` | `(value: number, text: string) => string \| boolean \| HTMLElement` | `null` |
| `template` | `string \| Function` | `''` |
| `border` | `StockChartBorderProps` | `{ color: '', width: 0, dashArray: '' }` |

```tsx
<StockChartPrimaryXAxis>
    <StockChartAxisLabel format="MMM d" intersectAction="Rotate45" edgeLabelPlacement="Shift" />
</StockChartPrimaryXAxis>
```

## Titles, grid lines and tick lines

`StockChartAxisTitle`: `text` (`''`), `padding` (`5`), `rotationAngle` (`null`), `align` (`'Center'`), `overflow` (`'Wrap' | 'Trim' | 'None'`, default `'Wrap'`), `visible` (`true`), plus font props.

| Component | Props and defaults |
|---|---|
| `StockChartMajorGridLines` | `color` `''`, `width` `null`, `dashArray` `''`, `visible` `true`, `opacity` `null`, shadow props `null` |
| `StockChartMinorGridLines` | `color` `''`, `width` `0.7`, `dashArray` `''`, `visible` `true`, `opacity` `null` |
| `StockChartMajorTickLines` | `color` `''`, `width` `0`, `height` `5` |
| `StockChartMinorTickLines` | `color` `''`, `width` `0.7`, `height` `5` |

## Strip lines

```tsx
import { StockChartPrimaryYAxis, StockChartStripLine, StockChartStripLines } from '@syncfusion/react-stockchart';

<StockChartPrimaryYAxis>
    <StockChartStripLines>
        <StockChartStripLine startValue={110} endValue={112} color="#6750A4" opacity={0.15}
            text="Target zone" horizontalAlignment="Left" verticalAlignment="Top" />
    </StockChartStripLines>
</StockChartPrimaryYAxis>
```

- Price axis: `startValue` and `endValue` are numeric prices.
- Time axis: pass epoch milliseconds (`date.getTime()`), as the spec does, or use `range={{ start, end, size, sizeType }}` with `Date | number` values. `sizeType` is one of `'Auto' | 'Pixel' | 'Years' | 'Months' | 'Days' | 'Hours' | 'Minutes' | 'Seconds'`.
- Other props: `color` (`'#808080'`), `opacity` (`1`), `dashArray`, `borderColor`, `borderWidth` (`1`), `text`, `textStyle`, `rotation`, `style` (`{ color, dashArray, zIndex: 'Behind' | 'Over' }`). `horizontalAlignment` defaults to `'Center'`, `verticalAlignment` to `'Middle'`.
- JSDoc documents `visible` as default `false`, but the renderer passes `visible` through only when you set it. If a strip line does not appear, set `visible={true}` and verify.

## Limitations

- Axis `valueType` on the primary X axis is time based; the Double, Category and Logarithmic examples in `samples/axis` use extra named axes.
- There is no `Chart`-style `rangePadding`, `crossesAt`, `multiLevelLabels`, `plotOffset` or `zoomFactor` on these axes.
- Zoom and pan are configured by `StockChartZoomSettings`, not on the axis.

## Common mistakes

- Referencing `xAxisName` / `yAxisName` without a matching `StockChartAxis name`.
- Placing `StockChartAxis` outside `StockChartAxes`.
- Using `Percentage` or `Logarithmic` `scaleMode` on a named axis: it is read from the primary Y axis only.
- Using an axis prop that belongs to `@syncfusion/react-charts` (`rangePadding`, `labelRotation`).

## See also

- [series-types.md](series-types.md)
- [data-binding.md](data-binding.md)
- [real-time-data.md](real-time-data.md)
