# Stock Chart Data Binding

A `StockChartSeries` takes its records from `dataSource`: a plain array (local data or React state) or a `DataManager` from `@syncfusion/react-data`. Field props map each record to time, open, high, low, close and volume. The chart normalizes the records before drawing.

## Local arrays

```tsx
import { useMemo } from 'react';
import { StockChart, StockChartSeries, StockChartSeriesCollection } from '@syncfusion/react-stockchart';

interface Bar { date: Date; open: number; high: number; low: number; close: number; volume: number; }

export default function App() {
    const data: Bar[] = useMemo((): Bar[] => [
        { date: new Date(2026, 2, 2), open: 182, high: 185, low: 180, close: 184, volume: 3100 },
        { date: new Date(2026, 2, 3), open: 184, high: 188, low: 183, close: 187, volume: 2800 }
    ], []);
    return (
        <StockChart id="local" width="100%" height="480px">
            <StockChartSeriesCollection>
                <StockChartSeries dataSource={data} xField="date" open="open" high="high" low="low" close="close" volume="volume" />
            </StockChartSeriesCollection>
        </StockChart>
    );
}
```

Field props and defaults:

| Prop | Default |
|---|---|
| `xField` | `'x'` in code (JSDoc says `''`) |
| `open` | `'open'` |
| `high` | `'high'` |
| `low` | `'low'` |
| `close` | `'close'` |
| `volume` | `'volume'` |

If your record already uses `open`, `high`, `low`, `close` and `volume`, only `xField` is needed. Always set `xField` explicitly for a date field such as `date`.

## React state

Pass state straight into `dataSource`. Create a new array on every change (`[...prev, bar]`); mutating an array in place is not detected. See [real-time-data.md](real-time-data.md) for append and last-bar update patterns.

```tsx
const [bars, setBars] = useState<Bar[]>([]);
useEffect((): void => { void loadBars().then(setBars); }, []);
// <StockChartSeries dataSource={bars} xField="date" ... />
```

An empty array renders an empty chart. Do not conditionally mount the chart on `data.length` unless you need a full reset.

## Remote data with DataManager and Query

`dataSource` accepts a `DataManager`; `query` accepts a `Query` (or a string). The query is used only for a `DataManager`. Both come from `@syncfusion/react-data`.

```tsx
import { DataManager, Query } from '@syncfusion/react-data';
import { StockChart, StockChartSeries, StockChartSeriesCollection } from '@syncfusion/react-stockchart';

const manager: DataManager = new DataManager({ url: 'https://example.com/api/prices' });
const query: Query = new Query().take(1000);

export default function RemoteChart() {
    return (
        <StockChart id="remote" width="100%" height="480px">
            <StockChartSeriesCollection>
                <StockChartSeries dataSource={manager} query={query} xField="date"
                    open="open" high="high" low="low" close="close" volume="volume" />
            </StockChartSeriesCollection>
        </StockChart>
    );
}
```

Verified behavior (`useStockChartConfig.ts`):

- The chart runs `executeQuery` itself, with a clone of `query` (or a new `Query()` when none is given or it is a string).
- Keep the `DataManager` and `Query` instances stable (module scope, `useMemo` or `useRef`). A new instance on each render counts as a new source and triggers a new request.
- Until the response arrives the series is empty. Results are used only when the same `DataManager` and same `query` instance produced them, so stale responses are not shown after a swap.
- The response is read from `result`. It must be an array of objects; otherwise it is ignored. Request failures are swallowed silently, so there is no error event. Handle errors with your own `DataManager` calls if you need them.
- Remote paging or filtering by visible range is not driven by the chart. It loads the full query result.

## Dates

The time field accepts a `Date`, epoch milliseconds (number) or a date string. Strings are parsed with `new Date(value)`, so use ISO 8601 (`'2026-03-02T09:30:00Z'`). Strings with local formats parse inconsistently across browsers. JSON responses deliver strings, so ISO strings work as-is; there is no need to convert them to `Date` first, but converting avoids repeated parsing for large arrays.

A row with an unparseable time is dropped.

## Normalization rules

From `normalizeData` in `utils/helper.tsx`:

| Situation | Result |
|---|---|
| Not an array, or empty | No bars |
| Time not finite or close not finite | Row dropped |
| Missing or invalid open | Uses close |
| Missing or invalid high / low | High and low widened to enclose open and close |
| Invalid volume | `0` |
| Unsorted times | Rows are sorted ascending |
| Duplicate times | The last row for that time wins |

No warning is emitted for these repairs. Data does not have to be pre-sorted, but already ascending data takes a fast path. For large arrays, send it sorted with unique times.

## Time axis modes, aggregation and `xAlt`

- Time scale: the primary X axis `showInactivityGaps` prop (default `true`) selects time-proportional spacing; `false` places bars by index so weekends and closed hours leave no gaps. Details are in [axes.md](axes.md).
- `StockChartTimeScaleMode` (`'time' | 'index'`), `StockChartTimeField` (`'x' | 'xAlt'`) and `StockChartTimeUnit` are exported types used internally. There is no public `timeField` or `xAlt` prop on `StockChartSeries`. `xAlt` is an internal copy of the time used to force redraw when data changes. Do not document it as an option.
- Resampling: there is no prop to convert 1-minute bars to 5-minute bars. Aggregate before binding. The chart does merge bars for display when many more bars are visible than fit in the plot width. Merging keeps exact OHLC for the merged span. It is skipped while an indicator, a trendline or a marker is used. Tooltip, legend, data table and export keep using the source bars.

## Empty and missing data

- No `StockChartSeries` children: a fallback series with no data is used and the chart is empty.
- A `dataSource` that is neither an array nor a `DataManager` gives no data and no message.
- Sparse data (missing days) is drawn as is; see `showInactivityGaps`.

## Common mistakes

- Passing an object with a `result` array as `dataSource` (use the array, or a `DataManager`).
- Creating `new DataManager(...)` inside the component body: it refetches on every render.
- Using display-formatted date strings such as `'03/02/2026'`.
- Expecting a `timeField`, `xAlt` or resampling prop. They are not public.
- Mutating the array in place with `push`.

## See also

- [series-types.md](series-types.md)
- [real-time-data.md](real-time-data.md)
- [axes.md](axes.md)
