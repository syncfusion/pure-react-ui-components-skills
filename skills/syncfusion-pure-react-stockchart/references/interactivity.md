# Interactivity Reference

This reference covers pointer, touch and keyboard behaviour of `StockChart`: the tooltip, the crosshair, zooming and panning, highlighting, point selection and mouse events. All of these are declarative children placed directly inside `StockChart` (or a settings component), or event props on `StockChart`.

## Component hierarchy

```tsx
import {
  StockChart,
  StockChartSeries,
  StockChartSeriesCollection,
  StockChartTooltip,
  StockChartCrosshair,
  StockChartZoomSettings,
  StockChartHighlight,
} from '@syncfusion/react-stockchart';

<StockChart id="stock" width="100%" height="520px">
  <StockChartSeriesCollection>
    <StockChartSeries name="Price" type="Candle" dataSource={data}
      xField="date" open="open" high="high" low="low" close="close" volume="volume" />
  </StockChartSeriesCollection>
  <StockChartTooltip enable={true} />
  <StockChartCrosshair enable={true} lineType="Both" />
  <StockChartZoomSettings mouseWheelZoom={true} pan={true} />
  <StockChartHighlight enable={true} mode="Point" />
</StockChart>
```

Verified rules:

- `StockChartTooltip` and `StockChartTooltipSettings` both configure the tooltip and accept the same props (`StockChartTooltipSettingsProps`). `StockChartTooltip` is a chart child and may also contain gradient children; `StockChartTooltipSettings` is a settings component that renders nothing. Use one of them, not both.
- `StockChartCrosshair` is a chart child. `StockChartCrosshairTooltip` is a child of an axis (`StockChartPrimaryXAxis` / `StockChartPrimaryYAxis`) or of `StockChartCrosshair`.
- `StockChartZoomSettings` and `StockChartHighlight` are chart children placed directly in `StockChart`.
- The tooltip, crosshair, zooming and highlight are all off by default. The data table and Range Navigator are separate features (see [toolbar.md](toolbar.md) and [range-navigator.md](range-navigator.md)).

## Tooltip

Tooltip props (`StockChartTooltipSettingsProps`):

| Prop | Type | Default | Notes |
|------|------|---------|-------|
| `enable` | `boolean` | `false` | Turns the tooltip on. |
| `shared` | `boolean` | `true` | One tooltip groups every visible series and indicator value for the hovered bar. |
| `showMarker` | `boolean` | `false` | Marker at the hovered bar's close price. |
| `format` | `string` | not documented (generated from the series type) | Format of a financial series entry. Tokens below. |
| `headerText` | `string` | `''` | Header text. Supports tokens. |
| `template` | `(args: StockChartTooltipTemplateProps) => ReactNode` | `null` | Custom content instead of the built-in entries. |
| `position` | `'Fixed' \| 'Nearest'` | `'Fixed'` | Placement behaviour. |
| `location` | `{ x: number; y: number }` | `{ x: 0, y: 0 }` | Pixel position relative to the chart area. Documented for `Fixed` position. |
| `fill` | `string` | `''` | Empty means the theme tooltip color. |
| `opacity` | `number` | `0.75` | Background opacity. |
| `textStyle` | `StockChartFontProps` | theme typography | `fontFamily`, `fontSize`, `fontStyle`, `fontWeight`, `color`, `opacity`. |
| `border` | `StockChartBorderProps` | `{ color: '', width: 0, dashArray: '' }` | Outline. |
| `showHeaderLine` | `boolean` | `true` | Divider between header and entries. |
| `showNearestPoint` | `boolean` | `true` | Shared tooltip: use the nearest bar when the pointer is in a gap. |
| `showNearestTooltip` | `boolean` | `false` | Non-shared tooltip: show the nearest bar when not directly over a point. |
| `enableAnimation` | `boolean` | `true` | Animate movement between bars. |
| `duration` | `number` | `300` | Movement animation, ms. |
| `fadeOutDuration` | `number` | `1000` | Fade-out time, ms. |
| `fadeOutMode` | `'Click' \| 'Move'` | `'Move'` | When the tooltip hides after touch or pen interaction. |
| `enableTextWrap` | `boolean` | `false` | Wrap long lines instead of widening the tooltip. |

Format tokens: `${point.x}`, `${point.y}`, `${point.open}`, `${point.high}`, `${point.low}`, `${point.close}`, `${point.volume}`, `${point.index}`, `${series.name}`, `${point.data.<field>}`. An inline number format may follow a colon, for example `${point.close:n2}`.

### Basic and formatted tooltip

```tsx
import {
  StockChart, StockChartSeries, StockChartSeriesCollection, StockChartTooltip,
} from '@syncfusion/react-stockchart';

const data = [
  { date: new Date(2024, 0, 2), open: 100, high: 105, low: 98, close: 103, volume: 1200 },
  { date: new Date(2024, 0, 3), open: 103, high: 108, low: 101, close: 107, volume: 1500 },
  { date: new Date(2024, 0, 4), open: 107, high: 109, low: 102, close: 104, volume: 900 },
];

export default function App() {
  return (
    <StockChart id="tooltip-stock" width="100%" height="480px">
      <StockChartSeriesCollection>
        <StockChartSeries name="ACME" type="Candle" dataSource={data}
          xField="date" open="open" high="high" low="low" close="close" volume="volume" />
      </StockChartSeriesCollection>
      <StockChartTooltip
        enable={true}
        shared={false}
        showMarker={true}
        headerText="${series.name}"
        format="O: ${point.open} H: ${point.high} L: ${point.low} C: ${point.close:n2}"
      />
    </StockChart>
  );
}
```

### Template

`template` receives `StockChartTooltipTemplateProps`: `header`, `shared`, `items` (`StockChartTooltipItem[]`), `x` (Date of the bar) and `pointIndex`. Each item has `series` (`index`, `name`, `type`, `category` of `'Series' | 'Indicator'`, `lineName?`, `color`), `point` (`index`, `x`, `open`, `high`, `low`, `close`, `volume`, `y`), `data` (`StockChartPointData`) and `text`.

```tsx
<StockChartTooltip
  enable={true}
  template={(args) => (
    <div style={{ padding: 6 }}>
      <strong>{args.x.toDateString()}</strong>
      {args.items.map((item) => (
        <div key={item.series.index + (item.series.lineName ?? '')} style={{ color: item.series.color }}>
          {item.series.name}: {item.point.close}
        </div>
      ))}
    </div>
  )}
/>
```

### Position and fade-out

```tsx
<StockChartTooltip enable={true} position="Nearest" fadeOutMode="Click" fadeOutDuration={500} />
<StockChartTooltip enable={true} position="Fixed" location={{ x: 20, y: 20 }} />
```

### Render events

Set on `StockChart`. Both can change content or set `cancel = true`.

| Event | Argument | Fires |
|-------|----------|-------|
| `tooltipRender` | `StockChartTooltipRenderEvent`: `name`, `cancel`, `text`, `textStyle`, `headerText`, `series`, `point`, `data` | Before a non-shared tooltip renders. |
| `sharedTooltipRender` | `StockChartSharedTooltipRenderEvent`: `name`, `cancel`, `text: string[]`, `textStyle`, `headerText`, `series[]`, `point[]`, `data[]` | Before a shared tooltip renders. An empty text removes that entry. |

```tsx
<StockChart
  tooltipRender={(args) => { args.headerText = 'Quote'; }}
  sharedTooltipRender={(args) => { args.text = args.text.map((t) => t.toUpperCase()); }}
>
  {/* ... */}
</StockChart>
```

## Crosshair

`StockChartCrosshair` props (`StockChartCrosshairProps`):

| Prop | Type | Default | Notes |
|------|------|---------|-------|
| `enable` | `boolean` | `false` | |
| `lineType` | `'Vertical' \| 'Horizontal' \| 'Both'` | `'Both'` | |
| `lineStyle` | `{ color?, width?, dashArray?, opacity? }` | `{ color: '', width: 1, dashArray: '' }` for the prop; the line-style interface documents `dashArray` `'5,5'` and `opacity` `1` | Empty color uses the theme. |
| `snap` | `boolean` | `true` | Snap to the nearest data point or follow the pointer. |
| `highlightCategory` | `boolean` | `false` | Category axes only. |

`StockChartCrosshairTooltip` (`StockChartCrosshairTooltipProps`): `enable` (`false`), `fill` (`''`), `textStyle` (`StockChartFontProps`), `formatter` (`(value: number, text: string) => string | boolean`, default `null`). It shows the axis value label at the axis edge.

```tsx
<StockChart id="crosshair-stock" width="100%" height="480px">
  <StockChartSeriesCollection>
    <StockChartSeries name="ACME" type="Line" dataSource={data} xField="date" close="close" />
  </StockChartSeriesCollection>
  <StockChartCrosshair enable={true} lineType="Both" snap={false}
    lineStyle={{ color: '#888', width: 1, dashArray: '4,4' }} />
  <StockChartPrimaryXAxis>
    <StockChartCrosshairTooltip enable={true} />
  </StockChartPrimaryXAxis>
  <StockChartPrimaryYAxis>
    <StockChartCrosshairTooltip enable={true} formatter={(value, text) => text} />
  </StockChartPrimaryYAxis>
</StockChart>
```

Import `StockChartCrosshair`, `StockChartCrosshairTooltip`, `StockChartPrimaryXAxis` and `StockChartPrimaryYAxis` from `@syncfusion/react-stockchart`.

## Zooming and panning

`StockChartZoomSettings` props (`StockChartZoomSettingsProps`):

| Prop | Type | Default | Notes |
|------|------|---------|-------|
| `selectionZoom` | `boolean` | `false` | Drag a rectangle to zoom. |
| `mouseWheelZoom` | `boolean` | `false` | |
| `pinchZoom` | `boolean` | `false` | Touch pinch. |
| `pan` | `boolean` | `false` | Pan without toolbar interaction. |
| `mode` | `'XY' \| 'X' \| 'Y'` | `'XY'` | Axes affected. |
| `toolbar` | `StockChartZoomToolbarProps` | `{ visible: false, items: ['ZoomIn', 'ZoomOut', 'Pan', 'Reset'] }` | Zoom toolbar. |

`toolbar` fields: `visible`, `items` (`'ZoomIn' | 'ZoomOut' | 'Pan' | 'Reset'`), `position` (`{ hAlign?: 'Left' | 'Center' | 'Right'; vAlign?: 'Top' | 'Center' | 'Bottom'; x?: number; y?: number }`, default `{ hAlign: 'Right', vAlign: 'Top', x: 0, y: 0 }`).

```tsx
<StockChartZoomSettings
  selectionZoom={true}
  mouseWheelZoom={true}
  pinchZoom={true}
  pan={true}
  mode="X"
  toolbar={{ visible: true, items: ['ZoomIn', 'ZoomOut', 'Pan', 'Reset'], position: { hAlign: 'Right', vAlign: 'Top' } }}
/>
```

Events on `StockChart`: `zooming` (`ZoomStartEvent`, set `cancel` to reject) and `zoomComplete` (`ZoomEndEvent`). Both types come from `@syncfusion/react-charts`. A zoom that changes the visible range is also reported by `rangeChange` with `source: 'Chart'` and moves the Range Navigator and period selector, see [range-navigator.md](range-navigator.md).

## Highlight

`StockChartHighlight` props: `enable` (`false`), `mode` (`'Point' | 'Series' | 'Cluster'`, default `'None'` in the props interface), `fill` (`''`).

```tsx
<StockChartHighlight enable={true} mode="Series" fill="#eeeeee" />
```

When `enable` is `false` the chart passes mode `'None'` to the underlying chart. Note that the `mode` default `'None'` is not part of the `StockChartHighlightMode` union (`Point | Series | Cluster`); set `mode` explicitly together with `enable`.

## Point selection

A bar is selected by clicking a primary-series point (first series), by choosing a row in the data table, by keyboard, or programmatically. The `pointSelect` event reports it.

`StockChartPointSelectEvent`:

| Field | Type | Notes |
|-------|------|-------|
| `name` | `'pointSelect'` | |
| `cancel` | `boolean` | Set `true` to cancel the change. |
| `index` | `number \| null` | Bar index in the primary series; `null` when cleared. |
| `time` | `number \| null` | Time of the bar (epoch ms); `null` when cleared. |
| `source` | `'Chart' \| 'DataTable' \| 'Keyboard' \| 'Programmatic'` | Origin. |

```tsx
<StockChart
  pointSelect={(args) => {
    if (args.source === 'DataTable') { args.cancel = true; }
    console.log(args.index, args.time, args.source);
  }}
>
  {/* ... */}
</StockChart>
```

Keyboard (chart host focused, no Alt/Ctrl/Meta): `ArrowLeft` / `ArrowRight` move the selection, `Home` / `End` jump to the first / last visible bar, `Escape` clears, `P` pins or releases the legend on the selected bar (`legendPinChange` event with `time`). The selected bar is announced to screen readers.

## Mouse and click events

| Event | Argument | Notes |
|-------|----------|-------|
| `mouseMove` | `ChartMouseEvent` (from `@syncfusion/react-charts`) | Pointer moves over the chart. |
| `mouseClick` | `ChartMouseEvent` | Chart click. |
| `pointClick` | `PointClickEvent` | A rendered point is clicked. |
| `resized` | `StockChartResizeEvent` (`previousSize`, `currentSize`) | Container resized. |

## Common mistakes

- Expecting the tooltip, crosshair or zoom to work without `enable` / the zoom flags: all default to off.
- Declaring both `StockChartTooltip` and `StockChartTooltipSettings`.
- Using `ChartTooltip`, `ChartCrosshair` or `ChartZoomSettings` names from `@syncfusion/react-charts`: use the `StockChart*` components.
- Using Chart-only trackball or selection modes: StockChart exposes only `pointSelect` (bar selection) and highlight modes `Point | Series | Cluster`.

## See also

- [toolbar.md](toolbar.md)
- [range-navigator.md](range-navigator.md)
- [period-selector.md](period-selector.md)
- [print-and-export.md](print-and-export.md)
