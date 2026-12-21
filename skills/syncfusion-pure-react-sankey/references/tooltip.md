# Sankey Tooltip and Tooltip Templates

`SankeyTooltip` configures tooltips for nodes and links. Tooltips are off by default (`enable: false`). Declaring `<SankeyTooltip />` without `enable` does not turn them on.

## Props (`SankeyTooltipProps`)

| Prop | Type | Default | Notes |
| --- | --- | --- | --- |
| `enable` | `boolean` | `false` | Must be `true` |
| `followPointer` | `boolean` | `true` | `false` anchors to the hovered element |
| `enableAnimation` | `boolean` | `true` | Fade-in. Also skipped when reduced motion is preferred or `followPointer` is true |
| `duration` | `number` | `300` | Fade-in ms |
| `fadeOutDuration` | `number` | `1000` | Delay in ms before fading out after the pointer leaves |
| `fill` | `string` | `''` | Theme color when empty |
| `opacity` | `number` | `0.75` | |
| `border` | `SankeyBorderProps` | `{ color: '', width: 1, opacity: 1, dashArray: '' }` | |
| `textStyle` | `SankeyFontProps` | `{ fontSize: '12px', fontWeight: '400', ... }` | |
| `nodeFormat` | `string` | `'${node.label}: ${node.value}'` | |
| `linkFormat` | `string` | `'${link.source.label} → ${link.target.label}: ${link.value}'` | |
| `valueFormat` | `string` | `''` | `n0`..`n9`, `c0`..`c9`, `p0`..`p9`, or a string containing `{value}` |
| `nodeTemplate` | `string \| (props) => ReactNode` | `''` | See below |
| `linkTemplate` | `string \| (props) => ReactNode` | `''` | |

The JSDoc in the source shows `nodeFormat` as `'node.label: node.value'`; the runtime default uses `${...}` tokens.

## Format tokens

| Format | Tokens |
| --- | --- |
| `nodeFormat`, node string template | `${node.id}`, `${node.label}`, `${node.value}`, `${node.incomingValue}`, `${node.outgoingValue}` |
| `linkFormat`, link string template | `${link.id}`, `${link.source.id}`, `${link.source.label}`, `${link.target.id}`, `${link.target.label}`, `${link.value}` |

Values inserted by tokens use `valueFormat` and the root `locale`. Without `valueFormat`, numbers use `Intl.NumberFormat` with at most two fraction digits. Currency formats (`c0`..`c9`) always use USD. `nodeFormat` and `linkFormat` allow simple HTML such as `<b>` and `<br/>`; line breaks are split into tooltip lines.

```tsx
import { Sankey, SankeySeries, SankeyTooltip } from '@syncfusion/react-sankey';

const data = [
  { from: 'A', to: 'B', value: 1250.5 },
  { from: 'B', to: 'C', value: 900 },
];

export default function App() {
  return (
    <Sankey height="360px">
      <SankeySeries dataSource={data} sourceField="from" targetField="to" valueField="value" />
      <SankeyTooltip
        enable
        followPointer={false}
        valueFormat="c0"
        nodeFormat={'<b>${node.label}</b><br/>Value: ${node.value}'}
        linkFormat={'<b>${link.source.label} → ${link.target.label}</b><br/>Value: ${link.value}'}
      />
    </Sankey>
  );
}
```

## Precedence

For each item: function template result (non-null) → string template → `nodeFormat`/`linkFormat` → built-in default (header plus `Value: <b>...</b>`). A function template returning `null` or `undefined` falls through to the format.

## React tooltip templates

```tsx
import {
  Sankey, SankeySeries, SankeyTooltip,
  type SankeyNodeTooltipTemplateProps, type SankeyLinkTooltipTemplateProps,
} from '@syncfusion/react-sankey';

const data = [
  { from: 'Product A', to: 'Revenue', value: 120 },
  { from: 'Revenue', to: 'Gross Profit', value: 90 },
];

const nodeTemplate = ({ node, formattedValue }: SankeyNodeTooltipTemplateProps) => (
  <div style={{ minWidth: 150, padding: '8px 10px', background: '#FFFFFF', color: '#1F2937' }}>
    <strong style={{ color: node.fill }}>{node.label}</strong>
    <div>Value: {formattedValue}</div>
  </div>
);

const linkTemplate = ({ link, formattedValue }: SankeyLinkTooltipTemplateProps) => (
  <div style={{ minWidth: 190, padding: '8px 10px', background: '#FFFFFF', color: '#1F2937' }}>
    <strong>{link.source.label} → {link.target.label}</strong>
    <div>Value: {formattedValue}</div>
  </div>
);

export default function App() {
  return (
    <Sankey height="420px">
      <SankeySeries dataSource={data} sourceField="from" targetField="to" valueField="value" />
      <SankeyTooltip enable followPointer nodeTemplate={nodeTemplate} linkTemplate={linkTemplate} valueFormat="n0" />
    </Sankey>
  );
}
```

String templates (`nodeTemplate="<b>${node.label}</b>"`) are token-substituted with HTML-escaped values and rendered as HTML. Use function templates for anything interactive.

## Replacing content per hover: `onTooltipRender`

```tsx
<Sankey
  onTooltipRender={(args) => {
    if (args.type === 'Node' && args.node) {
      args.content = <em>{args.node.label} is a node</em>;
    }
  }}
>
```

`SankeyTooltipRenderEvent` fields: `id`, `type` (`'Node'` or `'Link'`), `node?`, `link?`, `content?` (writable `ReactNode` that replaces the configured content).

## Behavior notes

- The tooltip is not shown for items activated through the legend (hover or focus on legend items).
- Keyboard focus on a node or link also activates the item, so tooltips appear on focus when enabled.
- Tooltips use `@syncfusion/react-svg-tooltip` inside the SVG, so they are clipped to the chart area. Export and print remove them from the output.

## Common mistakes

- Declaring `<SankeyTooltip />` and expecting tooltips. Set `enable`.
- Using `{value}` in a template string. `{value}` is only for `valueFormat`; tokens in formats use `${...}`.
- Expecting `args.node.id` in templates. Use `node.label`.

## See also

- [interactivity.md](./interactivity.md)
- [events.md](./events.md)
- [globalization-and-rtl.md](./globalization-and-rtl.md)
