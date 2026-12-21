# Sankey Events

All events are props on the root `Sankey`. Names are not consistent in the source: render and pointer events have no `on` prefix; click, resize, legend and tooltip events do. Use the names exactly as listed.

| Prop | Args type | Fires |
| --- | --- | --- |
| `nodeRender` | `SankeyNodeRenderEvent` | Per node before drawing (layout pass); mutate args |
| `linkRender` | `SankeyLinkRenderEvent` | Per link before drawing; mutate args |
| `labelRender` | `SankeyLabelRenderEvent` | Per node label before drawing; mutate args |
| `nodeEnter` | `SankeyNodePointerEventArgs` | Pointer enters a node |
| `nodeLeave` | `SankeyNodePointerEventArgs` | Pointer leaves a node |
| `linkEnter` | `SankeyLinkPointerEventArgs` | Pointer enters a link |
| `linkLeave` | `SankeyLinkPointerEventArgs` | Pointer leaves a link |
| `onNodeClick` | `SankeyNodeClickEvent` | Node click, or `Enter`/`Space` on a focused node |
| `onLinkClick` | `SankeyLinkEvent` | Link click, or `Enter`/`Space` on a focused link |
| `onLegendClick` | `SankeyLegendClickEvent` | Legend item click, or `Enter`/`Space` on a focused legend item |
| `onTooltipRender` | `SankeyTooltipRenderEvent` | Before a tooltip shows; set `args.content` |
| `onResize` | `SankeyResizeEvent` | Host size changed after first render |

There are no `onLoad`, `onCreated`, `onDestroyed`, `onAnimationComplete`, or selection events.

## Args

| Type | Fields |
| --- | --- |
| `SankeyNodeRenderEvent` | `node` (read-only), `fill`, `opacity`, `border`, `offset` |
| `SankeyLinkRenderEvent` | `link` (read-only), `fill`, `opacity`, `border` |
| `SankeyLabelRenderEvent` | `node` (read-only), `text`, `color`, `x`, `y` |
| `SankeyNodePointerEventArgs` | `id`, `node`, `event: React.PointerEvent` |
| `SankeyLinkPointerEventArgs` | `id`, `link`, `originalData`, `event: React.PointerEvent` |
| `SankeyNodeClickEvent` | `id`, `node`, `event: React.MouseEvent \| React.KeyboardEvent` |
| `SankeyLinkEvent` | `id`, `link`, `originalData`, `event: React.MouseEvent \| React.KeyboardEvent` |
| `SankeyLegendClickEvent` | `id`, `node`, `event: React.MouseEvent \| React.KeyboardEvent` |
| `SankeyTooltipRenderEvent` | `id`, `type: 'Node' \| 'Link'`, `node?`, `link?`, `content?` |
| `SankeyResizeEvent` | `id`, `width`, `height` |

`id` is the Sankey `id`. `node` and `link` are model objects (`SankeyNodeModelProps`, `SankeyLinkModelProps`): `label`, `value`, `fill`, `borderColor`, and for links `source`, `target`.

## Example

```tsx
import { useState } from 'react';
import {
  Sankey, SankeySeries,
  type SankeyNodeClickEvent, type SankeyLinkEvent, type SankeyResizeEvent,
} from '@syncfusion/react-sankey';

const data = [
  { from: 'A', to: 'B', value: 10, note: 'first' },
  { from: 'B', to: 'C', value: 6, note: 'second' },
];

export default function App() {
  const [message, setMessage] = useState('');

  const onNodeClick = (args: SankeyNodeClickEvent) =>
    setMessage(`Node ${args.node.label}: ${args.node.value}`);

  const onLinkClick = (args: SankeyLinkEvent) =>
    setMessage(`Link ${args.link.label}, note: ${(args.originalData as { note: string }).note}`);

  const onResize = (args: SankeyResizeEvent) => console.log(args.width, args.height);

  return (
    <>
      <p aria-live="polite">{message}</p>
      <Sankey
        height="360px"
        onNodeClick={onNodeClick}
        onLinkClick={onLinkClick}
        onResize={onResize}
        nodeEnter={(args) => console.log('enter', args.node.label)}
        linkLeave={(args) => console.log('leave', args.link.label)}
      >
        <SankeySeries dataSource={data} sourceField="from" targetField="to" valueField="value" />
      </Sankey>
    </>
  );
}
```

## Render event guidance

- Render events are called while the layout is computed, not on every paint. Do not set React state inside them; mutate `args` only.
- Mutating `args.fill`, `opacity`, `border` is how you customize per-item appearance (see [nodes-and-links.md](./nodes-and-links.md)).
- `labelRender` can change `text`, `color`, `x`, `y` (see [labels.md](./labels.md)).

## Handler identity

Handlers are held through a ref-like mechanism: replacing the handler functions on re-render does not re-compute the layout, and the latest handler is always used. Other props are compared by serialized value; passing a new object literal with the same content does not re-layout. The exception is `noDataTemplate`, which is compared by identity.

## Click and highlight

A click handler runs on mouse click and on `Enter`/`Space` while an item has keyboard focus. Pointer hover (not click) sets the highlight; `Escape` clears a keyboard highlight.

## Common mistakes

- Using `onNodeEnter`, `onNodeRender`, or `onTooltipShow`. The names are `nodeEnter`, `nodeRender`, `onTooltipRender`.
- Reading `args.node.id`. Use `args.node.label`.
- Returning values from render handlers instead of mutating args.
- Calling `setState` in `nodeRender`, causing render loops.

## See also

- [interactivity.md](./interactivity.md)
- [tooltip.md](./tooltip.md)
- [sankey-props.md](./sankey-props.md)
