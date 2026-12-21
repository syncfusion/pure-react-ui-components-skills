# Getting started with the React Range Navigator

`@syncfusion/react-rangenavigator` renders an SVG range slider over a data series. The user drags two thumbs, or the selected region, to choose a sub-range of a continuous axis (numbers, dates, or logarithmic values). The component reports the chosen range through the `changed` event, and you usually feed that range into a chart, grid, or other view.

## Install

```bash
npm install @syncfusion/react-rangenavigator @syncfusion/react-base
# only when you bind a DataManager / Query
npm install @syncfusion/react-data
# only when you pair it with a chart
npm install @syncfusion/react-charts
```

`@syncfusion/react-base` and `@syncfusion/react-data` are dependencies of the package; install them explicitly in your app when you import from them.

## Import the theme CSS

```tsx
import '@syncfusion/react-base/styles/material.css';
```

The `theme` prop of the component changes the drawn colors (it sets `data-theme` and the SVG colors). The CSS import supplies base styles for the Syncfusion tooling. Keep both in the same theme family. See [styling-and-theming.md](./styling-and-theming.md).

## Minimal Range Navigator

```tsx
import { useState } from 'react';
import {
  RangeNavigator,
  RangeNavigatorSeriesCollection,
  RangeNavigatorSeries,
  RangeNavigatorTooltip,
  type RangeNavigatorChangedEventArgs,
} from '@syncfusion/react-rangenavigator';
import '@syncfusion/react-base/styles/material.css';

const data = Array.from({ length: 24 }, (_, i) => ({
  date: new Date(2024, i, 1),
  sales: 45000 + i * 3200 + Math.sin(i / 2) * 8000,
}));

export default function App() {
  const [range, setRange] = useState<[Date, Date]>([new Date(2024, 3, 1), new Date(2025, 2, 1)]);

  const onChanged = (args: RangeNavigatorChangedEventArgs) => {
    if (args.start instanceof Date && args.end instanceof Date) {
      setRange([args.start, args.end]);
    }
  };

  return (
    <RangeNavigator
      valueType="DateTime"
      labelFormat="MMM yy"
      intervalType="Months"
      value={range}
      width="100%"
      height="160"
      theme="Material"
      changed={onChanged}
    >
      <RangeNavigatorSeriesCollection>
        <RangeNavigatorSeries dataSource={data} xName="date" yName="sales" type="Area" />
      </RangeNavigatorSeriesCollection>
      <RangeNavigatorTooltip enable displayMode="Always" />
    </RangeNavigator>
  );
}
```

What each part does:

| Part | Purpose |
|---|---|
| `valueType="DateTime"` | The x values are dates. Default is `'Double'`. |
| `value` | The selected range `[start, end]`. Pass `Date` objects on date axes and numbers on numeric axes. |
| `changed` | Called with start, end, selected data, and zoom position/factor. See [events.md](./events.md). |
| `RangeNavigatorSeriesCollection` / `RangeNavigatorSeries` | Draws the preview series behind the slider. Omit them for the lightweight mode in [lightweight-mode.md](./lightweight-mode.md). |
| `RangeNavigatorTooltip` | Shows the value at each thumb. It is disabled unless `enable` is set. |

## Root data versus series data

Without any `RangeNavigatorSeries`, root `dataSource`, `xName`, and `yName` feed the lightweight navigator, which draws no series (see [lightweight-mode.md](./lightweight-mode.md)). To draw a series, always add `RangeNavigatorSeriesCollection > RangeNavigatorSeries`. A series without its own `dataSource`, `xName`, or `yName` falls back to the root values (see [data-binding.md](./data-binding.md)).

## Common mistakes

- Writing `<RangeNavigatorSeries>` directly under `RangeNavigator` without the collection. Series are ordered and registered by the collection; always wrap them.
- Passing ISO strings for dates. Use `Date` objects in the data and in `value`.
- Giving a numeric `height` such as `160`. `width` and `height` are typed `string`; use `"160"` or `"160px"`.
- Expecting a height from the parent when `height` is omitted. The default is `'120px'` (see [layout-and-sizing.md](./layout-and-sizing.md)).
- Importing from `@syncfusion/react-charts` for the navigator. The navigator lives in `@syncfusion/react-rangenavigator`.
- Looking for a `ref.current.refresh()` method. The ref only exposes the root `element` (see [rangenavigator-props.md](./rangenavigator-props.md)).

## See also

- [overview.md](./overview.md) for the component model and what is not supported
- [slider-and-selection.md](./slider-and-selection.md) for `value`, snapping, and deferred updates
- [troubleshooting.md](./troubleshooting.md)
