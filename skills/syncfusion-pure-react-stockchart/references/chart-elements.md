# Chart Elements Reference

This reference covers the text and decoration elements of the Stock Chart: title and subtitle, plot area, annotations, markers with data labels, series labels, last value labels, gradients, and stock event markers. Trendlines and indicators have their own files.

## Where each element goes

| Component | Parent | Cardinality |
|---|---|---|
| `StockChartTitle`, `StockChartSubtitle`, `StockChartArea` | `StockChart` | one each |
| `StockChartAnnotations` > `StockChartAnnotation` | `StockChart` | one group, many annotations |
| `StockChartMarker` | `StockChartSeries` | one per series |
| `StockChartDataLabel` | `StockChartMarker` | one per marker |
| `StockChartSeriesLabel`, `StockChartLastValueLabel` | `StockChartSeries` | one each per series |
| `StockChartLinearGradient` / `StockChartRadialGradient` | series, marker, trendline, indicator or tooltip | one gradient per parent |
| `StockChartGradientColorStop` | a gradient | many |
| `stockEvents` | prop of `StockChart` | array |

A second declaration of a "one per parent" element is ignored and the first is used. A parent cannot have both a linear and a radial gradient; the linear one wins.

## Title and subtitle

`StockChartTitle` and `StockChartSubtitle` share `StockChartTitleProps`, which extends `StockChartFontProps`.

| Prop | Type | Default | Notes |
|---|---|---|---|
| `text` | `string` | `''` | Title text. Nothing is shown when empty. |
| `align` | `StockChartHorizontalAlignment` | `'Center'` | `'Left'`, `'Center'`, `'Right'`. |
| `background` | `string` | `'transparent'` | |
| `border` | `StockChartBorderProps` | `{ color: '', width: 1, dashArray: '' }` | |
| `opacity` | `number` | `1` | |
| `textOverflow` | `StockChartTextOverflow` | `'Wrap'` | `'Wrap'`, `'Trim'`, `'None'`. |
| `fontFamily`, `fontSize`, `fontStyle`, `fontWeight`, `color` | `string` | `''` | Font props are flat on the title, not nested in `font`. |

```tsx
<StockChartTitle text="ACME Corp (ACME)" align="Left" fontSize="18px" fontWeight="600" />
<StockChartSubtitle text="Daily, USD" align="Left" color="#6b7280" />
```

## Chart area

`StockChartArea` styles the plot area. Props: `border` (`{ color: '', width: 0, dashArray: '' }`), `background` (`'transparent'`), `opacity` (`1`), `backgroundImage` (`''`), `width` (`string`, default `null`) and `margin` (`{ left: 0, right: 0, top: 0, bottom: 0 }`).

```tsx
<StockChartArea background="#fafafa" border={{ color: '#d1d5db', width: 1 }} margin={{ left: 4, right: 4 }} />
```

The root `StockChart` has its own `background`, `backgroundImage`, `border` and `margin` (default margin is 10 pixels on each side) for the whole component.

## Annotations

Annotations place HTML, text or an element id at a chart position. Place `StockChartAnnotation` inside `StockChartAnnotations`.

| Prop | Type | Default | Notes |
|---|---|---|---|
| `x` | `string \| Date \| number` | `null` | Axis value for `Point`, pixels for `Pixel`. |
| `y` | `string \| number` | `null` | Axis value for `Point`, pixels for `Pixel`. |
| `content` | `string` | `''` | HTML string, plain text or a DOM element id. |
| `coordinateUnit` | `'Pixel' \| 'Point'` | `'Point'` | `StockChartAnnotationCoordinateUnit`. Applies to both `x` and `y`. |
| `hAlign` | `HorizontalAlignment` | `'Center'` | `'Left'`, `'Center'`, `'Right'`. |
| `vAlign` | `VerticalAlignment` | `'Center'` | `'Top'`, `'Center'`, `'Bottom'`. |
| `xAxisName` | `string \| null` | `null` | Named X axis used when `coordinateUnit` is `'Point'`. |
| `yAxisName` | `string \| null` | `null` | Named Y axis used when `coordinateUnit` is `'Point'`. |
| `accessibility` | `StockChartAccessibilityProps` | `{ ariaLabel: '', role: 'img', focusable: false, tabIndex: 0 }` | |

```tsx
<StockChartAnnotations>
  <StockChartAnnotation x={new Date(2025, 1, 14)} y={118} content="Earnings" hAlign="Left" vAlign="Top"
    accessibility={{ ariaLabel: 'Earnings release' }} />
  <StockChartAnnotation coordinateUnit="Pixel" x={20} y={20} content="<b>Demo data</b>" hAlign="Left" vAlign="Top" />
</StockChartAnnotations>
```

Use `Point` to anchor an annotation to a date and price; it moves with zoom and pan. Use `Pixel` for fixed overlays.

## Markers and data labels

`StockChartMarker` draws a symbol at each data point of the series. Put `StockChartDataLabel` inside it for labels.

| Marker prop | Type | Default |
|---|---|---|
| `visible` | `boolean` | `false` |
| `width`, `height` | `number` | `5`, `5` |
| `shape` | `StockChartMarkerShape \| null` | `null` |
| `filled` | `boolean` | `false` (treated as `true` when `fill` is set) |
| `fill` | `string \| null` | `''` |
| `border` | `StockChartBorderProps` | `{ color: '', width: 2, dashArray: '' }` |
| `opacity` | `number` | `1` |
| `offset` | `{ x?: number; y?: number }` | `{ x: 0, y: 0 }` |
| `highlightable` | `boolean` | `true` |
| `imageUrl` | `string` | `''` (used when `shape` is `'Image'`) |

`StockChartMarkerShape`: `Circle`, `Rectangle`, `Triangle`, `Diamond`, `Pentagon`, `Star`, `Cross`, `Plus`, `InvertedTriangle`, `HorizontalLine`, `VerticalLine`, `Image`, `None`.

| Data label prop | Type | Default |
|---|---|---|
| `visible` | `boolean` | `false` |
| `showZero` | `boolean` | `true` |
| `labelField` | `string \| null` | `''` (data field whose value is shown) |
| `format` | `string \| null` | `''` (for example `'C'`, `'n1'`, `'P'`) |
| `position` | `StockChartDataLabelPosition` | `'Auto'` (`Outer`, `Auto`, `Top`, `Bottom`, `Middle`) |
| `textAlign` | `StockChartHorizontalAlignment` | `'Center'` |
| `fill` | `string` | `'transparent'` |
| `opacity` | `number` | `1` |
| `border` | `StockChartBorderProps` | `{ color: '', width: 1 }` |
| `borderRadius` | `{ x?: number; y?: number }` | `{ x: 5, y: 5 }` |
| `margin` | `StockChartMarginProps` | `{ left: 5, right: 5, top: 5, bottom: 5 }` |
| `font` | `StockChartFontProps` | theme font |
| `rotationAngle`, `enableRotation` | `number`, `boolean` | `0`, `false` |
| `intersectMode` | `StockChartDataLabelIntersectMode` | `'Hide'` (`None`, `Hide`, `Rotate90`) |
| `formatter` | `(index: number, text: string) => string \| boolean` | `null` |
| `template` | `(data: StockChartDataLabelTemplateProps) => JSX.Element \| null` | `null` |

The template receives `x`, `y`, `label`, `seriesIndex` and `pointIndex`.

```tsx
<StockChartSeries type="Line" dataSource={data} xField="date" close="close" name="Close">
  <StockChartMarker visible shape="Circle" width={6} height={6} fill="#2563eb">
    <StockChartDataLabel visible labelField="close" position="Top" format="n1" borderRadius={{ x: 4, y: 4 }}
      font={{ fontSize: '11px', color: '#111827' }} />
  </StockChartMarker>
</StockChartSeries>
```

Markers and labels draw from the points that are rendered. While any marker is declared, the Stock Chart does not merge bars, so very large data sets stay at full resolution.

## Series label

`StockChartSeriesLabel` writes the series name or custom text on the plot.

| Prop | Type | Default |
|---|---|---|
| `visible` | `boolean` | `false` |
| `text` | `string` | `''` |
| `font` | `StockChartFontProps` | `{ fontSize: '14px', fontStyle: 'Normal', fontWeight: 'Normal', opacity: 1, ... }` |
| `background` | `string` | `'transparent'` |
| `border` | `StockChartBorderProps` | `{ color: '', width: 0, dashArray: '' }` |
| `opacity` | `number` | `1` |
| `showOverlapText` | `boolean` | `false` |

## Last value label

`StockChartLastValueLabel` shows the latest value at the edge of the visible range.

| Prop | Type | Default |
|---|---|---|
| `enable` | `boolean` | `false` |
| `background` | `string` | `''` |
| `font` | `StockChartFontProps` | `{ fontSize: '12px', fontFamily: 'Roboto', fontWeight: 'Normal', fontStyle: 'Normal', opacity: 1, color: '' }` |
| `border` | `StockChartBorderProps` | `{ color: '#D3D3D3', width: 1, dashArray: '' }` |
| `lineStyle` | `{ color?: string; width?: number; dashArray?: string }` | `{ width: 1, color: '', dashArray: '' }` |
| `rx`, `ry` | `number` | `5`, `5` (corner radius of the label background) |

```tsx
<StockChartSeries type="Candle" dataSource={data} xField="date" open="open" high="high" low="low" close="close" volume="volume">
  <StockChartLastValueLabel enable background="#111827" font={{ color: '#ffffff', fontSize: '12px' }}
    lineStyle={{ color: '#111827', width: 1, dashArray: '3,3' }} rx={3} ry={3} />
  <StockChartSeriesLabel visible text="ACME" />
</StockChartSeries>
```

## Gradients

Use a gradient child to fill supported elements (series, marker, trendline, indicator, tooltip). A gradient holds `StockChartGradientColorStop` children.

`StockChartLinearGradient`: `x1` (`0`), `y1` (`0`), `x2` (`1`), `y2` (`0`); values are numbers or strings. `StockChartRadialGradient`: `cx` (`'50%'`), `cy` (`'50%'`), `r` (`'50%'`), `fx`, `fy` (`''`).

`StockChartGradientColorStop`: `color` (required string), `offset` (number from 0 to 100, or a percentage string; default `''`), `opacity` (`1`). Use `offset` explicitly; the default is an empty string.

```tsx
<StockChartSeries type="Line" dataSource={data} xField="date" close="close">
  <StockChartLinearGradient x1={0} y1={0} x2={0} y2={1}>
    <StockChartGradientColorStop offset={0} color="#2563eb" opacity={0.9} />
    <StockChartGradientColorStop offset={100} color="#2563eb" opacity={0.2} />
  </StockChartLinearGradient>
</StockChartSeries>

<StockChartTooltip enable shared>
  <StockChartRadialGradient cx="50%" cy="50%">
    <StockChartGradientColorStop offset={0} color="#ffffff" />
    <StockChartGradientColorStop offset={100} color="#e5e7eb" />
  </StockChartRadialGradient>
</StockChartTooltip>
```

## Stock events (event markers)

Event markers are enabled with the root `stockEvents` prop, an array of `StockChartStockEventProps`. They are not declarative children. They render only when the array is non-empty, and each marker sits on the bar nearest to its date.

| Prop | Type | Default | Notes |
|---|---|---|---|
| `date` | `Date \| number \| string` | required | Event date. |
| `text` | `string` | `''` | Text inside text-bearing marker types. |
| `description` | `string` | `''` | Tooltip and accessible name. |
| `type` | `StockChartEventMarkerType` | `'Circle'` | See below. |
| `border` | `StockChartBorderProps` | `{ color: 'black', width: 1, dashArray: '' }` | |
| `background` | `string` | `'transparent'` | Marker fill. |
| `showOnSeries` | `boolean` | `true` | `false` places the marker at the bottom of the price pane. |
| `placeAt` | `'open' \| 'high' \| 'low' \| 'close'` | `'close'` | Price used for vertical position. |
| `textStyle` | `StockChartFontProps` | theme typography | |
| `seriesIndexes` | `number[]` | `[]` | Empty shows the event on every visible series. |

`StockChartEventMarkerType`: `Circle`, `Square`, `Flag`, `Text`, `Sign`, `Triangle`, `InvertedTriangle`, `ArrowUp`, `ArrowDown`, `ArrowLeft`, `ArrowRight`, `Pin`.

```tsx
<StockChart
  height="520px"
  stockEvents={[
    { date: new Date(2025, 1, 14), type: 'Flag', text: 'E', description: 'Q4 earnings', background: '#fde68a', placeAt: 'high' },
    { date: new Date(2025, 2, 3), type: 'ArrowDown', description: 'Guidance cut', background: '#fecaca', showOnSeries: false },
  ]}
>
  {/* series and other children */}
</StockChart>
```

## Border radius

Only these elements expose a corner radius: data label `borderRadius` (`{ x, y }`, default 5 and 5) and last value label `rx` and `ry` (default 5 and 5). Other elements have no radius prop.

## Fonts

Text elements take a font object: `StockChartFontProps` has `fontFamily`, `fontSize`, `fontStyle`, `fontWeight`, `color` and `opacity` (default `1`). All strings default to `''`, which uses the theme font. Title and subtitle take these props directly; data labels, series labels, last value labels and event `textStyle` take them as an object.

## Common mistakes

- Putting `StockChartDataLabel` directly under `StockChartSeries`. It must be inside `StockChartMarker`.
- Looking for a component to declare event markers. Use the `stockEvents` prop.
- Passing `font` to `StockChartTitle`. Use `fontSize`, `fontFamily`, and so on directly.
- Mixing `coordinateUnit="Pixel"` with date values in `x`.
- Declaring both a linear and a radial gradient on the same parent.
- Using Chart-only features that StockChart does not declare, such as `ChartAnnotationCollection` or `ChartLegend`. Use the `StockChart*` names.

## See also

- [technical-indicators.md](technical-indicators.md)
- [trendlines.md](trendlines.md)
- [legend-and-data-table.md](legend-and-data-table.md)
