# Styling and Theming

The Stock Chart has six built-in themes selected by the `theme` prop. The prop colors the chart, toolbars and drawing overlay. Component CSS from the Syncfusion theme packages must also be loaded, because the toolbar, buttons, date range picker and chart chrome use `sf-*` classes. This page covers themes, CSS loading, bull and bear colors, backgrounds, borders, fonts and dark mode.

## Themes

`theme` takes a `StockChartTheme` string. The default is `'Material'`.

| Value | Mode |
|---|---|
| `'Material'` | Light |
| `'MaterialDark'` | Dark |
| `'Tailwind'` | Light |
| `'TailwindDark'` | Dark |
| `'Bootstrap'` | Light |
| `'BootstrapDark'` | Dark |

Any name containing `Dark` switches the chrome to dark mode. The root element then gets the classes `sf-dark-mode sf-stock-chart-dark`. Light themes get `sf-light-mode`.

```tsx
import { StockChart, StockChartSeries, StockChartSeriesCollection } from '@syncfusion/react-stockchart';

const data = [
  { date: new Date(2026, 0, 5), open: 100, high: 105, low: 98, close: 103, volume: 12000 },
  { date: new Date(2026, 0, 6), open: 103, high: 108, low: 101, close: 107, volume: 15000 },
];

export default function DarkChart() {
  return (
    <StockChart id="darkChart" width="100%" height="500px" theme="MaterialDark">
      <StockChartSeriesCollection>
        <StockChartSeries name="Price" type="Candle" dataSource={data} xField="date"
          open="open" high="high" low="low" close="close" volume="volume" />
      </StockChartSeriesCollection>
    </StockChart>
  );
}
```

## Loading the CSS

The `theme` prop does not import any stylesheet. The repository's Storybook loads `samples/sample.css`, which imports these files from `@syncfusion/react-material-theme`:

```css
@import "node_modules/@syncfusion/react-material-theme/styles/base/material.css";
@import 'node_modules/@syncfusion/react-material-theme/styles/button/index.css';
@import 'node_modules/@syncfusion/react-material-theme/styles/calendar/index.css';
@import 'node_modules/@syncfusion/react-material-theme/styles/toolbar/index.css';
@import "node_modules/@syncfusion/react-material-theme/styles/daterangepicker/index.css";
@import 'node_modules/@syncfusion/react-material-theme/styles/stock-chart/index.css';
```

In an application, import the same files once at the entry point (adjust the path to your bundler). Other theme families (Tailwind, Bootstrap) have SCSS sources under `react-themes/styles/stock-chart/` (`material.scss`, `tailwind`, `bootstrap`). Verify the matching published package name and file paths in your installed version before using them; this repository only demonstrates the Material package.

Load the CSS family that matches the `theme` prop. For example, pair `theme="Tailwind"` with the Tailwind CSS, or the toolbar and chart colors will not agree.

## Provider

`StockChart` reads the surrounding `Provider` from `@syncfusion/react-base` for text direction, and wraps its own children in a `Provider` that carries the chart `locale`. A `Provider` is optional for a plain LTR chart. Use it for RTL (see [globalization-and-rtl.md](globalization-and-rtl.md)).

```tsx
import { Provider } from '@syncfusion/react-base';
// <Provider dir="ltr"> <StockChart .../> </Provider>
```

The theme is not taken from `Provider`. Always pass `theme` to the `StockChart` itself.

## Theme variables set on the root

The root element receives inline CSS custom properties derived from the theme. You can read them in your own CSS for neighbouring UI. The names come from `themeVariables` in `layout/StockChartLayoutHelper.ts`:

`--sc-background`, `--sc-surface`, `--sc-on-surface`, `--sc-on-surface-variant`, `--sc-border`, `--sc-primary`, `--sc-on-primary`, `--sc-hover`, `--sc-font`.

`--sc-background` comes from the `background` prop.

## Bull and bear colors

Colors are set per series. The theme supplies defaults, which are not exposed as a prop.

| Prop on `StockChartSeries` | Type | Default | Notes |
|---|---|---|---|
| `fill` | `string \| null` | `''` | Series stroke color, or the rising-bar fill for candle series |
| `bullFillColor` | `string \| null` | `''` | Declared, but not read by the renderer; use `fill` |
| `bearFillColor` | `string \| null` | `''` | Fill for bars where close is below open |
| `border` | `StockChartBorderProps` | `{ color: '', width: 0 }` | Border around candles |
| `width` | `number` | `1` | Stroke width in pixels |
| `opacity` | `number` | `1` | 0 to 1 |
| `dashArray` | `string` | `''` | Solid when empty |

When the props are empty, the theme chrome uses these bull and bear colors (from `utils/theme.tsx`): light `#089981` / `#F23645`, dark `#26A69A` / `#EF5350`.

```tsx
<StockChartSeries name="Price" type="Candle" dataSource={data} xField="date"
  open="open" high="high" low="low" close="close" volume="volume"
  fill="#16A34A" bearFillColor="#DC2626" border={{ color: '#111827', width: 1 }} />
```

In the source, the series renderer maps `fill` to the bull color and `bearFillColor` to the bear color (`useChartModel.ts` and `StockChartSeriesRenderer.tsx`). `bullFillColor` is declared in `StockChartSeriesProps` but no code path reads it from the declarative series, so use `fill` for the rising color. The bundled overview sample uses `fill` plus `bearFillColor`.

## Backgrounds and borders

| Prop | Component | Type | Default |
|---|---|---|---|
| `background` | `StockChart` | `string` (CSS color) | `''` |
| `backgroundImage` | `StockChart` | `string` (URL) | `''` |
| `border` | `StockChart` | `{ color, width, dashArray }` | `{ color: '', width: 1, dashArray: '' }` |
| `background`, `opacity`, `backgroundImage`, `border`, `margin`, `width` | `StockChartArea` | see below | plot area: `'transparent'`, `1`, `''`, `{ color: '', width: 0, dashArray: '' }` |

```tsx
import { StockChart, StockChartArea, StockChartSeries, StockChartSeriesCollection } from '@syncfusion/react-stockchart';

<StockChart width="100%" height="500px" background="#0B1220" border={{ color: '#334155', width: 1, dashArray: '' }}>
  <StockChartSeriesCollection>
    <StockChartSeries type="Candle" dataSource={data} xField="date" open="open" high="high" low="low" close="close" volume="volume" />
  </StockChartSeriesCollection>
  <StockChartArea background="#111827" opacity={0.9} border={{ color: '#475569', width: 1 }} />
</StockChart>
```

## Fonts and text

- The theme sets the chrome font through `--sc-font`. Set a font on a parent element only for your own surrounding UI.
- Titles take `fontFamily`, `fontSize`, `fontStyle`, `fontWeight`, `color` and `opacity` (`StockChartFontProps`) through `StockChartTitle` and `StockChartSubtitle`.
- Axis labels take the same font fields through `StockChartAxisLabel`, nested in `StockChartPrimaryXAxis` or `StockChartPrimaryYAxis`.
- The legend takes `color` and `fontSize` (default `'12px'`) through `StockChartLegendSettings`.

```tsx
<StockChartPrimaryXAxis>
  <StockChartAxisLabel fontFamily="Inter, sans-serif" fontSize="11px" color="#94A3B8" />
  <StockChartMajorGridLines color="rgba(148,163,184,0.2)" width={1} />
</StockChartPrimaryXAxis>
```

## Gridlines, crosshair and indicators

Child components such as `StockChartMajorGridLines`, `StockChartMinorGridLines`, `StockChartCrosshair` and `StockChartIndicator` (props `fill`, `width`, `bandColor`, `macdPositiveColor`, `macdNegativeColor`) carry their own color props. See the interface dump in `src/stock-chart/base/interfaces.tsx` for exact fields.

## Range navigator colors

`StockChartRangeNavigatorSettings` takes `navigatorStyleSettings` with `thumbColor`, `thumbWidth` (default 20), `thumbBorder`, `selectedRegionColor` and `unselectedRegionColor` (all colors default to `''`, meaning theme).

## CSS classes

The root element has `e-control e-stockchart e-lib sf-stock-chart-root`, plus `sf-stock-chart-rtl` in RTL. Inner parts use the `sf-stock-chart-*` prefix, for example `sf-stock-chart-top-toolbar`, `sf-stock-chart-body`, `sf-stock-chart-chart-container`, `sf-stock-chart-navigator`, `sf-stock-chart-legend`, `sf-stock-chart-datatable`. These are internal markup. They can change between versions, so prefer props over CSS overrides.

## Common mistakes

- Setting `theme="MaterialDark"` but loading only the light CSS, which gives a mismatched toolbar.
- Putting a dark `background` on the chart without setting `theme` to a dark theme. Toolbar text stays dark.
- Expecting `Provider` to set the theme. It does not.
- Using colors without a dark counterpart for axis text when switching theme at runtime.

## See also

- [layout-and-sizing.md](layout-and-sizing.md)
- [accessibility.md](accessibility.md)
- [globalization-and-rtl.md](globalization-and-rtl.md)
- [troubleshooting.md](troubleshooting.md)
