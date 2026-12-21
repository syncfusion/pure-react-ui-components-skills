# Sankey Props and API Reference

Complete prop tables for `Sankey` and its child components. Defaults come from `@default` tags and `base/default-properties.tsx`. Types are exported from `@syncfusion/react-sankey`.

## Sankey root props (`SankeyProps`)

| Prop | Type | Default | Notes |
| --- | --- | --- | --- |
| `id` | `string` | auto (`sankey_<id>`) | Prefix for SVG element ids |
| `width` | `string \| number` | `'100%'` | |
| `height` | `string \| number` | `'450px'` | |
| `background` | `string` | `''` | CSS color; empty uses theme |
| `backgroundImage` | `string` | `''` | Image URL |
| `border` | `SankeyBorderProps` | `{ color: '', width: 0, opacity: 1, dashArray: '' }` | |
| `margin` | `SankeyMarginProps` | `{ top: 10, right: 10, bottom: 10, left: 10 }` | |
| `theme` | `SankeyTheme` | `'Material'` | |
| `orientation` | `SankeyOrientation` | `'Horizontal'` | |
| `enableRtl` | `boolean` | `false` (falls back to `Provider dir`) | JSDoc marks `@private`; the component reads it |
| `locale` | `string` | `'en-US'` | Number formatting locale |
| `accessibility` | `SankeyAccessibilityProps` | `{ ariaLabel: '', description: '', focusable: true, role: '', tabIndex: 0 }` | |
| `focusOutline` | `SankeyFocusOutlineProps` | `{ color: '', width: 1.5, offset: 0 }` | |
| `noDataTemplate` | `string \| ReactNode \| () => ReactNode` | `null` (built-in text "No data to display") | Shown when no valid links |
| `children` | `ReactNode` | none | Only the five Sankey child components |

Event props: `nodeRender`, `linkRender`, `labelRender`, `nodeEnter`, `nodeLeave`, `linkEnter`, `linkLeave`, `onNodeClick`, `onLinkClick`, `onResize`, `onLegendClick`, `onTooltipRender`. See [events.md](./events.md).

## Ref (`ISankey`)

```tsx
const ref = useRef<ISankey>(null);
<Sankey ref={ref} />
```

| Member | Public | Notes |
| --- | --- | --- |
| `element` | used by `print`/`exportSankey` | Root `HTMLDivElement`, `null` before mount |
| `theme` | yes | Mirrors the `theme` prop |
| `getLayout()` | private | Computed layout model |
| `refresh()` | private | Remeasures host and recomputes layout |

Pass the ref to `print(ref.current)` and `exportSankey(ref.current, type, fileName)`. See [print-and-export.md](./print-and-export.md).

## SankeySeries (`SankeySeriesProps`)

| Prop | Type | Default | Notes |
| --- | --- | --- | --- |
| `dataSource` | `object[]` | `[]` | One record per link |
| `sourceField` | `string` | `''` | Field with source node id |
| `targetField` | `string` | `''` | Field with target node id |
| `valueField` | `string` | `''` | Field with positive numeric flow |
| `palettes` | `string[]` | `[]` (theme palette) | Node fills; repeats when fewer than nodes |
| `borderPalettes` | `string[]` | `[]` (theme border colors) | Node borders |
| `nodeSettings` | `SankeyNodeSettingsProps` | see below | |
| `linkSettings` | `SankeyLinkProps` | see below | |
| `labelSettings` | `SankeyLabelProps` | see below | Node labels |
| `linkLabelSettings` | `SankeyLinkLabelProps` | see below | Link labels |
| `animation` | `SankeyAnimationProps` | `{ enable: true, duration: 1000, delay: 0 }` | Initial render only |
| `accessibility` | `SankeySeriesAccessibilityProps` | see below | |

### nodeSettings (`SankeyNodeSettingsProps`)

| Prop | Type | Default |
| --- | --- | --- |
| `width` | `number` | `20` |
| `padding` | `number` | `10` |
| `alignment` | `SankeyNodeAlignment` | `'Right'` |
| `verticalAlignment` | `SankeyVerticalAlignment` | `'Center'` |
| `sort` | `SankeyNodeSort` | `'Auto'` |
| `fill` | `string` | `''` |
| `border` | `SankeyBorderProps` | `{ color: '', width: 1, opacity: 1, dashArray: '' }` |
| `opacity` | `number` | `1` |
| `highlightOpacity` | `number` | `1` |
| `inactiveOpacity` | `number` | `0.3` |

### linkSettings (`SankeyLinkProps`)

| Prop | Type | Default |
| --- | --- | --- |
| `fill` | `string` | `''` |
| `colorType` | `SankeyLinkColorType` | `'Blend'` |
| `border` | `SankeyBorderProps` | `{ color: '', width: 0, opacity: 0.25, dashArray: '' }` |
| `opacity` | `number` | `0.35` |
| `highlightOpacity` | `number` | `1` |
| `inactiveOpacity` | `number` | `0.3` |
| `curvature` | `number` | `0.55` (clamped to 0..1) |

### labelSettings (`SankeyLabelProps`)

| Prop | Type | Default |
| --- | --- | --- |
| `visible` | `boolean` | `true` |
| `placement` | `SankeyLabelPlacement` | `'Left'` |
| `edgePlacement` | `SankeyEdgeLabelPlacement` | `'Outside'` |
| `color`, `fontFamily` | `string` | `''` |
| `fontSize` | `string` | `'12px'` |
| `fontWeight` | `string` | `'400'` |
| `fontStyle` | `string` | `'Normal'` |
| `opacity` | `number` | `1` |
| `format` | `string` | `''` (placeholders `${node.id}`, `${node.label}`, `${node.value}`) |
| `template` | `string \| (props: SankeyNodeLabelTemplateProps) => ReactNode` | `''` |

### linkLabelSettings (`SankeyLinkLabelProps`)

| Prop | Type | Default |
| --- | --- | --- |
| `visible` | `boolean` | `false` |
| `format` | `string` | `''` in the interface; runtime default `'${link.value}'` |
| `template` | `string \| (props: SankeyLinkLabelTemplateProps) => ReactNode` | `''` |
| `color`, `fontFamily` | `string` | `''` |
| `fontSize` | `string` | `'11px'` |
| `fontWeight` | `string` | `'400'` |
| `fontStyle` | `string` | `'Normal'` |
| `opacity` | `number` | `1` |

### series accessibility (`SankeySeriesAccessibilityProps`)

| Prop | Type | Default |
| --- | --- | --- |
| `focusable` | `boolean` | `true` |
| `nodeDescriptionFormat` | `string` | `'${node.label}, total ${node.value}, incoming ${node.incomingValue}, outgoing ${node.outgoingValue}'` |
| `linkDescriptionFormat` | `string` | `'${link.source.label} to ${link.target.label}, value: ${link.value}'` |
| `nodeRole`, `linkRole` | `string` | `'img'` |

## SankeyTitle and SankeySubtitle (`SankeyTitleProps`)

| Prop | Type | Default (title / subtitle) |
| --- | --- | --- |
| `text` | `string` | `''` |
| `fontStyle` | `string` | `'Normal'` |
| `fontSize` | `string` | `'16px'` / `'13px'` |
| `fontWeight` | `string` | `'600'` / `'400'` |
| `color`, `fontFamily`, `background` | `string` | `''` |
| `align` | `SankeyTitleAlignment` | `'Center'` |
| `opacity` | `number` | `1` |
| `textOverflow` | `SankeyTextOverflow` | `'Wrap'` |
| `position` | `SankeyTitlePosition` | `'Top'` (subtitle inherits the title position when unset) |
| `x`, `y` | `number` | `0` (used with `position="Custom"`) |
| `border` | `SankeyBorderProps` | `{ color: '', width: 0, opacity: 1, dashArray: '' }` |
| `accessibility` | `SankeyAccessibilityProps` | `{ ariaLabel: '', role: 'heading', focusable: true, tabIndex: 0 }` |

## SankeyLegend (`SankeyLegendProps`)

See [legend.md](./legend.md) for the full table and examples.

## SankeyTooltip (`SankeyTooltipProps`)

See [tooltip.md](./tooltip.md).

## Shared object types

| Type | Fields (defaults) |
| --- | --- |
| `SankeyBorderProps` | `color: ''`, `width: 0`, `opacity: 1`, `dashArray: ''` |
| `SankeyMarginProps` | `top/right/bottom/left: 10` |
| `SankeyFontProps` | `color: ''`, `fontFamily: ''`, `fontSize: '12px'`, `fontWeight: '400'`, `fontStyle: 'Normal'`, `opacity: 1` |
| `SankeyAnimationProps` | `enable: true`, `duration: 1000`, `delay: 0` |
| `SankeyFocusOutlineProps` | `color: ''` (theme accent), `width: 1.5`, `offset: 0` |
| `SankeyAccessibilityProps` | `ariaLabel`, `description`, `focusable: true`, `role`, `tabIndex: 0` |

## Model types passed to callbacks and templates

| Type | Fields |
| --- | --- |
| `SankeyNodeModelProps` | `label: string`, `value: number`, `fill: string`, `borderColor: string` |
| `SankeyLinkModelProps` | `label`, `source: SankeyNodeModelProps`, `target: SankeyNodeModelProps`, `value`, `fill`, `borderColor` |
| `SankeyNodeLabelTemplateProps` | `node`, `formattedValue` |
| `SankeyLinkLabelTemplateProps` | `link`, `formattedValue` |
| `SankeyLegendTemplateProps` | `node`, `fill`, `formattedValue` |
| `SankeyNodeTooltipTemplateProps` | `node`, `formattedValue` |
| `SankeyLinkTooltipTemplateProps` | `link`, `formattedValue` |

Node models do not expose `id`; `label` equals the id.

## Enum literals

| Type | Values | Default |
| --- | --- | --- |
| `SankeyTheme` | `Material`, `MaterialDark`, `Tailwind`, `TailwindDark`, `Bootstrap`, `BootstrapDark` | `Material` |
| `SankeyOrientation` | `Horizontal`, `Vertical` | `Horizontal` |
| `SankeyNodeAlignment` | `Left`, `Right`, `Center` | `Right` |
| `SankeyVerticalAlignment` | `Top`, `Center`, `Bottom` | `Center` |
| `SankeyNodeSort` | `Auto`, `Data`, `Ascending`, `Descending` | `Auto` |
| `SankeyLinkColorType` | `Source`, `Target`, `Blend` | `Blend` |
| `SankeyLabelPlacement` | `Left`, `Right`, `Center` | `Left` |
| `SankeyEdgeLabelPlacement` | `Inside`, `Outside` | `Outside` |
| `SankeyTitleAlignment` | `Left`, `Center`, `Right` | `Center` |
| `SankeyTextOverflow` | `Wrap`, `Trim`, `None` | `Wrap` |
| `SankeyTitlePosition` | `Top`, `Left`, `Bottom`, `Right`, `Custom` | `Top` |
| `SankeyLegendPosition` | `Top`, `Bottom`, `Left`, `Right` | `Bottom` |
| `SankeyLegendShape` | `Rectangle`, `Circle`, `Diamond` | `Rectangle` |
| `SankeyExportType` | `SVG`, `PNG`, `JPEG` | none |

## Example using several props

```tsx
import { Sankey, SankeySeries, type ISankey } from '@syncfusion/react-sankey';
import { useRef } from 'react';

const data = [
  { from: 'A', to: 'C', value: 10 },
  { from: 'B', to: 'C', value: 6 },
];

export default function App() {
  const ref = useRef<ISankey>(null);
  return (
    <Sankey
      ref={ref}
      width="100%"
      height="400px"
      margin={{ top: 20, right: 40, bottom: 20, left: 40 }}
      border={{ color: '#CBD5E1', width: 1 }}
      noDataTemplate={<span>Nothing to show</span>}
    >
      <SankeySeries
        dataSource={data}
        sourceField="from"
        targetField="to"
        valueField="value"
        nodeSettings={{ width: 24, padding: 12, alignment: 'Left', sort: 'Data' }}
      />
    </Sankey>
  );
}
```

## See also

- [layout-and-orientation.md](./layout-and-orientation.md)
- [nodes-and-links.md](./nodes-and-links.md)
- [events.md](./events.md)
