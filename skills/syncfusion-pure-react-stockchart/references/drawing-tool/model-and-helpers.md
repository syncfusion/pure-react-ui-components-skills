# Drawing Model and Helper API

The drawing tool exports a set of pure functions for creating, validating, serializing, laying out and editing drawings without rendering anything. Use them to seed a controlled `drawings` collection, build your own toolbar actions, import or export JSON, or compute Fibonacci, regression, position and volume-profile values. Everything here is imported from `@syncfusion/react-stockchart`.

All helpers are immutable: they return new drawings or arrays and never mutate their inputs.

## The drawing model

```ts
interface DrawingOf<T extends DrawingType> {
  id: string;
  type: T;
  version: 2;                       // DRAWING_VERSION
  paneId: string;                   // 'main' for the price pane
  anchors: StockChartDrawingPoint[]; // { x, y } in data coordinates
  params: DrawingParamsMap[T];
  style: DrawingStyleMap[T];
  locked: boolean;                  // selectable but not editable
  visible: boolean;                 // hidden drawings are kept, not rendered
  zIndex: number;                   // larger paints on top
  groupId: string | null;
  name: string;                     // shown in the drawing manager
}
type StockChartDrawing = { [K in DrawingType]: DrawingOf<K> }[DrawingType];
type StockChartDrawingInput = StockChartDrawing | StockChartDrawingV1;
```

`StockChartDrawingPoint` is `{ x: number; y: number }`. `x` is epoch milliseconds on a DateTime axis. `StockChartDrawingV1` is the Phase 1 format (`startX`, `startY`, `endX`, `endY`) accepted on input and migrated. Only seven types exist in v1: `TrendLine`, `Ray`, `HorizontalLine`, `VerticalLine`, `Rectangle`, `Ellipse`, `Text`.

## Creating and normalizing

| Function | Signature | Notes |
| --- | --- | --- |
| `createDrawing` | `(type: DrawingType, anchors: StockChartDrawingPoint[], options?: CreateDrawingOptions) => StockChartDrawing` | Fills `params` and `style` from the tool defaults. Anchors are copied. Defaults: `paneId 'main'`, `zIndex 0`, `name` = tool label, `locked false`, `visible true`. |
| `createId` | `(prefix?: string) => string` | Unique id. Default prefix `'drawing'`. |
| `normalizeDrawing` | `(value: unknown, colors?: DrawingColors) => StockChartDrawing \| null` | Migrates v1, fills missing members with defaults, returns `null` for anything that is not a drawing. |
| `normalizeDrawings` | `(list: unknown, colors?: DrawingColors) => StockChartDrawing[]` | Drops invalid entries and duplicate ids. Returns `[]` for a non-array. |
| `migrateV1` | `(old: StockChartDrawingV1, colors?: DrawingColors) => StockChartDrawing \| null` | `null` for an unknown type. |

`CreateDrawingOptions`: `id`, `paneId`, `colors` (`DrawingColors`), `template` (applied only when `template.type === type`), `zIndex`, `name`.

```tsx
import {
  createDrawing,
  normalizeDrawings,
  type StockChartDrawing,
} from '@syncfusion/react-stockchart';

const trend: StockChartDrawing = createDrawing(
  'TrendLine',
  [{ x: Date.UTC(2025, 3, 2), y: 84 }, { x: Date.UTC(2025, 3, 20), y: 101 }],
  { id: 'trend-1', name: 'Uptrend' },
);

// Accepts legacy v1 drawings and unknown input.
const safe: StockChartDrawing[] = normalizeDrawings([
  trend,
  { id: 'old', type: 'Ray', paneId: 'main', startX: 1, startY: 2, endX: 3, endY: 4 },
  { nonsense: true },
]);
// safe has 2 entries.
```

Default colors come from `DEFAULT_DRAWING_COLORS` (`stroke '#2962ff'`, `selection '#2962ff'`, `handleFill '#ffffff'`, `text '#131722'`, `fill '#2962ff'`, `positive '#089981'`, `negative '#f23645'`, `surface '#ffffff'`).

## Serialization

| Function | Signature | Notes |
| --- | --- | --- |
| `DRAWING_FORMAT` | `'syncfusion-stockchart-drawings'` | Document format id. |
| `DRAWING_VERSION` | `2` | Current model version. |
| `serializeDrawings` | `(drawings: StockChartDrawing[], templates?: StockChartDrawingTemplate[]) => string` | JSON of `{ format, version, drawings, templates }`. |
| `parseDrawings` | `(json: string, colors?: DrawingColors) => ParsedDrawings` | Accepts a document or a bare array (current or v1). |

`ParsedDrawings`: `{ drawings, templates, rejected: number, error: string | null }`. `error` is `'Invalid JSON'` or `'Not a drawing document'`; otherwise `null`.

```ts
import { parseDrawings, serializeDrawings } from '@syncfusion/react-stockchart';

const json: string = serializeDrawings(drawings, templates);
const result = parseDrawings(json);
if (result.error === null) {
  console.log(result.drawings.length, 'accepted,', result.rejected, 'rejected');
}
```

## Templates and style edits

| Function | Signature | Notes |
| --- | --- | --- |
| `createTemplate` | `(drawing: StockChartDrawing, name: string) => StockChartDrawingTemplate` | Deep-copies `params` and `style`. |
| `applyTemplate` | `(drawing: StockChartDrawing, template: StockChartDrawingTemplate) => StockChartDrawing` | Returns the drawing unchanged when `template.type` differs. |
| `primaryColor` | `(drawing) => string` | Color the quick color picker edits. |
| `recolor` | `(drawing, color: string) => StockChartDrawing` | Replaces the primary color across the style. |
| `primaryStroke` | `(drawing) => DrawingStroke \| null` | |
| `patchPrimaryStroke` | `(drawing, patch: Partial<DrawingStroke>) => StockChartDrawing` | |
| `drawingText` | `(drawing) => string \| null` | `null` for tools without a `text` param. |
| `setDrawingText` | `(drawing, value: string) => StockChartDrawing` | Unchanged for tools without text. |
| `setDrawingValue` | `(drawing, root: 'params' \| 'style', path: string[], value: unknown) => StockChartDrawing` | Nested update by path. Numeric path segments index arrays. |

```tsx
import {
  applyTemplate,
  createDrawing,
  createTemplate,
  patchPrimaryStroke,
  setDrawingValue,
} from '@syncfusion/react-stockchart';

const a = createDrawing('FibRetracement', [{ x: 1, y: 100 }, { x: 2, y: 80 }]);
const styled = patchPrimaryStroke(a, { width: 3, dash: 'Dashed' });
const hidden618 = setDrawingValue(styled, 'params', ['levels', '4', 'visible'], false);
const template = createTemplate(hidden618, 'Default'); // 'Default' templates apply to new drawings of the type
const b = applyTemplate(createDrawing('FibRetracement', [{ x: 3, y: 90 }, { x: 4, y: 70 }]), template);
```

## Commands (selection operations)

All take the full collection and the target ids and return a new collection.

| Function | Signature | Notes |
| --- | --- | --- |
| `updateDrawings` | `(drawings, ids: string[], change: (d) => StockChartDrawing) => StockChartDrawing[]` | |
| `removeDrawings` | `(drawings, ids: string[]) => StockChartDrawing[]` | |
| `cloneDrawings` | `(drawings, ids, shift: (p, d) => StockChartDrawingPoint) => { drawings, clones }` | Clones get new ids and top z-indexes, `locked: false`. Group ids are remapped consistently. |
| `reorderDrawings` | `(drawings, ids, command: LayerCommand) => StockChartDrawing[]` | `LayerCommand`: `'BringToFront' \| 'SendToBack' \| 'BringForward' \| 'SendBackward'`. Z-indexes are renumbered from 0. |
| `groupDrawings` | `(drawings, ids) => StockChartDrawing[]` | Needs at least two ids, otherwise returns the input unchanged. |
| `ungroupDrawings` | `(drawings, ids) => StockChartDrawing[]` | Sets `groupId` to `null`. |
| `expandGroups` | `(drawings, ids) => string[]` | Adds the members of every selected group. |

```tsx
import {
  cloneDrawings,
  groupDrawings,
  removeDrawings,
  reorderDrawings,
  type StockChartDrawing,
} from '@syncfusion/react-stockchart';

declare const drawings: StockChartDrawing[];

const grouped = groupDrawings(drawings, ['a', 'b']);
const front = reorderDrawings(grouped, ['a'], 'BringToFront');
const { drawings: withCopy } = cloneDrawings(front, ['a'], (p) => ({ x: p.x + 86_400_000, y: p.y }));
const trimmed = removeDrawings(withCopy, ['b']);
```

## History helpers

A generic undo and redo store of snapshots.

| Function | Signature |
| --- | --- |
| `createHistory` | `<T>() => History<T>` (`{ past: T[]; future: T[] }`) |
| `pushHistory` | `<T>(history, previous: T, limit: number) => History<T>`. Records the state before a change, clears `future`, keeps at most `max(1, limit)` entries. |
| `undoHistory` | `<T>(history, current: T) => { history; value: T } \| null`. `null` when `past` is empty. |
| `redoHistory` | `<T>(history, current: T) => { history; value: T } \| null`. `null` when `future` is empty. |

```ts
import {
  createHistory, pushHistory, undoHistory, redoHistory,
  type History, type StockChartDrawing,
} from '@syncfusion/react-stockchart';

let history: History<StockChartDrawing[]> = createHistory<StockChartDrawing[]>();
let current: StockChartDrawing[] = [];

function commit(next: StockChartDrawing[]): void {
  history = pushHistory(history, current, 100);
  current = next;
}
function undo(): void {
  const r = undoHistory(history, current);
  if (r) { history = r.history; current = r.value; }
}
function redo(): void {
  const r = redoHistory(history, current);
  if (r) { history = r.history; current = r.value; }
}
```

## Snapping

```ts
snapPoint(px: number, py: number, pane: DrawingPane, settings: DrawingSnapSettings, modifier: boolean): SnapResult
nearestBarIndex(bars: DrawingBar[], x: number): number   // -1 without bars
effectiveMagnet(mode: MagnetMode, modifier: boolean): MagnetMode
```

`px` and `py` are overlay pixels. `settings` is `DrawingSnapSettings` (`magnet`, `target`, `toIndicators`, `toTime`, `threshold`); `DEFAULT_SNAP` is `{ magnet: 'None', target: 'OHLC', toIndicators: true, toTime: true, threshold: 12 }`. `SnapResult` is `{ point, snapped, target }` where `target` is `'Open'`, `'High'`, `'Low'`, `'Close'`, an indicator name or `null`. `modifier` is the `Ctrl` or `Cmd` state: it turns `None` into `Strong` and `Weak` or `Strong` into `None`.

## Layout and hit testing

These need a `DrawingPane` (`id`, `scale: DrawingScale`, `bars`, `indicators`), a `DrawingFormatter` (`createFormatter(locale?)`) and `DrawingColors`.

| Function | Signature | Notes |
| --- | --- | --- |
| `layoutDrawing` | `(drawing, panes: DrawingPane[], formatter, colors) => DrawingLayout \| null` | `null` when the pane is missing, there are no anchors or a pixel is not finite. |
| `layoutDrawings` | `(drawings, panes, formatter, colors) => DrawingLayout[]` | Visible drawings only, bottom first (by `zIndex`). |
| `hitTest` | `(layouts: DrawingLayout[], point: PixelPoint, tolerance: number) => DrawingHit \| null` | Topmost hit. `PixelPoint` is `{ x: number; y: number }` (the type is not exported; pass an object literal). |
| `translateDrawing` | `(drawing, pane, dx, dy, indexes?: number[] \| null) => StockChartDrawing` | Moves anchors by pixel offsets. `indexes` moves only some anchors. |
| `moveAnchor` | `(drawing, index: number, value: StockChartDrawingPoint) => StockChartDrawing` | Applies the tool's constraints. |

`DrawingScale` has `plot` (`DrawingRect`) and `toPixelX`, `toValueX`, `toPixelY`, `toValueY`. `DrawingLayout` has `drawing`, `tool`, `pane`, `points`, `primitives`, `bounds`. `DrawingHit` is `{ layout, part }`.

```ts
import {
  createFormatter, DEFAULT_DRAWING_COLORS, hitTest, layoutDrawings,
  type DrawingPane, type StockChartDrawing,
} from '@syncfusion/react-stockchart';

declare const drawings: StockChartDrawing[];
declare const pane: DrawingPane;

const layouts = layoutDrawings(drawings, [pane], createFormatter('en-US'), DEFAULT_DRAWING_COLORS);
const hit = hitTest(layouts, { x: 120, y: 80 }, 6);
console.log(hit?.layout.drawing.id, hit?.part);
```

## Registry helpers

| Export | Notes |
| --- | --- |
| `ALL_DRAWING_TYPES` | `DrawingType[]` in palette order. |
| `ALL_DRAWING_TOOLS` | `['Select', 'Pan', ...ALL_DRAWING_TYPES]`. |
| `DRAWING_GROUPS`, `DRAWING_GROUP_LABELS` | Group order and display names (`Map<DrawingGroup, string>`). |
| `TOOLS` | `RegisteredTool[]`. |
| `getTool(type)` | `RegisteredTool` (`type`, `group`, `label`, `icon`, `anchors`, `mode`, `screen`, `clicks`, `createParams`, `createStyle`, `build`, `complete`, `dragAnchors`, `constrain`). |
| `isDrawingType(value: unknown)` | Type guard. |
| `toolInfo(tool)` | `{ type, group, label } \| null` (`null` for `Select` and `Pan`). |
| `toolLabel(tool)` | Display label. |
| `createFormatter(locale?)` | `DrawingFormatter`. |
| `DEFAULT_DRAWING_COLORS`, `DEFAULT_SNAP`, `FIB_RATIOS` | `FIB_RATIOS` is `[0, 0.236, 0.382, 0.5, 0.618, 0.786, 1, 1.618, 2.618, 3.618, 4.236]`. |

## Fibonacci helpers

```ts
retracementPrices(a: StockChartDrawingPoint, b: StockChartDrawingPoint, list: DrawingLevel[], reverse: boolean): LevelValue[]
extensionPrices(a, b, c: StockChartDrawingPoint, list: DrawingLevel[], reverse: boolean): LevelValue[]
spiralPoints(a: PixelPoint, b: PixelPoint, clockwise: boolean, turns: number): PixelPoint[]
```

`LevelValue` is `{ level: DrawingLevel; price: number }`. Retracement level 0 is at the second anchor and level 1 at the first (`reverse` swaps them). Extension projects the A to B move from C. `LevelValue` and `PixelPoint` are not re-exported from the package index; use `ReturnType<typeof retracementPrices>` if you need the type, and pass `spiralPoints` plain `{ x, y }` objects.

```ts
import { retracementPrices, FIB_RATIOS, type DrawingLevel } from '@syncfusion/react-stockchart';

const levels: DrawingLevel[] = FIB_RATIOS.slice(0, 7).map((value) => ({ value, color: '#787b86', visible: true }));
const prices = retracementPrices({ x: 1, y: 120 }, { x: 2, y: 90 }, levels, false);
prices.forEach((p) => console.log(p.level.value, p.price));
```

## Regression helper

```ts
regression(bars: DrawingBar[], x1: number, x2: number, source: 'Close' | 'Open' | 'High' | 'Low' | 'HL2'): RegressionResult | null
```

Least squares of the chosen bar value against bar index for bars between `x1` and `x2`. Returns `null` with fewer than two bars. `RegressionResult` has `start` and `end` (fitted values at the first and last bar), `startX` and `endX` (their times), `deviation` (standard deviation of the residuals), `pearson` (correlation coefficient) and `count` (bars).

## Position helpers

```ts
positionStats(long: boolean, anchors: StockChartDrawingPoint[], p: PositionParams): PositionStats
positionOutcome(long: boolean, anchors: StockChartDrawingPoint[], bars: DrawingBar[]): 'Target' | 'Stop' | 'Open' | 'Pending'
```

`anchors` are entry, target and stop. `PositionStats` has `entry`, `target`, `stop`, `reward`, `risk`, `ratio`, `quantity`, `targetPercent`, `stopPercent`, `targetAmount`, `stopAmount`. `positionOutcome` evaluates the bars after the entry.

```ts
import { positionStats, createDrawing } from '@syncfusion/react-stockchart';

const long = createDrawing('LongPosition', [{ x: 1, y: 100 }, { x: 2, y: 110 }, { x: 2, y: 95 }]);
if (long.type === 'LongPosition') {
  const stats = positionStats(true, long.anchors, long.params);
  console.log(stats.ratio, stats.quantity);
}
```

## Volume profile helpers

```ts
volumeProfile(bars: DrawingBar[], x1: number, x2: number, rowCount: number, valueAreaPercent: number): VolumeProfile | null
ghostBars(d: DrawingOf<'GhostFeed'>, interval: number): DrawingBar[]
```

`VolumeProfile`: `rows` (each `{ low, high, up, down }`), `poc` (index of the point-of-control row), `valueArea` (inclusive `[from, to]` row indexes) and `total`. Each bar's volume is spread across the rows its range covers. Returns `null` when no bars fall in the range.

## Pattern and annotation helpers

- `harmonicRatios(type, anchors)`: leg ratios of `XABCDPattern`, `CypherPattern`, `ABCDPattern` or `ThreeDrives`.
- `elliottLabel(label: string, degree: ElliottDegree): string`: formats a wave label for a degree.
- `calloutBody(p: CalloutParams, at: PixelPoint, font, padding: number): DrawingRect`: body rectangle of a callout in pixels.

## Common mistakes

- Mutating a drawing and passing the same array back to a controlled `drawings` prop. Create new objects (the helpers already do).
- Calling `groupDrawings` with one id. It returns the input unchanged.
- Passing pixel positions to `createDrawing`. Anchors are data coordinates.
- Expecting `parseDrawings` to throw. It returns `error` instead.
- Assuming `applyTemplate` converts types. It returns the drawing unchanged when types differ.

## See also

- [Drawing tool overview](../drawing-tool.md)
- [Tool catalog](tool-catalog.md)
- [Persistence and state](persistence-and-state.md)
