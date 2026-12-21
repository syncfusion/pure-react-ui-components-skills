# Globalization and RTL

The Stock Chart formats dates, prices and volumes with the `locale` prop and the browser `Intl` APIs. Right-to-left layout is not a Stock Chart prop. It comes from the `dir` of the surrounding `Provider` from `@syncfusion/react-base`.

## Locale

| Prop | Type | Default | Notes |
|---|---|---|---|
| `locale` | `string` | `'en-US'` | A BCP 47 tag such as `'de-DE'`, `'fr-FR'`, `'ja-JP'`, `'ar-EG'` |

The locale is applied to:

- X-axis labels and crosshair or tooltip date text (via `Intl.DateTimeFormat` in `formatInZone`)
- Y-axis labels, tooltip numbers and volume (via `toLocaleString(locale)`)
- The legend (`priceFormat`, `volumeFormat`, `dateFormat` are `Intl` option objects)
- The Data Table (`priceFormat` is `Intl.NumberFormatOptions`)
- The toolbar, period buttons and date range picker, through the inner `Provider locale`
- The `lang` attribute on the root element

```tsx
import { StockChart, StockChartLegendSettings, StockChartSeries, StockChartSeriesCollection } from '@syncfusion/react-stockchart';

const data = [
  { date: new Date(2026, 0, 5), open: 100, high: 105, low: 98, close: 103, volume: 12000 },
  { date: new Date(2026, 0, 6), open: 103, high: 108, low: 101, close: 107, volume: 15000 },
];

export default function German() {
  return (
    <StockChart width="100%" height="500px" locale="de-DE">
      <StockChartSeriesCollection>
        <StockChartSeries name="ACME" type="Candle" dataSource={data} xField="date"
          open="open" high="high" low="low" close="close" volume="volume" />
      </StockChartSeriesCollection>
      <StockChartLegendSettings
        priceFormat={{ style: 'currency', currency: 'EUR', minimumFractionDigits: 2, maximumFractionDigits: 2 }}
        dateFormat={{ year: 'numeric', month: 'long', day: 'numeric' }} />
    </StockChart>
  );
}
```

Built-in UI strings (toolbar tooltips, "No data to display", "Price legend") are English text in the source. Only the formats follow `locale`. Localizing those strings is not documented for the Stock Chart.

## Time zone

The primary X axis has `timeZone` (default `'Local'`). Set an IANA zone to display bars in an exchange's time, for example `'America/New_York'`. Combine it with `locale`.

```tsx
<StockChartPrimaryXAxis timeZone="America/New_York" />
```

## Date format overrides

| Where | Prop | Type | Default |
|---|---|---|---|
| Toolbar date range picker | `StockChartToolbarSettings.dateFormat` | `string` | `'MMM d, y'` |
| Legend | `StockChartLegendSettings.dateFormat` | `Intl.DateTimeFormatOptions` | date-only for daily bars, date and time for intraday |
| Axis labels | `StockChartAxisLabel.format` | `string` | `''` (global format strings such as `C`, `n1`, `P`) |

## RTL

Wrap the chart in a `Provider` with `dir="rtl"`. The chart reads it with `useProviderContext()` and derives `enableRtl` from it.

```tsx
import { Provider } from '@syncfusion/react-base';
import { StockChart, StockChartSeries, StockChartSeriesCollection } from '@syncfusion/react-stockchart';

export default function Rtl() {
  return (
    <Provider dir="rtl">
      <StockChart width="100%" height="500px" locale="ar-EG">
        <StockChartSeriesCollection>
          <StockChartSeries type="Candle" dataSource={data} xField="date"
            open="open" high="high" low="low" close="close" volume="volume" />
        </StockChartSeriesCollection>
      </StockChart>
    </Provider>
  );
}
```

`data` is any array as shown in the earlier example.

What the RTL setting affects, from the source:

- The root gets `dir="rtl"` and the class `sf-stock-chart-rtl`.
- Zoom position is mirrored for the chart (`chartZoomPosition`), and the range navigator receives the RTL flag, so the time axis runs right to left.
- The top toolbar, Data Table dialog and legend receive `enableRtl` and set `dir="rtl"`.
- The drawing toolbar flyouts open mirrored, and its Left and Right arrow keys swap.

Notes:

- There is no `enableRtl` prop on `StockChart` itself. `enableRtl` exists on `PeriodSelector` and `DrawingTool` (standalone), where it supplies the direction through the shared Provider.
- The price axis defaults to the right side. Whether to move it with `opposedPosition` in RTL is a design choice; verify visually.
- Set `locale` for an RTL language separately. RTL does not change the locale.

## Standalone components

```tsx
<PeriodSelector minimum={first} maximum={last} locale="fr-FR" enableRtl={false} />
```

`PeriodSelector` wraps itself in a `Provider` only when `locale` or `enableRtl` is set.

## Common mistakes

- Passing `dir="rtl"` or `enableRtl` to `StockChart`. Neither is a prop.
- Expecting `locale` to translate toolbar text.
- Using Latin digit patterns in `StockChartAxisLabel.format` and expecting locale digits.
- Passing an invalid locale tag. `Intl` throws a `RangeError` for malformed tags.

## See also

- [styling-and-theming.md](styling-and-theming.md)
- [accessibility.md](accessibility.md)
- [layout-and-sizing.md](layout-and-sizing.md)
- [troubleshooting.md](troubleshooting.md)
