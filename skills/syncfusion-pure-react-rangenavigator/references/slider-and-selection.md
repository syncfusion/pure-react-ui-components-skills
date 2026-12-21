# Slider and selection

The slider is the selected range between two thumbs. It is controlled through the `value` prop and reported through the `changed` event. Pointer input is the only way the user changes it.

## Value prop

| Axis | `value` entries | `changed` args `start`/`end` |
|---|---|---|
| `Double` | `number` | `number` |
| `DateTime` | `Date` | `Date` |
| `DateTimeCategory` | `Date` | category value |
| `Logarithmic` | real data values (converted with `logBase`) | real data values |

If `value` is empty or an endpoint is missing or not finite, that end falls back to the axis minimum or maximum. A reversed pair is normalized. The initial selection also fires `changed` once after the first render.

## Controlled pattern

```tsx
import { useCallback, useState } from 'react';
import {
  RangeNavigator,
  RangeNavigatorSeriesCollection,
  RangeNavigatorSeries,
  type RangeNavigatorChangedEventArgs,
} from '@syncfusion/react-rangenavigator';

const data = Array.from({ length: 36 }, (_, i) => ({ x: new Date(2022, i, 1), y: 20 + (i % 9) * 5 }));

export default function App() {
  const [range, setRange] = useState<[Date, Date]>([new Date(2023, 0, 1), new Date(2023, 11, 1)]);

  const onChanged = useCallback((args: RangeNavigatorChangedEventArgs) => {
    if (!(args.start instanceof Date) || !(args.end instanceof Date)) return;
    const start = args.start;
    const end = args.end;
    setRange((prev) =>
      prev[0].getTime() === start.getTime() && prev[1].getTime() === end.getTime() ? prev : [start, end]
    );
  }, []);

  return (
    <>
      <button type="button" onClick={() => setRange([new Date(2022, 0, 1), new Date(2022, 5, 1)])}>First half of 2022</button>
      <RangeNavigator valueType="DateTime" intervalType="Months" labelFormat="MMM yy" value={range} changed={onChanged} width="100%" height="140">
        <RangeNavigatorSeriesCollection>
          <RangeNavigatorSeries dataSource={data} xName="x" yName="y" type="Area" />
        </RangeNavigatorSeriesCollection>
      </RangeNavigator>
    </>
  );
}
```

Verified behavior:

- Setting a new `value` moves the slider (with the animation described below). If the new `value` equals the range last emitted by `changed`, the component treats it as an echo and does not reset the internal selection.
- A `value` update does not raise `changed` by itself, other than the initial render. The doc comment says `changed` is "not fired during programmatic value updates unless the underlying data changes".
- Keep the `changed` callback cheap. It can fire for every pointer move when not deferred.
- Guard against loops: compare the incoming range before calling `setState` (as above).

## Interactions

| Gesture | Result |
|---|---|
| Drag the left or right thumb | Resizes the selection. |
| Drag the selected region | Moves the whole window, clamped to the axis ends. |
| Click or tap an unselected region | Animates the window to that position (duration is the internal `animationDuration`, 500 ms). |
| Click a primary or grouped label | Selects that label's interval (see `allowIntervalData`). |
| `pointerleave` during a drag | Ends the drag, snapping first when `allowSnapping` is on. |

Touch input sets `touch-action: none` on the root so pointer drags do not scroll the page.

## allowSnapping

When `true`, after a drag or an animation the start and end snap to the nearest visible axis label (and the axis maximum). Use it with an explicit `interval` and `intervalType` so the snap points are meaningful.

```tsx
<RangeNavigator valueType="DateTime" intervalType="Months" interval={1} allowSnapping value={range} changed={onChanged}>
  {/* series */}
</RangeNavigator>
```

## enableDeferredUpdate

When `true`, `changed` is not raised on every pointer move while dragging. The slider still moves visually, and the event is emitted when the user releases. Use it when `changed` triggers heavy work such as re-rendering a large chart. Without it, `changed` fires continuously during drag.

## allowIntervalData

Applies to clicks on axis labels. When `true`, the selection runs from the clicked label to one millisecond before the next label, so adjacent intervals do not share a boundary. When `false` the end is the next label's value (or the axis maximum for the last label).

## Reading the selection

`changed` args give `start`, `end`, `selectedData` (data points inside the range), `zoomPosition` (0 to 1 start offset), and `zoomFactor` (0 to 1 window size). Details in [events.md](./events.md).

## Limits

- No keyboard control of the thumbs. See [accessibility.md](./accessibility.md) for external controls.
- No minimum or maximum selection width option, no `step` prop, and no thumb-lock option.
- No `periodSelector`. Build your own buttons that set `value`.

## Common mistakes

- Calling `setState` with a new array in `changed` every time with equal values (causes extra renders).
- Passing `value` outside `minimum`/`maximum`.
- Using strings for dates in `value`.
- Expecting `changed` after you set `value` programmatically. Update your own state at the same time as setting `value`.

## See also

- [events.md](./events.md)
- [with-charts.md](./with-charts.md)
- [styling-and-theming.md](./styling-and-theming.md) for selected-region and thumb styling
