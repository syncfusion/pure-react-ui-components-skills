# Axes: value types, intervals, labels, grid and tick lines

The Range Navigator has a single horizontal x-axis. There is no y-axis component, no axis title, no strip lines, and no multiple axes. Configure the axis with root props and the label, grid line, and tick line children.

## Value types

| `valueType` | Use for | Notes |
|---|---|---|
| `'Double'` | Numbers | Default. Use `labelFormat="n0"`/`"n2"` and `useGroupingSeparator`. |
| `'DateTime'` | Continuous time | Use `intervalType`, `interval`, `labelFormat`. |
| `'DateTimeCategory'` | Dates where gaps (weekends, holidays) should be skipped | Each distinct date is one category. Grouping by `groupBy` works. |
| `'Logarithmic'` | Values spanning orders of magnitude | `logBase` (default 10). `value`, `minimum`, `maximum` use real data values. |

```tsx
import {
  RangeNavigator,
  RangeNavigatorSeriesCollection,
  RangeNavigatorSeries,
} from '@syncfusion/react-rangenavigator';

const data = Array.from({ length: 100 }, (_, i) => ({
  x: Number(Math.pow(10, i * 0.1).toFixed(2)),
  y: 30 + (i % 7) * 6,
}));

export default function App() {
  return (
    <RangeNavigator valueType="Logarithmic" logBase={10} interval={1} labelIntersectAction="None" width="100%" height="120">
      <RangeNavigatorSeriesCollection>
        <RangeNavigatorSeries dataSource={data} xName="x" yName="y" type="StepLine" width={2} />
      </RangeNavigatorSeriesCollection>
    </RangeNavigator>
  );
}
```

## Range and interval

| Prop | Notes |
|---|---|
| `minimum`, `maximum` | `number` or `Date`. Default `null`: the data extent. |
| `interval` | Step between major ticks. For dates it combines with `intervalType` (`interval={3} intervalType="Months"`). |
| `intervalType` | `'Auto'`, `'Years'`, `'Quarter'`, `'Months'`, `'Weeks'`, `'Days'`, `'Hours'`, `'Minutes'`, `'Seconds'`. Ignored for `Double` and `Logarithmic`. |

```tsx
<RangeNavigator
  valueType="DateTime"
  minimum={new Date(2025, 0, 1)}
  maximum={new Date(2025, 3, 10)}
  intervalType="Days"
  interval={10}
  labelFormat="MMM dd"
  value={[new Date(2025, 0, 1), new Date(2025, 3, 10)]}
>
  {/* series */}
</RangeNavigator>
```

## Label format and locale

| Prop | Purpose |
|---|---|
| `labelFormat` | Date pattern (`'MMM-yy'`, `'yyyy'`, `'MMM dd'`) or number format (`'n0'`, `'n2'`). Empty uses automatic formatting. |
| `skeleton` + `skeletonType` | Locale-aware date skeleton (`'yMMMd'`) with `'Date'`, `'DateTime'`, or `'Time'`. |
| `locale` | BCP 47 tag; changes month names and number separators. |
| `useGroupingSeparator` | Show `1,000` style separators. |

Date format tokens used in the samples: `yyyy`, `MMM`, `MMM-yy`, `MMM yyyy`, `MMM dd`, `yyyy/MM/dd`, `dd MMM yyyy`.

## Label placement, position, and intersection

| Prop | Values | Effect |
|---|---|---|
| `labelPosition` | `'Outside'` (default), `'Inside'` | Labels below the plot or inside it. |
| `tickPosition` | `'Outside'` (default), `'Inside'` | Tick marks outside or inside. |
| `labelPlacement` | `'Auto'` (default), `'OnTicks'`, `'BetweenTicks'` | Label alignment to ticks. |
| `labelIntersectAction` | `'Hide'` (default), `'None'` | Hide overlapping labels, or show all. |

## Grouped (secondary) labels

Set `enableGrouping` to add a second label row on `DateTime` and `DateTimeCategory` axes. Pick the grouping unit with `groupBy` and align the grouped labels with `secondaryLabelAlignment` (`'Near'`, `'Middle'`, `'Far'`). The grouped row is skipped when the primary interval type is already `'Years'` and a series is drawn. Clicking a label (primary or grouped) selects that interval; see [slider-and-selection.md](./slider-and-selection.md).

```tsx
<RangeNavigator
  valueType="DateTime"
  intervalType="Months"
  labelFormat="MMM"
  enableGrouping
  groupBy="Years"
  secondaryLabelAlignment="Middle"
  height="180"
>
  {/* series */}
</RangeNavigator>
```

## Label, grid line, and tick line children

```tsx
import {
  RangeNavigator,
  RangeNavigatorLabelStyle,
  RangeNavigatorMajorGridLines,
  RangeNavigatorMajorTickLines,
} from '@syncfusion/react-rangenavigator';

<RangeNavigator valueType="DateTime">
  <RangeNavigatorLabelStyle fontFamily="Arial" size="12px" fontWeight="600" color="#333333" opacity={1} textAlignment="Center" />
  <RangeNavigatorMajorGridLines color="#e0e0e0" width={1} dashArray="3,3" />
  <RangeNavigatorMajorTickLines color="#666666" width={1} height={6} />
</RangeNavigator>
```

| Child | Props | Defaults |
|---|---|---|
| `RangeNavigatorLabelStyle` | `fontFamily`, `size`, `fontStyle`, `fontWeight`, `color` (strings), `opacity` (number), `textAlignment` (`Alignment`) | strings `''` (theme font), `opacity` 1, `textAlignment` `'Center'` |
| `RangeNavigatorMajorGridLines` | `color`, `width`, `dashArray` | `''`, `1`, `''` |
| `RangeNavigatorMajorTickLines` | `color`, `width`, `height` | `''`, `1`, `5` |

`RangeNavigatorGridLines` and `RangeNavigatorTickLines` are the same components under shorter names. Minor grid lines and minor tick lines do not exist.

## Common mistakes

- Giving `Double` data a date `labelFormat`.
- Setting `intervalType` on a `Double` axis (ignored).
- Putting `value` exponents on a logarithmic axis (`[4, 6]` means the values 4 and 6, not 10^4).
- Expecting axis titles or a visible y-axis.
- Setting `interval` so small that labels overlap with `labelIntersectAction="None"`.

## See also

- [rangenavigator-props.md](./rangenavigator-props.md)
- [globalization-and-rtl.md](./globalization-and-rtl.md)
- [styling-and-theming.md](./styling-and-theming.md)
