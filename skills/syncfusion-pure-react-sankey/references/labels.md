# Sankey Labels, Titles, and Templates

Node labels, link labels, and the title and subtitle. Label settings live on `SankeySeries` (`labelSettings`, `linkLabelSettings`); title and subtitle are child components.

## Node labels (`labelSettings`)

| Prop | Default | Notes |
| --- | --- | --- |
| `visible` | `true` | |
| `placement` | `'Left'` | `Left`, `Right`, `Center` |
| `edgePlacement` | `'Outside'` | `Inside`, `Outside`. Controls labels at the first and last columns |
| `color` | `''` | Theme color when empty |
| `fontFamily`, `fontSize` (`'12px'`), `fontWeight` (`'400'`), `fontStyle` (`'Normal'`), `opacity` (`1`) | | |
| `format` | `''` | Placeholders `${node.id}`, `${node.label}`, `${node.value}` (also `${node.incomingValue}`, `${node.outgoingValue}` in the token table) |
| `template` | `''` | String or render function; wins over `format` |

`format` values are formatted using the root `locale`. When `format` is empty the label is the node label.

```tsx
import { Sankey, SankeySeries } from '@syncfusion/react-sankey';

const data = [
  { from: 'Online', to: 'Revenue', value: 140 },
  { from: 'Retail', to: 'Revenue', value: 100 },
];

export default function App() {
  return (
    <Sankey height="360px">
      <SankeySeries
        dataSource={data}
        sourceField="from"
        targetField="to"
        valueField="value"
        labelSettings={{
          visible: true,
          placement: 'Right',
          edgePlacement: 'Outside',
          fontSize: '13px',
          fontWeight: '600',
          format: '${node.label} (${node.value})',
        }}
      />
    </Sankey>
  );
}
```

## Label template (React)

```tsx
import {
  Sankey, SankeySeries, type SankeyNodeLabelTemplateProps,
} from '@syncfusion/react-sankey';

const data = [{ from: 'A', to: 'B', value: 10 }];

const labelTemplate = ({ node, formattedValue }: SankeyNodeLabelTemplateProps) => (
  <div style={{ fontSize: 12 }}>
    <b style={{ color: node.fill }}>{node.label}</b> {formattedValue}
  </div>
);

export default function App() {
  return (
    <Sankey height="320px">
      <SankeySeries
        dataSource={data}
        sourceField="from"
        targetField="to"
        valueField="value"
        labelSettings={{ template: labelTemplate }}
      />
    </Sankey>
  );
}
```

A render function that returns `null`, `undefined`, or `false` falls back to `format`.

## Template rules

- String templates use `${token}` placeholders. Values are HTML-escaped. Unknown tokens become empty strings. The resulting HTML is sanitized: `script`, `iframe`, `object`, `embed` elements are removed, and `on*`, `style`, `href`, `src`, `background`, `formaction`, and `data-*` attributes are stripped.
- Node tokens: `node.id`, `node.label`, `node.value`, `node.incomingValue`, `node.outgoingValue`.
- Link tokens: `link.id`, `link.source.id`, `link.source.label`, `link.target.id`, `link.target.label`, `link.value`.
- Function templates receive an args object with `formattedValue` already locale-formatted.
- Templates are measured off-screen to size labels and legend items; heavy templates slow layout.

## Link labels (`linkLabelSettings`)

Hidden by default.

| Prop | Default | Notes |
| --- | --- | --- |
| `visible` | `false` | |
| `format` | `''` (runtime default `${link.value}`) | `${link.value}`, `${link.source.label}`, `${link.target.label}` |
| `template` | `''` | `(props: SankeyLinkLabelTemplateProps) => ReactNode` |
| `color`, `fontFamily`, `fontSize` (`'11px'`), `fontWeight`, `fontStyle`, `opacity` | | |

```tsx
<SankeySeries
  dataSource={data}
  sourceField="from"
  targetField="to"
  valueField="value"
  linkLabelSettings={{ visible: true, format: '${link.source.label} to ${link.target.label}: ${link.value}' }}
/>
```

## Changing a label at runtime: `labelRender`

```tsx
<Sankey
  labelRender={(args) => {
    args.text = args.text.toUpperCase();
    if (args.node.label === 'Revenue') args.color = '#E11D48';
  }}
>
```

| Field | Writable |
| --- | --- |
| `node` | read-only |
| `text`, `color`, `x`, `y` | yes |

## Title and subtitle

```tsx
import { Sankey, SankeyTitle, SankeySubtitle, SankeySeries } from '@syncfusion/react-sankey';

<Sankey height="450px">
  <SankeyTitle text="Energy Flow" align="Left" fontSize="18px" textOverflow="Trim" />
  <SankeySubtitle text="Terawatt-hours" align="Left" />
  <SankeySeries dataSource={data} sourceField="from" targetField="to" valueField="value" />
</Sankey>
```

| Prop | Notes |
| --- | --- |
| `position` | `Top` (default), `Left`, `Bottom`, `Right`, `Custom` |
| `x`, `y` | Used with `Custom` |
| `align` | `Left`, `Center`, `Right` |
| `textOverflow` | `Wrap` (default), `Trim`, `None` |
| `background`, `border` | Box around the text |

The subtitle inherits the title position when its own `position` is unset. Title and subtitle render with `role="heading"` by default.

## Common mistakes

- Using `${node.label}` inside `format` of a tooltip with a different token set. Label, tooltip, and legend token sets differ slightly; see [tooltip.md](./tooltip.md).
- Expecting `linkLabelSettings.visible` to be true. Link labels are off by default.
- Putting HTML event handlers or `style` attributes in string templates. They are stripped; use a function template.
- Inline `format` using `$${link.value}M`: the first `$` is literal text; the `${...}` is the token.

## See also

- [legend.md](./legend.md)
- [globalization-and-rtl.md](./globalization-and-rtl.md)
- [events.md](./events.md)
