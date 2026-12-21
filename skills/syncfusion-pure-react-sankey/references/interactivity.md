# Sankey Interactivity: Hover, Highlight, Selection

Interaction is built in. There is no prop to enable or disable highlighting.

## Highlight on hover or focus

Hovering a node, link, or legend item (or moving keyboard focus to it) makes it the active item. Elements are then split into three states:

| Active item | Highlighted (state `highlight`) | Dimmed (state `inactive`) |
| --- | --- | --- |
| Node | The node, its direct incoming and outgoing links, and the nodes at the other end of those links | Everything else |
| Link | The link, its source node, and its target node | Everything else |
| Legend item | The item's node and its directly connected flow | Everything else |

Highlight does not continue through a shared neighbor; only direct connections light up.

Opacity per state:

| Setting | Default |
| --- | --- |
| `nodeSettings.opacity` (normal) | `1` |
| `nodeSettings.highlightOpacity` | `1` |
| `nodeSettings.inactiveOpacity` | `0.3` |
| `linkSettings.opacity` (normal) | `0.35` |
| `linkSettings.highlightOpacity` | `1` |
| `linkSettings.inactiveOpacity` | `0.3` |

```tsx
import { Sankey, SankeySeries } from '@syncfusion/react-sankey';

const data = [
  { from: 'A', to: 'X', value: 10 },
  { from: 'B', to: 'X', value: 20 },
  { from: 'X', to: 'Y', value: 18 },
  { from: 'X', to: 'Z', value: 12 },
];

export default function App() {
  return (
    <Sankey height="380px">
      <SankeySeries
        dataSource={data}
        sourceField="from"
        targetField="to"
        valueField="value"
        nodeSettings={{ inactiveOpacity: 0.15 }}
        linkSettings={{ opacity: 0.4, highlightOpacity: 0.9, inactiveOpacity: 0.08 }}
      />
    </Sankey>
  );
}
```

To disable the dimming effect, set `inactiveOpacity` equal to the normal opacity (for example nodes `1`, links `0.35`).

## Pointer events

`nodeEnter`, `nodeLeave`, `linkEnter`, `linkLeave` receive the React `PointerEvent` plus the item. `linkEnter` and `linkLeave` also give `originalData`. See [events.md](./events.md).

## Click

`onNodeClick`, `onLinkClick`, `onLegendClick`. Clicking is a callback only; Sankey keeps no persistent "selected" state, so hold your own selected id in React state and style with `nodeRender`/`linkRender`.

```tsx
import { useState } from 'react';
import { Sankey, SankeySeries } from '@syncfusion/react-sankey';

const data = [
  { from: 'A', to: 'B', value: 10 },
  { from: 'A', to: 'C', value: 5 },
];

export default function App() {
  const [selected, setSelected] = useState<string | null>(null);
  return (
    <Sankey
      height="320px"
      onNodeClick={(a) => setSelected(a.node.label)}
      nodeRender={(a) => {
        if (a.node.label === selected) a.fill = '#E11D48';
      }}
    >
      <SankeySeries dataSource={data} sourceField="from" targetField="to" valueField="value" />
    </Sankey>
  );
}
```

## Tooltip

See [tooltip.md](./tooltip.md). Tooltips are off by default.

## Not supported

- Zoom, pan, crosshair, trackball.
- Built-in selection modes or `selectedItems`.
- Dragging or reordering nodes.
- Expand/collapse of node groups.

## See also

- [keyboard-navigation.md](./keyboard-navigation.md)
- [nodes-and-links.md](./nodes-and-links.md)
- [tooltip.md](./tooltip.md)
