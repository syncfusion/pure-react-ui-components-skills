# Print and export

Printing and export are standalone functions that take the navigator's root element, not ref methods. Get the element from a ref.

## API

| Function | Signature | Notes |
|---|---|---|
| `print` | `print(element: HTMLDivElement \| null \| undefined, elements?: string[] \| string \| Element): void` | Opens a new window with the navigator content and starts the browser print dialog. Does nothing when `element` is empty or the pop-up is blocked. `elements` prints other element ids or nodes instead. |
| `rangeNavigatorExport` | `rangeNavigatorExport(element, type, fileName, orientation?, width?, height?, isVertical?): void` | Downloads the file. |

`rangeNavigatorExport` parameters:

| Parameter | Type | Default | Notes |
|---|---|---|---|
| `element` | `HTMLDivElement \| null \| undefined` | | Use `ref.current?.element`. Skipped when empty or when no SVG is found. |
| `type` | `ExportType` | | `'PNG'`, `'JPEG'`, `'SVG'`, `'PDF'`. |
| `fileName` | `string` | | Without extension. |
| `orientation` | `PdfPageOrientation` | `'Landscape'` | `'Landscape'` or `'Portrait'`; PDF only. |
| `width`, `height` | `number` | element size | Output size in pixels. |
| `isVertical` | `boolean` | `true` | Stack direction when several sources are exported. |

There is no XLSX or CSV export, and no `export` method on the ref.

## Example

```tsx
import { useRef } from 'react';
import {
  RangeNavigator,
  RangeNavigatorSeriesCollection,
  RangeNavigatorSeries,
  RangeNavigatorTooltip,
  print,
  rangeNavigatorExport,
  type ExportType,
  type RangeNavigatorRef,
} from '@syncfusion/react-rangenavigator';

const data = Array.from({ length: 100 }, (_, i) => ({ date: new Date(2025, 0, i + 1), value: 50 + Math.sin(i / 8) * 20 + i * 0.3 }));

export default function App() {
  const ref = useRef<RangeNavigatorRef>(null);

  const exportAs = (type: ExportType) => rangeNavigatorExport(ref.current?.element, type, `range-navigator-${type}`, 'Landscape');

  return (
    <div>
      <RangeNavigator
        ref={ref}
        valueType="DateTime"
        minimum={new Date(2025, 0, 1)}
        maximum={new Date(2025, 3, 10)}
        value={[new Date(2025, 0, 1), new Date(2025, 3, 10)]}
        labelFormat="MMM dd"
        intervalType="Days"
        interval={10}
        width="100%"
        height="200"
      >
        <RangeNavigatorSeriesCollection>
          <RangeNavigatorSeries dataSource={data} xName="date" yName="value" type="Line" width={2} fill="#6750A4" />
        </RangeNavigatorSeriesCollection>
        <RangeNavigatorTooltip enable displayMode="Always" />
      </RangeNavigator>
      <button type="button" onClick={() => print(ref.current?.element)}>Print</button>
      {(['PNG', 'JPEG', 'SVG', 'PDF'] as ExportType[]).map((t) => (
        <button key={t} type="button" onClick={() => exportAs(t)}>Export {t}</button>
      ))}
    </div>
  );
}
```

## Behavior notes

- Export clones the main navigator SVG (identified by `<id>_svg`) and merges visible tooltip SVGs at their on-screen position, so `displayMode="Always"` tooltips appear in the output. The live DOM is not modified.
- The output background is white for light themes and the dark theme color for dark themes, read from `data-theme` at export time.
- PDF export uses `@syncfusion/pdf-export`, a dependency of the package. If PDF export fails in your bundler, check the console for a missing module and verify it is installed.
- `print` uses `window.open`. Call it from a user gesture (a click handler), or the browser may block the pop-up.
- If the root has no id, a generated one is used; no extra setup is needed.

## Common mistakes

- Calling `ref.current.print()` or `ref.current.export()`. They do not exist.
- Passing the ref object instead of `ref.current?.element`.
- Passing `'png'` (lowercase). Literals are `'PNG'`, `'JPEG'`, `'SVG'`, `'PDF'`.
- Exporting before the first render completes (the SVG is not there yet; the call is skipped with a warning).

## See also

- [tooltip.md](./tooltip.md)
- [styling-and-theming.md](./styling-and-theming.md)
- [advanced-patterns.md](./advanced-patterns.md)
