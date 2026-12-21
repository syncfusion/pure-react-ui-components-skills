# Sankey Layout, Orientation, and Sizing

Layout is one hierarchical algorithm. You control flow direction, column assignment, node ordering, spacing, margins, and size.

## Orientation

| Value | Flow |
| --- | --- |
| `Horizontal` (default) | Left to right (right to left in RTL) |
| `Vertical` | Top to bottom |

```tsx
import {
  Sankey, SankeySeries, SankeyTitle, SankeyLegend,
} from '@syncfusion/react-sankey';

const flows = [
  { from: 'Product A', to: 'Revenue', value: 120 },
  { from: 'Product B', to: 'Revenue', value: 80 },
  { from: 'Revenue', to: 'Gross Profit', value: 140 },
  { from: 'Revenue', to: 'Cost of Revenue', value: 60 },
];

export default function App() {
  return (
    <Sankey width="100%" height="620px" orientation="Vertical">
      <SankeyTitle text="Vertical Revenue Flow" />
      <SankeySeries
        dataSource={flows}
        sourceField="from"
        targetField="to"
        valueField="value"
        nodeSettings={{ width: 18, padding: 16 }}
        linkSettings={{ curvature: 0.5 }}
      />
      <SankeyLegend position="Right" align="Center" />
    </Sankey>
  );
}
```

Orientation is a root prop (`Sankey.orientation`), not a series prop. In Vertical mode a node `offset` from `nodeRender` moves it to the right when positive.

## Column assignment: `nodeSettings.alignment`

| Value | Behavior |
| --- | --- |
| `Left` | Column by distance from the flow origin |
| `Right` (default) | Column by distance from the flow end |
| `Center` | Intermediate nodes positioned from their connections |

## Node ordering: `nodeSettings.sort`

| Value | Behavior |
| --- | --- |
| `Auto` (default) | Reduces link crossings |
| `Data` | Order of first appearance in `dataSource` |
| `Ascending` | By label A to Z |
| `Descending` | By label Z to A |

## Vertical placement: `nodeSettings.verticalAlignment`

`Top`, `Center` (default), `Bottom`. Applies to the position of nodes within the space across the flow axis.

## Spacing and shape

| Prop | Default | Effect |
| --- | --- | --- |
| `nodeSettings.width` | `20` | Node thickness along the flow |
| `nodeSettings.padding` | `10` | Gap between nodes in a column (negative or non-finite clamps to 0) |
| `linkSettings.curvature` | `0.55` | 0 straight to 1 strongly curved (clamped) |
| `margin` (root) | `10` each side | Space around the diagram |

An invalid `nodeSettings.width` (not positive) falls back to 20 with a development warning.

## Sizing

| Prop | Default | Notes |
| --- | --- | --- |
| `width` | `'100%'` | Number is pixels; strings accept px, %, and viewport units |
| `height` | `'450px'` | |

- The root `div` uses `overflow: hidden`; the SVG fits the measured host size.
- Percentage or viewport sizes depend on the parent. If a relative size resolves to 0, Sankey falls back to 600 x 450 px and marks the host with `data-size-fallback`, with a development warning.
- A `ResizeObserver` tracks the host. `onResize` fires with `{ id, width, height }` only when the measured size changes after the first render.

```tsx
<div style={{ height: 480 }}>
  <Sankey width="100%" height="100%" onResize={(a) => console.log(a.width, a.height)}>
    {/* ... */}
  </Sankey>
</div>
```

## Space reserved by other elements

Title, subtitle, and legend reserve bands on their side (`position`), and the diagram uses the remaining area. Title and subtitle `position` values: `Top`, `Left`, `Bottom`, `Right`, `Custom` (with `x`, `y`). Legend `position`: `Top`, `Bottom`, `Left`, `Right`.

## Not supported

- Circular layout or custom layout algorithms.
- Manual node coordinates. Use `nodeRender` `offset` for small nudges.
- Cycles. Remove them from the data.

## See also

- [nodes-and-links.md](./nodes-and-links.md)
- [labels.md](./labels.md)
- [legend.md](./legend.md)
- [globalization-and-rtl.md](./globalization-and-rtl.md)
