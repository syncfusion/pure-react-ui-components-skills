# Sankey Legend

`SankeyLegend` lists the nodes with their fill colors. It is configuration-only and must be a direct child of `Sankey`. The provider default is `visible: true` with position `Bottom`; declaring `<SankeyLegend />` explicitly is the supported way to configure it and `visible={false}` hides it.

## Props (`SankeyLegendProps`)

| Prop | Type | Default | Notes |
| --- | --- | --- | --- |
| `visible` | `boolean` | `true` | |
| `position` | `SankeyLegendPosition` | `'Bottom'` | `Top`, `Bottom` arrange items horizontally; `Left`, `Right` vertically |
| `align` | `HorizontalAlignment \| VerticalAlignment` | `'Center'` | `Left`/`Center`/`Right` for Top and Bottom; `Top`/`Center`/`Bottom` for Left and Right. A mismatch is treated as `Center` |
| `shape` | `SankeyLegendShape` | `'Rectangle'` | `Rectangle`, `Circle`, `Diamond` |
| `itemPadding` | `number` | `12` | Pixels between items |
| `background` | `string` | `''` | Transparent when empty |
| `border` | `SankeyBorderProps` | `{ color: '', width: 0, opacity: 1, dashArray: '' }` | |
| `textStyle` | `SankeyFontProps` | `{ fontSize: '12px', fontWeight: '400', ... }` | |
| `accessibility` | `SankeyAccessibilityProps` | `{ ariaLabel: 'Legend', role: 'list', focusable: false }` | |
| `template` | `string \| (props: SankeyLegendTemplateProps) => ReactNode` | `''` | Item label template; the shape marker stays |

`HorizontalAlignment` and `VerticalAlignment` are types from `@syncfusion/react-base`.

## Position examples

```tsx
import {
  Sankey, SankeySeries, SankeyLegend,
} from '@syncfusion/react-sankey';

const data = [
  { from: 'Product A', to: 'Revenue', value: 120 },
  { from: 'Product B', to: 'Revenue', value: 80 },
  { from: 'Revenue', to: 'Profit', value: 150 },
];

export default function App() {
  return (
    <Sankey height="460px">
      <SankeySeries dataSource={data} sourceField="from" targetField="to" valueField="value" />
      <SankeyLegend
        position="Right"
        align="Top"
        shape="Circle"
        itemPadding={8}
        background="#F8FAFC"
        border={{ color: '#CBD5E1', width: 1 }}
        textStyle={{ fontSize: '13px', fontWeight: '600' }}
      />
    </Sankey>
  );
}
```

## Hiding the legend

```tsx
<SankeyLegend visible={false} />
```

## Legend template

String templates support `${node.*}` tokens. Render functions receive `{ node, fill, formattedValue }`.

```tsx
import { SankeyLegend, type SankeyLegendTemplateProps } from '@syncfusion/react-sankey';

const legendTemplate = ({ node, formattedValue }: SankeyLegendTemplateProps) => (
  <span>{node.label}: {formattedValue}</span>
);

<SankeyLegend position="Bottom" template={legendTemplate} />;
```

## Legend interaction

- Hovering or focusing a legend item highlights that node and its directly connected links; the rest dims (see [interactivity.md](./interactivity.md)). The tooltip is suppressed for legend-driven highlights.
- A mouse click on a legend item calls `onLegendClick` on the root `Sankey`. `Enter` or `Space` on a focused item also calls `onNodeClick` for that node, then `onLegendClick`:

```tsx
<Sankey onLegendClick={(args) => console.log(args.node.label, args.event.type)}>
```

- Legend items do not hide or show nodes.
- Keyboard: legend items are focusable only when `SankeyLegend.accessibility.focusable` is `true` and the root `accessibility.focusable` is not `false`. Then arrows, `Home`, `End`, `Enter`, `Space`, and `Escape` work. In RTL, `ArrowLeft` and `ArrowRight` are reversed.

```tsx
<SankeyLegend accessibility={{ ariaLabel: 'Flow nodes', role: 'list', focusable: true }} />
```

## Common mistakes

- Using a position name in `align` (`align="Bottom"` on a Bottom legend). It falls back to `Center`.
- Expecting a data-driven legend toggle. Not supported.
- Expecting `Legend` to list links. It lists nodes only.

## See also

- [layout-and-orientation.md](./layout-and-orientation.md)
- [accessibility.md](./accessibility.md)
- [events.md](./events.md)
