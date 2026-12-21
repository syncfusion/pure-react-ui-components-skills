# Drawing Tool Reference

Use the drawing tool to let users draw trend lines, Fibonacci levels, shapes, annotations, patterns and measurements on top of a StockChart. Inside a StockChart you configure it with `StockChartDrawingToolSettings`. The same engine is also exported as standalone `DrawingTool`, `DrawingToolbar` and `DrawingIcon` components and as a set of pure model helpers.

Drawings store anchors in data coordinates (`x` is epoch milliseconds on a DateTime axis, `y` is a price), never pixels. They therefore follow the chart when it is zoomed, panned or resized.

## Minimal setup

`StockChartDrawingToolSettings` is a declarative child of `StockChart`. The palette is rendered at the left of the chart area (vertical orientation).

```tsx
import {
  StockChart,
  StockChartSeries,
  StockChartSeriesCollection,
  StockChartDrawingToolSettings,
} from '@syncfusion/react-stockchart';

interface Row { date: Date; open: number; high: number; low: number; close: number; volume: number; }

const data: Row[] = Array.from({ length: 60 }, (_: unknown, i: number): Row => ({
  date: new Date(Date.UTC(2025, 3, i + 1)),
  open: 80 + i, high: 87 + i, low: 76 + i, close: 83 + i, volume: 1200 + i * 40,
}));

export default function App() {
  return (
    <StockChart height="520px">
      <StockChartSeriesCollection>
        <StockChartSeries
          name="Price" type="Candle" dataSource={data}
          xField="date" open="open" high="high" low="low" close="close" volume="volume"
        />
      </StockChartSeriesCollection>
      <StockChartDrawingToolSettings enable={true} />
    </StockChart>
  );
}
```

`enable` defaults to `true` (from `DRAWING_DEFAULTS`). When the settings child is omitted the drawing config still resolves to its defaults, so the palette is shown unless you set `enable={false}`.

## StockChartDrawingToolSettings props

Defaults below come from the `@default` tags in `StockChartDrawingToolSettingsProps` and from `DRAWING_DEFAULTS` in `base/default-properties.tsx`.

| Prop | Type | Default | Notes |
| --- | --- | --- | --- |
| `enable` | `boolean` | `true` | Renders the drawing palette and allows interaction. `false` removes the palette. |
| `drawings` | `StockChartDrawingInput[]` | `[]` unless restored from persistence | Presence of this prop makes the collection controlled. See [persistence-and-state.md](drawing-tool/persistence-and-state.md). Accepts current and Phase 1 (v1) drawings. |
| `activeTool` | `StockChartDrawingToolType` | `'Select'` | `'Select'`, `'Pan'` or any drawing type. Changing the prop activates that tool. |
| `tools` | `StockChartDrawingToolType[]` | all registered tools | Tools shown in the palette. `[]` shows none. Invalid or duplicate values are ignored. |
| `allowSelection` | `boolean` | `true` | Users can select drawings. |
| `allowEditing` | `boolean` | `true` | Users can move anchors and change properties. |
| `allowDelete` | `boolean` | `true` | Users can remove drawings. Also passed to the palette. |
| `magnet` | `'None' \| 'Weak' \| 'Strong'` | `'None'` | Magnet mode while placing and editing anchors. `Ctrl` or `Cmd` toggles it temporarily. |
| `snapTarget` | `'OHLC' \| 'Open' \| 'High' \| 'Low' \| 'Close'` | `'OHLC'` | Price snapped to. `OHLC` snaps to the nearest of the four. |
| `snapToIndicators` | `boolean` | `true` | Anchors can snap to rendered indicator values. |
| `snapToTime` | `boolean` | `true` | Anchors align to data-point times. |
| `snapThreshold` | `number` | `12` | Capture distance in pixels for the weak magnet. |
| `stayInDrawingMode` | `boolean` | `false` | Keeps the creation tool active after a drawing completes. |
| `showManager` | `boolean` | `false` | Opens the drawing manager panel next to the palette. |
| `historyLimit` | `number` | `100` | Maximum undo and redo entries. |
| `templates` | `StockChartDrawingTemplate[]` | `[]` | Style presets. A template named `Default` is applied to new drawings of its type. |
| `persistence` | `StockChartDrawingPersistence` | not set (disabled) | See [persistence-and-state.md](drawing-tool/persistence-and-state.md). |

Not available on `StockChartDrawingToolSettings`: toolbar orientation, toolbar position, locale and RTL. Locale and RTL follow the `StockChart` root (`locale`, `enableRtl`). The StockChart always uses the default (vertical) palette orientation. Use the standalone `DrawingToolbar` if you need `orientation="Horizontal"`.

## Tools in the palette

`StockChartDrawingToolType` is `'Select' | 'Pan' | StockChartDrawingType`. The palette is built from `tools` (or all tools), grouped in this order: Cursor, Lines, GannFibonacci, Shapes, Annotations, Patterns, Measurement. Groups with several tools open a flyout menu. See [drawing-tool/tool-catalog.md](drawing-tool/tool-catalog.md) for every type.

```tsx
// Only cursors, trend lines and Fibonacci retracement.
<StockChartDrawingToolSettings
  tools={['Select', 'Pan', 'TrendLine', 'HorizontalLine', 'FibRetracement']}
  activeTool="TrendLine"
/>
```

Besides the tool buttons, the palette has these actions: magnet cycle (`None`, `Weak`, `Strong`), stay in drawing mode, lock all, hide all, drawing manager, undo, redo and remove all. Lock all, hide all and remove all raise `drawingChange` or `drawingRemove` proposals like any other change.

## Select and Pan modes

| Tool | Behavior |
| --- | --- |
| `Select` | Select, move and edit drawings. Dragging empty plot area pans the chart. |
| `Pan` | Dragging the plot pans the chart. |

Chart panning by drag is applied only while the active tool is `Select` or `Pan` (see `useChartGestures`). While a creation tool is active, pointer input places anchors instead. `Escape` during creation cancels the drawing and returns to `Select`.

## Magnet and snapping

```tsx
<StockChartDrawingToolSettings
  magnet="Weak"
  snapTarget="Close"
  snapToIndicators={false}
  snapToTime={true}
  snapThreshold={16}
/>
```

- `Strong` snaps every anchor to the nearest bar and to the nearest candidate price.
- `Weak` snaps only when the pointer is within `snapThreshold` pixels of a candidate.
- Holding `Ctrl` or `Cmd` while placing toggles the magnet: `None` becomes `Strong`, `Weak` and `Strong` become `None` (`effectiveMagnet`).
- With `magnet="None"` the X value still aligns to the nearest bar when `snapToTime` is true and the pointer is inside the data range.

The pure function is exported as `snapPoint`; see [drawing-tool/model-and-helpers.md](drawing-tool/model-and-helpers.md).

## Controlled drawings and events

```tsx
import { useState } from 'react';
import {
  StockChart,
  StockChartDrawingToolSettings,
  createDrawing,
  type StockChartDrawing,
  type StockChartDrawingEvent,
} from '@syncfusion/react-stockchart';

const initial: StockChartDrawing[] = [
  createDrawing('HorizontalLine', [{ x: Date.UTC(2025, 3, 20), y: 100 }], { id: 'support', paneId: 'main' }),
];

export default function Controlled() {
  const [drawings, setDrawings] = useState<StockChartDrawing[]>(initial);
  const commit = (args: StockChartDrawingEvent): void => setDrawings(args.drawings);
  return (
    <StockChart
      drawingChange={commit}
      drawingComplete={commit}
      drawingRemove={commit}
    >
      {/* series omitted for brevity */}
      <StockChartDrawingToolSettings drawings={drawings} />
    </StockChart>
  );
}
```

Events are root `StockChart` props (not props of the settings child). Each receives `StockChartDrawingEvent`.

| Event prop | Raised when |
| --- | --- |
| `drawingStart` | Creation starts. Can be cancelled. |
| `drawingChange` | A drawing is edited, moved, styled, locked, grouped, reordered, imported, undone or redone. |
| `drawingComplete` | Creation completes. |
| `drawingSelect` | The selection changes. |
| `drawingRemove` | A drawing is removed or all are cleared. |

`StockChartDrawingEvent` members: `name`, `cancel` (set `true` to reject), `action` (`StockChartDrawingAction`), `drawing` (primary drawing or `null`), `affected`, `drawings` (the proposed collection after the change) and `selectedIds`.

`StockChartDrawingAction` values: `Create`, `Move`, `Edit`, `Style`, `Text`, `Remove`, `Clone`, `Layer`, `Lock`, `Visibility`, `Group`, `Import`, `Template`, `Undo`, `Redo`, `Clear`.

Details of controlled versus uncontrolled behavior, history and persistence are in [drawing-tool/persistence-and-state.md](drawing-tool/persistence-and-state.md).

## Standalone components

The drawing engine is exported without StockChart. All three components come from `@syncfusion/react-stockchart`.

### DrawingTool

A controlled overlay. The host owns drawings, the active tool, the selection and the history; the component proposes changes through events. It renders nothing when `panes` is empty.

| Prop | Type | Notes |
| --- | --- | --- |
| `drawings` | `StockChartDrawing[]` | Required. Drawings to render. |
| `activeTool` | `DrawingToolType` | Required. |
| `selectedIds` | `string[]` | Required. |
| `panes` | `DrawingPane[]` | Required. Each pane has `id`, `scale` (`DrawingScale`), `bars` and `indicators`. The first pane is the default. |
| `snap` | `Partial<DrawingSnapSettings>` | `magnet`, `target`, `toIndicators`, `toTime`, `threshold`. Defaults: `DEFAULT_SNAP`. |
| `stayInDrawingMode`, `allowSelection`, `allowEditing`, `allowDelete`, `enableRtl` | `boolean` | Same meaning as the settings props. |
| `colors` | `Partial<DrawingColors>` | Theme colors. Defaults: `DEFAULT_DRAWING_COLORS`. |
| `formatter` | `Partial<DrawingFormatter>` | Label formatting. `createFormatter(locale)` builds the default. |
| `templates` | `StockChartDrawingTemplate[]` | Saved templates. |
| `locale`, `id`, `className`, `style` | | Misc. |
| `canUndo`, `canRedo`, `managerOpen` | `boolean` | Host-owned state for the toolbar and manager. |
| `onDrawingStart`, `onDrawingChange`, `onDrawingComplete`, `onDrawingSelect`, `onDrawingRemove` | `(args: StockChartDrawingEvent) => void` | The host commits `args.drawings` unless it sets `args.cancel`. |
| `onActiveToolChange` | `(tool: DrawingToolType) => void` | |
| `onTemplatesChange` | `(templates) => void` | |
| `onUndo`, `onRedo` | `() => void` | |
| `onManagerOpenChange` | `(open: boolean) => void` | |
| `onPan` | `(deltaPixels: number) => void` | Called while the Pan tool drags. |

Ref (`DrawingToolRef`): `element`, `getExportSource()` (the SVG element) and `cancel()` (cancels an in-progress creation).

The standalone component uses `on*` prop names. The StockChart root uses un-prefixed names (`drawingChange`). Do not mix them.

### DrawingToolbar

The palette alone. Required props: `tools`, `activeTool`, `hasSelection`, `hasDrawings`, `magnet`, `stayInDrawingMode`, `allLocked`, `allHidden`, `managerOpen`, `onToolChange`, `onMagnetChange`, `onStayInDrawingModeChange`, `onLockAll`, `onHideAll`, `onClearAll`, `onManagerToggle`. Optional: `id`, `className`, `style`, `allowDelete`, `orientation` (`'Vertical'` default or `'Horizontal'`), `enableRtl`, `canUndo`, `canRedo`, `onUndo`, `onRedo`.

```tsx
import { useState } from 'react';
import {
  DrawingToolbar,
  ALL_DRAWING_TOOLS,
  type DrawingToolType,
  type MagnetMode,
} from '@syncfusion/react-stockchart';

export default function Palette() {
  const [tool, setTool] = useState<DrawingToolType>('Select');
  const [magnet, setMagnet] = useState<MagnetMode>('None');
  const [stay, setStay] = useState<boolean>(false);
  return (
    <DrawingToolbar
      orientation="Horizontal"
      tools={ALL_DRAWING_TOOLS}
      activeTool={tool}
      hasSelection={false}
      hasDrawings={false}
      magnet={magnet}
      stayInDrawingMode={stay}
      allLocked={false}
      allHidden={false}
      managerOpen={false}
      onToolChange={setTool}
      onMagnetChange={setMagnet}
      onStayInDrawingModeChange={setStay}
      onLockAll={() => undefined}
      onHideAll={() => undefined}
      onClearAll={() => undefined}
      onManagerToggle={() => undefined}
    />
  );
}
```

### DrawingIcon

Inline 18 px SVG icon of a tool or toolbar action. `name` is a `DrawingToolType` or a toolbar action key. Use `<DrawingIcon name="TrendLine" />`.

## Registry exports

`ALL_DRAWING_TOOLS`, `ALL_DRAWING_TYPES`, `DRAWING_GROUPS`, `DRAWING_GROUP_LABELS`, `TOOLS`, `getTool`, `isDrawingType`, `toolInfo` and `toolLabel` describe the catalog at run time. Example: filter the palette to one group.

```tsx
import { ALL_DRAWING_TYPES, toolInfo, type DrawingToolType } from '@syncfusion/react-stockchart';

const fibTools: DrawingToolType[] = ALL_DRAWING_TYPES.filter(
  (type) => toolInfo(type)?.group === 'GannFibonacci',
);
```

## Common mistakes

- Using `on*` event names on `StockChart` (`onDrawingChange`). The root props are `drawingStart`, `drawingChange`, `drawingComplete`, `drawingSelect` and `drawingRemove`.
- Passing `drawings` and never applying `args.drawings` in the events. A controlled collection does not update on its own.
- Expecting `Icon`, `Sticker` or `Emoji` tools. They appear in the parameter maps but are not registered and are not part of `DrawingType`.
- Creating drawings with pixel anchors. Anchors are data coordinates.
- Using a `paneId` other than `'main'` for the price pane.
- Expecting toolbar orientation, position or a drawing-specific locale on the settings child. Not supported there.

## See also

- [Tool catalog](drawing-tool/tool-catalog.md)
- [Model and helper API](drawing-tool/model-and-helpers.md)
- [Persistence and state](drawing-tool/persistence-and-state.md)
- [Keyboard navigation](keyboard-navigation.md)
