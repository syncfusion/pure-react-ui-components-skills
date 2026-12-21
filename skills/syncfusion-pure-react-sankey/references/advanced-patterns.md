# Sankey Advanced Patterns, Performance, and Testing

## Animation

`SankeySeries.animation`: `{ enable: true, duration: 1000, delay: 0 }`. Animation plays on the initial render only. It is skipped when `enable` is false, `duration` is `0`, or the user prefers reduced motion.

```tsx
<SankeySeries dataSource={data} sourceField="from" targetField="to" valueField="value"
  animation={{ enable: true, duration: 800, delay: 100 }} />
```

Disable animation for tests, export, and print-sensitive pages (`animation={{ enable: false }}`).

## Performance

- Keep `dataSource` identity stable (`useMemo`, state, or module scope). Normalization re-runs only when the array reference or a field name changes.
- Root props are compared by serialized value excluding functions, so passing a new but equal `margin` or `accessibility` object does not re-layout. Handler functions are updated in place.
- `nodeRender`, `linkRender`, and `labelRender` run per element during layout; keep them O(1). Build a lookup `Record` once outside the component instead of `Array.find` per call for large graphs.
- Templates (labels, legend, tooltip) are measured off-screen. Prefer `format` strings for graphs with hundreds of nodes.
- Link labels add one text per link; leave `linkLabelSettings.visible` false for dense diagrams.
- The spec suite covers many nodes, many links, deep hierarchies, and wide graphs; link `Blend` gradients create one SVG gradient per link.
- Do not recreate `<Sankey>` on parent re-render by changing its `key` or nesting it in a component defined inside render.

## Live updates

Replace the array with a new reference; the diagram recomputes layout (no animation replay).

```tsx
import { useEffect, useState } from 'react';
import { Sankey, SankeySeries } from '@syncfusion/react-sankey';

export default function App() {
  const [rows, setRows] = useState([
    { from: 'A', to: 'B', value: 10 },
    { from: 'A', to: 'C', value: 5 },
  ]);

  useEffect(() => {
    const t = setInterval(() => {
      setRows((prev) => prev.map((r) => ({ ...r, value: Math.max(1, r.value + (Math.random() * 4 - 2)) })));
    }, 2000);
    return () => clearInterval(t);
  }, []);

  return (
    <Sankey height="320px">
      <SankeySeries dataSource={rows} sourceField="from" targetField="to" valueField="value"
        animation={{ enable: false }} />
    </Sankey>
  );
}
```

## Data preparation helpers

Sankey needs a DAG with positive values. Pre-process when your data may contain cycles or zeros:

```tsx
type Flow = { from: string; to: string; value: number };

const clean = (rows: Flow[]) => rows.filter((r) => r.from !== r.to && r.value > 0);
```

Cycle removal is also done by the component (first link wins), but doing it yourself gives you control over which link is kept.

## Composition

- Wrap `Sankey` in a sized container; it measures its host with a `ResizeObserver`.
- To react to container changes caused by non-resize layout changes (collapsing panels), the component also re-measures on host size changes; `onResize` lets you track them.
- Do not wrap the Sankey child components in custom components: only the five Sankey children are supported as direct children, and the root inspects `children` by type. Compose by building the props object instead:

```tsx
const seriesProps = { dataSource: data, sourceField: 'from', targetField: 'to', valueField: 'value' } as const;
<Sankey><SankeySeries {...seriesProps} /></Sankey>
```

## Multiple diagrams

Give each `Sankey` a unique `id` when several render on one page, as SVG gradient ids and element ids are derived from it (auto-generated ids are unique already).

## Testing

The component's own tests use Jest, jsdom, and `@testing-library/react` with this fixture shape:

```tsx
import { render } from '@testing-library/react';
import { Sankey, SankeySeries } from '@syncfusion/react-sankey';

const flows = [
  { from: 'A', to: 'X', size: 10 },
  { from: 'X', to: 'Y', size: 18 },
];

test('renders nodes', () => {
  const { container } = render(
    <Sankey id="t" width="600px" height="400px">
      <SankeySeries dataSource={flows} sourceField="from" targetField="to" valueField="size"
        animation={{ enable: false }} />
    </Sankey>
  );
  expect(container.querySelector('[data-node-id="A"]')).not.toBeNull();
  expect(container.querySelector('svg')).not.toBeNull();
});
```

Useful selectors: `svg[role="region"]`, `[data-node-id="<id>"]`, `[data-link-id="<source>→<target>#<index>"]`, `g[id$="_legend"]`, `[role="listitem"]` (legend items), `rect.e-sankey-background`. Always set an explicit pixel `width` and `height` (jsdom has no layout) and disable animation. Fire `pointerEnter`/`click` through `fireEvent` on the node `rect`; focus a node and send `keyDown` for keyboard cases.

## See also

- [data-binding.md](./data-binding.md)
- [troubleshooting.md](./troubleshooting.md)
- [events.md](./events.md)
