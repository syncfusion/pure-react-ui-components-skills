# Series and series children

The Range Navigator draws one or more preview series behind the slider. Series are declared with `RangeNavigatorSeriesCollection` and `RangeNavigatorSeries`. This is an overview-only preview: there is no y-axis, legend, marker, or data label.

## Structure

```tsx
import {
  RangeNavigator,
  RangeNavigatorSeriesCollection,
  RangeNavigatorSeries,
} from '@syncfusion/react-rangenavigator';

const data = Array.from({ length: 60 }, (_, i) => ({
  x: new Date(2024, 0, i + 1),
  price: 100 + Math.sin(i / 6) * 20,
  volume: 60 + Math.cos(i / 5) * 15,
}));

export default function App() {
  return (
    <RangeNavigator valueType="DateTime" width="100%" height="160">
      <RangeNavigatorSeriesCollection>
        <RangeNavigatorSeries dataSource={data} xName="x" yName="price" type="Area" fill="rgba(0, 189, 174, 0.3)" border={{ color: '#00bdae', width: 2 }} />
        <RangeNavigatorSeries dataSource={data} xName="x" yName="volume" type="Line" fill="#e91e63" width={2} />
      </RangeNavigatorSeriesCollection>
    </RangeNavigator>
  );
}
```

Rules:

- `RangeNavigatorSeries` must be a direct child of `RangeNavigatorSeriesCollection`. The collection assigns each series an order from its position and removes non-element children.
- With no `RangeNavigatorSeries` at all, the navigator switches to lightweight mode (no drawing). See [lightweight-mode.md](./lightweight-mode.md).
- All series share one x-axis and one y-range computed from all series.

## RangeNavigatorSeries props

| Prop | Type | Default | Notes |
|---|---|---|---|
| `dataSource` | `object \| DataManager` | `[]` | Array of objects, `DataManager`, or promise. Falls back to the root `dataSource` when omitted. |
| `xName` | `string` | `''` | X field. Falls back to the root `xName`. Dotted paths (`'a.b'`) are resolved. |
| `yName` | `string` | `''` | Y field. Falls back to the root `yName`. |
| `query` | `Query \| string` | `undefined` | Query for this series. Falls back to the root `query`. |
| `type` | `RangeNavigatorType` | `'Line'` | See table below. |
| `fill` | `string` | `''` | Main color. For `Area`, `SplineArea`, `Column` it is the area fill; for `Line`, `Spline`, `StepLine` it is the line color. Empty uses the theme palette by series index. |
| `width` | `number` | `1` | Line thickness for `Line`, `Spline`, `StepLine`. Ignored for area and column types. Marked `@private` in source, but it is the property the renderer reads. |
| `opacity` | `number` | `1` | Series opacity. |
| `dashArray` | `string` | `'0'` | Dash pattern of the line. |
| `border` | `RangeNavigatorBorderProps` | `{ color: 'transparent', width: 2, dashArray: '' }` | Outline path. Border color falls back to the series color when `color` is empty. Border width `0` hides it. See note below. |
| `animation` | `RangeNavigatorAnimationProps` | `{ enable: true, duration: 1000, delay: 0 }` | Initial clip animation. |
| `stroke`, `strokeWidth` | `string`, `number` | `''`, `1` | Declared on the type, but the renderer derives the stroke from `fill` and `width`. Do not rely on them. |

Border note: the declared default color is `'transparent'`, and the renderer uses `border.color` only when it is truthy. `'transparent'` is truthy, so the default border is invisible. Set `border.color` to see an outline.

## Series types

| `type` | Rendering |
|---|---|
| `'Line'` | Straight segments between points. |
| `'Spline'` | Smooth curve through the points. |
| `'StepLine'` | Horizontal and vertical segments. |
| `'Area'` | Filled area under the polyline. |
| `'SplineArea'` | Filled area under a smooth curve. |
| `'Column'` | Vertical columns. |

Other types (`Bar`, `Scatter`, `Candle`, `Pie`, and so on) are not supported. Use `@syncfusion/react-charts` for them in a detail view.

## Animation

```tsx
<RangeNavigatorSeries
  dataSource={data}
  xName="x"
  yName="price"
  type="Area"
  animation={{ enable: false }}
/>
```

Animation runs on the first render and when the theme changes, not on resize. Disable it for large data or test environments.

## Empty or sparse data

- An empty array renders the frame, axis, and slider without a series path.
- A single point is accepted. Pair it with an explicit `minimum`, `maximum`, and `value` for a useful axis.
- Points with a non-numeric `yName` value become `NaN`; filter them out in your data.

## Common mistakes

- Putting `type="Candle"` or `"Bar"` (invalid literal).
- Setting `stroke="red"` on a `Line` series and expecting a red line. Use `fill="red"`.
- Setting `width` and expecting an `Area` outline. Use `border={{ color, width }}`.
- Nesting a series inside another child instead of the collection.
- Mixing x types across series on one axis (dates in one, numbers in another).

## See also

- [data-binding.md](./data-binding.md)
- [axes.md](./axes.md)
- [styling-and-theming.md](./styling-and-theming.md)
