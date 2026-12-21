# Advanced patterns, performance, and testing

## Preset range buttons

The package has no period selector. Build buttons that set the controlled `value`.

```tsx
import { useState } from 'react';
import {
  RangeNavigator,
  RangeNavigatorSeriesCollection,
  RangeNavigatorSeries,
  type RangeNavigatorChangedEventArgs,
} from '@syncfusion/react-rangenavigator';

const end = new Date(2025, 11, 31);
const data = Array.from({ length: 730 }, (_, i) => ({ x: new Date(2024, 0, 1 + i), y: 100 + Math.sin(i / 20) * 15 + i * 0.05 }));
const presets: { label: string; months: number }[] = [
  { label: '3M', months: 3 },
  { label: '6M', months: 6 },
  { label: '1Y', months: 12 },
];

export default function App() {
  const [range, setRange] = useState<[Date, Date]>([new Date(2025, 5, 30), end]);

  const onChanged = (args: RangeNavigatorChangedEventArgs) => {
    if (args.start instanceof Date && args.end instanceof Date) setRange([args.start, args.end]);
  };

  return (
    <>
      {presets.map((p) => (
        <button key={p.label} type="button" onClick={() => setRange([new Date(end.getFullYear(), end.getMonth() - p.months, end.getDate()), end])}>
          {p.label}
        </button>
      ))}
      <RangeNavigator valueType="DateTime" intervalType="Months" labelFormat="MMM yy" value={range} changed={onChanged} width="100%" height="140">
        <RangeNavigatorSeriesCollection>
          <RangeNavigatorSeries dataSource={data} xName="x" yName="y" type="Area" animation={{ enable: false }} />
        </RangeNavigatorSeriesCollection>
      </RangeNavigator>
    </>
  );
}
```

## Multiple series on one axis

Register several `RangeNavigatorSeries` with the same x type. Each series can use its own `dataSource`, `yName`, `type`, `fill`, and `opacity`. See [series.md](./series.md). The y-range is the union of all series.

## Performance

| Concern | Guidance |
|---|---|
| Heavy `changed` handler (chart redraw, fetch) | Set `enableDeferredUpdate` so it fires on release, or debounce your own work. |
| Large data (thousands of points) | Pre-aggregate for the overview, for example one point per day or week. The navigator needs a coarse preview, not every tick. Turn off series `animation`. |
| Re-renders on every parent render | Memoize data, `DataManager`, and `Query` (`useMemo`). A changed array/query reference triggers a re-resolve and a full re-layout. |
| Layout re-computation | Only structural props (data, axis, theme, size, children settings) trigger a full re-layout. `value`, `allowSnapping`, `enableDeferredUpdate`, `allowIntervalData`, and tooltip settings update interaction state without one. |
| Resize storms | Re-layout is debounced by 500 ms; avoid animating the container width. |
| Rapid state loops | Compare the new range with the current one before `setState` (see [slider-and-selection.md](./slider-and-selection.md)). |

Animation, grid lines, and label measurement run in the browser; there is no server rendering of the SVG content. In Next.js, mark the file `'use client'` and render the component in a client component.

## Dynamic children

Child components register in layout effects. Toggling a child (for example `{showTooltip && <RangeNavigatorTooltip enable />}`) works: removing it clears its registration, and the root falls back to defaults.

## Testing

The package tests use Jest 29, jsdom, and `@testing-library/react`. jsdom has no layout, so the component measures 0 width unless you provide sizes. Approaches that work:

1. Stub `clientWidth`, `offsetWidth`, `clientHeight`, `offsetHeight`, and `getBoundingClientRect` on `Element.prototype` for the container, and provide a `ResizeObserver` and `requestAnimationFrame` polyfill (the package specs do this).
2. Test your own logic around the component by mocking it, and test the `changed` handler directly with a hand-built `RangeNavigatorChangedEventArgs`.

Minimal handler test:

```tsx
import type { RangeNavigatorChangedEventArgs } from '@syncfusion/react-rangenavigator';

test('stores the selected date range', () => {
  const setRange = jest.fn();
  const onChanged = (args: RangeNavigatorChangedEventArgs) => {
    if (args.start instanceof Date && args.end instanceof Date) setRange([args.start, args.end]);
  };
  onChanged({ start: new Date(2024, 0, 1), end: new Date(2024, 5, 1), selectedData: [], zoomPosition: 0, zoomFactor: 0.5, selectedPeriod: '' });
  expect(setRange).toHaveBeenCalledWith([new Date(2024, 0, 1), new Date(2024, 5, 1)]);
});
```

Useful DOM hooks (from the package specs): the root has class `e-rangenavigator`, the SVG id is `<id>_svg`, the tooltip container id is `<id>_Secondary_Element`, and the slider parts have ids ending in `_leftUnSelectedArea`, `_rightUnSelectedArea`, `_LeftSlider_ThumpLine`. Set an explicit `id` to select reliably. These ids are internal and can change.

Pointer interaction in tests: dispatch `pointerdown`, `pointermove`, `pointerup` on the root with `fireEvent`, after providing a `getBoundingClientRect`. `PointerEvent` is not defined in older jsdom; supply a polyfill or use `fireEvent.pointerDown`.

Also: `jest.config.js` coverage in the source repo is thresholded; copy the polyfill set from `spec/slider.spec.tsx` (`installTestEnvironment`) into your own setup file rather than re-deriving it.

## Next.js and SSR

Render in a client component (`'use client'`). The component touches `window`, `document`, and `navigator` in effects, so a server render outputs only the root element until it mounts.

## See also

- [data-binding.md](./data-binding.md)
- [with-charts.md](./with-charts.md)
- [troubleshooting.md](./troubleshooting.md)
