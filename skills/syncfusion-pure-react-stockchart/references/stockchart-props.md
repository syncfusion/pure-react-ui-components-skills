# StockChart props, ref contract and enum literals

This reference lists every prop of the root `StockChart` component (`StockChartProps`), the `IStockChart` ref contract, and every string-literal type exported from `src/stock-chart/base/enum.tsx`. Series, axes, toolbar, legend, tooltip, range navigator, drawing tool and data table options are NOT root props. They are declared as child components (see [Where other options live](#where-other-options-live)). Event props are summarized here and documented in full in [events.md](events.md).

All names below come from `StockChartProps` in `src/stock-chart/base/interfaces.tsx`. Defaults come from `@default` tags or `default-properties.tsx`. "Not documented" means the source states no default.

## Minimal usage

```tsx
import { StockChart, StockChartSeries, StockChartSeriesCollection } from '@syncfusion/react-stockchart';

interface Bar { date: Date; open: number; high: number; low: number; close: number; volume: number; }

const data: Bar[] = [
    { date: new Date(2024, 0, 2), open: 100, high: 105, low: 98, close: 103, volume: 1200 },
    { date: new Date(2024, 0, 3), open: 103, high: 108, low: 101, close: 107, volume: 1500 },
    { date: new Date(2024, 0, 4), open: 107, high: 109, low: 102, close: 104, volume: 900 }
];

export default function App() {
    return (
        <StockChart id="stockchart" width="100%" height="500px">
            <StockChartSeriesCollection>
                <StockChartSeries name="Price" type="Candle" dataSource={data} xField="date"
                    open="open" high="high" low="low" close="close" volume="volume" />
            </StockChartSeriesCollection>
        </StockChart>
    );
}
```

## Layout and appearance props

| Prop | Type | Default | Notes |
|---|---|---|---|
| `id` | `string` | `''` | `id` of the root DOM element. |
| `width` | `string` | `null` (not set) | CSS size string, such as `'100%'` or `'800px'`. A number is not accepted. |
| `height` | `string` | `null` (not set) | CSS size string. Give the chart an explicit height. |
| `background` | `string` | `''` | Background color behind the chart content. |
| `backgroundImage` | `string` | `''` | Image painted behind the chart content. |
| `border` | `StockChartBorderProps` | `{ color: '', width: 1, dashArray: '' }` | Outline of the chart container. |
| `margin` | `StockChartMarginProps` | `{ top: 10, right: 10, bottom: 10, left: 10 }` | Space between the container edge and the content, in pixels. |
| `focusOutline` | `StockChartFocusOutlineProps` | `{ width: 1.5, color: null, offset: 0 }` | Outline drawn when the chart container has keyboard focus. |
| `theme` | `StockChartTheme` | `'Material'` | Built-in theme. See [Enum literals](#enum-literals). |
| `locale` | `string` | `'en-US'` | Locale used to format dates, numbers and labels. |
| `symbol` | `string` | `''` | Instrument symbol. Prefix of the price legend and Data Table titles, and part of the drawing persistence key. |
| `interval` | `string` | `''` | Bar interval label such as `'1D'`. Used by drawing persistence only. |
| `stockEvents` | `StockChartStockEventProps[]` | `[]` | Event markers drawn at dates on the chart. |
| `children` | `ReactNode` | none | Declarative child components. |

`StockChartBorderProps`: `color?: string` (default `''`), `width?: number` (default `0` in the interface, root default above), `dashArray?: string`.
`StockChartMarginProps`: `top`, `right`, `bottom`, `left` (all `number`, default `10`).
`StockChartFocusOutlineProps`: `width?: number` (1.5), `color?: string`, `offset?: number`.

```tsx
<StockChart
    id="stock" width="100%" height="480px" theme="TailwindDark" locale="de-DE"
    background="#101418" margin={{ top: 20, right: 20, bottom: 10, left: 10 }}
    border={{ color: '#444', width: 1, dashArray: '4,2' }}
    symbol="ACME" interval="1D"
>
    {/* children */}
</StockChart>
```

### Stock event markers

`stockEvents` takes `StockChartStockEventProps[]`. Marker `type` is a `StockChartEventMarkerType` (default `'Circle'`). `placeAt` is a `StockChartEventMarkerPriceField` (default `'close'`) that picks the price used for the marker's vertical position. For the other fields (date, text and so on) read `StockChartStockEventProps` in `interfaces.tsx` before writing code.

## Accessibility

| Prop | Type | Default | Notes |
|---|---|---|---|
| `accessibility` | `StockChartAccessibilityProps` | `{ ariaLabel: '', focusable: true, role: '', tabIndex: 0 }` | Accessible name, role and focus behavior of the chart container. |

| `StockChartAccessibilityProps` field | Type | Default | Notes |
|---|---|---|---|
| `ariaLabel` | `string` | `''` | Mapped to `aria-label`. |
| `focusable` | `boolean` | `true` | Set `false` to remove the chart from the tab sequence. |
| `role` | `string` | `''` | ARIA role. When empty the role is inferred. |
| `tabIndex` | `number` | `0` | Tab order of the container. |

```tsx
<StockChart accessibility={{ ariaLabel: 'ACME daily price chart', role: 'application', tabIndex: 0 }} />
```

## Direction (RTL), locale and theme

- There is no `enableRtl` prop on `StockChart`. The text direction is read from the surrounding `@syncfusion/react-base` `Provider` (`dir="rtl"`). The root component forwards `dir` and `locale` to its own inner `Provider`.
- `locale` is a root prop and defaults to `'en-US'`.
- `theme` is a root prop and accepts only the six literals in `StockChartTheme`.

```tsx
import { Provider } from '@syncfusion/react-base';
import { StockChart } from '@syncfusion/react-stockchart';

<Provider dir="rtl">
    <StockChart locale="ar-SA" theme="Bootstrap" height="480px" />
</Provider>
```

## Scale mode, auto scale and axis-level options

The root has no `scaleMode` prop. Price scale options live on the primary Y axis (`StockChartAxisType`, declared with `StockChartPrimaryYAxis` or `StockChartAxes`/`StockChartAxis`):

| Axis prop | Type | Default | Notes |
|---|---|---|---|
| `scaleMode` | `StockChartScaleMode` | `'Regular'` | `'Regular'`, `'Percentage'` or `'Logarithmic'`. |
| `autoScale` | `boolean` | `true` | Calculate the visible price range automatically. |
| `invertScale` | `boolean` | `false` | Reverse the price axis direction. |
| `timeZone` | `string` | not documented | Time zone for time-axis labels. |
| `showSessions` | `boolean` | `false` | Show market sessions on the time axis. |
| `showInactivityGaps` | `boolean` | `false` | Keep gaps for periods with no market activity. |

## Controlled and uncontrolled visible range

The visible range is uncontrolled by default. It starts from the period with `selected` set (or the full data range), and changes through the toolbar, the period selector, the Range Navigator and chart zoom or pan.

To control it, pass `selectedRange` on `StockChartRangeNavigatorSettings` (not on the root) and apply the range reported by `rangeChange`.

| Setting (on `StockChartRangeNavigatorSettings`) | Type | Default | Notes |
|---|---|---|---|
| `selectedRange` | `[Date, Date] \| null` | `null` | When supplied (not `undefined`), the range is controlled. Apply `rangeChange` values to it. |

```tsx
import { useState } from 'react';
import {
    StockChart, StockChartRangeNavigatorSettings, StockChartSeries, StockChartSeriesCollection,
    type StockChartRangeChangeEvent
} from '@syncfusion/react-stockchart';

export function Controlled({ data }: { data: object[] }) {
    const [range, setRange] = useState<[Date, Date]>([new Date(2024, 0, 1), new Date(2024, 5, 30)]);
    return (
        <StockChart height="500px" rangeChange={(args: StockChartRangeChangeEvent): void => setRange([args.start, args.end])}>
            <StockChartSeriesCollection>
                <StockChartSeries dataSource={data} xField="date" open="open" high="high" low="low" close="close" volume="volume" />
            </StockChartSeriesCollection>
            <StockChartRangeNavigatorSettings selectedRange={range} />
        </StockChart>
    );
}
```

If the parent does not apply a reported range in controlled mode, the navigator slider returns to the committed range. Programmatic changes to `selectedRange` raise `rangeChange` with `source: 'Programmatic'` and cannot be cancelled.

## Selection, live data and aggregation

- Point selection has no controlled prop. Observe it with `pointSelect` (index, time, source) and cancel it with `args.cancel`. The legend pin has the same shape (`legendPinChange`).
- There is no live-update or aggregation prop. For live data, replace the `dataSource` array of `StockChartSeries` with a new array (see `samples/LiveStockChart.tsx`) and drive the visible range with `selectedRange`.
- Candle aggregation is not a root feature. Aggregate the data before passing it, and describe the interval with `symbol`/`interval` only for persistence.

## Animation

The root has no `animation` prop. Animation is configured per element with `StockChartAnimationProps` (`enable`, `duration`, `delay`):

| Where | Prop | Notes |
|---|---|---|
| `StockChartSeries` | `animation` | Series reveal. |
| `StockChartRangeNavigatorSettings` | `animation` | Default `{ enable: true, duration: 1000, delay: 0 }`. |
| `StockChartTrendline` | `animation` | Trendline reveal. |
| `StockChartTooltipSettings` | `enableAnimation` (default `true`), `duration` (`300`), `fadeOutDuration` (`1000`) | Tooltip movement and fade. |

## Event props (summary)

All are optional functions on `StockChartProps`. Default `null`. Details in [events.md](events.md).

| Prop | Argument type | Cancellable |
|---|---|---|
| `mouseMove`, `mouseClick` | `ChartMouseEvent` | No |
| `pointClick` | `PointClickEvent` | No |
| `zooming` | `ZoomStartEvent` | Yes (`cancel`) |
| `zoomComplete` | `ZoomEndEvent` | No |
| `rangeChange` | `StockChartRangeChangeEvent` | Yes |
| `periodChange` | `StockChartPeriodChangeEvent` | Yes |
| `seriesTypeChange` | `StockChartSeriesTypeChangeEvent` | Yes |
| `trendlineChange` | `StockChartTrendlineChangeEvent` | Yes |
| `indicatorChange` | `StockChartIndicatorChangeEvent` | Yes |
| `drawingStart`, `drawingChange`, `drawingComplete`, `drawingSelect`, `drawingRemove` | `StockChartDrawingEvent` | Yes |
| `resized` | `StockChartResizeEvent` | No |
| `pointSelect` | `StockChartPointSelectEvent` | Yes |
| `legendPinChange` | `StockChartLegendPinEvent` | Yes |
| `tooltipRender` | `StockChartTooltipRenderEvent` | Yes |
| `sharedTooltipRender` | `StockChartSharedTooltipRenderEvent` | Yes |

## Where other options live

| Option group | Component | Props type |
|---|---|---|
| Series data and look | `StockChartSeriesCollection` > `StockChartSeries` | `StockChartSeriesProps` |
| Period buttons | `StockChartPeriods` > `StockChartPeriod` | `StockChartPeriodProps` |
| Top toolbar | `StockChartToolbarSettings` | `StockChartToolbarSettingsProps` |
| Range Navigator | `StockChartRangeNavigatorSettings` | `StockChartRangeNavigatorSettingsProps` |
| Drawing tool | `StockChartDrawingToolSettings` | `StockChartDrawingToolSettingsProps` |
| Data Table | `StockChartDataTableSettings` | `StockChartDataTableSettingsProps` |
| Legend | `StockChartLegendSettings` | `StockChartLegendSettingsProps` |
| Tooltip | `StockChartTooltipSettings` (also `StockChartTooltip`) | `StockChartTooltipSettingsProps` |
| Titles | `StockChartTitle`, `StockChartSubtitle` | `StockChartTitleProps` |
| Plot area, annotations, axes, crosshair, zoom, indicators, trendlines, gradients | see the component list in SKILL.md | matching `*Props` interfaces |

### Toolbar, range navigator and drawing defaults

| Setting | Defaults |
|---|---|
| `StockChartToolbarSettings` | `enable: true`; `tools`: all eight (`DataTable`, `PeriodSelector`, `DateRangePicker`, `SeriesType`, `Trendline`, `Indicators`, `Export`, `Print`); `overflowMode: 'Scrollable'`; `dateFormat: 'MMM d, y'`; all `enable*Selector`, `enableExport`, `enablePrint` flags `true` |
| `StockChartRangeNavigatorSettings` | `enable: true`; `height: '90px'`; `seriesType: 'Area'`; `allowSnapping: false`; `enableDeferredUpdate: false`; `disableRangeSelector: false`; `tooltip.enable: false`, `tooltip.displayMode: 'OnDemand'` |
| `StockChartDrawingToolSettings` | `enable: true`; `activeTool: 'Select'`; `allowSelection`, `allowEditing`, `allowDelete: true`; `magnet: 'None'`; `snapTarget: 'OHLC'`; `snapThreshold: 12`; `stayInDrawingMode: false`; `showManager: false`; `historyLimit: 100`; `persistence.enabled: false`, `persistence.scope: 'SymbolInterval'` |
| `StockChartLegendSettings` | `mode: 'Detailed'`; `position: 'TopLeft'` |
| `StockChartTooltipSettings` | `opacity: 0.75`; `position: 'Fixed'`; `fadeOutMode: 'Move'`; `showNearestPoint: true`; `showNearestTooltip: false`; `showHeaderLine: true`; `enableTextWrap: false` |

## IStockChart ref contract

`StockChart` is a `forwardRef` component with ref type `IStockChart` (it extends `StockChartProps`). Import `IStockChart` from `@syncfusion/react-stockchart`.

| Member | Signature | Notes |
|---|---|---|
| `export` | `(type: StockChartExportType, fileName?: string, orientation?: PdfPageOrientation, header?: PdfExportTextOptions, footer?: PdfExportTextOptions) => void` | `fileName` defaults to `StockChart` when omitted, empty, whitespace-only or only periods. `orientation`, `header`, `footer` apply only to `'PDF'`. `PdfPageOrientation` comes from `@syncfusion/pdf-export`. Image and PDF exports include the chart, drawing overlay, legends and Range Navigator. `XLSX` and `CSV` contain the price data for the visible range. |
| `print` | `() => void` | Opens a print window with the current theme and triggers the print dialog. |
| `element` | `HTMLDivElement \| null` (optional) | Root DOM element. Marked `@private` in the source; avoid depending on it. |

`PdfExportTextOptions`: `content: string`, `fontSize?: number`, `x?: number`, `y?: number`.

Also exported from `src/stock-chart/utils/StockChartActions`: `print(element)` and `exportStockChart(element, type, fileName?, orientation?, header?, footer?)`, which take the root `HTMLDivElement`.

```tsx
import { useRef } from 'react';
import { StockChart, type IStockChart } from '@syncfusion/react-stockchart';

export function ExportButtons() {
    const chartRef = useRef<IStockChart>(null);
    return (
        <>
            <button type="button" onClick={(): void => chartRef.current?.export('PNG', 'acme-price')}>PNG</button>
            <button type="button" onClick={(): void => chartRef.current?.export('PDF', 'acme', 'Landscape', { content: 'ACME report', fontSize: 14 })}>PDF</button>
            <button type="button" onClick={(): void => chartRef.current?.print()}>Print</button>
            <StockChart ref={chartRef} height="400px" />
        </>
    );
}
```

## Enum literals

Every export of `src/stock-chart/base/enum.tsx` is a string-literal union type (not a TypeScript `enum`). Use the quoted values as props.

| Type | Values |
|---|---|
| `StockChartSeriesType` | `'Line'`, `'Spline'`, `'Hilo'`, `'HiloOpenClose'`, `'Candle'` |
| `StockChartTrendlineType` | `'None'`, `'Linear'`, `'Exponential'`, `'Logarithmic'`, `'Polynomial'`, `'Power'`, `'MovingAverage'` |
| `StockChartIndicatorType` | `'AccumulationDistribution'`, `'Atr'`, `'Ema'`, `'Sma'`, `'Tma'`, `'Momentum'`, `'Macd'`, `'Rsi'`, `'Stochastic'`, `'BollingerBands'` |
| `StockChartExportType` | `'PNG'`, `'JPEG'`, `'JPG'`, `'SVG'`, `'PDF'`, `'XLSX'`, `'CSV'` |
| `StockChartScaleMode` | `'Regular'`, `'Percentage'`, `'Logarithmic'` |
| `StockChartTheme` | `'Material'`, `'MaterialDark'`, `'Tailwind'`, `'TailwindDark'`, `'Bootstrap'`, `'BootstrapDark'` |
| `StockChartRangeSource` | `'PeriodSelector'`, `'RangeNavigator'`, `'Chart'`, `'Programmatic'` |
| `StockChartOverflowMode` | `'Scrollable'`, `'Popup'`, `'MultiRow'`, `'Extended'` |
| `StockChartSortDirection` | `'Ascending'`, `'Descending'` |
| `StockChartIndicatorPane` | `'Price'`, `'Separate'` |
| `StockChartEdgeLabelPlacement` | `'Shift'`, `'Hide'`, `'None'` |
| `StockChartAxisLabelPosition` | `'Inside'`, `'Outside'` |
| `StockChartLabelPlacement` | `'BetweenTicks'`, `'OnTicks'` |
| `StockChartMarkerShape` | `'Circle'`, `'Rectangle'`, `'Triangle'`, `'Diamond'`, `'Pentagon'`, `'Star'`, `'Cross'`, `'Plus'`, `'InvertedTriangle'`, `'HorizontalLine'`, `'VerticalLine'`, `'Image'`, `'None'` |
| `StockChartTrendlineLegendShape` | `'Circle'`, `'Rectangle'`, `'Triangle'`, `'Diamond'`, `'Cross'`, `'HorizontalLine'`, `'VerticalLine'`, `'Pentagon'`, `'InvertedTriangle'`, `'SeriesType'`, `'Image'` |
| `StockChartMacdType` | `'Line'`, `'Histogram'`, `'Both'` |
| `StockChartCrosshairLineType` | `'Vertical'`, `'Horizontal'`, `'Both'` |
| `StockChartZoomMode` | `'XY'`, `'X'`, `'Y'` |
| `StockChartStripLineSizeType` | `'Auto'`, `'Pixel'`, `'Years'`, `'Months'`, `'Days'`, `'Hours'`, `'Minutes'`, `'Seconds'` |
| `StockChartZIndex` | `'Behind'`, `'Over'` |
| `StockChartVerticalAlignment` | `'Top'`, `'Middle'`, `'Bottom'` |
| `StockChartToolbarVerticalAlignment` | `'Top'`, `'Center'`, `'Bottom'` |
| `StockChartChartAreaVerticalAlignment` | `'Top'`, `'Center'`, `'Bottom'` |
| `StockChartHorizontalAlignment` | `'Left'`, `'Center'`, `'Right'` |
| `StockChartAxisValueType` | `'Double'`, `'DateTime'`, `'Category'`, `'Logarithmic'` |
| `StockChartAxisIntervalType` | `'Auto'`, `'Years'`, `'Months'`, `'Days'`, `'Hours'`, `'Minutes'`, `'Seconds'` |
| `StockChartAxisSkeletonType` | `'Date'`, `'DateTime'`, `'Time'` |
| `StockChartTextOverflow` | `'Wrap'`, `'Trim'`, `'None'` |
| `StockChartFinancialField` | `'Open'`, `'High'`, `'Low'`, `'Close'` |
| `StockChartDataLabelPosition` | `'Outer'`, `'Auto'`, `'Top'`, `'Bottom'`, `'Middle'` |
| `StockChartDataLabelIntersectMode` | `'None'`, `'Hide'`, `'Rotate90'` |
| `StockChartLabelIntersectMode` | `'None'`, `'Hide'`, `'Wrap'`, `'Trim'`, `'MultipleRows'`, `'Rotate45'`, `'Rotate90'` |
| `StockChartHighlightMode` | `'Point'`, `'Series'`, `'Cluster'` |
| `StockChartAnnotationCoordinateUnit` | `'Pixel'`, `'Point'` |
| `StockChartEventMarkerType` | `'Circle'`, `'Square'`, `'Flag'`, `'Text'`, `'Sign'`, `'Triangle'`, `'InvertedTriangle'`, `'ArrowUp'`, `'ArrowDown'`, `'ArrowLeft'`, `'ArrowRight'`, `'Pin'` |
| `StockChartEventMarkerPriceField` | `'open'`, `'high'`, `'low'`, `'close'` (lowercase) |
| `StockChartIndicatorChangeAction` | `'Add'`, `'Remove'` |
| `StockChartNavigatorTooltipDisplayMode` | `'Always'`, `'OnDemand'` |
| `StockChartNavigatorSeriesType` | `'Line'`, `'Area'`, `'StepLine'` |
| `StockChartDataTableValueType` | `'number'`, `'datetime'` |
| `StockChartDataTableTextAlign` | `'Left'`, `'Right'` |
| `StockChartDataTableExportType` | `'XLSX'`, `'CSV'` |
| `StockChartDataTableColumn` | `'Date'`, `'Open'`, `'High'`, `'Low'`, `'Close'`, `'Volume'`, `'Change'`, `'ChangePercent'` |
| `StockChartTimeScaleMode` | `'time'`, `'index'` |
| `StockChartTimeField` | `'x'`, `'xAlt'` |
| `StockChartTimeUnit` | `'day'`, `'week'`, `'month'` |
| `StockChartTooltipPhase` | `'visible'`, `'fading'`, `'hidden'` |
| `StockChartTooltipPosition` | `'Fixed'`, `'Nearest'` |
| `StockChartFadeOutMode` | `'Click'`, `'Move'` |
| `StockChartTooltipSeriesCategory` | `'Series'`, `'Indicator'` |
| `StockChartMenuItemType` | `'radio'`, `'checkbox'`, `'action'` |
| `StockChartMenuItemRole` | `'menuitem'`, `'menuitemcheckbox'`, `'menuitemradio'` |
| `StockChartMenuFocusTarget` | `'first'`, `'last'`, `'checked'` |
| `StockChartLegendMode` | `'Compact'`, `'Detailed'` |
| `StockChartLegendPosition` | `'TopLeft'`, `'TopRight'`, `'BottomLeft'`, `'BottomRight'` |
| `StockChartPointSelectSource` | `'Chart'`, `'DataTable'`, `'Keyboard'`, `'Programmatic'` |
| `StockChartTopToolbarToolType` | `'DataTable'`, `'PeriodSelector'`, `'DateRangePicker'`, `'SeriesType'`, `'Trendline'`, `'Indicators'`, `'Export'`, `'Print'` |
| `StockChartPdfPageOrientation` | `'Portrait'`, `'Landscape'` |
| `StockChartPeriodIntervalType` | `'Years'`, `'Quarter'`, `'Months'`, `'Weeks'`, `'Days'`, `'Hours'`, `'Minutes'`, `'Seconds'`, `'YTD'`, `'All'` |
| `StockChartMagnetMode` | `'None'`, `'Weak'`, `'Strong'` |
| `StockChartSnapTarget` | `'OHLC'`, `'Open'`, `'High'`, `'Low'`, `'Close'` |
| `StockChartDrawingPersistenceScope` | `'SymbolInterval'`, `'Symbol'`, `'Global'` |
| `StockChartZoomToolbarItem` | `'ZoomIn'`, `'ZoomOut'`, `'Pan'`, `'Reset'` |
| `StockChartDrawingToolType` | `'Select'`, `'Pan'`, plus every drawing type below |

`StockChartDrawingToolType` additionally accepts these drawing types (the internal `StockChartDrawingType` union is not exported by name; the drawing-tool module exports the same values as `DrawingType`):

| Group | Values |
|---|---|
| Lines | `'TrendLine'`, `'Ray'`, `'InfoLine'`, `'ExtendedLine'`, `'TrendAngle'`, `'HorizontalLine'`, `'HorizontalRay'`, `'CrossLine'`, `'VerticalLine'`, `'ParallelChannel'`, `'RegressionTrend'`, `'FlatTopBottom'`, `'DisjointChannel'` |
| Gann and Fibonacci | `'FibRetracement'`, `'FibExtension'`, `'Pitchfork'`, `'SchiffPitchfork'`, `'ModifiedSchiffPitchfork'`, `'InsidePitchfork'`, `'FibChannel'`, `'FibTimeZone'`, `'GannBox'`, `'GannSquare'`, `'GannSquareFixed'`, `'GannFan'`, `'FibSpeedFan'`, `'FibTrendTime'`, `'FibCircles'`, `'Pitchfan'`, `'FibSpiral'`, `'FibSpeedArcs'`, `'FibWedge'` |
| Shapes | `'Rectangle'`, `'RotatedRectangle'`, `'Circle'`, `'Ellipse'`, `'Triangle'`, `'Polyline'`, `'Path'`, `'Curve'`, `'Arc'`, `'DoubleCurve'`, `'Brush'`, `'Highlighter'` |
| Annotations | `'Text'`, `'AnchoredText'`, `'Note'`, `'AnchoredNote'`, `'Callout'`, `'Comment'`, `'PriceLabel'`, `'PriceNote'`, `'ArrowMarker'`, `'ArrowMarkLeft'`, `'ArrowMarkRight'`, `'ArrowMarkUp'`, `'ArrowMarkDown'`, `'FlagMark'` |
| Patterns | `'XABCDPattern'`, `'CypherPattern'`, `'ABCDPattern'`, `'TrianglePattern'`, `'ThreeDrives'`, `'HeadAndShoulders'`, `'ElliottImpulse'`, `'ElliottTriangle'`, `'ElliottTripleCombo'`, `'ElliottCorrection'`, `'ElliottDoubleCombo'`, `'CyclicLines'`, `'TimeCycles'`, `'SineLine'` |
| Measurement | `'LongPosition'`, `'ShortPosition'`, `'Forecast'`, `'DateRange'`, `'PriceRange'`, `'DatePriceRange'`, `'BarsPattern'`, `'GhostFeed'`, `'Projection'`, `'FixedRangeVolumeProfile'` |

Event-related literals from the drawing-tool module: `StockChartDrawingEventName` (`'drawingStart'`, `'drawingChange'`, `'drawingComplete'`, `'drawingSelect'`, `'drawingRemove'`) and `StockChartDrawingAction` (`'Create'`, `'Move'`, `'Edit'`, `'Style'`, `'Text'`, `'Remove'`, `'Clone'`, `'Layer'`, `'Lock'`, `'Visibility'`, `'Group'`, `'Import'`, `'Template'`, `'Undo'`, `'Redo'`, `'Clear'`).

## Common mistakes

- Passing `width={500}` or `height={400}`. Both are strings: `width="500px"`.
- Looking for `enableRtl`, `scaleMode`, `animation`, `selectedRange`, `toolbar` or `legend` on `StockChart`. They are not root props. Use the `Provider` `dir`, the Y axis, the child settings components or the series.
- Using a Chart-only series type (`'Column'`, `'Area'`, `'Pie'`) on `StockChartSeries`. Only `'Line'`, `'Spline'`, `'Hilo'`, `'HiloOpenClose'` and `'Candle'` exist. `'Area'` and `'StepLine'` are valid only for the Range Navigator overview.
- Giving a controlled `selectedRange` and not applying `rangeChange`. The slider snaps back.
- Using uppercase price fields in `stockEvents.placeAt` (`'Close'`). The literals are lowercase.
- Calling `ref.current.export('png')`. Export types are uppercase.

## See also

- [events.md](events.md)
