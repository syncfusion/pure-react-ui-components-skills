# Real-Time Stock Chart Data

A live Stock Chart is a normal controlled chart: keep the bars in React state, replace the array on every tick, and let the chart redraw. The chart detects two live-update shapes and animates them itself: the last bar changed, or one bar was appended. The working reference is `samples/LiveStockChart.tsx`; `samples/axis/DateTimeAxis.tsx` is a smaller feed, and `samples/Performance.tsx` measures large data sets.

## Pattern: update the last bar or append a bar

```tsx
import { useEffect, useRef, useState } from 'react';
import {
    StockChart, StockChartSeries, StockChartSeriesCollection, StockChartRangeNavigatorSettings
} from '@syncfusion/react-stockchart';

interface Bar { date: Date; open: number; high: number; low: number; close: number; volume: number; }

const MINUTE: number = 60000;
const MAX_BARS: number = 2000;

export default function Live({ initial }: { initial: Bar[] }) {
    const [bars, setBars] = useState<Bar[]>(initial);
    const ref = useRef<Bar[]>(initial);
    ref.current = bars;

    useEffect((): (() => void) => {
        const id: number = window.setInterval((): void => {
            const current: Bar[] = ref.current;
            const last: Bar = current[current.length - 1] as Bar;
            const price: number = +(last.close * (1 + (Math.random() - 0.5) * 0.002)).toFixed(2);
            const newMinute: boolean = Date.now() - last.date.getTime() >= MINUTE;
            const next: Bar[] = newMinute ?
                [...current, { date: new Date(last.date.getTime() + MINUTE), open: last.close, high: Math.max(last.close, price),
                    low: Math.min(last.close, price), close: price, volume: 100 }].slice(-MAX_BARS) :
                [...current.slice(0, -1), { ...last, close: price, high: Math.max(last.high, price),
                    low: Math.min(last.low, price), volume: last.volume + 50 }];
            ref.current = next;
            setBars(next);
        }, 1000);
        return (): void => window.clearInterval(id);
    }, []);

    return (
        <StockChart id="live" width="100%" height="600px">
            <StockChartSeriesCollection>
                <StockChartSeries name="Price" type="Candle" dataSource={bars} xField="date" open="open" high="high"
                    low="low" close="close" volume="volume" animation={{ enable: true, duration: 800 }} />
            </StockChartSeriesCollection>
            <StockChartRangeNavigatorSettings enable={true} />
        </StockChart>
    );
}
```

Rules:

- Replace the array and replace the last bar object (`{ ...last, close }`). The sample comments that a new object is needed "so the change is visible to React". Do not mutate in place.
- Keep times strictly ascending. A tick for an existing time replaces that bar (duplicate times: the last row wins); an out-of-order time makes the chart re-sort.
- Clear the timer in the effect cleanup, and use a ref (as the sample does) so the interval always sees the latest array.
- Use `window.setInterval` returning `number`.

## How updates are animated

From `hooks/useLiveAnimation.ts`:

- The series `animation` (default `{ enable: true, duration: 1000, delay: 0 }`) plays as the initial reveal only.
- Later updates are tweened by the Stock Chart itself, only when the change is a live update: same earlier bars, with only the last bar changed or one bar appended. The tween keeps the open and always encloses the open and interpolated close with high and low.
- Other changes (bars added at the start, several bars appended, a different series, a changed earlier bar) redraw without a tween.
- Update duration is the series `animation.duration`; the constant default when none is set is 300 ms (`DEFAULT_UPDATE_DURATION`). A frame slower than 120 ms ends the running tween at its final values.
- To disable animation: `animation={{ enable: false }}`.

## Keeping the live edge in view

The range navigator and period buttons control the visible range. `StockChartRangeNavigatorSettings.selectedRange` (`[Date, Date] | null`) makes the range controlled, and `rangeChange` reports each committed change:

```tsx
import type { StockChartRangeChangeEvent } from '@syncfusion/react-stockchart';

const [range, setRange] = useState<[Date, Date]>(initialRange);
const onRangeChange = (args: StockChartRangeChangeEvent): void => { setRange([args.start, args.end]); };
// <StockChart rangeChange={onRangeChange}> ... <StockChartRangeNavigatorSettings selectedRange={range} />
```

`args.isInteraction` tells user gestures from programmatic changes. `LiveStockChart.tsx` follows the live candle only while the user keeps it in view: it moves the range to the new last bar when a bar is appended and following is on, stops following when the user scrolls back (`args.end` before the last bar), and offers a "Go live" button. Copy `liveRange` from that sample: it keeps the user's width and moves the end to the last bar, and keeps the start at the first bar for the "All" view.

## Bounding data

Unbounded arrays grow memory, normalization time and DOM work on each tick.

- Cap the array: `[...current, bar].slice(-MAX_BARS)`.
- Keep intraday history and daily history in separate stored arrays; swap `dataSource` when the user changes interval.
- Setting `interval` and `symbol` on `StockChart` labels the data for drawing persistence; they do not load data.

## Performance tips

Verified in source (`useChartModel.ts`, `useStockChart.ts`):

- Display aggregation: when more bars are visible than there are pixels in the plot (one pixel per drawn bar), consecutive bars are merged for drawing with exact OHLC, and bars far outside the view are not handed to the drawing layer. Tooltip, legend, data table and export still use the source bars.
- Aggregation is switched off while any technical indicator, any trendline or any series marker is present, because those are computed from the drawn points. For very large data sets, avoid indicators, markers and trendlines, or keep the visible range small.
- Normalization has a fast path for strictly ascending, unique times. Send sorted data.
- Keep `DataManager` and `Query` instances stable (see [data-binding.md](data-binding.md)).
- Do not give the chart a new `key` on each tick: that remounts it. `Performance.tsx` does this only on purpose to time a full render.
- Memoize generated or transformed arrays with `useMemo`.
- Disable unused UI to cut work: `<StockChartToolbarSettings enable={false} />`, `<StockChartRangeNavigatorSettings enable={false} />`, `<StockChartLegendSettings visible={false} />`.
- Update in a single `setState` per tick. If your feed is faster than about 10 updates per second, batch ticks and flush on a timer.

`samples/Performance.tsx` renders 1k, 10k, 100k and 1 million-bar candle charts (it also lists a 100-million option that it guards against memory limits) with a plain candle series and no other children, and measures time until the chart area border element appears. Its numbers are not published as guarantees; measure on your target device.

## Common mistakes

- Mutating `bars` with `push` or assigning `bars[bars.length - 1].close = x`.
- Re-creating the whole data array with unsorted or duplicate times, which forces a re-sort and loses the live-tween path.
- Changing the earlier bars on each tick (for example recalculating all values): the chart cannot use the incremental animation.
- Leaving the interval running after unmount.
- Setting `selectedRange` and not updating it from `rangeChange`: the chart then snaps back to the supplied range.

## See also

- [data-binding.md](data-binding.md)
- [series-types.md](series-types.md)
- [axes.md](axes.md)
