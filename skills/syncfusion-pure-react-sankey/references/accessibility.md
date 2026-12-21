# Sankey Accessibility

The Sankey SVG exposes ARIA semantics for the diagram, nodes, links, legend, and titles. Keyboard behavior is in [keyboard-navigation.md](./keyboard-navigation.md).

## What is rendered

| Element | Semantics |
| --- | --- |
| SVG root | `role` = `accessibility.role` or `'region'`; `aria-label`; `aria-roledescription="Sankey diagram"`; `aria-describedby` pointing to the description and the keyboard instructions |
| Node (`rect`) | `role` = series `nodeRole` (default `'img'`); `aria-roledescription="node"`; `aria-label` from `nodeDescriptionFormat` |
| Link (`path`) | `role` = series `linkRole` (default `'img'`); `aria-label` from `linkDescriptionFormat` |
| Legend item | `role="listitem"` inside a list; `aria-label` `"<label>, legend item"`, `aria-posinset`, `aria-setsize` |
| Title and subtitle | `role="heading"` with `aria-level` |
| No data message | `role="status"` |

When `accessibility.ariaLabel` is empty, the label is built as `"<title text>. Sankey diagram with N nodes and M links"`.

## Root accessibility (`Sankey.accessibility`)

| Prop | Default | Effect |
| --- | --- | --- |
| `ariaLabel` | `''` | Overrides the generated label |
| `description` | `''` | Rendered as `<desc>` and referenced by `aria-describedby` |
| `focusable` | `true` | `false` removes tab stop (`tabIndex -1`) and keyboard navigation |
| `role` | `''` (uses `'region'`) | e.g. `'figure'`, `'application'` |
| `tabIndex` | `0` | Container and active item tab index |

## Series accessibility (`SankeySeries.accessibility`)

| Prop | Default |
| --- | --- |
| `focusable` | `true` |
| `nodeDescriptionFormat` | `'${node.label}, total ${node.value}, incoming ${node.incomingValue}, outgoing ${node.outgoingValue}'` |
| `linkDescriptionFormat` | `'${link.source.label} to ${link.target.label}, value: ${link.value}'` |
| `nodeRole`, `linkRole` | `'img'` |

Additional placeholders listed in the source JSDoc: `node.id`, `index`, `count`, `link.source.id`, `link.target.id`.

```tsx
import { Sankey, SankeySeries, SankeyTitle } from '@syncfusion/react-sankey';

const data = [
  { from: 'Grid', to: 'Factory', value: 70 },
  { from: 'Solar', to: 'Factory', value: 30 },
];

export default function App() {
  return (
    <Sankey
      height="360px"
      accessibility={{
        ariaLabel: 'Energy sources feeding the factory',
        description: 'Grid supplies 70 units and solar supplies 30 units.',
        role: 'figure',
      }}
      focusOutline={{ color: '#1D4ED8', width: 2, offset: 2 }}
    >
      <SankeyTitle text="Energy" />
      <SankeySeries
        dataSource={data}
        sourceField="from"
        targetField="to"
        valueField="value"
        accessibility={{
          nodeDescriptionFormat: '${node.label}: ${node.value} units',
          linkDescriptionFormat: '${link.source.label} supplies ${link.target.label}: ${link.value}',
        }}
      />
    </Sankey>
  );
}
```

## Focus outline

`Sankey.focusOutline`: `color` (empty uses the theme accent), `width` (`1.5`), `offset` (`0`). The outline is drawn only for keyboard focus.

## Legend accessibility

`SankeyLegend.accessibility` defaults to `{ ariaLabel: 'Legend', role: 'list', focusable: false }`. Set `focusable: true` to make legend items keyboard reachable.

## Motion

Initial animation is skipped when the user prefers reduced motion (`prefers-reduced-motion: reduce`) or when `animation.duration` is `0`. Tooltip fade-in is also disabled in that case.

## Checklist

- Provide an `ariaLabel` or a `SankeyTitle` so the generated name is meaningful.
- Use `description` for the key takeaway.
- Do not depend on color alone; enable node labels (`labelSettings.visible`) and legend.
- Keep contrast between `palettes` and the background.
- Do not set `focusable: false` unless an alternative (such as a data table) is provided.

## See also

- [keyboard-navigation.md](./keyboard-navigation.md)
- [styling-and-theming.md](./styling-and-theming.md)
- [globalization-and-rtl.md](./globalization-and-rtl.md)
