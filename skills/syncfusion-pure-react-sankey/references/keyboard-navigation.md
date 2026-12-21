# Sankey Keyboard Navigation

Keyboard support is on when `accessibility.focusable` is not `false` on `Sankey` and `SankeySeries.accessibility.focusable` is not `false`. Nodes and links use a roving tabindex: one item is in the tab order at a time.

## Entering the diagram

| Key | Behavior |
| --- | --- |
| `Tab` | Moves focus to the diagram container, then to the active node or link |
| `Alt + J` | Focuses the Sankey container from anywhere on the page and draws the focus outline (`focusOutline`) |

The focus ring appears only after a keyboard interaction; clicking does not show it.

## Nodes and links

| Key | On a node | On a link |
| --- | --- | --- |
| Arrow keys | Move to the neighboring node (along or across the flow) | Along the flow: go to the target or source node. Across the flow: go to the sibling link |
| `Shift` + arrow along the flow | Move to the node's downstream or upstream links | not applicable |
| `Home` | First node | First node |
| `End` | Last node | Last node |
| `Enter` or `Space` | Select the node: highlight it and fire `onNodeClick` | Highlight the link and fire `onLinkClick` |
| `Escape` | Clear the highlight | Clear the highlight |

Arrow keys are interpreted relative to the flow: in Horizontal orientation "along" is left or right, in Vertical it is up or down. RTL mirrors the horizontal direction.

## Legend

Legend items are reachable only when `SankeyLegend.accessibility.focusable` is `true` (default `false`).

| Key | Behavior |
| --- | --- |
| Arrow keys | Move between items (left and right swap in RTL) |
| `Home`, `End` | First, last item |
| `Enter`, `Space` | Highlights the node, calls `onNodeClick` and `onLegendClick` |
| `Escape` | Clear highlight |

```tsx
import {
  Sankey, SankeySeries, SankeyLegend,
} from '@syncfusion/react-sankey';

const data = [
  { from: 'A', to: 'B', value: 10 },
  { from: 'B', to: 'C', value: 6 },
];

export default function App() {
  return (
    <Sankey height="360px" focusOutline={{ color: '#2563EB', width: 2, offset: 0 }}>
      <SankeySeries dataSource={data} sourceField="from" targetField="to" valueField="value" />
      <SankeyLegend accessibility={{ ariaLabel: 'Legend', role: 'list', focusable: true }} />
    </Sankey>
  );
}
```

## Instructions for screen readers

When data exists and focus is enabled, the SVG contains a `<desc>` with these instructions and references it from `aria-describedby`.

## Disabling

`accessibility={{ focusable: false }}` on `Sankey` makes the container `tabIndex=-1` and removes the instruction description. `SankeySeries.accessibility.focusable: false` turns off node and link focus.

## See also

- [accessibility.md](./accessibility.md)
- [interactivity.md](./interactivity.md)
- [legend.md](./legend.md)
