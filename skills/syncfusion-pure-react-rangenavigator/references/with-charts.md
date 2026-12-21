# Using the Range Navigator with other charts

The navigator does not link to a chart on its own. Store the selected range in React state, update it in `changed`, and pass it to the chart's axis `minimum` and `maximum`. The pattern below is from `samples/rtl`, which pairs the navigator with `Chart` from `@syncfusion/react-charts`.

```bash
npm install @syncfusion/react-rangenavigator @syncfusion/react-charts @syncfusion/react-base
```

## Navigator driving a Chart

```tsx
import { useCallback, useState } from 'react';
import {
  Chart,
  ChartPrimaryXAxis,
  ChartPrimaryYAxis,
  ChartAxisLabel,
  ChartSeries,
  ChartSeriesCollection,
  ChartTooltip,
} from '@syncfusion/react-charts';
import {
  RangeNavigator,
  RangeNavigatorSeriesCollection,
  RangeNavigatorSeries,
  RangeNavigatorTooltip,
  type RangeNavigatorChangedEventArgs,
} from '@syncfusion/react-rangenavigator';
import '@syncfusion/react-base/styles/material.css';

const data = Array.from({ length: 60 }, (_, i) => ({
  date: new Date(2021, i, 1),
  value: 82 + Math.sin(i / 6) * 2.5,
}));

export default function App() {
  const [range, setRange] = useState<[Date, Date]>([new Date(2022, 0, 1), new Date(2024, 0, 1)]);

  const onChanged = useCallback((args: RangeNavigatorChangedEventArgs) => {
    if (!(args.start instanceof Date) || !(args.end instanceof Date)) return;
    const start = args.start;
    const end = args.end;
    setRange((prev) =>
      prev[0].getTime() === start.getTime() && prev[1].getTime() === end.getTime() ? prev : [start, end]
    );
  }, []);

  return (
    <div>
      <RangeNavigator
        valueType="DateTime"
        minimum={data[0].date}
        maximum={data[data.length - 1].date}
        labelFormat="yyyy"
        intervalType="Years"
        interval={1}
        value={range}
        width="100%"
        height="120"
        changed={onChanged}
      >
        <RangeNavigatorSeriesCollection>
          <RangeNavigatorSeries dataSource={data} xName="date" yName="value" type="Area" width={2} fill="#364E86" opacity={0.72} />
        </RangeNavigatorSeriesCollection>
        <RangeNavigatorTooltip enable displayMode="Always" format="dd MMM yyyy" />
      </RangeNavigator>

      <Chart width="100%" height="360px">
        <ChartPrimaryXAxis valueType="DateTime" minimum={range[0]} maximum={range[1]}>
          <ChartAxisLabel format="MMM yyyy" />
        </ChartPrimaryXAxis>
        <ChartPrimaryYAxis minimum={78} maximum={88} interval={2} />
        <ChartSeriesCollection>
          <ChartSeries dataSource={data} xField="date" yField="value" type="Area" name="CPI" />
        </ChartSeriesCollection>
        <ChartTooltip enable />
      </Chart>
    </div>
  );
}
```

Notes:

- Use the same `minimum`/`maximum` and `valueType` on both components so the ranges map one to one. The navigator uses `xName`/`yName`; the chart uses `xField`/`yField`.
- Use `enableDeferredUpdate` if re-rendering the chart on every drag step is slow.
- Avoid storing a new array on every event when the value did not change (see the guard above).

## Financial charts

For stock charts, `@syncfusion/react-stockchart` has its own built-in range navigator and period selector. Do not wire the standalone navigator to a stock chart unless you want a separate control.

## Other consumers

Any consumer works: a data grid filter, a list, a map, or your own SVG. Use `args.selectedData` (points in the range) or filter your own data with `args.start` and `args.end`.

```tsx
const visible = data.filter((d) => d.date >= range[0] && d.date <= range[1]);
```

## See also

- [slider-and-selection.md](./slider-and-selection.md)
- [events.md](./events.md)
- [advanced-patterns.md](./advanced-patterns.md)
