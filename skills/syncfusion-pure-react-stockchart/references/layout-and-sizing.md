# Layout and Sizing

The Stock Chart is one root `div` that stacks a top toolbar, a body (drawing palette plus chart plus drawing overlay) and a range navigator. The root size comes from `width` and `height`. The chart area is measured from the chart container with a `ResizeObserver`, so the chart follows its parent when sizes are relative.

## Root size

| Prop | Type | Default | Notes |
|---|---|---|---|
| `width` | `string` | `null` | Pixels (`'800px'`) or percent (`'100%'`) |
| `height` | `string` | `null` | When unset, the root uses `height: inherit` |
| `id` | `string` | `''` | Id of the root element |

A chart with no resolved height has a zero-height chart container, so nothing is drawn. Always give a `height`, or make sure a parent has a definite height and use `height="100%"`.

```tsx
import { StockChart, StockChartSeries, StockChartSeriesCollection } from '@syncfusion/react-stockchart';

interface Bar { date: Date; open: number; high: number; low: number; close: number; volume: number; }
const data: Bar[] = [
  { date: new Date(2026, 0, 5), open: 100, high: 105, low: 98, close: 103, volume: 12000 },
  { date: new Date(2026, 0, 6), open: 103, high: 108, low: 101, close: 107, volume: 15000 },
];

export default function Fixed() {
  return (
    <StockChart id="fixed" width="100%" height="600px">
      <StockChartSeriesCollection>
        <StockChartSeries type="Candle" dataSource={data} xField="date"
          open="open" high="high" low="low" close="close" volume="volume" />
      </StockChartSeriesCollection>
    </StockChart>
  );
}
```

## Responsive container

Use `width="100%"` and a parent with a defined height.

```tsx
<div style={{ height: '70vh', minWidth: 0 }}>
  <StockChart width="100%" height="100%">{/* children */}</StockChart>
</div>
```

In flex or grid layouts, add `min-width: 0` to the parent so the chart can shrink. The chart reports container size changes through the `resized` event.

## The `resized` event

`resized(args: StockChartResizeEvent)` fires when the root element is resized. The args are `{ name: 'resized', previousSize: StockChartSize, currentSize: StockChartSize }`. `StockChartSize` has `width` and `height` in pixels.

```tsx
<StockChart width="100%" height="500px"
  resized={(args) => console.log(args.previousSize, args.currentSize)}>
  {/* children */}
</StockChart>
```

## Margin and chart area

| Prop | Component | Default | Notes |
|---|---|---|---|
| `margin` | `StockChart` | `{ top: 10, right: 10, bottom: 10, left: 10 }` | Space between the chart's outer edge and its chart area (pixels) |
| `margin` | `StockChartArea` | `{ left: 0, right: 0, top: 0, bottom: 0 }` | Spacing inside the plot area |
| `width` | `StockChartArea` | `null` | Fixed plot-area width, for example `'500px'` |

```tsx
<StockChart width="100%" height="500px" margin={{ top: 20, right: 40, bottom: 10, left: 10 }}>
  {/* children */}
</StockChart>
```

## Vertical regions

From top to bottom inside the root:

1. Top toolbar (`StockChartToolbarSettings`). Omitted when `enable={false}`.
2. Body: the drawing palette (`StockChartDrawingToolSettings`, default `enable` true) beside the chart container.
3. Range navigator (`StockChartRangeNavigatorSettings`), with `height` default `'90px'`. Omitted when `enable={false}`. The chart gets the remaining height.
4. Data Table dialog, rendered as a modal over the root (it takes no layout space).

Turning off the toolbar, the navigator and the drawing tools gives the most room for the plot.

```tsx
import {
  StockChart, StockChartDrawingToolSettings, StockChartRangeNavigatorSettings, StockChartToolbarSettings,
  StockChartSeries, StockChartSeriesCollection
} from '@syncfusion/react-stockchart';

<StockChart width="100%" height="420px">
  <StockChartSeriesCollection>
    <StockChartSeries type="Candle" dataSource={data} xField="date" open="open" high="high" low="low" close="close" volume="volume" />
  </StockChartSeriesCollection>
  <StockChartToolbarSettings enable={false} />
  <StockChartDrawingToolSettings enable={false} />
  <StockChartRangeNavigatorSettings enable={true} height="60px" />
</StockChart>
```

## Price pane, indicator panes and volume

Pane indicators are `AccumulationDistribution`, `Atr`, `Macd`, `Momentum`, `Rsi` and `Stochastic`. Overlay indicators are `Sma`, `Ema`, `Tma` and `BollingerBands`, drawn on the price pane. The pane heights are fixed by `getPaneLayout` in `utils/helper.tsx`, not by a prop:

| Pane indicators active | Height of each indicator pane | Price pane |
|---|---|---|
| 0 | none | 100% |
| 1 | 25% | 75% |
| 2 | 20% each | 60% |
| 3 or more | `floor(60 / count)`% each | rest |

Volume is read from the series `volume` field (default `'volume'`). Records with a missing volume count as 0. See [data-binding.md](data-binding.md) for field mapping. The price axis is on the right by default: `opposedPosition` defaults to `true` for the primary Y axis in the chart view (when unset). Set `opposedPosition={false}` on `StockChartPrimaryYAxis` to move it left.

## Legend position

`StockChartLegendSettings` `position` places the legend in a corner of the price pane. Default `'TopLeft'`. Values: `'TopLeft'`, `'TopRight'`, `'BottomLeft'`, `'BottomRight'`.

## Common mistakes

- No `height` and a parent without height: the chart is empty (the layout shows nothing until the chart container has a positive width and height).
- Percent height inside an auto-height parent.
- Rendering in a hidden tab (`display: none`): size is 0 until it is shown. The observer re-measures when it becomes visible.
- Setting a huge `margin` that leaves no plot room.

## See also

- [styling-and-theming.md](styling-and-theming.md)
- [accessibility.md](accessibility.md)
- [troubleshooting.md](troubleshooting.md)
- [advanced-patterns.md](advanced-patterns.md)
