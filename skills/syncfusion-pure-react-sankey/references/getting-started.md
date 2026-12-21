# Getting Started with the React Sankey

This reference covers installing `@syncfusion/react-sankey`, importing the theme CSS, and rendering a first Sankey diagram.

## Install

```bash
npm install @syncfusion/react-sankey @syncfusion/react-base
```

`@syncfusion/react-sankey` declares `@syncfusion/react-base`, `@syncfusion/react-data`, and `@syncfusion/react-svg-tooltip` as dependencies. React 19 is the version the source is built and tested with.

## Import CSS

```tsx
import '@syncfusion/react-base/styles/material.css';
```

The `theme` prop on `Sankey` styles the SVG itself (see [styling-and-theming.md](./styling-and-theming.md)); the CSS import supplies the shared base styles. Import the stylesheet that matches the theme you use.

## Minimal diagram

```tsx
import '@syncfusion/react-base/styles/material.css';
import { Sankey, SankeySeries } from '@syncfusion/react-sankey';

const flows = [
  { from: 'Online Sales', to: 'Revenue', value: 140 },
  { from: 'Retail Sales', to: 'Revenue', value: 100 },
  { from: 'Revenue', to: 'Gross Profit', value: 190 },
  { from: 'Revenue', to: 'Operating Cost', value: 50 },
];

export default function App() {
  return (
    <Sankey width="100%" height="450px">
      <SankeySeries
        dataSource={flows}
        sourceField="from"
        targetField="to"
        valueField="value"
      />
    </Sankey>
  );
}
```

Each record is one link. Nodes are created automatically from the distinct values of `sourceField` and `targetField`. There is no separate node list.

## Typical full diagram

```tsx
import {
  Sankey,
  SankeyTitle,
  SankeySubtitle,
  SankeySeries,
  SankeyLegend,
  SankeyTooltip,
} from '@syncfusion/react-sankey';

const flows = [
  { from: 'Product A', to: 'Revenue', value: 120 },
  { from: 'Product B', to: 'Revenue', value: 80 },
  { from: 'Services', to: 'Revenue', value: 60 },
  { from: 'Revenue', to: 'Gross Profit', value: 180 },
  { from: 'Revenue', to: 'Cost of Revenue', value: 80 },
  { from: 'Gross Profit', to: 'Net Profit', value: 130 },
  { from: 'Gross Profit', to: 'Tax', value: 50 },
];

export default function App() {
  return (
    <Sankey id="revenue-flow" width="100%" height="520px" theme="Material">
      <SankeyTitle text="Revenue Flow" />
      <SankeySubtitle text="Values in USD thousands" />
      <SankeySeries
        dataSource={flows}
        sourceField="from"
        targetField="to"
        valueField="value"
        palettes={['#2563EB', '#7C3AED', '#0891B2', '#16A34A', '#EA580C', '#DC2626']}
        linkSettings={{ colorType: 'Blend', opacity: 0.5 }}
        labelSettings={{ visible: true, edgePlacement: 'Outside' }}
      />
      <SankeyLegend visible position="Bottom" align="Center" />
      <SankeyTooltip enable valueFormat="n0" />
    </Sankey>
  );
}
```

## Rules for the tree

- `Sankey` accepts only these direct children: `SankeyTitle`, `SankeySubtitle`, `SankeySeries`, `SankeyLegend`, `SankeyTooltip`. Any other direct child logs a development warning (`Unsupported direct child`) and is not rendered as part of the diagram.
- The child components are configuration-only. They return `null`; they register their props with the root through context.
- Declare exactly one `SankeySeries`. If several are declared, only the first renders (development warning: `Multiple SankeySeries children`).
- Without a `SankeySeries`, or with an empty graph, the "no data" message renders (see `noDataTemplate` in [sankey-props.md](./sankey-props.md)).

## Sizing

`width` defaults to `'100%'` and `height` to `'450px'`. A percentage height needs a parent with a definite height; otherwise the component falls back to 600 x 450 px internally. See [layout-and-orientation.md](./layout-and-orientation.md).

## Common mistakes

- Using `nodes` and `links` arrays. Sankey takes one flat `dataSource` of link records plus three field names.
- Omitting `sourceField`, `targetField`, or `valueField`. All three are required; otherwise nothing renders.
- Passing string-only values such as `"abc"` or zero/negative numbers as `value`. Those records are skipped.
- Creating cycles (A to B, B to A). The later link that closes the cycle is dropped.
- Using the legacy EJ2 `SankeyComponent`, `nodes`, or `links` props. They do not exist here.

## See also

- [overview.md](./overview.md)
- [data-binding.md](./data-binding.md)
- [sankey-props.md](./sankey-props.md)
- [registering-license-keys.md](./registering-license-keys.md)
