---
name: syncfusion-pure-react-sankey
description: Build interactive Sankey flow diagrams with the Syncfusion Pure React package @syncfusion/react-sankey (Sankey, SankeySeries, SankeyTitle, SankeySubtitle, SankeyLegend, SankeyTooltip, print, exportSankey). Covers flat source/target/value data binding, horizontal and vertical orientation, node alignment and sorting, node and link styling, palettes and node color mapping with nodeRender, link color types (Source, Target, Blend), node and link labels, label formats and React templates, legend positions and shapes, tooltips and tooltip templates, hover highlight and dimming, click and pointer events, keyboard navigation, ARIA accessibility, themes (Material, Tailwind, Bootstrap, dark variants), locale number formatting and RTL, initial animation, SVG/PNG/JPEG export and print, performance, testing, troubleshooting and license registration. Use whenever the user mentions Syncfusion Sankey, @syncfusion/react-sankey, flow diagrams, energy or financial flow visualization, or node-link flow charts in React.
metadata:
  author: "Syncfusion Inc"
  version: "36.1.28"
---

# React Sankey Implementation Skill

**Build flow diagrams in React with the Syncfusion Pure React Sankey.**

This skill is a routing hub for `@syncfusion/react-sankey`: setup, the component model, data binding, layout, styling, labels, legend, tooltip, interaction, accessibility, export, and troubleshooting. Read only the references the current request needs.

## Scope Covered by This Skill

Aligned to the features implemented in the `@syncfusion/react-sankey` source (`src/sankey`):

- Components: `Sankey`, `SankeyTitle`, `SankeySubtitle`, `SankeySeries`, `SankeyLegend`, `SankeyTooltip`; functions `print` and `exportSankey`
- Flat link records mapped with `sourceField`, `targetField`, `valueField`; automatic nodes; cycle and invalid-record removal
- Horizontal and Vertical orientation; node alignment (`Left`, `Right`, `Center`), vertical alignment, sort (`Auto`, `Data`, `Ascending`, `Descending`), node width and padding, link curvature
- Palettes, border palettes, `nodeRender`, `linkRender`, link color types `Source`, `Target`, `Blend`
- Node labels, link labels, format tokens, React and string templates, `labelRender`
- Legend (position, align, shape, template, keyboard), tooltip (formats, `valueFormat`, templates, `onTooltipRender`)
- Hover and keyboard highlight with active/inactive opacity; click, pointer, resize events
- ARIA roles and labels, keyboard navigation, focus outline, reduced motion
- Six themes, margins, borders, background; locale number formatting; RTL through `Provider` or `enableRtl`
- Initial animation; SVG, PNG, JPEG export; browser print
- Samples: Blend, Orientation, Node Color Mapping, Labels, Legend Positions, Tooltip Template, Print/Export, Microsoft financial flow

Not supported: separate nodes/links collections, circular or custom layouts, cycles, multiple series, PDF export, zoom/pan, node dragging, legend toggling.

---

## Quick Start

### Install

```bash
npm install @syncfusion/react-sankey @syncfusion/react-base
```

### Import CSS

```tsx
import '@syncfusion/react-base/styles/material.css';
```

### Create a Sankey

```tsx
import {
  Sankey,
  SankeyTitle,
  SankeySeries,
  SankeyLegend,
  SankeyTooltip,
} from '@syncfusion/react-sankey';

const flows = [
  { from: 'Online Sales', to: 'Revenue', value: 140 },
  { from: 'Retail Sales', to: 'Revenue', value: 100 },
  { from: 'Revenue', to: 'Gross Profit', value: 190 },
  { from: 'Revenue', to: 'Operating Cost', value: 50 },
];

export default function App() {
  return (
    <Sankey width="100%" height="450px">
      <SankeyTitle text="Revenue Flow" />
      <SankeySeries dataSource={flows} sourceField="from" targetField="to" valueField="value" />
      <SankeyLegend position="Bottom" />
      <SankeyTooltip enable />
    </Sankey>
  );
}
```

Each record is a link; nodes come from the distinct ids. Do not draw nodes or links by hand, and do not pass separate `nodes` and `links` arrays.

Full setup: [getting-started.md](./references/getting-started.md).

---

## Reference Routing

| Request topic | Read first |
| --- | --- |
| Install, first diagram, tree rules | [getting-started.md](./references/getting-started.md) |
| Component model, exports, normalization rules, unsupported features | [overview.md](./references/overview.md) |
| Every prop, ref, default, enum literal | [sankey-props.md](./references/sankey-props.md) |
| Data fields, records, React state, remote data | [data-binding.md](./references/data-binding.md) |
| Orientation, alignment, sort, sizing, margins | [layout-and-orientation.md](./references/layout-and-orientation.md) |
| Node and link styling, palettes, color mapping, link color types | [nodes-and-links.md](./references/nodes-and-links.md) |
| Node and link labels, templates, title and subtitle | [labels.md](./references/labels.md) |
| Legend position, shape, template | [legend.md](./references/legend.md) |
| Tooltip formats, templates, `onTooltipRender` | [tooltip.md](./references/tooltip.md) |
| Hover highlight, click, opacity states | [interactivity.md](./references/interactivity.md) |
| Event props and arg types | [events.md](./references/events.md) |
| ARIA, labels, roles, focus outline | [accessibility.md](./references/accessibility.md) |
| Keyboard behavior | [keyboard-navigation.md](./references/keyboard-navigation.md) |
| Themes, colors, fonts | [styling-and-theming.md](./references/styling-and-theming.md) |
| Locale, number formats, RTL | [globalization-and-rtl.md](./references/globalization-and-rtl.md) |
| Print, SVG/PNG/JPEG export | [print-and-export.md](./references/print-and-export.md) |
| Animation, performance, live data, testing | [advanced-patterns.md](./references/advanced-patterns.md) |
| Sample catalog and patterns | [samples.md](./references/samples.md) |
| Warnings, blank chart, wrong output | [troubleshooting.md](./references/troubleshooting.md) |
| Register a license key | [registering-license-keys.md](./references/registering-license-keys.md) |

---

## Feature Selector by Use Case

| Use case | Use | Why |
| --- | --- | --- |
| Show flow between stages | `Sankey` + `SankeySeries` | Link thickness equals value |
| Top-to-bottom flow | `orientation="Vertical"` | Root prop |
| Different color per node | `palettes`, or `nodeRender` for named nodes | Order or name based |
| Links colored by origin or destination | `linkSettings.colorType` `Source` / `Target` | `Blend` is the default |
| Show values on nodes or links | `labelSettings.format`, `linkLabelSettings.visible` | Tokens `${node.value}`, `${link.value}` |
| Custom tooltip UI | `SankeyTooltip.nodeTemplate` / `linkTemplate` functions | React content |
| Save an image | `exportSankey(ref, 'PNG', name)` | SVG, PNG, JPEG |
| Save PDF | `print(ref)` then browser "Save as PDF" | No PDF export |
| Hierarchy tree, org chart | Not a Sankey | Use a different component |
| Data with loops | Not supported | Remove cycles first |

---

## Verified Implementation Rules

- Import only exported names from `@syncfusion/react-sankey`: `Sankey`, `SankeyTitle`, `SankeySubtitle`, `SankeySeries`, `SankeyLegend`, `SankeyTooltip`, `print`, `exportSankey`, and types.
- Direct children of `Sankey` are limited to the five child components. Declare one `SankeySeries`.
- `SankeySeries` needs `dataSource`, `sourceField`, `targetField`, `valueField`. Values must be positive numbers. There is no `nodes`, `links`, `yField`, or per-record color field.
- Node and link settings are object props on `SankeySeries`: `nodeSettings`, `linkSettings`, `labelSettings`, `linkLabelSettings`, `animation`, `accessibility`. Orientation, theme, locale, size, margin, border are on `Sankey`.
- Event props: `nodeRender`, `linkRender`, `labelRender`, `nodeEnter`, `nodeLeave`, `linkEnter`, `linkLeave` (no prefix); `onNodeClick`, `onLinkClick`, `onLegendClick`, `onTooltipRender`, `onResize` (with prefix). Render events mutate their args and return nothing.
- Node models expose `label`, `value`, `fill`, `borderColor`; the label equals the node id. There is no `id` on callback models.
- Enum values are capitalized string literals (`'Horizontal'`, `'Blend'`, `'Outside'`, `'Rectangle'`).
- Tooltips are off until `<SankeyTooltip enable />`. Link labels are off until `linkLabelSettings.visible`.
- Format tokens use `${...}`; `valueFormat` uses `n0`..`n9`, `c0`..`c9`, `p0`..`p9`, or `{value}`.
- Keep `dataSource` references stable and replace arrays instead of mutating them.
- Print and export are standalone functions that take the `ISankey` ref: `exportSankey(ref.current, 'SVG' | 'PNG' | 'JPEG', fileName)`, `print(ref.current)`.
- Locale for numbers is `Sankey.locale`; RTL comes from `Provider dir="rtl"` (`@syncfusion/react-base`) or `enableRtl`.
- Register a license with `registerLicense` from `@syncfusion/react-base`; never embed real keys.

---

## Workflow

1. **Confirm it is a flow diagram** with quantities between connected entities. See [overview.md](./references/overview.md).
2. **Shape the data** into `{ source, target, value }` records forming a DAG. See [data-binding.md](./references/data-binding.md).
3. **Build the base chart** from [getting-started.md](./references/getting-started.md).
4. **Layout and style**: [layout-and-orientation.md](./references/layout-and-orientation.md), [nodes-and-links.md](./references/nodes-and-links.md), [styling-and-theming.md](./references/styling-and-theming.md).
5. **Add text and helpers**: [labels.md](./references/labels.md), [legend.md](./references/legend.md), [tooltip.md](./references/tooltip.md).
6. **Wire interaction**: [interactivity.md](./references/interactivity.md), [events.md](./references/events.md).
7. **Accessibility and locale**: [accessibility.md](./references/accessibility.md), [keyboard-navigation.md](./references/keyboard-navigation.md), [globalization-and-rtl.md](./references/globalization-and-rtl.md).
8. **Export, performance, tests**: [print-and-export.md](./references/print-and-export.md), [advanced-patterns.md](./references/advanced-patterns.md).
9. **Debug**: [troubleshooting.md](./references/troubleshooting.md); licensing in [registering-license-keys.md](./references/registering-license-keys.md).

---

## Validation Checklist for Generated Samples

- Imports come from `@syncfusion/react-sankey` and `@syncfusion/react-base`, and every import is used.
- One `Sankey` with at most one each of title, subtitle, series, legend, tooltip as direct children.
- `sourceField`, `targetField`, `valueField` match keys in the data; values are positive; no cycles or self-links.
- Enum literals match the capitalization in [sankey-props.md](./references/sankey-props.md).
- Tooltip has `enable`; handlers use the exact prop names above.
- Explicit `height` (or a parent with a definite height) is set.
- Templates are functions when they need React content; string templates use only `${token}` placeholders.
- No invented props (`nodes`, `links`, `layout`, `colorField`, `enableSelection`, `toolbar`).

## Best Practices Checklist

- Use `palettes` for general colors and `nodeRender` only for exceptions.
- Keep `nodeRender`/`linkRender` handlers cheap and free of state updates.
- Memoize large data arrays; disable animation for live updates and tests.
- Provide an `ariaLabel` or title, keep node labels visible, and avoid color-only meaning.
- Use `labelSettings.format` instead of templates for large graphs.
- Pass the ref, not the DOM node, to `print` and `exportSankey`.
- Set `locale` on `Sankey` when number formatting must match the user's language.

## When to Use Each Reference

- Starting from scratch: getting-started, then data-binding.
- "Why is nothing showing?": troubleshooting, then data-binding.
- "What is the prop for X?": sankey-props.
- Look and feel: nodes-and-links, styling-and-theming, labels, legend.
- Behavior: tooltip, interactivity, events, keyboard-navigation.
- Compliance and i18n: accessibility, globalization-and-rtl.
- Delivery: print-and-export, advanced-patterns, registering-license-keys.
- Copying a known pattern: samples.
