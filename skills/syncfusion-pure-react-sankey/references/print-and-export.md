# Sankey Print and Export

Printing and exporting are standalone functions exported from `@syncfusion/react-sankey`. They take the `Sankey` ref (`ISankey`), not methods on the ref.

| Function | Signature | Output |
| --- | --- | --- |
| `print` | `print(sankey: ISankey): void` | Opens a new window with a clone of the diagram and the browser print dialog |
| `exportSankey` | `exportSankey(sankey: ISankey, type: SankeyExportType, fileName?: string): void` | Downloads a file |

`SankeyExportType` is `'SVG' | 'PNG' | 'JPEG'`. `fileName` has no extension; it defaults to `Sankey` when omitted, empty, whitespace-only, or only periods.

## Example (from the print/export sample)

```tsx
import { useRef } from 'react';
import {
  Sankey, SankeySeries, SankeyTitle, SankeyLegend,
  exportSankey, print,
  type ISankey, type SankeyExportType,
} from '@syncfusion/react-sankey';

const flowData = [
  { from: 'Product A', to: 'Revenue', value: 120 },
  { from: 'Product B', to: 'Revenue', value: 80 },
  { from: 'Revenue', to: 'Gross Profit', value: 180 },
  { from: 'Revenue', to: 'Cost of Revenue', value: 20 },
];

export default function App() {
  const sankeyRef = useRef<ISankey>(null);

  const handleExport = (type: SankeyExportType) => {
    if (sankeyRef.current) exportSankey(sankeyRef.current, type, 'company-revenue-flow');
  };

  return (
    <div>
      <div style={{ display: 'flex', gap: 8, marginBottom: 12 }}>
        <button type="button" onClick={() => sankeyRef.current && print(sankeyRef.current)}>Print</button>
        {(['SVG', 'PNG', 'JPEG'] as SankeyExportType[]).map((type) => (
          <button key={type} type="button" onClick={() => handleExport(type)}>Export {type}</button>
        ))}
      </div>
      <Sankey ref={sankeyRef} width="100%" height="520px" background="#FFFFFF">
        <SankeyTitle text="Print and Export" />
        <SankeySeries dataSource={flowData} sourceField="from" targetField="to" valueField="value" />
        <SankeyLegend position="Bottom" />
      </Sankey>
    </div>
  );
}
```

## Behavior

- Export clones the rendered `<svg>`, sets `xmlns`, width, height, and `viewBox` from the measured size, adds a background rectangle (white, or black for `Dark` themes), and removes tooltips and the keyboard focus ring.
- `SVG` downloads the markup. `PNG` and `JPEG` draw the SVG to a canvas (JPEG quality 0.95). Raster failures are logged with `console.error('Sankey export failed.', error)`.
- `print` clones the root element, forces visible overflow, applies the theme background, removes tooltips, focus outlines, and measurement nodes, and passes it to the print window. A popup blocker can stop it; it returns silently when `window.open` fails.
- Both functions return immediately when `ref.current.element` is null or no SVG is found. Call them after the chart has rendered.
- `exportSankey` returns `void`. The sample uses `void exportSankey(...)`; raster export finishes asynchronously.
- Wait for the initial animation before exporting if you need a fully drawn image, or set `animation={{ enable: false }}`.

## Not supported

- PDF export (use `print` and choose "Save as PDF" in the browser).
- Excel, CSV, or other data export.
- `ref.current.export()` / `ref.current.print()` methods; use the standalone functions.
- Exporting to a Blob or data URL without download.

## Common mistakes

- Passing the DOM element instead of the ref object.
- Including an extension in `fileName`.
- Exporting before mount (`ref.current` is null).
- Using `JPG` as the type. The literal is `JPEG`.

## See also

- [styling-and-theming.md](./styling-and-theming.md)
- [troubleshooting.md](./troubleshooting.md)
- [sankey-props.md](./sankey-props.md)
