# Sankey Styling and Theming

## Themes

`Sankey.theme` accepts `Material` (default), `MaterialDark`, `Tailwind`, `TailwindDark`, `Bootstrap`, `BootstrapDark`. The theme supplies the default palette, node and link border colors, fonts, tooltip colors, focus color, and no-data color. Export and print use a white background for light themes and black for themes whose name contains `Dark`.

```tsx
import '@syncfusion/react-base/styles/material.css';
import { Sankey, SankeySeries } from '@syncfusion/react-sankey';

const data = [
  { from: 'A', to: 'B', value: 10 },
  { from: 'B', to: 'C', value: 6 },
];

export default function App() {
  return (
    <Sankey theme="TailwindDark" height="360px">
      <SankeySeries dataSource={data} sourceField="from" targetField="to" valueField="value" />
    </Sankey>
  );
}
```

Match the CSS import to the theme (for the Material example in this skill, `material.css`). The `theme` prop is independent of the CSS file; set both. Other CSS file names are not verified in this component's source; check `@syncfusion/react-base/styles` in your installed version.

## Surface appearance

| Prop | Default | Notes |
| --- | --- | --- |
| `background` | `''` | Theme background when empty |
| `backgroundImage` | `''` | |
| `border` | width `0` | `{ color, width, opacity, dashArray }` |
| `margin` | `10` each | |

## Colors

| Goal | Use |
| --- | --- |
| Node colors in order | `SankeySeries.palettes` |
| Node borders in order | `SankeySeries.borderPalettes` |
| One color for all nodes | `nodeSettings.fill` |
| One color for all links | `linkSettings.fill` |
| Link follows node | `linkSettings.colorType` (`Source`, `Target`, `Blend`) |
| Individual items | `nodeRender`, `linkRender` events |

Precedence is documented in [nodes-and-links.md](./nodes-and-links.md).

## Text

Fonts use `fontFamily`, `fontSize`, `fontWeight`, `fontStyle`, `color`, `opacity` on `labelSettings`, `linkLabelSettings`, `SankeyTitle`, `SankeySubtitle`, `SankeyLegend.textStyle`, and `SankeyTooltip.textStyle`. Empty strings use the theme font.

## Dark mode with an app theme

Drive `theme` from state and switch the CSS import with your build system:

```tsx
import { useState } from 'react';
import { Sankey, SankeySeries, type SankeyTheme } from '@syncfusion/react-sankey';

const data = [{ from: 'A', to: 'B', value: 5 }];

export default function App() {
  const [theme, setTheme] = useState<SankeyTheme>('Material');
  return (
    <>
      <button onClick={() => setTheme(theme === 'Material' ? 'MaterialDark' : 'Material')}>Toggle</button>
      <Sankey theme={theme} background={theme.includes('Dark') ? '#111827' : '#FFFFFF'} height="320px">
        <SankeySeries dataSource={data} sourceField="from" targetField="to" valueField="value" />
      </Sankey>
    </>
  );
}
```

## Opacity and curvature

`nodeSettings.opacity`, `linkSettings.opacity` (default `0.35`), and `curvature` (`0.55`) shape the look. Opacity values are clamped to 0..1 with a development warning.

## Not supported

- Custom theme objects or CSS variables for the SVG internals; override with props.
- Per-link gradients beyond Source/Target/Blend; use `linkRender` for custom solid colors.
- CSS-class based styling of nodes and links. Elements carry `data-node-id` and `data-link-id` attributes for tests, not a public styling contract.

## See also

- [nodes-and-links.md](./nodes-and-links.md)
- [labels.md](./labels.md)
- [print-and-export.md](./print-and-export.md)
