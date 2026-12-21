# Period Selector Reference

A period selector is a row of quick range buttons (`1M`, `6M`, `YTD`, `All`) with an optional date range picker. This package provides it in two forms:

1. Inside `StockChart`: declare `StockChartPeriods` / `StockChartPeriod` children. The chart shows the buttons in its top toolbar and applies the chosen range itself.
2. Standalone: the `PeriodSelector` component. It does not depend on any chart. It reports the range through `onPeriodChange` and your code applies it to a chart or any other view.

## Periods inside StockChart

```tsx
import {
  StockChart,
  StockChartSeries,
  StockChartSeriesCollection,
  StockChartPeriods,
  StockChartPeriod,
} from '@syncfusion/react-stockchart';

const data = Array.from({ length: 400 }, (_, i) => ({
  date: new Date(2023, 0, 1 + i),
  open: 100 + i / 5, high: 105 + i / 5, low: 95 + i / 5, close: 102 + i / 5, volume: 1000 + i,
}));

export default function App() {
  return (
    <StockChart id="periods-stock" width="100%" height="520px">
      <StockChartSeriesCollection>
        <StockChartSeries name="ACME" type="Candle" dataSource={data}
          xField="date" open="open" high="high" low="low" close="close" volume="volume" />
      </StockChartSeriesCollection>
      <StockChartPeriods>
        <StockChartPeriod text="1M" intervalType="Months" interval={1} />
        <StockChartPeriod text="3M" intervalType="Months" interval={3} />
        <StockChartPeriod text="YTD" intervalType="YTD" />
        <StockChartPeriod text="1Y" intervalType="Years" interval={1} />
        <StockChartPeriod text="All" intervalType="All" selected={true} />
      </StockChartPeriods>
    </StockChart>
  );
}
```

When no `StockChartPeriod` is declared, the chart uses `1M`, `3M`, `6M`, `YTD`, `1Y` and `All` (`All` selected). Declared periods keep their declaration order.

`StockChartPeriod` props (`StockChartPeriodProps`):

| Prop | Type | Default | Notes |
|------|------|---------|-------|
| `text` | `string` | required | Button label. |
| `intervalType` | `StockChartPeriodIntervalType` | required | Unit, see below. |
| `interval` | `number` | `1` | Number of units. Not used by `YTD` and `All`. |
| `selected` | `boolean` | `false` | Selected on first render. The first selected, non-disabled period wins. |
| `disabled` | `boolean` | `false` | Disables the button. |

Where the buttons appear and how they overflow is controlled by the toolbar: `enablePeriodSelector`, `enableDateRangePicker`, `overflowMode`, `dateFormat` on `StockChartToolbarSettings` ([toolbar.md](toolbar.md)).

Events on `StockChart`: `periodChange` (`StockChartPeriodChangeEvent`: `name`, `cancel`, `period` (`StockChartPeriodProps | null`), `index`, `start`, `end`, `isInteraction`) and `rangeChange` ([range-navigator.md](range-navigator.md)). Set `cancel = true` to reject.

```tsx
<StockChart
  periodChange={(args) => {
    console.log(args.period?.text ?? 'custom range', args.index, args.start, args.end);
  }}
>
  {/* ... */}
</StockChart>
```

## Interval types

`PeriodIntervalType` (standalone) and `StockChartPeriodIntervalType` (chart) have the same values:

| Value | Meaning |
|-------|---------|
| `'Years'` | `interval` x 12 months back from the last data point |
| `'Quarter'` | `interval` x 3 months |
| `'Months'` | `interval` months. The day is clamped (Mar 31 minus 1 month is Feb 28 or 29) |
| `'Weeks'` | `interval` x 7 days |
| `'Days'` | `interval` days |
| `'Hours'`, `'Minutes'`, `'Seconds'` | Exact time units |
| `'YTD'` | From Jan 1 of the last data point's year (local time) |
| `'All'` | The whole data range |

Every period ends at the last data point (`maximum`) and never starts before the first data point (`minimum`). Use `Hours`, `Minutes` or `Seconds` only with intraday data.

## Standalone PeriodSelector

```tsx
import { PeriodSelector, type IPeriodSelector, type PeriodChangeEvent, type PeriodProps } from '@syncfusion/react-stockchart';
```

Props (`PeriodSelectorProps`):

| Prop | Type | Default | Notes |
|------|------|---------|-------|
| `minimum` | `Date \| number` | required | First value of the data (Date or epoch ms). |
| `maximum` | `Date \| number` | required | Last value of the data. |
| `periods` | `PeriodProps[]` | `1M, 3M, 6M, YTD, 1Y, All` (`All` selected) | Same fields as `StockChartPeriod`. |
| `start`, `end` | `Date \| number \| null` | `undefined` | Range currently shown by the view. Provide both for controlled mode, so the highlighted button and date picker follow other interactions such as zooming. Omit both for uncontrolled mode. |
| `showDateRangePicker` | `boolean` | `false` | Adds a date range picker at the end of the toolbar. |
| `dateFormat` | `string` | `'MMM d, y'` | Picker display format. |
| `overflowMode` | `'Scrollable' \| 'Popup' \| 'MultiRow' \| 'Extended'` | `'Scrollable'` | Behaviour when buttons do not fit the width. |
| `disabled` | `boolean` | `false` | Disables the whole selector. |
| `width` | `string \| number` | `'100%'` | |
| `id`, `className`, `style` | | `undefined`, `''`, `undefined` | Root element. |
| `ariaLabel` | `string` | `'Period selector'` | Toolbar label. |
| `locale` | `string` | `undefined` | Culture for buttons and picker. |
| `enableRtl` | `boolean` | `undefined` | Right-to-left. |
| `children` | `ReactNode` | `undefined` | Extra items after the period buttons: `ToolbarItem`, `ToolbarSeparator`, `ToolbarSpacer` from `@syncfusion/react-navigations`. |
| `onPeriodChange` | `(args: PeriodChangeEvent) => void` | `undefined` | See below. |

Ref (`IPeriodSelector`): `element` (root) and `selectPeriod(index)`, which behaves like a click on that button except `isInteraction` is `false`.

### onPeriodChange

`PeriodChangeEvent` fields: `cancel` (set `true` to reject, the selector keeps its range), `period` (`PeriodProps | null`, `null` for the date range picker), `index` (`-1` for a custom date range), `start`, `end` (handlers may modify them to adjust the accepted range), `isInteraction` (`false` for the initial `selected` period or `selectPeriod`).

It fires when a button is clicked, a custom range is chosen, the initial `selected` period is applied, or `selectPeriod` is called.

### Driving a StockChart from a standalone selector

Disable the chart's own toolbar and control its visible range with `selectedRange`.

```tsx
import { useState } from 'react';
import {
  PeriodSelector,
  StockChart,
  StockChartSeries,
  StockChartSeriesCollection,
  StockChartToolbarSettings,
  StockChartRangeNavigatorSettings,
  type PeriodChangeEvent,
} from '@syncfusion/react-stockchart';

const data = Array.from({ length: 365 }, (_, i) => ({
  date: new Date(2024, 0, 1 + i),
  open: 100 + i / 4, high: 106 + i / 4, low: 96 + i / 4, close: 103 + i / 4, volume: 1000 + i,
}));
const minimum = data[0].date;
const maximum = data[data.length - 1].date;

export default function App() {
  const [range, setRange] = useState<[Date, Date]>([minimum, maximum]);

  const onPeriodChange = (args: PeriodChangeEvent) => {
    setRange([args.start, args.end]);
  };

  return (
    <>
      <PeriodSelector
        minimum={minimum}
        maximum={maximum}
        start={range[0]}
        end={range[1]}
        showDateRangePicker={true}
        overflowMode="Popup"
        onPeriodChange={onPeriodChange}
      />
      <StockChart
        id="external-periods"
        width="100%"
        height="480px"
        rangeChange={(args) => setRange([args.start, args.end])}
      >
        <StockChartSeriesCollection>
          <StockChartSeries name="ACME" type="Candle" dataSource={data}
            xField="date" open="open" high="high" low="low" close="close" volume="volume" />
        </StockChartSeriesCollection>
        <StockChartToolbarSettings enable={false} />
        <StockChartRangeNavigatorSettings selectedRange={range} />
      </StockChart>
    </>
  );
}
```

### Extra toolbar items

```tsx
import { ToolbarItem, ToolbarSeparator } from '@syncfusion/react-navigations';

<PeriodSelector minimum={minimum} maximum={maximum}>
  <ToolbarSeparator />
  <ToolbarItem><button type="button">Custom</button></ToolbarItem>
</PeriodSelector>
```

`@syncfusion/react-navigations` is a dependency of the package, but import it from your own project only if it resolves there.

## Common mistakes

- Omitting `minimum` or `maximum` on `PeriodSelector`: both are required and periods are resolved against them.
- Passing only one of `start` / `end`: provide both for controlled mode.
- Leaving the chart toolbar enabled and also rendering a standalone selector: two selectors then show.
- Not updating `start` / `end` after zooming or navigator drags: the highlighted button goes stale.
- Using `interval` with `YTD` or `All`: it is ignored.
- Using `PeriodSelector` types `PeriodProps` vs `StockChartPeriodProps`: same shape, either works.

## See also

- [toolbar.md](toolbar.md)
- [range-navigator.md](range-navigator.md)
- [interactivity.md](interactivity.md)
