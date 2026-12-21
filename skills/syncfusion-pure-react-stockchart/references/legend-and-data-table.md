# Legend and Data Table Reference

The Stock Chart has a built-in price legend (OHLC, volume, change, indicator and comparison entries) and a Data Table dialog that lists the visible bars. Configure them with `StockChartLegendSettings` and `StockChartDataTableSettings`. Both are settings components that render nothing themselves; place them directly under `StockChart`.

This is not the Chart package legend. There is no `ChartLegend`, series legend click toggle or legend-item list. The Stock Chart legend describes the hovered, pinned, selected, or latest bar.

## Legend

```tsx
import {
  StockChart, StockChartLegendSettings, StockChartSeries, StockChartSeriesCollection,
} from '@syncfusion/react-stockchart';
import type { JSX } from 'react';

interface Bar { date: Date; open: number; high: number; low: number; close: number; volume: number; }

export function App({ data }: { data: Bar[] }): JSX.Element {
  return (
    <StockChart height="560px" symbol="ACME">
      <StockChartSeriesCollection>
        <StockChartSeries name="ACME" type="Candle" dataSource={data} xField="date" open="open" high="high" low="low" close="close" volume="volume" />
      </StockChartSeriesCollection>
      <StockChartLegendSettings mode="Detailed" position="TopLeft" showVolume showChange />
    </StockChart>
  );
}
```

### `StockChartLegendSettings` props

| Prop | Type | Default | Notes |
|---|---|---|---|
| `visible` | `boolean` | `true` | `false` removes the legend and the pane legends. |
| `mode` | `StockChartLegendMode` | `'Detailed'` | `'Compact'` or `'Detailed'`. |
| `position` | `StockChartLegendPosition` | `'TopLeft'` | `'TopLeft'`, `'TopRight'`, `'BottomLeft'`, `'BottomRight'` corner of the price pane. |
| `expanded` | `boolean` | `true` | Initial state of the collapsible indicator and comparison list. |
| `showOhlc` | `boolean` | `true` | Open, high, low, close. |
| `showVolume` | `boolean` | `true` | Shown in `Detailed` mode only. |
| `showChange` | `boolean` | `true` | Absolute and percent change. |
| `showIndicators` | `boolean` | `true` | Indicator entries. |
| `showIndicatorParameters` | `boolean` | `true` | Adds the parameters, for example `EMA (14)`. |
| `showComparisons` | `boolean` | `true` | Entries for additional series. |
| `toggleVisibility` | `boolean` | `true` | Eye toggles for indicators and comparison series. |
| `priceFormat` | `Intl.NumberFormatOptions` | `{ minimumFractionDigits: 2, maximumFractionDigits: 2 }` | Prices and change. |
| `volumeFormat` | `Intl.NumberFormatOptions` | `{ notation: 'compact', maximumFractionDigits: 2 }` | |
| `dateFormat` | `Intl.DateTimeFormatOptions` | date only for daily bars, date and time for intraday | |
| `background` | `string` | `'transparent'` | |
| `color` | `string` | `''` (theme text color) | |
| `fontSize` | `string` | `'12px'` | CSS size. |
| `announceChanges` | `boolean` | `true` | Announces keyboard-selected bar values to screen readers. |
| `template` | `(data: StockChartLegendData) => ReactNode` | not set | Replaces the price row (title, date, OHLC, volume, change). The pin button and the indicator list stay. |

### Modes

- `Detailed`: full labels (Open, High, Low, Close, Volume, Change), the bar date, and volume.
- `Compact`: short labels (O, H, L, C, Δ), values only, no date and no volume.

### Which bar the legend shows

The legend shows, in order of priority: the pinned bar, the hovered bar, the keyboard-selected bar, then the latest visible bar.

### Pin

The legend has a pin button. Pinning keeps the legend on the current bar. The root event `legendPinChange` fires on pin and unpin.

| Arg field | Type | Notes |
|---|---|---|
| `name` | `'legendPinChange'` | |
| `cancel` | `boolean` | Set `true` to cancel the change. |
| `time` | `number \| null` | Time of the pinned bar, or `null` when unpinned. |

```tsx
<StockChart legendPinChange={(args: StockChartLegendPinEvent): void => console.log(args.time)}>{/* children */}</StockChart>
```

Related root event: `pointSelect` (`StockChartPointSelectEvent`) with `index`, `time` and `source` (`'Chart'`, `'DataTable'`, `'Keyboard'`, `'Programmatic'`).

### Indicator entries

Overlay indicators (`Sma`, `Ema`, `Tma`, `BollingerBands`) are listed under the price legend. Each separate-pane indicator gets a small legend in its own pane. Each entry shows a color swatch, the name, optional parameters, and one value per output (for example %K and %D). With `toggleVisibility` the entry has a button to hide or show the indicator; a hidden indicator is drawn transparent but stays in the legend. When there are overlay or comparison entries, an expand/collapse button appears, and `expanded` sets its starting state.

### Comparison entries

Every series after the first in `StockChartSeriesCollection` is a comparison series. Its entry shows the name, color, the close at the selected bar, and the percent change from the first visible bar. `toggleVisibility` lets users hide it.

### Legend data for templates

`StockChartLegendData`: `time`, `hover`, `pinned`, `open`, `high`, `low`, `close`, `volume`, `change`, `changePercent`, `indicators` (`StockChartLegendIndicator[]`), `comparisons` (`StockChartLegendComparison[]`).

- `StockChartLegendIndicator`: `type`, `name`, `parameters` (string), `pane` (`'Price'` or `'Separate'`), `color`, `visible`, `values` (`{ name, value }[]`).
- `StockChartLegendComparison`: `name`, `color`, `visible`, `close` (`number | null`), `changePercent` (`number | null`).

```tsx
<StockChartLegendSettings
  template={(d: StockChartLegendData): ReactNode => (
    <span>{d.pinned ? 'Pinned ' : ''}O {d.open.toFixed(2)} H {d.high.toFixed(2)} L {d.low.toFixed(2)} C {d.close.toFixed(2)}</span>
  )}
/>
```

Import `StockChartLegendData` as a type and `ReactNode` from `react`.

## Data Table

The Data Table is a modal dialog opened from the `DataTable` button of the top toolbar. It lists the bars inside the visible range of the primary series.

Requirements to see it:

- `StockChartToolbarSettings` `enable` is not `false`, and `tools` contains `'DataTable'` (the default tool list does).
- `StockChartDataTableSettings` `enable` is not `false` (default `true`).

```tsx
<StockChartDataTableSettings
  title="ACME bars"
  columns={['Date', 'Close', 'Volume', 'ChangePercent']}
  sortDirection="Descending"
  height={420}
  priceFormat={{ maximumFractionDigits: 3 }}
/>
```

The dialog title is `symbol` of the root (when set), a middle dot, then `title`.

### `StockChartDataTableSettings` props

| Prop | Type | Default | Notes |
|---|---|---|---|
| `enable` | `boolean` | `true` | |
| `title` | `string` | `'Data Table'` | |
| `columns` | `StockChartDataTableColumn[]` | `['Date', 'Open', 'High', 'Low', 'Close', 'Volume', 'Change', 'ChangePercent']` | Order sets column order. Duplicates and unknown names are dropped; an empty result falls back to all columns. |
| `sortDirection` | `StockChartSortDirection` | `'Descending'` | Date order of the rows: `'Ascending'` or `'Descending'`. |
| `allowSelection` | `boolean` | `true` | Rows can be selected with click, Enter or Space. |
| `syncSelection` | `boolean` | `true` | Selecting a row selects that bar on the chart, and the selected bar scrolls into view. |
| `allowCopy` | `boolean` | `true` | Shows the Copy button (tab-separated text to the clipboard). |
| `allowExport` | `boolean` | `true` | Shows the CSV button. |
| `height` | `number` | `360` | Maximum height of the table body in pixels. |
| `priceFormat` | `Intl.NumberFormatOptions` | `{ maximumFractionDigits: 2 }` | Only `maximumFractionDigits` is read for prices, change, and change percent. |
| `allowSorting`, `allowFiltering`, `allowSearching`, `allowResizing`, `allowReordering`, `showColumnChooser`, `enableStickyHeader`, `enableVirtualization` | `boolean` | `true` | Declared in the API, but see below. |

### Columns

`StockChartDataTableColumn`: `Date`, `Open`, `High`, `Low`, `Close`, `Volume`, `Change`, `ChangePercent`.

| Column | Header | Value type | Alignment | Width |
|---|---|---|---|---|
| `Date` | Date | `datetime` | Left | 170 |
| `Open`, `High`, `Low`, `Close` | same | `number` | Right | 110 |
| `Volume` | Volume | `number` | Right | 130 |
| `Change` | Change | `number` | Right | 110 |
| `ChangePercent` | Change % | `number` | Right | 110 |

Alignment and width are fixed per column; there are no props to change them. `StockChartDataTableValueType` is `'number' | 'datetime'` and `StockChartDataTableTextAlign` is `'Left' | 'Right'`.

`Change` is the close minus the previous close (or minus the open for the first bar). `ChangePercent` is that change relative to the previous close.

### Internal grid

The table is rendered by a built-in HTML table (`role="grid"`) inside a dialog with `aria-modal`, focus trap and Escape to close. It is not a Syncfusion Grid despite the JSDoc wording. In the current source, `allowSorting`, `allowFiltering`, `allowSearching`, `allowResizing`, `allowReordering`, `showColumnChooser`, `enableStickyHeader` and `enableVirtualization` have defaults but are not read by the dialog, so they change nothing. Rows are sorted only by date, through `sortDirection`. Do not promise column filters, search, resizing or a column chooser to users.

Cell formatting: dates use the chart's date formatting, volume uses `toLocaleString()`, and other numbers use `toFixed` with `priceFormat.maximumFractionDigits`.

### Export

Two separate paths exist:

- Dialog buttons: Copy (tab-separated, header row included) and CSV (downloads `stock-data.csv`, comma-separated, with quoting). These follow the visible columns and the row order shown. They are controlled by `allowCopy` and `allowExport`.
- Toolbar Export menu: `StockChartToolbarSettings.exportTypes` (default `['PNG', 'JPEG', 'SVG', 'PDF', 'XLSX', 'CSV']`) and the ref method `export(type, fileName, orientation, header, footer)`. `XLSX` and `CSV` here write the visible-range bars of every series with columns Date, Open, High, Low, Close, Volume (plus a leading Series column when there is more than one series). The `StockChartDataTableExportType` type is `'XLSX' | 'CSV'`.

The dialog has no XLSX button. For XLSX, use the toolbar menu or the ref.

```tsx
import { useRef, type JSX } from 'react';
import { StockChart, type IStockChart } from '@syncfusion/react-stockchart';

export function ExportButton(): JSX.Element {
  const chart = useRef<IStockChart>(null);
  return (
    <>
      <button type="button" onClick={(): void => chart.current?.export('XLSX', 'prices')}>Export XLSX</button>
      <StockChart ref={chart} height="480px">{/* children */}</StockChart>
    </>
  );
}
```

### Selection and `pointSelect`

When `syncSelection` is on, choosing a row selects the matching bar and raises `pointSelect` with `source: 'DataTable'`. Set `args.cancel = true` to refuse it.

## Common mistakes

- Using `StockChartLegend` or `ChartLegend`. Use `StockChartLegendSettings`.
- Expecting `Compact` mode to show volume or the date. It does not.
- Using `legendPinChange` to toggle series. It only reports pin and unpin.
- Setting `allowFiltering`, `allowSearching`, `allowResizing` or `showColumnChooser` and expecting UI. They are inert in this source.
- Giving `columns` strings in another case, such as `'changePercent'`. Use `ChangePercent`.
- Disabling the toolbar and expecting the Data Table button. The dialog opens from the toolbar tool.

## See also

- [technical-indicators.md](technical-indicators.md) for the indicator values listed in the legend
- [chart-elements.md](chart-elements.md)
- [trendlines.md](trendlines.md)
