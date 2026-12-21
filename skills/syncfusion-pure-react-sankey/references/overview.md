# React Sankey Overview

The Pure React Sankey (`@syncfusion/react-sankey`) renders flow diagrams as SVG. Quantities move between nodes through curved links whose thickness is proportional to the value. This reference describes the component model, exports, data pipeline, and what is not supported.

## Exports

From `@syncfusion/react-sankey`:

| Export | Kind | Purpose |
| --- | --- | --- |
| `Sankey` | component (forwardRef, ref type `ISankey`) | Root. Props are `SankeyProps` |
| `SankeyTitle` | config component | Title (`SankeyTitleProps`) |
| `SankeySubtitle` | config component | Subtitle (`SankeyTitleProps`) |
| `SankeySeries` | config component | Data, field mapping, node/link/label settings (`SankeySeriesProps`) |
| `SankeyLegend` | config component | Legend (`SankeyLegendProps`) |
| `SankeyTooltip` | config component | Tooltip (`SankeyTooltipProps`) |
| `print(sankey)` | function | Print through a browser window |
| `exportSankey(sankey, type, fileName?)` | function | Export SVG, PNG, JPEG |
| all types from `base/interfaces` | types | `SankeyProps`, `ISankey`, event types, template props, and so on |

Enum types (`SankeyTheme`, `SankeyOrientation`, `SankeyNodeAlignment`, `SankeyVerticalAlignment`, `SankeyNodeSort`, `SankeyLinkColorType`, `SankeyLabelPlacement`, `SankeyEdgeLabelPlacement`, `SankeyTitleAlignment`, `SankeyTextOverflow`, `SankeyTitlePosition`, `SankeyLegendPosition`, `SankeyLegendShape`, `SankeyExportType`) are string-literal unions, not runtime enums. Pass the string.

## Component hierarchy

```
Sankey
  SankeyTitle        (optional)
  SankeySubtitle     (optional)
  SankeySeries       (required, one)
  SankeyLegend       (optional; provider default is visible: true, so the legend is expected even if not declared. Use visible={false} to hide)
  SankeyTooltip      (optional; tooltips are off unless declared with enable)
```

The nested settings (`nodeSettings`, `linkSettings`, `labelSettings`, `linkLabelSettings`, `animation`, `accessibility`) are object props on `SankeySeries`, not child components.

## Data pipeline

1. `SankeySeries` registers `dataSource`, `sourceField`, `targetField`, `valueField`.
2. The records are normalized into a directed acyclic graph (DAG). Skipped records produce development warnings.
3. Layout assigns columns (`nodeSettings.alignment`), orders nodes (`nodeSettings.sort`), sizes nodes and links by value.
4. SVG renders nodes, links, labels, legend, title, tooltip, and focus outline.

Normalization rules (from `normalizeGraph`):

- Records that are null or not objects are skipped.
- Empty source or target ids are skipped. Ids are normalized to strings.
- Values are coerced with `Number()`; non-finite or `<= 0` values are skipped.
- Self-links (`source === target`) are removed.
- A link that would close a cycle is removed; the first link wins.
- Several links between the same node pair are allowed.
- A node's `value` is `max(incomingValue, outgoingValue)`.
- Node label equals its id. There is no separate label field.

## Not supported

| Expectation | Status | Alternative |
| --- | --- | --- |
| Separate `nodes` and `links` props | Not supported | Flat records through `SankeySeries.dataSource` |
| Per-node label, color, or custom data fields in the data | Not supported | Map by id in the `nodeRender` event, or use `palettes` |
| Circular layout, custom layout algorithm | Not supported | Only `orientation: 'Horizontal' \| 'Vertical'` |
| Cycles (feedback links) | Removed | Pre-process the data into a DAG |
| `DataManager` / remote adapters on the series | Not documented in source | Fetch with your own code and pass an array |
| Multiple series | Only the first renders | Compose several `Sankey` components |
| PDF export | Not supported | `exportSankey` supports `SVG`, `PNG`, `JPEG`; use `print` and the browser's "Save as PDF" |
| Link gradients configured by prop | Not a prop | `linkSettings.colorType: 'Blend'` blends source and target colors |
| Toggling nodes via legend click | Not built in | Use `onLegendClick`; clicking highlights the node and its flow |
| Dragging nodes | Not supported | `nodeRender` can apply a fixed `offset` |
| Drilldown / selection state persistence | Not supported | Click sets the active highlight; handle `onNodeClick` yourself |
| Imperative ref methods for users | Only `element`, `theme` are public | `getLayout` and `refresh` exist on the ref but are marked private |
| `enableRtl` prop | Marked `@private` in the source JSDoc but read by the component | Prefer `Provider dir="rtl"` from `@syncfusion/react-base` |

## See also

- [getting-started.md](./getting-started.md)
- [sankey-props.md](./sankey-props.md)
- [data-binding.md](./data-binding.md)
- [troubleshooting.md](./troubleshooting.md)
