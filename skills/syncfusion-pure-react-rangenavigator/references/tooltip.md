# Tooltip

The tooltip shows the value at each thumb as a callout. It is configured with the `RangeNavigatorTooltip` child. There is no shared tooltip, no series tooltip, and no tooltip template.

## Props

| Prop | Type | Default | Notes |
|---|---|---|---|
| `enable` | `boolean` | `false` at runtime | The JSDoc on the prop says `true`, but `default-properties.tsx` resolves to `false`. Always set `enable` explicitly. |
| `displayMode` | `TooltipDisplayMode` | `'OnDemand'` | `'Always'` keeps both tooltips visible. `'OnDemand'` shows them while a thumb is hovered or dragged. |
| `format` | `string` | `''` | Pattern. See below. |
| `fill` | `string` | `''` | Background color. Empty uses the theme. |
| `opacity` | `number` | `0.75` | Tooltip opacity. |
| `textStyle` | `RangeNavigatorLabelStyleProps` | `{ fontFamily: '', size: '12px', fontStyle: 'Normal', fontWeight: '', color: '' }` | Font settings. |
| `border` | `RangeNavigatorBorderProps` | `{ color: '', width: null, dashArray: '' }` | Callout border. |

## Format rules

The text uses the first non-empty value among `tooltip.format`, the axis `labelFormat`, and the root `labelFormat`.

- Date axes: a date pattern (`'dd MMM yyyy'`, `'yyyy/MM/dd'`). With no format, `MM/dd/yyyy` is used.
- Numeric axes: a number format (`'n2'`). `useGroupingSeparator` adds separators.
- A format that contains `{value}` is a template. `{value}` is replaced with the value formatted by default (dates as `MM/dd/yyyy`, numbers with the default formatter), so you cannot combine a template with a custom date pattern. Example: `format="Value: {value}"`.
- Dates and numbers follow `locale`.

## Example

```tsx
import {
  RangeNavigator,
  RangeNavigatorSeriesCollection,
  RangeNavigatorSeries,
  RangeNavigatorTooltip,
} from '@syncfusion/react-rangenavigator';

const data = Array.from({ length: 30 }, (_, i) => ({ x: new Date(2025, 0, i + 1), y: 50 + i }));

export default function App() {
  return (
    <RangeNavigator valueType="DateTime" width="100%" height="160">
      <RangeNavigatorSeriesCollection>
        <RangeNavigatorSeries dataSource={data} xName="x" yName="y" type="Area" />
      </RangeNavigatorSeriesCollection>
      <RangeNavigatorTooltip
        enable
        displayMode="Always"
        format="dd MMM yyyy"
        fill="#1f2937"
        opacity={0.9}
        textStyle={{ color: '#ffffff', size: '12px', fontWeight: '600' }}
        border={{ color: '#111827', width: 1 }}
      />
    </RangeNavigator>
  );
}
```

## Layout effect

An enabled tooltip reserves 35 px at the top of the component in addition to the margin, so leave room in `height`. The tooltip elements live in a sibling container with id `<id>_Secondary_Element`, rendered before the SVG. Export composes visible tooltips into the output image (see [print-and-export.md](./print-and-export.md)).

## Common mistakes

- Adding `<RangeNavigatorTooltip />` and expecting it to show. Set `enable`.
- Using Chart-style tokens such as `{point.x}`. Only `{value}` is recognized.
- Setting `displayMode="Always"` on a very narrow container where both callouts overlap.
- Declaring the tooltip child more than once. Only the last registration is used.

## See also

- [styling-and-theming.md](./styling-and-theming.md)
- [axes.md](./axes.md)
