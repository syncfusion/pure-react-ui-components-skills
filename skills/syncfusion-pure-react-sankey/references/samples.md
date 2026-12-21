# Sankey Sample Catalog

The component repository ships these Storybook samples (`samples/*.tsx`). Each uses one `Sankey` with `SankeySeries` and a flat `from`/`to`/`value` data array. Use them as patterns.

| Sample | Demonstrates | Key props | Reference |
| --- | --- | --- | --- |
| `DefaultSankey` | Basic diagram | `SankeySeries` field mapping | [getting-started.md](./getting-started.md) |
| `BlendSankey` | Switching link color mode with a `select` | `linkSettings.colorType` `Blend`/`Source`/`Target`, `SankeySubtitle`, `SankeyTooltip` with HTML formats | [nodes-and-links.md](./nodes-and-links.md) |
| `OrientationSankey` | Vertical flow | `orientation="Vertical"`, legend `Right` | [layout-and-orientation.md](./layout-and-orientation.md) |
| `NodeColorMappingSankey` | Specific node colors over a palette | `nodeRender` setting `args.fill` from a name map | [nodes-and-links.md](./nodes-and-links.md) |
| `LabelsSankey` | Node and link labels | `labelSettings`, `linkLabelSettings` | [labels.md](./labels.md) |
| `LegendPositionsSankey` | Legend positions and alignment | `SankeyLegend.position`, `align`, `shape` | [legend.md](./legend.md) |
| `TooltipTemplateSankey` | React tooltip templates | `SankeyTooltip.nodeTemplate`, `linkTemplate`, `valueFormat="n0"` | [tooltip.md](./tooltip.md) |
| `PrintExportSankey` | Print and SVG/PNG/JPEG export | `ref`, `print`, `exportSankey` | [print-and-export.md](./print-and-export.md) |
| `MicrosoftFinancialFlowSankey` | 21 links, USD millions, per-node colors | `nodeSettings.sort: 'Descending'`, `labelSettings.format`, `nodeRender` | [nodes-and-links.md](./nodes-and-links.md) |

## Blend sample pattern

```tsx
import { useState } from 'react';
import {
  Sankey, SankeyLegend, SankeySeries, SankeySubtitle, SankeyTitle, SankeyTooltip,
  type SankeyLinkColorType,
} from '@syncfusion/react-sankey';

const flowData = [
  { from: 'Online Sales', to: 'Revenue', value: 140 },
  { from: 'Retail Sales', to: 'Revenue', value: 100 },
  { from: 'Services', to: 'Revenue', value: 60 },
  { from: 'Revenue', to: 'Gross Profit', value: 190 },
  { from: 'Revenue', to: 'Operating Cost', value: 110 },
  { from: 'Gross Profit', to: 'Net Profit', value: 130 },
  { from: 'Gross Profit', to: 'Tax', value: 60 },
];

export default function App() {
  const [colorType, setColorType] = useState<SankeyLinkColorType>('Blend');
  return (
    <div>
      <label htmlFor="link-color-type">Link color type: </label>
      <select
        id="link-color-type"
        value={colorType}
        onChange={(e) => setColorType(e.target.value as SankeyLinkColorType)}
      >
        <option value="Blend">Blend</option>
        <option value="Source">Source</option>
        <option value="Target">Target</option>
      </select>
      <Sankey width="100%" height="540px" background="#FFFFFF">
        <SankeyTitle text="Revenue Flow Link Colors" />
        <SankeySubtitle text={`Current link color type: ${colorType}`} />
        <SankeySeries
          dataSource={flowData}
          sourceField="from"
          targetField="to"
          valueField="value"
          palettes={['#2563EB', '#0891B2', '#16A34A', '#7C3AED', '#EA580C', '#DC2626', '#DB2777', '#65A30D']}
          nodeSettings={{ width: 20, padding: 14, inactiveOpacity: 0.25 }}
          linkSettings={{ colorType, opacity: 0.55, highlightOpacity: 0.95, inactiveOpacity: 0.15 }}
          labelSettings={{ visible: true, edgePlacement: 'Outside', format: '${node.label}' }}
          animation={{ enable: true, duration: 800 }}
        />
        <SankeyLegend visible position="Bottom" align="Center" />
        <SankeyTooltip
          enable
          followPointer={false}
          nodeFormat={'<b>${node.label}</b><br/>Value: ${node.value}'}
          linkFormat={'<b>${link.source.label} → ${link.target.label}</b><br/>Value: ${link.value}'}
        />
      </Sankey>
    </div>
  );
}
```

## Test and automation harnesses

`samples/testing.*` and `samples/automation/` hold a configurable test page, a performance page, and a memory-leak page. They are repository tooling, not consumer patterns.

## See also

- [getting-started.md](./getting-started.md)
- [advanced-patterns.md](./advanced-patterns.md)
