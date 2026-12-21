# Troubleshooting

Symptoms, causes and fixes for the Stock Chart, taken from the source. Misplaced or invalid declarative children are ignored without a thrown error or console output: `reportConfigurationIssue` in `hooks/resolveChartChildren.ts` only records the message internally. A chart that "ignores" a child almost always has a nesting or prop problem.

## Symptom table

| Symptom | Cause | Fix |
|---|---|---|
| Nothing renders, or only the toolbar shows | Chart container has zero width or height. The view returns the empty state when the measured size is not positive | Set `height` (for example `'600px'`) or give the parent a definite height; avoid `display: none` ancestors |
| Text "No data to display" | `dataSource` is empty, not an array, or every row is invalid | Pass an array of objects; check field names and values |
| Series is empty but data exists | `xField`, `open`, `high`, `low`, `close` or `volume` names do not match your record keys. Documented defaults are `'open'`, `'high'`, `'low'`, `'close'`, `'volume'`; `xField` default is `''` | Set `xField` and the OHLC names to your keys |
| Rows silently dropped | A row is dropped when its X is not a valid time or its close is not finite | Convert strings to numbers; check for `null`, `''` and `NaN` |
| Wrong or shifted dates | X values given as strings are parsed with `new Date(string)`; date-only ISO strings are parsed as UTC, so a local display can show the previous day | Pass `Date` objects, epoch milliseconds, or set `timeZone` on `StockChartPrimaryXAxis` |
| Bars are in the wrong order or one bar is missing | Out-of-order data is sorted, and rows with the same X keep only the last | Supply unique timestamps in ascending order (also the fast path for large data) |
| Open, high and low look flat | A missing open uses the close; high and low are widened to enclose open and close | Provide all OHLC fields |
| Volume is 0 or missing | `volume` field missing or not numeric (counts as 0) | Set `volume="yourField"` |
| Unstyled toolbar, buttons or date picker | Theme CSS not imported | Import the base, button, calendar, toolbar, daterangepicker and stock-chart CSS (see [styling-and-theming.md](styling-and-theming.md)) |
| Dark theme with a light toolbar | `theme` and CSS family do not match | Use the same theme family and mode for both |
| A child component has no effect | Child is under the wrong parent, or outside `<StockChart>`. Examples: `StockChartAxisLabel` must be inside an axis; `StockChartMarker` under a series; `StockChartPeriod` under `StockChartPeriods` | Check nesting against the samples; see [Nesting rules](#nesting-rules) |
| Two of the same child (for example two `StockChartTooltip`) | Only the first child of a kind per parent is used | Declare one |
| Indicator does not appear | `StockChartIndicator` without `type` is ignored; only the first indicator of a type is used; indicators are computed from the first (primary) series | Set `type`, declare each type once |
| `type="Bar"`, `"Area"` or other series type has no effect | Supported series types are `'Line'`, `'Spline'`, `'Hilo'`, `'HiloOpenClose'`, `'Candle'` only. No `ChartSeries`, no pie, no Renko/Heikin-Ashi type | Use a supported type; for other types use `@syncfusion/react-charts` |
| Range navigator uses a different style than expected | `StockChartRangeNavigatorSettings.seriesType` is a navigator type, default `'Area'` | Set it explicitly |
| Chart does not zoom or period buttons do nothing | `selectedRange` is set (controlled) and not updated from `rangeChange` | Update state in `rangeChange`, or remove `selectedRange` |
| Selected period button is wrong after zoom | The period stays selected only while the range matches it | Expected behavior |
| Export to XLSX or PDF fails | `@syncfusion/excel-export` (XLSX) or `@syncfusion/pdf-export` (PDF) is not installed. The repository lists both in `dependencies`; whether your app resolves them depends on your install | Install both packages |
| `ref.current.export` is not a function | Ref attached to the wrong element, or used before mount | Use `useRef<IStockChart>(null)` on `StockChart` and call after mount |
| RTL not applied | `dir` or `enableRtl` passed to `StockChart` | Wrap in `<Provider dir="rtl">` from `@syncfusion/react-base` |
| `RangeError: Incorrect locale information provided` | Invalid `locale` tag | Use a valid BCP 47 tag, such as `'de-DE'` |
| Tooltip or legend numbers formatted in the wrong style | `priceFormat` and `volumeFormat` are `Intl` option objects, not format strings | Pass `{ minimumFractionDigits: 2 }`, not `'n2'` |
| Test renders an empty chart | jsdom has no layout; percent sizes measure 0 | Use pixel `width` and `height`; see [advanced-patterns.md](advanced-patterns.md) |
| Chart flickers or resets on every render | New `dataSource` array on every render, or changing the set of series (series membership remounts the inner chart) | Memoize data; keep the series list stable |
| License banner or warning text | No license key registered | See [registering-license-keys.md](registering-license-keys.md) |
| Drawings lost on reload | `persistence.enabled` is `false` by default | Set `persistence={{ enabled: true }}` and supply `symbol` and `interval` |
| Drawings shared across symbols | Same `symbol` and `interval` | Set `symbol` and `interval` on `StockChart` |

## Nesting rules

- All declarative children must be inside `<StockChart>`. Children of `StockChartSeriesCollection` are `StockChartSeries`; children of `StockChartPeriods` are `StockChartPeriod`; `StockChartIndicators` holds `StockChartIndicator`.
- Axis parts (`StockChartAxisLabel`, `StockChartAxisTitle`, `StockChartMajorGridLines`, `StockChartMinorGridLines`, `StockChartMajorTickLines`, `StockChartMinorTickLines`, `StockChartStripLines`) go inside `StockChartPrimaryXAxis`, `StockChartPrimaryYAxis` or `StockChartAxis`.
- Settings components (`StockChartToolbarSettings`, `StockChartRangeNavigatorSettings`, `StockChartDrawingToolSettings`, `StockChartDataTableSettings`, `StockChartLegendSettings`, `StockChartTooltipSettings`) are direct children of `StockChart`.
- Settings components render `null`. They register by context, so render them inside `<StockChart>` (a wrapper component is fine as long as it renders under `StockChart`).

The authoritative allowed-parents table is `parentsOf(kind)` in `layout/StockChartChild.tsx`.

## Wrong imports

| Wrong | Right |
|---|---|
| `import { Chart } from '@syncfusion/react-charts'` for a stock chart | `import { StockChart } from '@syncfusion/react-stockchart'` |
| `ChartSeries` inside `StockChart` | `StockChartSeries` |
| `import { Provider } from '@syncfusion/react-stockchart'` | `import { Provider } from '@syncfusion/react-base'` |
| `DataManager` from the stock chart package | `import { DataManager, Query } from '@syncfusion/react-data'` |

## Pre-flight validation checklist

1. Imports come from `@syncfusion/react-stockchart` (and `@syncfusion/react-base`, `@syncfusion/react-data` where needed).
2. Theme CSS for the chosen `theme` family is imported once at the app entry.
3. A license key is registered at startup (placeholder only in source control).
4. `StockChart` has a `height`, and its parent has a definite size when percentages are used.
5. Exactly one `StockChartSeriesCollection` with at least one `StockChartSeries`; the first series is the primary series.
6. The series declares `xField` and the OHLC and `volume` field names that exist in the records.
7. X values are `Date` objects or epoch milliseconds, unique and ascending.
8. Series `type` is one of `Line`, `Spline`, `Hilo`, `HiloOpenClose`, `Candle`.
9. Every child sits under a valid parent; no duplicates of single-use children.
10. `dataSource` is memoized or held in state, not created inline in JSX.
11. With `selectedRange`, `rangeChange` updates it.
12. `theme` and CSS agree; RTL uses `Provider dir="rtl"`.
13. For export, `@syncfusion/pdf-export` and `@syncfusion/excel-export` are installed.
14. An accessible name is set with `accessibility.ariaLabel`.
15. In tests, pixel sizes are used and `ResizeObserver` is available.

## Source observations

- `bullFillColor` on `StockChartSeries` is declared but the renderer maps `fill` to the bull color (see [styling-and-theming.md](styling-and-theming.md)).
- The `focusOutline.color` prop-level doc shows `null`, while the field-level doc shows `''`.
- Configuration issues are collected but not logged, which makes wrong nesting hard to spot.

## See also

- [layout-and-sizing.md](layout-and-sizing.md)
- [styling-and-theming.md](styling-and-theming.md)
- [accessibility.md](accessibility.md)
- [globalization-and-rtl.md](globalization-and-rtl.md)
- [advanced-patterns.md](advanced-patterns.md)
- [registering-license-keys.md](registering-license-keys.md)
