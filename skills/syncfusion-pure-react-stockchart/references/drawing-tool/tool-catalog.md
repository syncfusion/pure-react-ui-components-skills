# Drawing Tool Catalog

This file lists every drawing type of `@syncfusion/react-stockchart`, grouped as in the palette (`DRAWING_GROUPS`), with the number of anchors each tool needs, how it is created and its key `params`. The data comes from `src/drawing-tool/tools/*.ts` (registry) and `DrawingParamsMap` in `base/interfaces.ts`.

The catalog has 82 drawing types plus the two cursors `Select` and `Pan`. `StockChartDrawingType` (used by `StockChartDrawingToolSettings.tools` and `activeTool`) lists the same 82 types. Use `ALL_DRAWING_TYPES` for the run-time list.

## Groups

`DRAWING_GROUPS` order: `Cursor`, `Lines`, `GannFibonacci`, `Shapes`, `Annotations`, `Patterns`, `Measurement`. `DRAWING_GROUP_LABELS` maps them to display names.

| Group | Label | Types |
| --- | --- | --- |
| `Cursor` | Cursors | `Select`, `Pan` |
| `Lines` | Trend Line Tools | 13 |
| `GannFibonacci` | Gann and Fibonacci Tools | 19 |
| `Shapes` | Geometric Shapes | 12 |
| `Annotations` | Annotation Tools | 14 |
| `Patterns` | Patterns | 14 |
| `Measurement` | Prediction and Measurement Tools | 10 |

## Creation modes

| Mode | How the user creates it |
| --- | --- |
| `drag` | Press, drag and release, or two clicks. |
| `click` | One click per anchor. |
| `freehand` | Press and draw. |
| `multi` | Click each anchor, finish with a double click or `Enter`. |

Some tools need more anchors than clicks. `clicks` is the number of clicks that create them and the tool completes the remaining anchors itself (`complete`). When `clicks` is not listed below it equals the anchor count (or 2 for `drag`).

`screen` tools (`AnchoredText`, `AnchoredNote`) store anchors as plot fractions (0 to 1) so they stay fixed on screen. All other tools store data coordinates.

## Lines

| Type | Label | Anchors | Mode | Key params |
| --- | --- | --- | --- | --- |
| `TrendLine` | Trend Line | 2 | drag | `text`, `textAlign`, `textPosition`, `extendLeft`, `extendRight`, `showMidpoint`, `showPriceChange`, `showPercentChange`, `showBarsRange`, `showDateRange`, `showAngle`, `showEndpointLabels` |
| `Ray` | Ray | 2 | drag | `text`, `textAlign`, `reverse`, `showOriginMarker`, `showAngle`, `showChange` |
| `InfoLine` | Info Line | 2 | drag | Same as `TrendLine` |
| `ExtendedLine` | Extended Line | 2 | drag | Same as `TrendLine` |
| `TrendAngle` | Trend Angle | 2 | drag | `text`, `showAngle`, `showChange`, `arcRadius` |
| `HorizontalLine` | Horizontal Line | 1 | click | `text`, `textAlign`, `textPosition`, `showTitle`, `showPriceLabel`, `labelSide`, `format` |
| `HorizontalRay` | Horizontal Ray | 1 | click | Horizontal line params plus `direction` (`'Left' \| 'Right'`) |
| `CrossLine` | Cross Line | 1 | click | `showPriceLabel`, `showTimeLabel`, `format` |
| `VerticalLine` | Vertical Line | 1 | click | `text`, `textOrientation`, `showTimeLabel`, `extendAllPanes`, `dateFormat` |
| `ParallelChannel` | Parallel Channel | 3 | click | `text`, `extendLeft`, `extendRight`, `showMiddleLine`, `showBackground` |
| `RegressionTrend` | Regression Trend | 2 | drag | `deviation`, `source`, `showUpper`, `showLower`, `showPearson`, `extendRight`, `showBackground` |
| `FlatTopBottom` | Flat Top/Bottom | 3 | click | Channel params |
| `DisjointChannel` | Disjoint Channel | 3 | click | Channel params |

`RegressionTrend` is computed from the bars between the two anchors (`regression` helper). `source` is `'Close' | 'Open' | 'High' | 'Low' | 'HL2'`; the default `deviation` is `2` and the default `source` is `'Close'`.

## Gann and Fibonacci

Level-based tools use `DrawingLevel[]` (`value`, `color`, `visible`). Their style type is `LevelsStyle` (`trend`, `level`, `fill`, `text`, `interaction`).

| Type | Label | Anchors | Mode | Key params |
| --- | --- | --- | --- | --- |
| `FibRetracement` | Fib Retracement | 2 | drag | `levels`, `reverse`, `showPrices`, `showLevels`, `extendLeft`, `extendRight`, `labelSide`, `showBackground`, `showTrendLine` |
| `FibExtension` | Trend-Based Fib Extension | 3 | click | Fib levels params (default levels 0, 0.618, 1, 1.618, 2.618) |
| `FibChannel` | Fib Channel | 3 | click | Fib levels params (default levels 0, 0.382, 0.618, 1; `labelSide: 'Right'`) |
| `FibTimeZone` | Fib Time Zone | 2 | drag | `levels`, `showLabels` (default 0, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89) |
| `FibTrendTime` | Trend-Based Fib Time | 3 | click | `levels`, `showLabels` (default 0, 0.382, 0.5, 0.618, 1, 1.382, 1.618, 2, 2.618) |
| `FibSpeedFan` | Fib Speed Resistance Fan | 2 | drag | `priceLevels`, `timeLevels`, `showGrid`, `showBackground`, `showLabels`, `reverse` |
| `FibCircles` | Fib Circles | 2 | drag | `levels`, `showLabels`, `showBackground`, `fullCircles` (default `true`) |
| `FibSpeedArcs` | Fib Speed Resistance Arcs | 2 | drag | Arc params |
| `FibWedge` | Fib Wedge | 3 | click | Arc params |
| `FibSpiral` | Fib Spiral | 2 | drag | `clockwise` (default `true`), `turns` (default `4`) |
| `Pitchfork` | Pitchfork | 3 | click | `levels`, `showBackground`, `extendLines` |
| `SchiffPitchfork` | Schiff Pitchfork | 3 | click | Pitchfork params |
| `ModifiedSchiffPitchfork` | Modified Schiff Pitchfork | 3 | click | Pitchfork params |
| `InsidePitchfork` | Inside Pitchfork | 3 | click | Pitchfork params |
| `Pitchfan` | Pitchfan | 3 | click | Pitchfork params |
| `GannBox` | Gann Box | 2 | drag | `priceLevels`, `timeLevels`, `showAngles`, `showBackground`, `showLabels` |
| `GannSquare` | Gann Square | 2 | drag | `levels`, `showArcs`, `showFan`, `showBackground`, `bars`, `pricePerBar` |
| `GannSquareFixed` | Gann Square Fixed | 1 | click | Gann square params. `bars` and `pricePerBar` set the fixed size. The tool completes the second anchor. |
| `GannFan` | Gann Fan | 2 | drag | `angles` (`GannAngle[]`: `price`, `time`, `color`, `visible`), `showLabels`, `showBackground` |

Fibonacci helpers: `retracementPrices`, `extensionPrices`, `spiralPoints`, and the `FIB_RATIOS` constant. See [model-and-helpers.md](model-and-helpers.md).

## Shapes

Shape style type is `ShapeStyle` (`border`, `fill`, `text`, `label`) except freehand tools (`FreehandStyle`: `stroke`).

| Type | Label | Anchors | Mode | Key params |
| --- | --- | --- | --- | --- |
| `Rectangle` | Rectangle | 2 | drag | `text`, `textAlign`, `textPosition`, `showPriceRange`, `showPercentChange`, `showMidline`, `showQuarterLevels`, `extendLeft`, `extendRight` |
| `RotatedRectangle` | Rotated Rectangle | 3 | click | `text`, `showMeasurements` |
| `Circle` | Circle | 2 | drag | `text`, `showMeasurements` |
| `Ellipse` | Ellipse | 2 | drag | `text`, `rotation`, `showMeasurements` |
| `Triangle` | Triangle | 3 | click | `text`, `showMeasurements` |
| `Polyline` | Polyline | 2 minimum | multi | `text`, `closed`, `arrowStart`, `arrowEnd` |
| `Path` | Path | 2 minimum | multi | Polyline params (default `arrowEnd: true`; `Polyline` defaults to `arrowEnd: false`; both default `closed: false`) |
| `Curve` | Curve | 3 (2 clicks) | drag | `text`, `showMeasurements` |
| `Arc` | Arc | 3 (2 clicks) | drag | Shape params |
| `DoubleCurve` | Double Curve | 3 (2 clicks) | drag | Shape params |
| `Brush` | Brush | 2 minimum | freehand | `smoothing` (default `2`) |
| `Highlighter` | Highlighter | 2 minimum | freehand | `smoothing` (default `2`) |

## Annotations

| Type | Label | Anchors | Mode | Key params |
| --- | --- | --- | --- | --- |
| `Text` | Text | 1 | click | `text`, `align`, `wrap`, `sizing` (`'Auto' \| 'Fixed'`), `width`, `rotation`, `anchor` (`'TopLeft' \| 'Center' \| 'BottomLeft'`) |
| `AnchoredText` | Anchored Text | 1 | click | Text params. Screen-anchored. |
| `Note` | Note | 1 | click | `title`, `text`, `expanded` |
| `AnchoredNote` | Anchored Note | 1 | click | Note params. Screen-anchored. |
| `Comment` | Comment | 1 | click | Note params (default `text: 'Comment'`, `expanded: true`) |
| `Callout` | Callout | 2 | drag | `text`, `connector` (`'Straight' \| 'Elbow' \| 'Curved' \| 'Arrow'`), `sizing`, `width`, `height`, `minWidth`, `maxWidth`, `align`, `wrap`, `control` |
| `PriceLabel` | Price Label | 1 | click | `text`, `format` (`DrawingPriceFormat`) |
| `PriceNote` | Price Note | 2 | drag | Price label params |
| `ArrowMarker` | Arrow Marker | 2 | drag | `text`, `size` |
| `ArrowMarkLeft` | Arrow Mark Left | 1 | click | Mark params |
| `ArrowMarkRight` | Arrow Mark Right | 1 | click | Mark params |
| `ArrowMarkUp` | Arrow Mark Up | 1 | click | Mark params (positive color) |
| `ArrowMarkDown` | Arrow Mark Down | 1 | click | Mark params (negative color) |
| `FlagMark` | Flag Mark | 1 | click | Mark params (negative color) |

`DrawingPriceFormat` is `{ kind: 'Number' | 'Currency' | 'Percentage' | 'Custom'; decimals; currency; pattern }`. In `pattern`, `{value}` is replaced by the formatted number.

## Patterns

| Type | Label | Anchors | Mode | Key params |
| --- | --- | --- | --- | --- |
| `XABCDPattern` | XABCD Pattern | 5 | click | `showRatios`, `showBackground` |
| `CypherPattern` | Cypher Pattern | 5 | click | Harmonic params |
| `ABCDPattern` | ABCD Pattern | 4 | click | Harmonic params |
| `ThreeDrives` | Three Drives Pattern | 7 | click | Harmonic params |
| `TrianglePattern` | Triangle Pattern | 4 | click | `showBackground`, `extendLines`, `showLabels` |
| `HeadAndShoulders` | Head and Shoulders | 7 | click | Chart pattern params |
| `ElliottImpulse` | Elliott Impulse Wave (12345) | 6 | click | `degree` (`'Primary' \| 'Intermediate' \| 'Minor' \| 'Minute'`), `showLabels`, `showLines` |
| `ElliottTriangle` | Elliott Triangle Wave (ABCDE) | 6 | click | Elliott params |
| `ElliottTripleCombo` | Elliott Triple Combo Wave (WXYXZ) | 6 | click | Elliott params |
| `ElliottCorrection` | Elliott Correction Wave (ABC) | 4 | click | Elliott params |
| `ElliottDoubleCombo` | Elliott Double Combo Wave (WXY) | 4 | click | Elliott params |
| `CyclicLines` | Cyclic Lines | 2 | drag | `showLabels`, `maxCycles` |
| `TimeCycles` | Time Cycles | 2 | drag | Cycle params |
| `SineLine` | Sine Line | 2 | drag | Cycle params |

Helpers: `harmonicRatios(type, anchors)` and `elliottLabel(label, degree)`.

## Measurement

| Type | Label | Anchors | Mode | Key params |
| --- | --- | --- | --- | --- |
| `LongPosition` | Long Position | 3 (1 click) | click | `sizing` (`'Quantity' \| 'Risk'`), `quantity`, `accountSize`, `riskPercent`, `currency`, `showStats`, `compact` |
| `ShortPosition` | Short Position | 3 (1 click) | click | Position params |
| `Forecast` | Forecast | 2 | drag | `showStats`, `showBackground` |
| `DateRange` | Date Range | 2 | drag | Measure params |
| `PriceRange` | Price Range | 2 | drag | Measure params |
| `DatePriceRange` | Date and Price Range | 2 | drag | Measure params |
| `BarsPattern` | Bars Pattern | 3 (2 clicks) | drag | `mode` (`'HighLow' \| 'OpenClose' \| 'Line'`, default `'OpenClose'`), `mirrored`, `flipped` |
| `GhostFeed` | Ghost Feed | 2 | drag | `barsPerSegment` (default `10`), `volatility` (default `1`) |
| `Projection` | Projection | 3 | click | `levels` (default 0.618, 1, 1.618), `showLabels` |
| `FixedRangeVolumeProfile` | Fixed Range Volume Profile | 2 | drag | `rows` (default `24`), `valueAreaPercent` (default `70`), `showPoc`, `showValueArea`, `placement` (`'Left' \| 'Right'`), `widthPercent` |

Helpers: `positionStats`, `positionOutcome`, `volumeProfile`, `ghostBars`.

## Style objects

Every drawing has `style` made of independent visual parts plus `interaction` (`hoverColor`, `selectionColor`, `handleFill`, `handleSize`). Parts use these shapes:

| Part | Members |
| --- | --- |
| `DrawingStroke` | `color`, `width`, `dash` (`'Solid' \| 'Dashed' \| 'Dotted'`), `opacity` |
| `DrawingFill` | `color`, `opacity` |
| `DrawingFont` | `color`, `size`, `family`, `bold`, `italic` |
| `DrawingBox` | `fill`, `border`, `radius`, `padding` |

Style types per family: `LineToolStyle` (lines), `HorizontalLineStyle`, `AxisLineStyle` (cross and vertical line), `ChannelStyle`, `LevelsStyle`, `ShapeStyle`, `FreehandStyle`, `TextToolStyle`, `NoteStyle`, `CalloutStyle`, `PriceLabelStyle`, `MarkStyle`, `PatternStyle`, `CycleStyle`, `PositionStyle`, `MeasureStyle`, `BarsStyle`, `VolumeProfileStyle`. `DrawingStyleMap[type]` and `DrawingParamsMap[type]` give the exact types.

Create a drawing with defaults, then override parts:

```tsx
import { createDrawing, type StockChartDrawing } from '@syncfusion/react-stockchart';

const base: StockChartDrawing = createDrawing(
  'FibRetracement',
  [{ x: Date.UTC(2025, 3, 5), y: 120 }, { x: Date.UTC(2025, 3, 25), y: 90 }],
  { id: 'fib-1' },
);
const named: StockChartDrawing = { ...base, name: 'Swing' };
```

Use `setDrawingValue(drawing, 'params' | 'style', path, value)` or `patchPrimaryStroke` for typed edits; see [model-and-helpers.md](model-and-helpers.md).

## Not supported

- `Icon`, `Sticker` and `Emoji` exist as keys of `DrawingParamsMap` and `DrawingStyleMap` (`MarkerParams`, `MarkerStyle`) but are not registered tools, are not part of `DrawingType` and cannot be created from the palette or with `createDrawing`.

## See also

- [Drawing tool overview](../drawing-tool.md)
- [Model and helper API](model-and-helpers.md)
- [Persistence and state](persistence-and-state.md)
