# Accessibility and keyboard

This reference lists what the source implements and what it does not. Do not claim WCAG conformance for the slider on the basis of this component alone.

## Implemented

| Element | Attribute | Value |
|---|---|---|
| Root `div` | `role` | `region` |
| Root `div` | `aria-label` | `Range navigator Syncfusion interactive chart.` |
| Root `div` | `tabIndex` | `0` (the root is focusable) |
| Root `div` | `outline` | `none` (no visible focus ring from the component) |
| `svg` | `aria-label` | `Interactive chart` |
| Selected region | `role="region"`, `aria-label` | `Range Slider with <n> data points` |

The accessible names are fixed English strings. They cannot be changed through props and are not localized.

## Not implemented

| Expectation | Reality |
|---|---|
| Arrow, Home, End, Page keys moving the thumbs | No key handlers exist. Only pointer events (`pointerdown`, `pointermove`, `pointerup`, `pointerleave`) change the range. |
| `role="slider"`, `aria-valuemin/max/now` on thumbs | Not present. |
| Visible focus indicator | The root sets `outline: none`. |
| Screen-reader announcements on change | No live region. |
| An `accessibility` prop or `ariaLabel` prop | Not present. |

## Recommended pattern: keyboard-operable companion controls

Because the thumbs are not keyboard-operable, provide equivalent controls that set the controlled `value`.

```tsx
import { useState } from 'react';
import {
  RangeNavigator,
  RangeNavigatorSeriesCollection,
  RangeNavigatorSeries,
  type RangeNavigatorChangedEventArgs,
} from '@syncfusion/react-rangenavigator';

const data = Array.from({ length: 48 }, (_, i) => ({ x: new Date(2022, i, 1), y: 30 + (i % 12) * 4 }));
const MIN = new Date(2022, 0, 1).getTime();
const MAX = new Date(2025, 11, 1).getTime();

export default function App() {
  const [range, setRange] = useState<[Date, Date]>([new Date(2023, 0, 1), new Date(2023, 11, 1)]);

  const onChanged = (args: RangeNavigatorChangedEventArgs) => {
    if (args.start instanceof Date && args.end instanceof Date) setRange([args.start, args.end]);
  };

  const shiftMonths = (delta: number) => {
    const start = new Date(range[0].getFullYear(), range[0].getMonth() + delta, 1);
    const end = new Date(range[1].getFullYear(), range[1].getMonth() + delta, 1);
    if (start.getTime() >= MIN && end.getTime() <= MAX) setRange([start, end]);
  };

  return (
    <section aria-label="Date range selection">
      <RangeNavigator valueType="DateTime" intervalType="Months" labelFormat="MMM yy" value={range} changed={onChanged} width="100%" height="140">
        <RangeNavigatorSeriesCollection>
          <RangeNavigatorSeries dataSource={data} xName="x" yName="y" type="Area" />
        </RangeNavigatorSeriesCollection>
      </RangeNavigator>
      <button type="button" onClick={() => shiftMonths(-1)}>Earlier by one month</button>
      <button type="button" onClick={() => shiftMonths(1)}>Later by one month</button>
      <p aria-live="polite">
        Selected: {range[0].toLocaleDateString()} to {range[1].toLocaleDateString()}
      </p>
    </section>
  );
}
```

Other recommendations:

- Show the selected range as text next to the navigator (a `aria-live="polite"` element as above).
- Use native `<input type="date">` or number inputs for exact entry.
- Keep sufficient contrast: choose `fill`, `selectedRegionColor`, and label colors that meet 3:1 against the background; the dark themes help in dark UIs.
- Add a visible focus style to a wrapper if you rely on the root being focusable.
- Do not use `Always` tooltips as the only way to read values; also render the values as text.

## See also

- [slider-and-selection.md](./slider-and-selection.md)
- [styling-and-theming.md](./styling-and-theming.md)
