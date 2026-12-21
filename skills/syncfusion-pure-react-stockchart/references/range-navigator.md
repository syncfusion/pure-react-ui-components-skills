# Range Navigator Reference

The Range Navigator is the overview strip below the main `StockChart`. It draws the primary series in miniature and lets the user drag handles to choose the visible range. It is built into `StockChart` and configured with `StockChartRangeNavigatorSettings`, a settings component placed directly inside `StockChart` that renders nothing itself. There is no separate Range Navigator component in this package; its public types are in `base/navigator-public.ts`.

## Basic usage

```tsx
import {
  StockChart,
  StockChartSeries,
  StockChartSeriesCollection,
  StockChartRangeNavigatorSettings,
} from '@syncfusion/react-stockchart';

const data = Array.from({ length: 60 }, (_, i) => ({
  date: new Date(2024, 0, i + 1),
  open: 100 + i, high: 108 + i, low: 95 + i, close: 104 + i, volume: 1000 + i * 10,
}));

export default function App() {
  return (
    <StockChart id="navigator-stock" width="100%" height="560px">
      <StockChartSeriesCollection>
        <StockChartSeries name="ACME" type="Candle" dataSource={data}
          xField="date" open="open" high="high" low="low" close="close" volume="volume" />
      </StockChartSeriesCollection>
      <StockChartRangeNavigatorSettings seriesType="Line" height="80px" allowSnapping={true} />
    </StockChart>
  );
}
```

The navigator is shown by default (`enable` is `true`). It renders only when the chart has data. The overview is built from the first series, which is the primary financial series.

## StockChartRangeNavigatorSettings props

| Prop | Type | Default | Notes |
|------|------|---------|-------|
| `enable` | `boolean` | `true` | `false` removes the navigator. |
| `height` | `string` | `'90px'` | Rendered height including the selection controls. The numeric part is used, so use pixel values such as `'80px'`. |
| `seriesType` | `'Line' \| 'Area' \| 'StepLine'` | `'Area'` | Style of the overview. These are the only navigator types. |
| `animation` | `{ enable?, duration?, delay? }` | `{ enable: true, duration: 1000, delay: 0 }` | Overview reveal animation. |
| `selectedRange` | `[Date, Date] \| null` | `null` | Controlled visible range. |
| `allowSnapping` | `boolean` | `false` | Handles snap to the nearest data point while dragging. |
| `enableDeferredUpdate` | `boolean` | `false` | Commit the range only after the drag ends. |
| `disableRangeSelector` | `boolean` | `false` | Hide the selection controls but keep the overview. |
| `tooltip` | `StockChartNavigatorTooltipProps` | see below | Tooltip while interacting. |
| `navigatorStyleSettings` | `StockChartNavigatorStyleProps` | see below | Handle and region colors. |

### Style (`StockChartNavigatorStyleProps`)

| Prop | Type | Default |
|------|------|---------|
| `thumbColor` | `string` | `''` |
| `thumbWidth` | `number` | `20` |
| `thumbBorder` | `StockChartNavigatorBorderProps` (`color?: string`, `width?: number`) | `{ width: 1, color: '' }` |
| `selectedRegionColor` | `string` | `''` |
| `unselectedRegionColor` | `string` | `''` |

Empty colors use the active theme.

### Tooltip (`StockChartNavigatorTooltipProps`)

| Prop | Type | Default | Notes |
|------|------|---------|-------|
| `enable` | `boolean` | `false` | |
| `fill` | `string` | `''` | |
| `textStyle` | `{ color?, size?, fontFamily?, fontWeight? }` | `{ color: '', size: '12px', fontFamily: '', fontWeight: '' }` | Strings. |
| `format` | `string` | `''` | Format of the tooltip value. |
| `displayMode` | `StockChartNavigatorTooltipDisplayMode` | `'OnDemand'` | `'Always'` or `'OnDemand'`. `'OnDemand'` shows it only while the range is being changed. |

```tsx
<StockChartRangeNavigatorSettings
  seriesType="StepLine"
  tooltip={{ enable: true, displayMode: 'Always', format: 'MMM dd, yyyy', textStyle: { size: '11px' } }}
  navigatorStyleSettings={{
    thumbColor: '#2563eb',
    thumbWidth: 16,
    thumbBorder: { color: '#1d4ed8', width: 1 },
    selectedRegionColor: 'rgba(37, 99, 235, 0.15)',
    unselectedRegionColor: 'rgba(0, 0, 0, 0.08)',
  }}
/>
```

## How it syncs with the main chart

One visible range drives the chart, the navigator, the toolbar period buttons and the date range picker. Changing it from any source updates all of them:

- Dragging the navigator handles (source `'RangeNavigator'`).
- A period button or the date range picker (source `'PeriodSelector'`).
- Zooming or panning the chart (source `'Chart'`), see [interactivity.md](interactivity.md).
- Initial period, data updates or a changed `selectedRange` (source `'Programmatic'`).

### rangeChange event

Set on `StockChart`. `StockChartRangeChangeEvent`:

| Field | Type | Notes |
|-------|------|-------|
| `name` | `'rangeChange'` | |
| `cancel` | `boolean` | Set `true` to reject the proposed range. The navigator returns to the committed range. |
| `start`, `end` | `Date` | Proposed range. |
| `zoomFactor`, `zoomPosition` | `number` | Zoom factor and position of the range. |
| `source` | `'PeriodSelector' \| 'RangeNavigator' \| 'Chart' \| 'Programmatic'` | Origin (`StockChartRangeSource`). |
| `selectedPeriod` | `string \| null` | Text of the matching period, or `null`. |
| `selectedPeriodIndex` | `number` | `-1` when no period matches. |
| `isInteraction` | `boolean` | `true` for user input. |

```tsx
<StockChart
  rangeChange={(args) => {
    if (args.source === 'RangeNavigator' && args.end.getTime() - args.start.getTime() < 7 * 86400000) {
      args.cancel = true; // keep at least one week
    }
  }}
>
  {/* ... */}
</StockChart>
```

### Controlled range

Pass `selectedRange` and update it from `rangeChange`. When the parent does not apply the reported range, the navigator springs back to the committed range.

```tsx
import { useState } from 'react';
import {
  StockChart, StockChartSeries, StockChartSeriesCollection, StockChartRangeNavigatorSettings,
} from '@syncfusion/react-stockchart';

export default function Controlled({ data }: { data: { date: Date; close: number }[] }) {
  const [range, setRange] = useState<[Date, Date]>([new Date(2024, 1, 1), new Date(2024, 2, 1)]);
  return (
    <StockChart
      id="controlled-stock"
      width="100%"
      height="520px"
      rangeChange={(args) => setRange([args.start, args.end])}
    >
      <StockChartSeriesCollection>
        <StockChartSeries name="ACME" type="Line" dataSource={data} xField="date" close="close" />
      </StockChartSeriesCollection>
      <StockChartRangeNavigatorSettings selectedRange={range} />
    </StockChart>
  );
}
```

`selectedRange` also sets the visible range when the navigator is disabled (`enable={false}`); only the strip is hidden. The range is clamped to the data bounds.

## Verified rules

- `StockChartRangeNavigatorSettings` takes no children.
- The navigator `seriesType` is independent of the main `StockChartSeries` `type`.
- The navigator is not drawn when `enable` is `false`, when there is no data, or when the full data range cannot be determined.
- The navigator is part of image, SVG and PDF export and print output ([print-and-export.md](print-and-export.md)).

## Common mistakes

- Using `'Candle'` or `'Area'` strings outside their sets: navigator types are `Line`, `Area`, `StepLine`.
- Setting `selectedRange` without updating it in `rangeChange`: the chart cannot move because the range is controlled.
- Expecting a standalone `RangeNavigator` component from this package.
- Passing `height` as a number: it is a string such as `'90px'`.

## Source notes

- `StockChartNavigatorTooltipProps.displayMode` is documented as `@default 'OnDemand'` while its text describes "only while the range is being changed"; `'Always'` shows it persistently.
- `seriesType` and `animation` are applied to the overview series (`layout/StockChartView.tsx`); the overview data is a down-sampled list of close prices of the primary series.

## See also

- [period-selector.md](period-selector.md)
- [toolbar.md](toolbar.md)
- [interactivity.md](interactivity.md)
- [print-and-export.md](print-and-export.md)
