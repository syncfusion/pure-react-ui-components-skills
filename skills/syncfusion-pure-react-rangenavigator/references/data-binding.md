# Data binding

Data binds either on each `RangeNavigatorSeries` or on the root `RangeNavigator`. A series that omits `dataSource`, `xName`, `yName`, or `query` inherits the root value.

## Accepted data sources

| Source | Where | Notes |
|---|---|---|
| Array of objects | root or series `dataSource` | Synchronous; renders on the first pass. |
| `DataManager` from `@syncfusion/react-data` | root or series `dataSource` | Resolved asynchronously through `executeQuery`. |
| Array plus `Query` | `dataSource` + `query` | The array is wrapped in a `DataManager` and the query is executed. |
| Promise of an array | `dataSource` | Resolved asynchronously. Typed through `RangeDataSource`; the prop type is `object \| DataManager`, so a promise may need a cast. |
| Any object with `executeQuery(query)` | `dataSource` | Accepted at runtime (`DataManagerLike`). |
| `null` or omitted | | Series renders no points. |

Binding fields: `xName` and `yName` are field names in each record. Dotted paths such as `'quote.close'` are resolved.

## Local array

```tsx
import {
  RangeNavigator,
  RangeNavigatorSeriesCollection,
  RangeNavigatorSeries,
} from '@syncfusion/react-rangenavigator';

const data = [
  { x: new Date(2024, 0, 1), y: 42 },
  { x: new Date(2024, 1, 1), y: 55 },
  { x: new Date(2024, 2, 1), y: 48 },
];

export default function App() {
  return (
    <RangeNavigator valueType="DateTime" width="100%" height="140">
      <RangeNavigatorSeriesCollection>
        <RangeNavigatorSeries dataSource={data} xName="x" yName="y" type="Area" />
      </RangeNavigatorSeriesCollection>
    </RangeNavigator>
  );
}
```

Keep the array reference stable (module scope, state, or `useMemo`). A new array reference every render triggers a re-resolve and re-render.

## Root-level data shared by series

```tsx
<RangeNavigator dataSource={data} xName="x" yName="y" valueType="DateTime">
  <RangeNavigatorSeriesCollection>
    <RangeNavigatorSeries type="Area" />
    <RangeNavigatorSeries type="Line" yName="y2" />
  </RangeNavigatorSeriesCollection>
</RangeNavigator>
```

The second series reuses the root `dataSource` and `xName` and overrides `yName`.

## DataManager and Query

This is the pattern from `samples/data-manager`.

```tsx
import { useMemo, useState } from 'react';
import { DataManager, Query } from '@syncfusion/react-data';
import {
  RangeNavigator,
  RangeNavigatorSeriesCollection,
  RangeNavigatorSeries,
  RangeNavigatorTooltip,
  type RangeNavigatorChangedEventArgs,
} from '@syncfusion/react-rangenavigator';

const sales = Array.from({ length: 24 }, (_, i) => ({
  date: new Date(2024, i, 1),
  sales: 45000 + i * 3200,
}));

export default function App() {
  const [count, setCount] = useState(12);
  const [range, setRange] = useState<[Date, Date]>([new Date(2024, 3, 1), new Date(2024, 9, 1)]);

  const manager = useMemo(() => new DataManager({ json: sales }), []);
  const query = useMemo(() => new Query().take(count), [count]);

  const onChanged = (args: RangeNavigatorChangedEventArgs) => {
    if (args.start instanceof Date && args.end instanceof Date) setRange([args.start, args.end]);
  };

  return (
    <>
      <button type="button" onClick={() => setCount(count === 12 ? 24 : 12)}>Toggle count</button>
      <RangeNavigator
        valueType="DateTime"
        labelFormat="MMM yyyy"
        width="100%"
        height="160"
        dataSource={manager}
        query={query}
        xName="date"
        yName="sales"
        value={range}
        changed={onChanged}
      >
        <RangeNavigatorSeriesCollection>
          <RangeNavigatorSeries type="Area" />
        </RangeNavigatorSeriesCollection>
        <RangeNavigatorTooltip enable displayMode="Always" format="${value}" />
      </RangeNavigator>
    </>
  );
}
```

Verified behavior:

- `useMemo` the `DataManager` and `Query`. The component compares source and query references; new instances every render cause repeated fetches.
- A `Query` instance is cloned and `requiresCount()` is applied before execution; you do not need to call it.
- Results may be an array, `{ result, count }`, or an OData-style `{ result: { value: [...] } }`; all are normalized. A `count` of `0` yields no rows.
- Stale responses are discarded: if the source changes while a request is pending, only the latest result is used.
- A rejected request renders an empty series rather than throwing.
- Remote data (`new DataManager({ url, adaptor })`) works through the same props. Configure the adaptor per `@syncfusion/react-data`.

## Date and number types

| `valueType` | x field type | Notes |
|---|---|---|
| `'Double'` | `number` | Default. |
| `'DateTime'` | `Date` or epoch-ms `number` | Date axis is continuous in time. |
| `'DateTimeCategory'` | `Date` | Each distinct date is one slot. Use for business-day data to avoid weekend gaps. |
| `'Logarithmic'` | positive `number` | `value`, `minimum`, `maximum`, `changed` args use real data values, not exponents. |

See [axes.md](./axes.md) for interval and label control.

## Common mistakes

- Binding date strings. Convert to `Date` first.
- Creating `new DataManager(...)` or `new Query()` inline in JSX.
- Leaving `xName`/`yName` empty on both the series and the root. No points render.
- Unsorted dates. Sort ascending for predictable paths and snapping.
- Updating data by mutating the array in place. Provide a new array.

## See also

- [series.md](./series.md)
- [advanced-patterns.md](./advanced-patterns.md)
- [troubleshooting.md](./troubleshooting.md)
