# Advanced Patterns

Patterns for controlled range state, live data, large data sets, dynamic indicators, composing standalone components and testing. Each is based on `samples/` or `spec/` in this repository.

## Controlled visible range

`StockChartRangeNavigatorSettings.selectedRange` (`[Date, Date] | null`, default `null`) makes the visible range controlled. When it is supplied, the chart no longer keeps its own range: apply the `rangeChange` values to your state, or the chart will not move. Source: `useVisibleRange.ts` (`controlled = selectedRange !== undefined`).

`rangeChange(args: StockChartRangeChangeEvent)` carries `start`, `end`, `zoomFactor`, `zoomPosition`, `source` (`'PeriodSelector' | 'RangeNavigator' | 'Chart' | 'Programmatic'`), `selectedPeriod`, `selectedPeriodIndex`, `isInteraction` and `cancel`. Set `args.cancel = true` to reject the proposed range.

```tsx
import { useState } from 'react';
import {
  StockChart, StockChartPeriod, StockChartPeriods, StockChartRangeNavigatorSettings,
  StockChartSeries, StockChartSeriesCollection, type StockChartRangeChangeEvent
} from '@syncfusion/react-stockchart';

interface Bar { date: Date; open: number; high: number; low: number; close: number; volume: number; }

export default function Controlled({ data }: { data: Bar[] }) {
  const [range, setRange] = useState<[Date, Date]>([data[0].date, data[data.length - 1].date]);
  const onRangeChange = (args: StockChartRangeChangeEvent): void => setRange([args.start, args.end]);
  return (
    <>
      <button type="button" onClick={() => setRange([data[0].date, data[Math.min(30, data.length - 1)].date])}>
        First 30 bars
      </button>
      <StockChart width="100%" height="560px" rangeChange={onRangeChange}>
        <StockChartSeriesCollection>
          <StockChartSeries type="Candle" dataSource={data} xField="date" open="open" high="high" low="low" close="close" volume="volume" />
        </StockChartSeriesCollection>
        <StockChartPeriods>
          <StockChartPeriod text="1M" intervalType="Months" interval={1} />
          <StockChartPeriod text="All" intervalType="All" selected={true} />
        </StockChartPeriods>
        <StockChartRangeNavigatorSettings selectedRange={range} />
      </StockChart>
    </>
  );
}
```

Programmatic changes (setting `selectedRange`) are reported with `source: 'Programmatic'` and `isInteraction: false`. Use `isInteraction` to tell user actions apart.

Passing a new array each render with the same dates is safe: the model keeps a stable identity while the endpoints are unchanged.

## Period state

`periodChange(args: StockChartPeriodChangeEvent)` reports the chosen period (`period`, `index`, `cancel`). Period buttons are declared with `StockChartPeriods` and `StockChartPeriod` (`text`, `intervalType`, `interval` default `1`, `selected`, `disabled`). `intervalType` values: `'Years'`, `'Quarter'`, `'Months'`, `'Weeks'`, `'Days'`, `'Hours'`, `'Minutes'`, `'Seconds'`, `'YTD'`, `'All'`.

## Live data

Keep the data array in state and replace it with a new array on each tick. Keep the controlled range moving with the last bar only while the user follows the live edge. `samples/LiveStockChart.tsx` is the reference. Key points from it:

- Update the last bar immutably: `[...current.slice(0, -1), updatedLast]`, or append a new bar.
- Clear the interval in the effect cleanup.
- Use `rangeChange` with `args.isInteraction` to stop following when the user scrolls back.
- Use `animation={{ enable: true, duration: 800 }}` or disable animation on the series for fast ticks.

## Large data

`samples/Performance.tsx` measures 1k to 1000k points. Guidance from the source:

- Create the data once (`useMemo` or module scope). A new array identity on each render triggers re-normalization.
- Supply bars in ascending time order. The normalizer uses a fast path for strictly ascending X and otherwise de-duplicates and sorts (`helper.tsx`, last row of duplicate X values wins).
- Records without a finite time or close are dropped. A missing open uses the close, and high and low are widened to enclose open and close.
- Do not rebuild declarative children conditionally on every render when the content has not changed.
- Memoize event handlers with `useCallback` if they are passed to memoized parents.
- Series membership changes (a different set of series) remount the inner chart. Avoid toggling series on and off at high frequency.
- For memory and render timing runs, see `samples/automation/performance` and `samples/automation/memory-leak`.

## Dynamic indicators and series

Render `StockChartIndicators` and `StockChartIndicator` from state. The toolbar can also add indicators and reports them through `indicatorChange` (args include `indicators: StockChartIndicatorType[]`). Mirror that into state so both routes agree, as in `samples/overview/stock-chart-overview.tsx`:

```tsx
import { useState } from 'react';
import {
  StockChart, StockChartIndicator, StockChartIndicators, StockChartSeries, StockChartSeriesCollection,
  type StockChartIndicatorChangeEvent, type StockChartIndicatorType
} from '@syncfusion/react-stockchart';

export default function Indicators({ data }: { data: Parameters<typeof StockChartSeries>[0]['dataSource'] }) {
  const [indicators, setIndicators] = useState<StockChartIndicatorType[]>(['Sma']);
  return (
    <StockChart width="100%" height="600px"
      indicatorChange={(args: StockChartIndicatorChangeEvent): void => setIndicators(args.indicators)}>
      <StockChartSeriesCollection>
        <StockChartSeries type="Candle" dataSource={data} xField="date" open="open" high="high" low="low" close="close" volume="volume" />
      </StockChartSeriesCollection>
      {indicators.length > 0 && (
        <StockChartIndicators>
          {indicators.map((type) => <StockChartIndicator key={type} type={type} />)}
        </StockChartIndicators>
      )}
    </StockChart>
  );
}
```

Use a `key` on `StockChart` to reset all state (range, indicators, drawings) when the instrument changes, and pass `symbol` and `interval` so drawing persistence is scoped per instrument.

## Composing with standalone components

`PeriodSelector` is exported from the package for use outside the chart. Required props are `minimum` and `maximum`. Feed it `start` and `end` so the highlighted button follows the connected view, and handle `onPeriodChange` (`args.start`, `args.end`, `args.cancel`, `args.index`, `args.isInteraction`).

```tsx
import { useState } from 'react';
import { PeriodSelector } from '@syncfusion/react-stockchart';

export function Selector({ first, last }: { first: Date; last: Date }) {
  const [range, setRange] = useState<{ start: Date; end: Date }>({ start: first, end: last });
  return (
    <PeriodSelector minimum={first} maximum={last} start={range.start} end={range.end}
      onPeriodChange={(args) => setRange({ start: args.start, end: args.end })} />
  );
}
```

Inside `StockChart`, do not add your own `PeriodSelector`; use `StockChartPeriods` and the toolbar. To use the standalone selector with a `StockChart`, set `StockChartToolbarSettings enablePeriodSelector={false}` and drive `StockChartRangeNavigatorSettings selectedRange` from the same state.

`DrawingTool` is a controlled overlay: you own `drawings`, `activeTool`, `selectedIds` and `panes`, and nothing is rendered without `panes`. Inside `StockChart` use `StockChartDrawingToolSettings` (`drawings`, `activeTool`, `persistence`) and the `drawingStart`, `drawingChange`, `drawingComplete`, `drawingSelect`, `drawingRemove` events. See [drawing-tool/tool-catalog.md](drawing-tool/tool-catalog.md).

## Imperative ref

`StockChart` forwards a ref of type `IStockChart`, with `export(type, fileName?, orientation?, header?, footer?)` and `print()`. Export types: `SVG`, `PNG`, `JPEG`, `JPG`, `PDF`, `XLSX`, `CSV`.

```tsx
import { useRef } from 'react';
import { StockChart, type IStockChart } from '@syncfusion/react-stockchart';

const ref = useRef<IStockChart>(null);
// <StockChart ref={ref} .../>
// ref.current?.export('PNG', 'prices');
```

## Testing with Jest and React Testing Library

The repository uses Jest 29 with jsdom (`jest.config.js`) and `@testing-library/react`. `jest.setup.js` adds a `ResizeObserver` stub and makes `getBoundingClientRect` of the root, chart container and chart element return the root's inline pixel `width` and `height`. Consequences for your own tests:

- Pass pixel sizes (`width="800px" height="500px"`). With `%` sizes jsdom reports a zero size, and the chart renders the empty state.
- If your environment has no `ResizeObserver`, stub it. `spec/stock-chart/stock-chart-integration.spec.tsx` shows a mock that captures callbacks so you can trigger a resize inside `act`.
- Mock `getBoundingClientRect` the same way as `jest.setup.js` when you cannot reuse it.
- Query by role and label: `getByRole('toolbar')`, `getByRole('region')`, `getByRole('status')`.
- Use `waitFor` for state that settles after layout effects.

```tsx
import { render, screen } from '@testing-library/react';
import { StockChart, StockChartSeries, StockChartSeriesCollection } from '@syncfusion/react-stockchart';

const data = [
  { date: new Date(Date.UTC(2026, 0, 5)), open: 100, high: 105, low: 98, close: 103, volume: 12000 },
  { date: new Date(Date.UTC(2026, 0, 6)), open: 103, high: 108, low: 101, close: 107, volume: 15000 },
];

it('renders the chart region', () => {
  render(
    <StockChart id="t" width="700px" height="440px">
      <StockChartSeriesCollection>
        <StockChartSeries type="Candle" dataSource={data} xField="date" open="open" high="high" low="low" close="close" volume="volume" />
      </StockChartSeriesCollection>
    </StockChart>
  );
  expect(screen.getByRole('region', { name: 'Stock chart' })).toBeInTheDocument();
});
```

Related specs: `spec/stock-chart/stock-chart-events.spec.tsx` (events), `stock-chart-drawing.spec.tsx` (drawing), `spec/period-selector/*` (selector), `spec/drawing-tool/toolbar-keyboard*.spec.tsx` (keyboard). Samples for manual testing: `samples/testing/Testing.tsx` (theme, locale, RTL, tooltip and toolbar switches) and `samples/automation`.

## Common mistakes

- Supplying `selectedRange` without updating it from `rangeChange`, which freezes the range.
- Creating the data array inline in JSX.
- Mutating the last bar in place. Use a new array so the change is detected.
- Using percent sizes in jsdom tests.
- Reusing one `StockChart` for different symbols without a `key`.

## See also

- [layout-and-sizing.md](layout-and-sizing.md)
- [accessibility.md](accessibility.md)
- [troubleshooting.md](troubleshooting.md)
