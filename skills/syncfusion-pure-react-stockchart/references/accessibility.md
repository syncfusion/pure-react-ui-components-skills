# Accessibility

The Stock Chart exposes a labelled region, a focusable chart surface with keyboard bar selection, live-region announcements of the selected bar, and labelled toolbar controls. This page lists what the source provides and what the application must add. It is grounded in `aria-*` and `role` usage under `src/stock-chart/` and `src/period-selector/`.

## `accessibility` prop

`accessibility` is a `StockChartAccessibilityProps` object on `StockChart`. It is passed to the inner Cartesian chart element together with `focusOutline`.

| Field | Type | Default | Notes |
|---|---|---|---|
| `ariaLabel` | `string` | `''` | Mapped to the DOM `aria-label` of the chart element |
| `focusable` | `boolean` | `true` | `false` removes the chart from the tab sequence (for decorative charts) |
| `role` | `string` | `''` | ARIA role, for example `'img'`, `'figure'`, `'application'` |
| `tabIndex` | `number` | `0` | `0` places the chart in the natural tab order |

```tsx
import { StockChart, StockChartSeries, StockChartSeriesCollection } from '@syncfusion/react-stockchart';

const data = [
  { date: new Date(2026, 0, 5), open: 100, high: 105, low: 98, close: 103, volume: 12000 },
  { date: new Date(2026, 0, 6), open: 103, high: 108, low: 101, close: 107, volume: 15000 },
];

export default function Accessible() {
  return (
    <StockChart width="100%" height="500px"
      accessibility={{ ariaLabel: 'ACME daily prices, January 2026', focusable: true, tabIndex: 0 }}
      focusOutline={{ width: 2, color: '#0B5FFF', offset: 2 }}>
      <StockChartSeriesCollection>
        <StockChartSeries name="ACME" type="Candle" dataSource={data} xField="date"
          open="open" high="high" low="low" close="close" volume="volume" />
      </StockChartSeriesCollection>
    </StockChart>
  );
}
```

Keep the `role` field empty when the chart contains interactive controls. A role of `img` hides the content of the element from assistive technology.

## Focus outline

`focusOutline` is a `StockChartFocusOutlineProps` object.

| Field | Type | Default |
|---|---|---|
| `width` | `number` | `1.5` |
| `color` | `string` | `''` (theme color) |
| `offset` | `number` | `0` |

The interface comment shows `null` for color in the prop-level `@default`; the field-level default is `''`. Both mean the theme decides.

## Indicator accessibility

`StockChartIndicator` has its own `accessibility` prop, documented default `{ ariaLabel: '', focusable: true, tabIndex: 0, role: '' }`.

## Semantics in the source

| Part | Semantics |
|---|---|
| Root element | `role="region"`, `aria-label="Stock chart"` (fixed text, `StockChartLayout.tsx`), `lang` set from `locale`, `dir` set from the Provider |
| Top toolbar | `role="toolbar"`, `aria-label="Stock chart toolbar"`; groups labelled "Chart tools" and "Export and data tools"; scroll buttons labelled "Scroll toolbar left/right" |
| Data table button | `aria-haspopup="dialog"`, `aria-expanded` |
| Data table dialog | `role="dialog"`, `aria-modal="true"`, `aria-labelledby`; the grid uses `role="grid"` with column headers, `aria-rowcount` and `aria-selected`; a polite status region announces changes |
| Price legend | `role="group"`, `aria-label="Price legend"`; indicator list `role="list"`; pin and expand buttons use `aria-pressed`, `aria-expanded`, `aria-controls` and descriptive `aria-label` text |
| Legend visibility toggles | Buttons with `aria-pressed` and labels such as "Hide ..." / "Show ..." |
| Live announcements | A visually hidden `role="status" aria-live="polite"` region reads the selected bar (open, high, low, close). Controlled by `StockChartLegendSettings.announceChanges` (default `true`) |
| Event markers (`stockEvents`) | SVG group with `aria-label="Stock chart events"`; each marker has `role="img"` and an `aria-label` taken from its `description`, else its text, else `Stock event` |
| Empty state | `role="status"` with the text `No data to display` |
| Period selector | Toolbar semantics (`role="toolbar"`), `ariaLabel` prop default `'Period selector'`, `aria-disabled` when disabled |
| Decorative SVG icons | `aria-hidden="true"` |

Because the root label is fixed as "Stock chart", add a specific name through `accessibility.ariaLabel` (applied to the inner chart) and give event markers a `description`.

## Keyboard summary

With focus on the chart surface: Left and Right arrows move the selected bar (starting at the last visible bar when nothing is selected), Home and End jump to the first and last visible bar, `P` pins or unpins the legend at the selected bar, and Escape clears the selection. Each move is announced when `announceChanges` is true. The toolbar, period buttons, menus, Data Table and drawing toolbar are keyboard operable through their controls. Full key maps are in [keyboard-navigation.md](keyboard-navigation.md).

## Color contrast guidance

- Do not rely on color alone for direction. The legend shows signed change values, and candle bodies differ in fill; keep `showChange` on (default `true`).
- Check custom `fill` and `bearFillColor` against the plot background at 3:1 for graphics and 4.5:1 for text (WCAG 2.2 AA, 1.4.11 and 1.4.3).
- For red and green color blindness, pick a blue and orange pair, and add a series `border` so bodies are distinguishable.
- Pick a dark theme (`MaterialDark`, `TailwindDark`, `BootstrapDark`) rather than recoloring a light theme with a dark `background`; see [styling-and-theming.md](styling-and-theming.md).
- Set `focusOutline.color` so it reaches 3:1 against the chart background.

## WCAG notes grounded in code

- 2.1.1 Keyboard: bar selection, toolbar and dialogs are operable by keyboard.
- 4.1.2 Name, Role, Value: controls have `aria-label`, `aria-pressed`, `aria-expanded`.
- 4.1.3 Status Messages: `role="status"` with `aria-live="polite"` for bar changes and data table updates.
- 1.3.1 Info and Relationships: Data Table exposes the full OHLC data in a grid, which is the text alternative for the plot. Keep `StockChartDataTableSettings` enabled when accessibility is a requirement.
- Not verified in this skill: screen-reader output of the inner SVG series. Test with NVDA or VoiceOver for your content.

## Common mistakes

- Setting `focusable={false}` on an interactive chart.
- Setting `role="img"` while keeping the toolbar and drawing tools.
- Leaving `ariaLabel` empty so the chart is only known as "Stock chart".
- Disabling `announceChanges` and `dataTable` together, which removes the non-visual route to the data.

## See also

- [keyboard-navigation.md](keyboard-navigation.md)
- [styling-and-theming.md](styling-and-theming.md)
- [globalization-and-rtl.md](globalization-and-rtl.md)
- [troubleshooting.md](troubleshooting.md)
