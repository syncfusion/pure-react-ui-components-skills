# Range Navigator events

`RangeNavigator` has two event props, both on the root component: `changed` and `resized`. Child components have no events. There are no cancelable events: the argument objects have no `cancel` field in the public types.

## Event summary

| Prop | Argument type | Fires |
|---|---|---|
| `changed` | `RangeNavigatorChangedEventArgs` | On the first render with the initial selection, and whenever the user changes the selected range (drag, track click, label click, snap, animation end). With `enableDeferredUpdate`, once at release. |
| `resized` | `RangeNavigatorResizedEventArgs` | After the container size changed and the navigator re-rendered (debounced 500 ms). |

## RangeNavigatorChangedEventArgs

| Field | Type | Notes |
|---|---|---|
| `start` | `number \| Date` | `Date` for `DateTime`; real value for `Logarithmic`. |
| `end` | `number \| Date` | Same type as `start`. |
| `selectedData` | `RangeSelectedData[]` | Items `{ x: Date \| number \| string; y: number }` inside the range. |
| `zoomPosition` | `number` | 0 to 1. Where the window starts (mirrored in RTL). |
| `zoomFactor` | `number` | 0 to 1. Window size relative to the whole range. |
| `selectedPeriod` | `string` | Always `''` in this package. |

## RangeNavigatorResizedEventArgs

| Field | Type |
|---|---|
| `previousWidth`, `previousHeight` | `number` |
| `currentWidth`, `currentHeight` | `number` |

## Example

```tsx
import { useState } from 'react';
import {
  RangeNavigator,
  RangeNavigatorSeriesCollection,
  RangeNavigatorSeries,
  type RangeNavigatorChangedEventArgs,
  type RangeNavigatorResizedEventArgs,
} from '@syncfusion/react-rangenavigator';

const data = Array.from({ length: 50 }, (_, i) => ({ x: i * 2, y: 10 + (i % 8) * 4 }));

export default function App() {
  const [log, setLog] = useState('');

  const changed = (args: RangeNavigatorChangedEventArgs) => {
    setLog(`${args.start} - ${args.end}, ${args.selectedData.length} points, factor ${args.zoomFactor.toFixed(2)}`);
  };
  const resized = (args: RangeNavigatorResizedEventArgs) => {
    console.log(`resized ${args.previousWidth}x${args.previousHeight} -> ${args.currentWidth}x${args.currentHeight}`);
  };

  return (
    <>
      <RangeNavigator valueType="Double" value={[20, 60]} changed={changed} resized={resized} width="100%" height="140">
        <RangeNavigatorSeriesCollection>
          <RangeNavigatorSeries dataSource={data} xName="x" yName="y" type="Column" />
        </RangeNavigatorSeriesCollection>
      </RangeNavigator>
      <p>{log}</p>
    </>
  );
}
```

## Type guards for dates

`start` and `end` are a union. Narrow them before storing:

```tsx
const changed = (args: RangeNavigatorChangedEventArgs) => {
  if (args.start instanceof Date && args.end instanceof Date) {
    // DateTime axis
  } else if (typeof args.start === 'number' && typeof args.end === 'number') {
    // Double, Logarithmic
  }
};
```

## Verified rules

- Always read the latest callback: the component stores the newest `changed` and `resized` props, so inline arrow functions are safe, but heavy work inside them runs on each drag step unless `enableDeferredUpdate` is on.
- `selectedData` is derived from the data points; with `DateTimeCategory` and `Logarithmic` the x values are the original data x values.
- Not present: `onChanged`, `beforeResize`, `load`, `loaded`, `labelRender`, `tooltipRender`, `selectionChanged`, or any `args.cancel`.

## See also

- [slider-and-selection.md](./slider-and-selection.md)
- [with-charts.md](./with-charts.md)
