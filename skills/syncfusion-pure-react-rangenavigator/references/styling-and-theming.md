# Styling and theming

All visuals are SVG drawn by the component. Style through the `theme` prop, root color props, and the style children. There is no CSS class hook for the inner SVG, and the root does not accept `className` or `style` in the public props.

## Themes

```tsx
import '@syncfusion/react-base/styles/material.css';
import { RangeNavigator } from '@syncfusion/react-rangenavigator';

<RangeNavigator theme="MaterialDark" />
```

| `theme` | Notes |
|---|---|
| `'Material'` (default), `'MaterialDark'` | Material palette. |
| `'Tailwind'`, `'TailwindDark'` | Indigo accents; dark uses cyan. |
| `'Bootstrap'`, `'BootstrapDark'` | Bootstrap palette. |
| `'Material3'`, `'Material3Dark'` | Accepted by the `theme` prop type (`RangeNavigatorTheme`) and use the Material palette for series colors. Not in the documented `Theme` union. |

The theme controls grid, axis, label, thumb, and region colors, the series color palette (used when a series has no `fill`), the tooltip colors, and the background used for export and print (white for light themes). The root element carries `data-theme`. Changing `theme` re-renders and replays the series animation.

Use the CSS theme file of the same family as the `theme` for the surrounding page (for example `tailwind.css` with `Tailwind`); the component itself does not read CSS variables.

## Selected and unselected regions

`RangeNavigatorStyleSettings` styles the regions; `RangeNavigatorThumbSettings` nests inside it.

```tsx
import {
  RangeNavigator,
  RangeNavigatorStyleSettings,
  RangeNavigatorThumbSettings,
} from '@syncfusion/react-rangenavigator';

<RangeNavigator valueType="Double" value={[20, 60]}>
  <RangeNavigatorStyleSettings
    selectedRegionColor="rgba(103, 80, 164, 0.25)"
    unselectedRegionColor="rgba(0, 0, 0, 0.35)"
    selectedRegionOpacity={1}
    unselectedRegionOpacity={1}
  >
    <RangeNavigatorThumbSettings
      type="Rectangle"
      width={14}
      height={26}
      fill="#ffffff"
      border={{ color: '#6750a4', width: 2 }}
    />
  </RangeNavigatorStyleSettings>
</RangeNavigator>
```

### RangeNavigatorStyleSettings props

| Prop | Type | Default | Notes |
|---|---|---|---|
| `selectedRegionColor` | `string` | `''` | Empty uses the theme color. |
| `unselectedRegionColor` | `string` | `''` | Empty uses the theme color. |
| `selectedRegionOpacity` | `number` | `1` | |
| `unselectedRegionOpacity` | `number` | `1` | |
| `thumb` | `RangeNavigatorThumbSettingsProps` | see below | Alternative to the nested child. A nested `RangeNavigatorThumbSettings` takes precedence. |

### RangeNavigatorThumbSettings props

| Prop | Type | Default | Notes |
|---|---|---|---|
| `type` | `ThumbType` | `'Circle'` | `'Circle'` or `'Rectangle'`. |
| `width` | `number` | `20` | Pixels. The theme default is 15 on mobile user agents when unset. |
| `height` | `number` | `20` | Pixels. A zero width or height removes the grip lines. |
| `fill` | `string` | `'rgba(250, 250, 250, 1)'` | Empty falls back to the theme thumb color. |
| `border` | `RangeNavigatorBorderProps` | `{ color: '', width: 1, dashArray: '' }` | |

`RangeNavigatorThumbSettings` outside `RangeNavigatorStyleSettings` is ignored.

## Border, margin, background

| Child or prop | Props | Defaults |
|---|---|---|
| `RangeNavigatorBorder` | `color`, `width`, `dashArray` | `''` (theme), `1`, `''` |
| `RangeNavigatorMargin` | `left`, `right`, `top`, `bottom` | `5` each |
| root `background` | CSS color string | `''` (theme background) |

```tsx
<RangeNavigator background="#fafafa">
  <RangeNavigatorBorder color="#cccccc" width={1} />
  <RangeNavigatorMargin left={16} right={16} top={8} bottom={8} />
</RangeNavigator>
```

The series border (the outline path drawn around the plot) uses `#DDDDDD` in light themes and `#49454F` in dark themes unless `RangeNavigatorBorder.color` is set.

## Series colors

Each series uses `fill`, `opacity`, `border`, and `dashArray`. With no `fill`, the series takes a color from the theme palette by index. See [series.md](./series.md).

## Label and tooltip fonts

`RangeNavigatorLabelStyle` styles axis labels ([axes.md](./axes.md)). `RangeNavigatorTooltip.textStyle`, `fill`, `opacity`, and `border` style the callout ([tooltip.md](./tooltip.md)).

## Dark mode example

```tsx
import '@syncfusion/react-base/styles/material-dark.css';
import {
  RangeNavigator,
  RangeNavigatorSeriesCollection,
  RangeNavigatorSeries,
} from '@syncfusion/react-rangenavigator';

const data = Array.from({ length: 20 }, (_, i) => ({ x: i, y: 10 + (i % 6) * 5 }));

export default function App() {
  return (
    <RangeNavigator theme="MaterialDark" width="100%" height="140">
      <RangeNavigatorSeriesCollection>
        <RangeNavigatorSeries dataSource={data} xName="x" yName="y" type="Area" />
      </RangeNavigatorSeriesCollection>
    </RangeNavigator>
  );
}
```

Confirm the CSS file name exists in your installed `@syncfusion/react-base` (`styles/material-dark.css`). The source only shows `styles/material.css`.

## Common mistakes

- Using `theme="Dark"` or any other unlisted string.
- Passing a `className` or inline `style` to `RangeNavigator`. They are not public props; wrap the component in a styled element.
- Expecting `selectedRegionColor` on the root. It belongs to `RangeNavigatorStyleSettings`.
- Using `RangeNavigatorThumbSettings` as a direct child of the root.

## See also

- [layout-and-sizing.md](./layout-and-sizing.md)
- [print-and-export.md](./print-and-export.md)
- [tooltip.md](./tooltip.md)
