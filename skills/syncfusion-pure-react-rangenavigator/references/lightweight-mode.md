# Lightweight mode

Lightweight mode is a Range Navigator without any series. It is a compact slider over an axis, useful for selecting a range of dates or numbers when a preview graphic is not needed. It is not a prop. The component enters it automatically when no `RangeNavigatorSeries` is registered (the internal flag is `isLightWeight = !hasSeries`).

## Behavior in lightweight mode

- No preview graphic is drawn. The axis is drawn in a short band (the plot height is halved) and the thumbs sit on the axis line.
- `height` still defaults to `'120px'`. The source also has a content-based height for lightweight mode (about 40 px plus margins, tooltip space, and grouping label space), but it is only used when `height` cannot be resolved. Set `height` explicitly, for example `"100"`.
- Theme colors differ: the selected region is a solid accent color (for example `#FF4081` in Material) and the unselected regions are a light gray, because there is no series behind them. In series mode the Material selected region is transparent.
- The root `dataSource`, `xName`, and `yName` still supply the axis extent and the `selectedData` returned by `changed`.

## Example

```tsx
import { useState } from 'react';
import {
  RangeNavigator,
  RangeNavigatorTooltip,
  type RangeNavigatorChangedEventArgs,
} from '@syncfusion/react-rangenavigator';

const data = Array.from({ length: 13 }, (_, i) => ({ x: new Date(2018, i, 1), y: 20 + (i % 5) * 8 }));

export default function App() {
  const [range, setRange] = useState<[Date, Date]>([new Date(2018, 5, 1), new Date(2018, 6, 1)]);

  const onChanged = (args: RangeNavigatorChangedEventArgs) => {
    if (args.start instanceof Date && args.end instanceof Date) setRange([args.start, args.end]);
  };

  return (
    <RangeNavigator
      valueType="DateTime"
      intervalType="Months"
      labelFormat="MMM"
      dataSource={data}
      xName="x"
      yName="y"
      value={range}
      width="100%"
      height="100"
      changed={onChanged}
    >
      <RangeNavigatorTooltip enable />
    </RangeNavigator>
  );
}
```

Note: `samples/light-weight` registers a `RangeNavigatorSeries` with `xName`/`yName` and no `type`. That renders a default `Line` series, so it is in series mode, not lightweight mode. Remove the series collection for true lightweight mode.

Without any data, set `minimum` and `maximum`:

```tsx
<RangeNavigator valueType="Double" minimum={0} maximum={100} interval={10} value={[20, 80]} width="100%" height="100" />
```

## When to use

| Need | Mode |
|---|---|
| Show the shape of the data behind the slider | Series mode |
| Pick dates or numbers only, minimal height | Lightweight |
| Month or year strips with `enableGrouping` | Either |

## See also

- [series.md](./series.md)
- [slider-and-selection.md](./slider-and-selection.md)
- [layout-and-sizing.md](./layout-and-sizing.md)
