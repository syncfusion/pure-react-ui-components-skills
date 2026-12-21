# Sankey Nodes and Links: Styling and Color Mapping

Node and link appearance is set through `SankeySeries` props (`palettes`, `borderPalettes`, `nodeSettings`, `linkSettings`) and the `nodeRender` and `linkRender` events on `Sankey`.

## Color precedence

Node fill (first match wins):

1. `args.fill` set inside `nodeRender`
2. `nodeSettings.fill`
3. `palettes[node.index % palettes.length]`, or the theme palette when `palettes` is empty
4. Theme default

Node border color: `nodeRender` border, then `nodeSettings.border.color`, then `borderPalettes`, then the theme node border.

Link fill:

1. `linkRender` `args.fill`
2. `linkSettings.fill` (any non-empty value overrides `colorType`)
3. `linkSettings.colorType`: `Source` uses the source node color, `Target` uses the target node color, `Blend` draws a gradient from source to target color.

Node index follows the order nodes are first seen in the data. Empty strings in `palettes` are ignored (development warning).

## Node settings

| Prop | Default | Notes |
| --- | --- | --- |
| `width` | `20` | |
| `padding` | `10` | Gap between nodes in a column |
| `fill` | `''` | Uniform node color; overrides palette |
| `border` | width `1`, opacity `1` | `color`, `width`, `opacity`, `dashArray` |
| `opacity` | `1` | |
| `highlightOpacity` | `1` | Related items while another item is active |
| `inactiveOpacity` | `0.3` | Unrelated items while another item is active |

## Link settings

| Prop | Default | Notes |
| --- | --- | --- |
| `colorType` | `'Blend'` | `Source`, `Target`, `Blend` |
| `fill` | `''` | Single color for all links |
| `opacity` | `0.35` | |
| `border` | width `0`, opacity `0.25` | |
| `highlightOpacity` | `1` | |
| `inactiveOpacity` | `0.3` | |
| `curvature` | `0.55` | 0 to 1 |

## Palette-based colors

```tsx
import { Sankey, SankeySeries } from '@syncfusion/react-sankey';

const data = [
  { from: 'Product A', to: 'Revenue', value: 120 },
  { from: 'Product B', to: 'Revenue', value: 80 },
  { from: 'Revenue', to: 'Gross Profit', value: 140 },
  { from: 'Revenue', to: 'Cost of Revenue', value: 60 },
];

export default function App() {
  return (
    <Sankey height="420px">
      <SankeySeries
        dataSource={data}
        sourceField="from"
        targetField="to"
        valueField="value"
        palettes={['#2563EB', '#7C3AED', '#0891B2', '#16A34A', '#EA580C', '#DC2626']}
        borderPalettes={['#1E3A8A']}
        linkSettings={{ colorType: 'Source', opacity: 0.45 }}
      />
    </Sankey>
  );
}
```

## Node color mapping by name (`nodeRender`)

`nodeRender` runs for each node before drawing. Mutate the `args` object; the return value is ignored. Nodes you do not override keep their palette color.

```tsx
import {
  Sankey, SankeySeries, SankeyLegend, type SankeyNodeRenderEvent,
} from '@syncfusion/react-sankey';

const data = [
  { from: 'Product A', to: 'Revenue', value: 120 },
  { from: 'Services', to: 'Revenue', value: 60 },
  { from: 'Revenue', to: 'Gross Profit', value: 180 },
  { from: 'Revenue', to: 'Cost of Revenue', value: 120 },
];

const nodeColors: Record<string, string> = {
  Revenue: '#E11D48',
  'Gross Profit': '#16A34A',
  'Cost of Revenue': '#DC2626',
};

export default function App() {
  return (
    <Sankey
      height="460px"
      nodeRender={(args: SankeyNodeRenderEvent) => {
        const fill = nodeColors[args.node.label];
        if (fill) args.fill = fill;
      }}
    >
      <SankeySeries
        dataSource={data}
        sourceField="from"
        targetField="to"
        valueField="value"
        palettes={['#2563EB', '#7C3AED', '#0891B2']}
      />
      <SankeyLegend position="Bottom" />
    </Sankey>
  );
}
```

Because links blend or follow node colors, colors set in `nodeRender` carry into `Source`, `Target`, and `Blend` link colors and into the legend.

## Node render event fields

| Field | Type | Writable |
| --- | --- | --- |
| `node` | `SankeyNodeModelProps` | read-only |
| `fill` | `string` | yes |
| `opacity` | `number` | yes |
| `border` | `SankeyBorderProps` | yes |
| `offset` | `number` (pixels along the breadth axis; positive = down in Horizontal, right in Vertical) | yes |

## Link render event

```tsx
<Sankey
  linkRender={(args) => {
    if (args.link.target.label === 'Tax') {
      args.fill = '#F59E0B';
      args.opacity = 0.7;
    }
  }}
>
```

A `linkRender` that changes `fill` replaces the Blend gradient for that link.

## Per-link color from data

Links do not read a color from the record. Set it in `linkRender` by comparing `args.link.source.label` and `args.link.target.label`.

## Large-value flows

Values may be large integers (the Microsoft sample uses USD millions such as `144546`). Control displayed text with `labelSettings.format`, `linkLabelSettings.format`, and `SankeyTooltip.valueFormat`.

## Example: financial flow (condensed from the Microsoft FY2025 sample)

```tsx
import {
  Sankey, SankeyTitle, SankeySubtitle, SankeySeries, SankeyLegend, SankeyTooltip,
} from '@syncfusion/react-sankey';

const financialFlows = [
  { from: 'United States Revenue', to: 'Total Revenue', value: 144546 },
  { from: 'Other Countries Revenue', to: 'Total Revenue', value: 137178 },
  { from: 'Total Revenue', to: 'Intelligent Cloud', value: 106265 },
  { from: 'Total Revenue', to: 'Productivity & Business Processes', value: 120810 },
  { from: 'Total Revenue', to: 'More Personal Computing', value: 54649 },
];

export default function App() {
  return (
    <Sankey height="600px" background="#FFFFFF">
      <SankeyTitle text="Revenue to Segments" fontWeight="400" />
      <SankeySubtitle text="Values are in USD millions." />
      <SankeySeries
        dataSource={financialFlows}
        sourceField="from"
        targetField="to"
        valueField="value"
        nodeSettings={{ width: 22, padding: 12, inactiveOpacity: 0.18, alignment: 'Right', sort: 'Descending' }}
        linkSettings={{ colorType: 'Blend', opacity: 0.52, highlightOpacity: 0.95, inactiveOpacity: 0.1 }}
        labelSettings={{ visible: true, edgePlacement: 'Outside', fontSize: '11px', format: '${node.label}' }}
        linkLabelSettings={{ visible: false, format: '$${link.value}M' }}
        animation={{ enable: true, duration: 900 }}
      />
      <SankeyLegend visible position="Bottom" align="Center" />
      <SankeyTooltip enable followPointer={false} />
    </Sankey>
  );
}
```

## Common mistakes

- Expecting `colorType` to apply when `linkSettings.fill` is set. A non-empty `fill` wins.
- Reading `args.node.id` in `nodeRender`. The model exposes `label` (which equals the id).
- Returning a color from `nodeRender`. Assign to `args.fill` instead.
- Changing `nodeRender` identity every render. The handler is re-invoked on layout recompute; keep it cheap.

## See also

- [interactivity.md](./interactivity.md) for `highlightOpacity` and `inactiveOpacity`
- [events.md](./events.md)
- [styling-and-theming.md](./styling-and-theming.md)
