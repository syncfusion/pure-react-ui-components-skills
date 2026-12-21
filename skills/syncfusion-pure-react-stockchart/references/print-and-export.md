# Print and Export Reference

`StockChart` can export itself as an image (PNG, JPEG, JPG, SVG), as a PDF, or as data (XLSX, CSV), and can print through the browser print dialog. You can trigger these from the top toolbar, from the `IStockChart` ref, or from two standalone helper functions.

## Triggering an export

| Way | How |
|-----|-----|
| Toolbar | Export menu and Print button of the top toolbar (see [toolbar.md](toolbar.md)). The toolbar always uses the file name `StockChart` and no PDF options. |
| Ref | `ref.current.export(type, fileName?, orientation?, header?, footer?)` and `ref.current.print()`. |
| Helper functions | `exportStockChart(element, type, fileName?, orientation?, header?, footer?)` and `print(element)`. Both are no-ops for a `null` / `undefined` element. |

### Ref API

```tsx
import { useRef } from 'react';
import {
  StockChart, StockChartSeries, StockChartSeriesCollection,
  type IStockChart,
} from '@syncfusion/react-stockchart';

const data = [
  { date: new Date(2024, 0, 2), open: 100, high: 105, low: 98, close: 103, volume: 1200 },
  { date: new Date(2024, 0, 3), open: 103, high: 108, low: 101, close: 107, volume: 1500 },
];

export default function App() {
  const chart = useRef<IStockChart | null>(null);
  return (
    <>
      <button type="button" onClick={() => chart.current?.export('PNG', 'market-report')}>PNG</button>
      <button type="button" onClick={() => chart.current?.export('CSV', 'market-data')}>CSV</button>
      <button type="button" onClick={() => chart.current?.print()}>Print</button>
      <StockChart ref={chart} id="export-stock" width="100%" height="480px">
        <StockChartSeriesCollection>
          <StockChartSeries name="ACME" type="Candle" dataSource={data}
            xField="date" open="open" high="high" low="low" close="close" volume="volume" />
        </StockChartSeriesCollection>
      </StockChart>
    </>
  );
}
```

`IStockChart` also exposes `element` (root `HTMLDivElement`), used by the standalone helpers.

### Standalone helpers

```tsx
import { exportStockChart, print, type IStockChart } from '@syncfusion/react-stockchart';

exportStockChart(chart.current?.element, 'SVG', 'market-report');
print(chart.current?.element);
```

The helpers work through a handle that the mounted chart attaches to its root element. They do nothing if the chart is not rendered.

## Export types

`StockChartExportType`: `'PNG' | 'JPEG' | 'JPG' | 'SVG' | 'PDF' | 'XLSX' | 'CSV'`.

| Type | Output |
|------|--------|
| `SVG` | One combined SVG with an opaque background. |
| `PNG` | Raster image of the same composition. |
| `JPEG`, `JPG` | Compressed raster image. |
| `PDF` | PDF containing the image. Accepts orientation, header and footer. |
| `XLSX` | Workbook with the price data for the visible range. |
| `CSV` | Text file with the price data for the visible range. |

`fileName` is given without an extension and defaults to `StockChart` when omitted, empty, whitespace-only or only periods. The toolbar's default list is `PNG, JPEG, SVG, PDF, XLSX, CSV` (`JPG` is valid in code but not in the default menu).

## What is included

- Image, SVG and PDF exports compose the chart SVG, the drawing overlay (drawings made with the drawing tool), the legends and the Range Navigator into one image.
- Not included: the top toolbar, the drawing toolbar, the data table dialog, the period selector, other dialogs, and transient overlays such as tooltips and crosshair.
- The background is `background` of `StockChart`, or the theme background when not set. Raster and PDF output are never transparent.
- `XLSX` and `CSV` contain the price rows of the visible range (not the image). Columns are Date, Open, High, Low, Close, Volume. With more than one series a `Series` column is added first.
- The data table dialog (`StockChartDataTableSettings`, `allowExport`) offers its own CSV button for the table rows; this is separate from the chart export.

## PDF options

`orientation` is a `PdfPageOrientation` from `@syncfusion/pdf-export` (`PdfPageOrientation.Landscape` or `PdfPageOrientation.Portrait`). When omitted, landscape is used if the image is at least as wide as tall, otherwise portrait. `StockChartPdfPageOrientation` (`'Portrait' | 'Landscape'`) is a separate string type exported by the package; the `export` signature itself takes the `PdfPageOrientation` enum.

`header` and `footer` use `PdfExportTextOptions`:

| Field | Type | Notes |
|-------|------|-------|
| `content` | `string` | Text to draw (required). |
| `fontSize` | `number` | Points. Spec notes default 14 (header) and 12 (footer). |
| `x` | `number` | Horizontal position. |
| `y` | `number` | Vertical position. |

```tsx
import { PdfPageOrientation } from '@syncfusion/pdf-export';

chart.current?.export('PDF', 'quarterly-report', PdfPageOrientation.Landscape,
  { content: 'ACME Corp - Quarterly Report', fontSize: 16, x: 10, y: 10 },
  { content: 'Confidential', fontSize: 10, x: 10, y: 10 });
```

Orientation, header and footer are ignored for every type except `PDF`.

## Print

`print()` clones the chart root into a dedicated print window using the current theme and opens the browser print dialog. The window includes the chart, drawing overlay, legends and Range Navigator. Menus, dialogs and the drawing text editor are removed from the clone. Toolbar buttons that are partly clipped on screen are removed.

## Required dependencies

`@syncfusion/pdf-export` (image, PDF) and `@syncfusion/excel-export` (XLSX) are listed in the package's `dependencies`, so a normal install of `@syncfusion/react-stockchart` brings them. You import `PdfPageOrientation` from `@syncfusion/pdf-export` only if you pass an orientation, so make sure it resolves in your project (install it explicitly if your package manager does not hoist it). CSV needs neither.

## Common mistakes

- Passing a file name with an extension; the extension is added from the type (a matching extension is stripped).
- Expecting XLSX/CSV to include indicators or the image; they contain price rows only.
- Expecting the toolbar Export menu to use a custom file name, orientation or header: use the ref API for that.
- Calling `export` or `print` before the chart has rendered: the call does nothing.
- Expecting errors: export and print failures are swallowed by the implementation, so a missing dependency or a blocked download gives no exception.

## Known limitations (from the repository spec)

- Print clones the whole root, so toolbar controls can appear in the printed output.
- Print prefixes ids with `print_` but may not rewrite `url(#...)` clip references.
- PDF page size is fixed (842 x 595 pt) and the image is fitted into it; header and footer are drawn into a small template and long text can be clipped. These were not verified in a browser.

## See also

- [toolbar.md](toolbar.md)
- [interactivity.md](interactivity.md)
- [range-navigator.md](range-navigator.md)
