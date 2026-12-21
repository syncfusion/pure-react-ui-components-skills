# Layout and sizing

The Range Navigator is a block-level `div` that draws one SVG sized to its container. Width follows the container; height comes from the `height` prop.

## Width and height

| Prop | Default | Behavior |
|---|---|---|
| `width` | `'600px'` | Resolved with `stringToNumber`: a `%` value is a percentage of the container width, other values are parsed as pixels (`"800"` and `"800px"` both work). If it cannot be resolved, the container width, then 600, is used. |
| `height` | `'120px'` | Pixels, or `%` of the **parent element's** height. A percentage height needs a parent with a definite height. |

Use `width="100%"` in responsive layouts.

```tsx
import {
  RangeNavigator,
  RangeNavigatorSeriesCollection,
  RangeNavigatorSeries,
  RangeNavigatorMargin,
} from '@syncfusion/react-rangenavigator';

const data = Array.from({ length: 40 }, (_, i) => ({ x: i, y: 20 + (i % 10) * 3 }));

export default function App() {
  return (
    <div style={{ width: '100%', maxWidth: 960 }}>
      <RangeNavigator width="100%" height="140">
        <RangeNavigatorMargin left={12} right={12} top={6} bottom={6} />
        <RangeNavigatorSeriesCollection>
          <RangeNavigatorSeries dataSource={data} xName="x" yName="y" type="Area" />
        </RangeNavigatorSeriesCollection>
      </RangeNavigator>
    </div>
  );
}
```

## Resize behavior

- A `ResizeObserver` on the root and the window `resize` event re-measure the width.
- The re-render is debounced by 500 ms. The `resized` event fires after it. See [events.md](./events.md).
- Series animation is not replayed on resize.
- Without `ResizeObserver` (old browsers, jsdom), only the window `resize` event is used.

## What consumes vertical space

Inside `height`, the plot loses space to: margins (`5` each by default), the tooltip when enabled (35 px), axis labels, and the grouped label row when `enableGrouping` is on. Increase `height` if the series looks squashed. Typical working heights are `"120"` to `"200"`.

On mobile user agents the series-mode content height calculation uses 80 instead of 120 and the default thumb size is 15 instead of 20 (used when no explicit size is set).

## Placing it with a chart

Give the navigator and the chart the same horizontal padding so the slider matches the chart's plot area visually. Put the navigator below the chart, in its own container:

```tsx
<div style={{ width: '100%' }}>
  <div style={{ height: 360 }}>{/* Chart */}</div>
  <RangeNavigator width="100%" height="120">{/* ... */}</RangeNavigator>
</div>
```

See [with-charts.md](./with-charts.md).

## Root element facts

- The root `div` is `position: relative; display: block; touch-action: none; user-select: none; outline: none`.
- The root has `role="region"`, `tabIndex={0}`, and `aria-label="Range navigator Syncfusion interactive chart."`.
- `id` is generated when omitted (`rangenavigator_57725_...`). Set `id` explicitly when you need stable test ids or print targets.

## Common mistakes

- `height="50%"` inside a parent with no height (renders at the default content height or zero).
- Passing numbers (`width={600}`) in TypeScript. The props are `string`.
- Hiding the container with `display: none` at mount, then showing it. The size measured at mount is 0; trigger a window `resize` or mount it after it is visible.
- Setting `width` to a fixed value and expecting it to follow the container.

## See also

- [rangenavigator-props.md](./rangenavigator-props.md)
- [styling-and-theming.md](./styling-and-theming.md)
- [troubleshooting.md](./troubleshooting.md)
