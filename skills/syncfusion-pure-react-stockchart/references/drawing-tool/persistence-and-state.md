# Drawing Persistence and State

This reference explains who owns the drawing collection (controlled versus uncontrolled), how drawings are saved and restored with `persistence`, how undo and redo work, how to import and export JSON, and how change events and cancellation behave. All settings are on `StockChartDrawingToolSettings`; events are props of `StockChart`.

## Controlled versus uncontrolled

Ownership is decided by one thing: whether `drawings` is passed to `StockChartDrawingToolSettings` (`settings.drawings !== undefined`).

| Mode | How | Behavior |
| --- | --- | --- |
| Uncontrolled | Omit `drawings` | The chart keeps an internal collection. Events are notifications you may cancel. |
| Controlled | Pass `drawings` (even `[]`) | The collection comes from your prop (normalized with `normalizeDrawings`). The chart only proposes changes; nothing changes until you pass a new array. |

```tsx
import { useState } from 'react';
import {
  StockChart,
  StockChartDrawingToolSettings,
  StockChartSeries,
  StockChartSeriesCollection,
  type StockChartDrawing,
  type StockChartDrawingEvent,
} from '@syncfusion/react-stockchart';

interface Row { date: Date; open: number; high: number; low: number; close: number; volume: number; }
const data: Row[] = Array.from({ length: 50 }, (_: unknown, i: number): Row => ({
  date: new Date(Date.UTC(2025, 3, i + 1)),
  open: 80 + i, high: 87 + i, low: 76 + i, close: 83 + i, volume: 1200 + i * 40,
}));

export default function ControlledDrawings() {
  const [drawings, setDrawings] = useState<StockChartDrawing[]>([]);
  const apply = (args: StockChartDrawingEvent): void => setDrawings(args.drawings);
  return (
    <StockChart
      height="520px"
      drawingChange={apply}
      drawingComplete={apply}
      drawingRemove={apply}
    >
      <StockChartSeriesCollection>
        <StockChartSeries
          name="Price" type="Candle" dataSource={data}
          xField="date" open="open" high="high" low="low" close="close" volume="volume"
        />
      </StockChartSeriesCollection>
      <StockChartDrawingToolSettings drawings={drawings} />
    </StockChart>
  );
}
```

Rules verified in `useDrawingController` and `spec/stock-chart/stock-chart-drawing.spec.tsx`:

- Apply `args.drawings` in `drawingChange`, `drawingComplete` and `drawingRemove`. Skipping one of them leaves the collection out of sync (for example, creation completes through `drawingComplete`, removal through `drawingRemove`).
- Setting `args.cancel = true` rejects the proposal in both modes. Your handler may also edit `args.drawings` before it is committed.
- `drawingSelect` updates the selection only; it never changes the collection.
- Selected ids that no longer exist in the collection are dropped automatically.
- Replacing the array (`setDrawings([...])`) updates the chart immediately, with no event.

## Persistence settings

`persistence` is `StockChartDrawingPersistence`. It is disabled when omitted.

| Prop | Type | Default | Notes |
| --- | --- | --- | --- |
| `enabled` | `boolean` | `false` | Saves to and restores from the storage provider. |
| `scope` | `'SymbolInterval' \| 'Symbol' \| 'Global'` | `'SymbolInterval'` | Controls the storage key. |
| `storageKey` | `string` | `'sf-stockchart-drawings'` | Key prefix. |
| `storage` | `Pick<Storage, 'getItem' \| 'setItem' \| 'removeItem'> \| null` | `window.localStorage` when available, otherwise `null` | Custom provider. Pass `null` to disable storage. |

Storage keys (`persistenceKey`, spec-verified):

| Scope | Key |
| --- | --- |
| `SymbolInterval` | `<storageKey>:<symbol>:<interval>` |
| `Symbol` | `<storageKey>:<symbol>` |
| `Global` | `<storageKey>` |

`symbol` and `interval` come from the `StockChart` props `symbol` and `interval`. When they are not set, the root defaults are used. For `SymbolInterval` and `Symbol` scopes, set `symbol` (and `interval`) so each instrument keeps its own drawings.

```tsx
<StockChart symbol="AAPL" interval="1D" height="520px"> {/* symbol and interval are strings */}
  {/* series */}
  <StockChartDrawingToolSettings
    persistence={{ enabled: true, scope: 'SymbolInterval', storageKey: 'my-app-drawings' }}
  />
</StockChart>
```

Custom storage (for example, session storage or an in-memory map):

```tsx
const memory = new Map<string, string>();
const storage = {
  getItem: (key: string): string | null => memory.get(key) ?? null,
  setItem: (key: string, value: string): void => { memory.set(key, value); },
  removeItem: (key: string): void => { memory.delete(key); },
};

<StockChartDrawingToolSettings persistence={{ enabled: true, storage }} />;
```

### What is stored and when

- The stored text is `serializeDrawings(drawings, templates)`: a JSON document `{ format: 'syncfusion-stockchart-drawings', version: 2, drawings, templates }`.
- On mount and whenever the key changes (symbol, interval, scope, storageKey), the chart reads the key and restores the drawings, templates, clears the selection and resets undo history.
- It writes after each change to the drawings or templates, but not right after loading a key if the visible drawings still equal those shown at load time. This prevents overwriting a stored document with the previous symbol's drawings.
- Storage errors (quota full or unavailable) are swallowed. Drawings stay in memory.
- A stored template list replaces the `templates` state when it is not empty.

### Persistence with controlled drawings

The stored document is never silently applied to a controlled collection. The chart raises `drawingChange` with `action: 'Import'` whose `args.drawings` and `args.affected` are the stored drawings. Accept them by committing `args.drawings`:

```tsx
<StockChart
  symbol="AAPL" interval="1D"
  drawingChange={(args: StockChartDrawingEvent): void => setDrawings(args.drawings)}
>
  <StockChartDrawingToolSettings drawings={drawings} persistence={{ enabled: true }} />
</StockChart>
```

If the stored document has no drawings, no import event is raised. Your own state is also written back to storage after you change it.

## Undo and redo

- Every committed change is one history entry (one creation, one complete drag, one settings change, one toolbar action). The limit is `historyLimit` (default `100`); older entries are dropped.
- Consecutive `Style` changes to the same drawings within a short interval merge into one entry, so dragging a color picker is a single undo step.
- Undo and redo raise `drawingChange` with `action: 'Undo'` or `'Redo'`, `drawing: null` and `drawings` set to the restored collection. Set `cancel` to block it. In controlled mode you must apply `args.drawings`.
- The palette has undo and redo buttons. `Ctrl+Z` undoes, `Ctrl+Y` or `Ctrl+Shift+Z` redoes (`Cmd` on macOS). See [../keyboard-navigation.md](../keyboard-navigation.md).
- Loading persisted drawings, or changing the persistence key, resets history.
- History is not persisted.

## Import and export JSON

The StockChart drawing controller defines `exportJson` and `importJson`, but nothing in the package wires them to the UI or to the `IStockChart` ref. For your own import and export, use the exported helpers:

```tsx
import {
  DRAWING_FORMAT,
  migrateV1,
  parseDrawings,
  serializeDrawings,
  type StockChartDrawing,
  type StockChartDrawingTemplate,
} from '@syncfusion/react-stockchart';

function exportDrawings(drawings: StockChartDrawing[], templates: StockChartDrawingTemplate[]): string {
  return serializeDrawings(drawings, templates); // format === DRAWING_FORMAT, version 2
}

function importDrawings(text: string, current: StockChartDrawing[]): StockChartDrawing[] {
  const parsed = parseDrawings(text);
  if (parsed.error !== null) { throw new Error(parsed.error); }
  const known = new Set(current.map((d) => d.id));
  return [...current, ...parsed.drawings.filter((d) => !known.has(d.id))];
}
```

Behavior verified in source:

- `DRAWING_FORMAT` is `'syncfusion-stockchart-drawings'`; a document must carry it, or the input must be a bare JSON array.
- `parseDrawings` normalizes every entry. It migrates Phase 1 drawings (`migrateV1`), fills missing members with defaults, drops unknown types and drops duplicate ids. `rejected` counts dropped entries.
- Phase 1 conversion: `HorizontalLine`, `VerticalLine` and `Text` keep one anchor (`startX`, `startY`), other types two. Unknown v1 types return `null`.
- The internal controller import (not reachable from public API) skips drawings whose id already exists and raises `drawingChange` with `action: 'Import'`. The `importDrawings` example above mirrors that rule.
- Passing v1 drawings directly in `drawings` also works: the collection is normalized.

## Change events in detail

All five events are props of `StockChart`, receive `StockChartDrawingEvent` and support `args.cancel`.

| Event | `name` | Typical `action` values |
| --- | --- | --- |
| `drawingStart` | `'drawingStart'` | `Create` |
| `drawingChange` | `'drawingChange'` | `Move`, `Edit`, `Style`, `Text`, `Clone`, `Layer`, `Lock`, `Visibility`, `Group`, `Import`, `Template`, `Undo`, `Redo` |
| `drawingComplete` | `'drawingComplete'` | `Create` |
| `drawingSelect` | `'drawingSelect'` | Selection change |
| `drawingRemove` | `'drawingRemove'` | `Remove`, `Clear` |

The exact action per interaction can vary; rely on `args.action` and `args.affected` instead of assuming one-to-one mapping.

`drawing` is the single affected drawing, or `null` when several or none are affected. `drawings` is the complete proposed collection. `selectedIds` is the selection after the change, already filtered to existing ids.

```tsx
<StockChart
  drawingStart={(args) => { if (args.drawing?.type === 'Brush') { args.cancel = true; } }}
  drawingRemove={(args) => { if (args.affected.some((d) => d.locked)) { args.cancel = true; } }}
  drawingSelect={(args) => console.log('selected', args.selectedIds)}
>
  {/* ... */}
</StockChart>
```

Toolbar actions go through the same events: "Lock all" and "Hide all" raise `drawingChange` (`Lock`, `Visibility`) and "Remove all" raises `drawingRemove` (`Clear`).

## Templates

`templates` holds `StockChartDrawingTemplate` entries (`id`, `name`, `type`, `params`, `style`). A template named `Default` applies automatically to new drawings of its type. Build one with `createTemplate(drawing, 'Default')`. The `templates` prop syncs into chart state when it changes; persisted templates are restored with the drawings.

```tsx
import {
  StockChartDrawingToolSettings,
  createDrawing,
  createTemplate,
  patchPrimaryStroke,
} from '@syncfusion/react-stockchart';

const sample = patchPrimaryStroke(
  createDrawing('TrendLine', [{ x: 0, y: 0 }, { x: 1, y: 1 }]),
  { dash: 'Dashed', width: 2 },
);
const defaultTrend = createTemplate(sample, 'Default');

<StockChartDrawingToolSettings templates={[defaultTrend]} />;
```

## Common mistakes

- Passing `drawings` and handling only `drawingComplete`. Removal, undo and edits come through other events.
- Expecting persistence to work without `enabled: true`.
- Using `scope: 'SymbolInterval'` without setting `symbol` and `interval`; every chart then shares the default key.
- Expecting persisted drawings to auto-apply in controlled mode. You must commit the `Import` proposal.
- Mutating `args.drawings` entries in place instead of returning new objects.
- Looking for `exportDrawings()` or `importDrawings()` (or `exportJson`) on the chart ref. `IStockChart` only has `export` (image/PDF) and `print`.

## See also

- [Drawing tool overview](../drawing-tool.md)
- [Model and helper API](model-and-helpers.md)
- [Tool catalog](tool-catalog.md)
- [Keyboard navigation](../keyboard-navigation.md)
