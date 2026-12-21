# Globalization and RTL

## Locale

The root `locale` prop (default `'en-US'`) takes a BCP 47 tag and drives date and number formatting in axis labels and tooltips.

```tsx
import {
  RangeNavigator,
  RangeNavigatorSeriesCollection,
  RangeNavigatorSeries,
  RangeNavigatorTooltip,
} from '@syncfusion/react-rangenavigator';

const data = Array.from({ length: 12 }, (_, i) => ({ x: new Date(2025, i, 1), y: 1000 + i * 250 }));

export default function App() {
  return (
    <RangeNavigator valueType="DateTime" locale="de-DE" labelFormat="MMM yyyy" intervalType="Months" width="100%" height="140">
      <RangeNavigatorSeriesCollection>
        <RangeNavigatorSeries dataSource={data} xName="x" yName="y" type="Column" />
      </RangeNavigatorSeriesCollection>
      <RangeNavigatorTooltip enable displayMode="Always" format="dd MMMM yyyy" />
    </RangeNavigator>
  );
}
```

Related props: `labelFormat`, `skeleton`, `skeletonType`, `useGroupingSeparator` (see [axes.md](./axes.md)). Locale data that the underlying formatter does not know falls back to its default behavior. Verify unusual locales visually.

There are no localizable UI strings in the navigator: the accessible names are fixed English text (see [accessibility.md](./accessibility.md)).

## RTL

RTL comes from `Provider` in `@syncfusion/react-base`, not from a prop on the navigator. The component reads `dir` from the provider.

```tsx
import { Provider } from '@syncfusion/react-base';
import {
  RangeNavigator,
  RangeNavigatorSeriesCollection,
  RangeNavigatorSeries,
  RangeNavigatorTooltip,
} from '@syncfusion/react-rangenavigator';

const data = Array.from({ length: 60 }, (_, i) => ({ date: new Date(2021, i, 1), value: 82 + Math.sin(i / 6) * 2 }));

export default function App() {
  return (
    <Provider dir="rtl">
      <RangeNavigator
        valueType="DateTime"
        labelFormat="yyyy"
        intervalType="Years"
        interval={1}
        width="100%"
        height="120"
        value={[new Date(2022, 0, 1), new Date(2024, 0, 1)]}
      >
        <RangeNavigatorSeriesCollection>
          <RangeNavigatorSeries dataSource={data} xName="date" yName="value" type="Area" width={2} fill="#364E86" opacity={0.72} />
        </RangeNavigatorSeriesCollection>
        <RangeNavigatorTooltip enable displayMode="Always" format="dd MMM yyyy" />
      </RangeNavigator>
    </Provider>
  );
}
```

Verified RTL behavior from the source:

- The x-axis is inverted, so the minimum is on the right.
- Labels, series path, and the series clip animation are mirrored.
- Dragging, selected-region moves, and clicks on the unselected regions or labels select the correct logical range.
- `changed` returns logical `start` and `end` (start is the lower value). `zoomPosition` is measured from the logical start of the mirrored axis.

When a `Chart` shares `Provider dir="rtl"`, keep its axis range driven by the navigator `value` (see [with-charts.md](./with-charts.md)).

## Common mistakes

- Looking for `enableRtl` on `RangeNavigator`.
- Setting `dir="rtl"` only on a parent HTML element. The component reads `Provider`, not the DOM `dir`.
- Formatting numbers with a locale but no `labelFormat`/`useGroupingSeparator`; set the format you want.

## See also

- [axes.md](./axes.md)
- [accessibility.md](./accessibility.md)
