# Sankey Troubleshooting

Warnings below are printed through `console.warn` with the prefix `[Sankey]`, only in non-production builds, once per distinct message.

| Symptom | Cause | Fix |
| --- | --- | --- |
| "No data to display" | No `SankeySeries`, empty `dataSource`, or all records skipped | Check the three field names and that values are positive numbers |
| Warning `Missing sourceField/targetField/valueField.` | A field prop is empty | Set all three |
| Warning `Missing dataSource.` | `dataSource` undefined | Pass an array |
| `Record N: invalid or non-positive value` | Zero, negative, NaN, or non-numeric value | Clean the data |
| `Record N: self-link "X" removed` | Source equals target | Remove from data |
| `Record N: detected cycle "A→B" removed` | Data has a loop | Break the cycle in the data |
| `Unsupported direct child "X"` | Something other than the five Sankey components under `Sankey` | Remove it or move it outside |
| `Multiple SankeySeries children` | More than one series | Only the first renders |
| Diagram is 600 x 450 or `data-size-fallback` attribute set | Percentage width/height with a parent of zero size | Give the parent a definite size or use pixel sizes |
| Tooltip never appears | `SankeyTooltip` missing or `enable` not set | `<SankeyTooltip enable />` |
| Legend missing | `visible={false}`, or no nodes | Remove `visible={false}` |
| Legend items not keyboard focusable | `focusable` defaults to false on the legend | Set `accessibility.focusable` to true |
| Link labels missing | Off by default | `linkLabelSettings={{ visible: true }}` |
| Labels cut off at the edges | Edge nodes' labels outside the plot | Increase `margin`, set `edgePlacement: 'Inside'`, or change `placement` |
| `colorType` has no effect | `linkSettings.fill` is set | Remove `fill` |
| Colors do not change after editing `palettes` in place | Same array identity | Pass a new array |
| Data update not shown | Array mutated in place | Create a new array |
| Export or print does nothing | `ref.current` null, no SVG yet, or popup blocked | Call after mount; allow popups |
| `exportSankey` PNG blank in tests | jsdom has no canvas | Test SVG export or mock canvas |
| Handler never fires: `onNodeEnter`, `onNodeRender` | Wrong prop names | Use `nodeEnter`, `nodeRender` |
| Wrong number format | `locale` not set on `Sankey` | Set `locale` on Sankey; the Provider locale is not read |
| RTL not applied | Provider missing `dir` and `enableRtl` not set | Wrap in `Provider dir="rtl"` |
| Licensing banner | No license registered | See [registering-license-keys.md](./registering-license-keys.md) |
| Type error on `SankeyProps` import | Importing a runtime value | All interfaces are type exports; use `import type` or named type imports |

## Layout oddities

- Nodes overlap or look cramped: lower `nodeSettings.padding`, increase `height`, or reduce node count.
- Very thin links: widths are proportional to value; the minimum link width is 1 px. Very small values next to very large ones can be almost invisible.
- Node `alignment` change appears to do nothing on shallow graphs: all alignments yield the same columns when every path has equal length.

## Suspected source quirks

- `SankeyProps.enableRtl` is documented `@private` but is functional.
- `SankeyLinkLabelProps.format` documents `''` while the runtime default is `'${link.value}'`.
- `SankeyTooltipProps.nodeFormat` JSDoc default `'node.label: node.value'` differs from the runtime `'${node.label}: ${node.value}'`.
- CHANGELOG mentions circular layout, gradients, and PDF export that are not in `src`; this skill documents only what the source implements.
- `ISankey` has no `print` or `export` methods; use the standalone `print` and `exportSankey` functions.

## Diagnostics

1. Open the console in a development build and read `[Sankey]` warnings.
2. Log `args` in `onNodeClick` to confirm node labels.
3. Temporarily set `animation={{ enable: false }}` to rule out animation issues.
4. Render a minimal fixed-size chart (`width="600px" height="400px"`) with three records to isolate data from layout.

## See also

- [data-binding.md](./data-binding.md)
- [getting-started.md](./getting-started.md)
- [layout-and-orientation.md](./layout-and-orientation.md)
