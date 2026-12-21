# StockChart events

`StockChart` exposes its events as optional callback props on the root component (not on child components). Every callback receives one argument object. Events that propose a change carry a `cancel` field: set `args.cancel = true` inside the handler to reject the change. All callbacks default to `null`.

Event arg types are exported from `@syncfusion/react-stockchart`. `ChartMouseEvent`, `PointClickEvent`, `ZoomStartEvent` and `ZoomEndEvent` come from `@syncfusion/react-charts`, which is a dependency of the stock chart package.

## Event summary

| Prop | Argument type | Fires | Cancel |
|---|---|---|---|
| `mouseMove` | `ChartMouseEvent` | Pointer moves over the chart. | No |
| `mouseClick` | `ChartMouseEvent` | Pointer click on the chart. | No |
| `pointClick` | `PointClickEvent` | A rendered data point is clicked. | No |
| `zooming` | `ZoomStartEvent` | Before a chart zoom is applied. | Yes |
| `zoomComplete` | `ZoomEndEvent` | After a chart zoom completes. | No |
| `rangeChange` | `StockChartRangeChangeEvent` | The visible range is about to be committed. | Yes (not for `'Programmatic'`) |
| `periodChange` | `StockChartPeriodChangeEvent` | A period button is selected. | Yes |
| `seriesTypeChange` | `StockChartSeriesTypeChangeEvent` | Toolbar series type changes. | Yes |
| `trendlineChange` | `StockChartTrendlineChangeEvent` | Toolbar trendline type changes. | Yes |
| `indicatorChange` | `StockChartIndicatorChangeEvent` | An indicator is added or removed. | Yes |
| `drawingStart` | `StockChartDrawingEvent` | Drawing creation starts. | Yes |
| `drawingChange` | `StockChartDrawingEvent` | A drawing is edited, restyled, locked, imported, or an undo or redo runs. | Yes |
| `drawingComplete` | `StockChartDrawingEvent` | Drawing creation completes. | Yes |
| `drawingSelect` | `StockChartDrawingEvent` | A drawing is selected or deselected. | Yes |
| `drawingRemove` | `StockChartDrawingEvent` | Drawings are removed or cleared. | Yes |
| `resized` | `StockChartResizeEvent` | The plot container size changed. | No |
| `pointSelect` | `StockChartPointSelectEvent` | A bar is selected or the selection is cleared. | Yes |
| `legendPinChange` | `StockChartLegendPinEvent` | The legend is pinned to or released from a bar. | Yes |
| `tooltipRender` | `StockChartTooltipRenderEvent` | Before a non-shared tooltip entry renders. | Yes |
| `sharedTooltipRender` | `StockChartSharedTooltipRenderEvent` | Before a shared tooltip renders. | Yes |

## Range, period and type events

### StockChartRangeChangeEvent

| Field | Type | Notes |
|---|---|---|
| `name` | `'rangeChange'` | |
| `cancel` | `boolean` | `true` rejects the proposed range. |
| `start`, `end` | `Date` | Proposed range. The handler may replace them. The result is clamped to the full data range. |
| `zoomFactor` | `number` | Fraction (0 to 1) of the full range that is visible. |
| `zoomPosition` | `number` | Fraction (0 to 1) where the visible range starts. |
| `source` | `StockChartRangeSource` | `'PeriodSelector'`, `'RangeNavigator'`, `'Chart'` or `'Programmatic'`. |
| `selectedPeriod` | `string \| null` | Text of the matching period button, or `null`. |
| `selectedPeriodIndex` | `number` | Index of the matching period, `-1` for none. |
| `isInteraction` | `boolean` | `true` when the user caused the change. |

When it fires: on every committed change from the period selector, the Range Navigator, chart zoom or pan, and when a controlled `selectedRange` changes. Cancelling from the Range Navigator returns the slider to the committed range. Cancel is ignored when `source` is `'Programmatic'`. The event does not fire if the new range equals the current one.

### StockChartPeriodChangeEvent

| Field | Type | Notes |
|---|---|---|
| `name` | `'periodChange'` | |
| `cancel` | `boolean` | `true` rejects the period. |
| `period` | `StockChartPeriodProps \| null` | Selected period (`text`, `intervalType`, `interval`, `selected`, `disabled`). |
| `index` | `number` | Period index. |
| `start`, `end` | `Date` | Range the period resolves to. The handler may change them. |
| `isInteraction` | `boolean` | `true` for user clicks. |

`periodChange` fires first. If it is not cancelled, the resulting range then goes through `rangeChange` with `source: 'PeriodSelector'`, which can also cancel it.

### StockChartSeriesTypeChangeEvent

`name: 'seriesTypeChange'`, `cancel`, `previousType: StockChartSeriesType`, `type: StockChartSeriesType`. Fires when the user picks a different series type and it differs from the current one.

### StockChartTrendlineChangeEvent

`name: 'trendlineChange'`, `cancel`, `previousType: StockChartTrendlineType`, `type: StockChartTrendlineType`. Fires when the user picks a different trendline type.

### StockChartIndicatorChangeEvent

| Field | Type | Notes |
|---|---|---|
| `name` | `'indicatorChange'` | |
| `cancel` | `boolean` | `true` rejects the operation. |
| `action` | `'Add' \| 'Remove'` | |
| `indicator` | `StockChartIndicatorType` | Indicator being added or removed. |
| `indicators` | `StockChartIndicatorType[]` | Active indicators after the change. The handler may edit this list. |

Clearing all indicators raises one `Remove` event per indicator, and each can be cancelled on its own.

```tsx
import { useState } from 'react';
import {
    StockChart, StockChartSeries, StockChartSeriesCollection,
    type StockChartIndicatorChangeEvent, type StockChartPeriodChangeEvent, type StockChartRangeChangeEvent,
    type StockChartSeriesTypeChangeEvent, type StockChartTrendlineChangeEvent
} from '@syncfusion/react-stockchart';

export function Handlers({ data }: { data: object[] }) {
    const [log, setLog] = useState<string>('');
    const firstDay: number = new Date(2024, 0, 1).getTime();

    const onRange = (args: StockChartRangeChangeEvent): void => {
        if (args.isInteraction && args.start.getTime() < firstDay) { args.cancel = true; return; }
        setLog(`${args.source}: ${args.start.toDateString()} - ${args.end.toDateString()}`);
    };
    const onPeriod = (args: StockChartPeriodChangeEvent): void => {
        if (args.period?.text === 'All') { args.cancel = true; }
    };
    const onSeriesType = (args: StockChartSeriesTypeChangeEvent): void => {
        setLog(`${args.previousType} -> ${args.type}`);
    };
    const onTrendline = (args: StockChartTrendlineChangeEvent): void => {
        if (args.type === 'Polynomial') { args.cancel = true; }
    };
    const onIndicator = (args: StockChartIndicatorChangeEvent): void => {
        if (args.action === 'Add' && args.indicators.length > 3) { args.cancel = true; }
    };

    return (
        <>
            <p>{log}</p>
            <StockChart height="500px" rangeChange={onRange} periodChange={onPeriod} seriesTypeChange={onSeriesType}
                trendlineChange={onTrendline} indicatorChange={onIndicator}>
                <StockChartSeriesCollection>
                    <StockChartSeries dataSource={data} xField="date" open="open" high="high" low="low" close="close" volume="volume" />
                </StockChartSeriesCollection>
            </StockChart>
        </>
    );
}
```

## Chart interaction events

| Event | Argument fields |
|---|---|
| `ChartMouseEvent` (`mouseMove`, `mouseClick`) | `target: string`, `x: number`, `y: number`, `axisData: { [key: string]: number }` |
| `PointClickEvent` (`pointClick`) | `pointIndex: number`, `seriesIndex: number`, `x: number`, `y: number`, `pageX?: number`, `pageY?: number` |
| `ZoomStartEvent` (`zooming`) | `axisData: AxisDataProps[]`, `cancel: boolean` |
| `ZoomEndEvent` (`zoomComplete`) | `axisName?`, `previousZoomFactor?`, `previousZoomPosition?`, `currentZoomFactor?`, `currentZoomPosition?`, `currentVisibleRange?`, `previousVisibleRange?` |

`zoomComplete` also feeds the stock chart range logic: the zoom is converted to a visible range and goes through `rangeChange` with `source: 'Chart'` before your `zoomComplete` handler runs.

### StockChartResizeEvent

`name: 'resized'`, `previousSize: StockChartSize`, `currentSize: StockChartSize`. `StockChartSize` is `{ width: number; height: number }` in pixels. No `cancel`.

### StockChartPointSelectEvent

| Field | Type | Notes |
|---|---|---|
| `name` | `'pointSelect'` | |
| `cancel` | `boolean` | `true` keeps the previous selection. |
| `index` | `number \| null` | Index of the bar in the primary series, `null` when cleared. |
| `time` | `number \| null` | Time of the bar, `null` when cleared. |
| `source` | `StockChartPointSelectSource` | `'Chart'`, `'DataTable'`, `'Keyboard'` or `'Programmatic'`. |

Fires only when the selected index changes.

### StockChartLegendPinEvent

`name: 'legendPinChange'`, `cancel: boolean`, `time: number | null` (`null` means the legend is unpinned).

```tsx
import {
    StockChart,
    type StockChartLegendPinEvent, type StockChartPointSelectEvent, type StockChartResizeEvent
} from '@syncfusion/react-stockchart';
import type { PointClickEvent, ZoomStartEvent } from '@syncfusion/react-charts';

const onSelect = (args: StockChartPointSelectEvent): void => {
    if (args.source === 'Keyboard' && args.index === 0) { args.cancel = true; }
};
const onPin = (args: StockChartLegendPinEvent): void => { console.log(args.time === null ? 'released' : 'pinned', args.time); };
const onResize = (args: StockChartResizeEvent): void => { console.log(args.previousSize, '->', args.currentSize); };
const onPoint = (args: PointClickEvent): void => { console.log(args.pointIndex, args.x, args.y); };
const onZoom = (args: ZoomStartEvent): void => { args.cancel = true; };

export const Interactive = () => (
    <StockChart height="400px" pointSelect={onSelect} legendPinChange={onPin} resized={onResize}
        pointClick={onPoint} zooming={onZoom} />
);
```

## Tooltip render events

Both events fire just before the tooltip is built, so they can rewrite or suppress content. They run only when the tooltip is enabled (`enable={true}` on `StockChartTooltipSettings`).

### StockChartTooltipRenderEvent (`tooltipRender`, non-shared)

Raised once per tooltip entry.

| Field | Type | Notes |
|---|---|---|
| `name` | `'tooltipRender'` | |
| `cancel` | `boolean` | `true` drops this entry. |
| `text` | `string` | Entry text. Editable. An empty string drops the entry. |
| `textStyle` | `StockChartFontProps` | Editable. |
| `headerText` | `string` | Editable. The value from the last non-cancelled entry is used. |
| `series` | `StockChartTooltipSeriesInfo` | `index`, `name`, `type`, `category` (`'Series'` or `'Indicator'`), `lineName?`, `color`. |
| `point` | `StockChartTooltipPointInfo` | `index`, `x: Date`, `open`, `high`, `low`, `close`, `volume`, `y: number \| null`. |
| `data` | `StockChartPointData` | `pointX: Date`, `pointY`, `pointIndex`, `seriesIndex`, `seriesName`, `pointText`, `rawData: object \| null`. |

### StockChartSharedTooltipRenderEvent (`sharedTooltipRender`)

Same fields, but `text` is `string[]`, and `series`, `point` and `data` are arrays aligned with `text`. `cancel = true` suppresses the whole tooltip. Setting an item of `text` to `''` removes that entry.

```tsx
import {
    StockChart, StockChartTooltipSettings,
    type StockChartSharedTooltipRenderEvent, type StockChartTooltipRenderEvent
} from '@syncfusion/react-stockchart';

const onTooltip = (args: StockChartTooltipRenderEvent): void => {
    if (args.series.category === 'Indicator') { args.cancel = true; return; }
    args.headerText = args.point.x.toDateString();
    args.text = `Close: ${args.point.close.toFixed(2)}`;
};
const onShared = (args: StockChartSharedTooltipRenderEvent): void => {
    args.text = args.text.map((t: string, i: number): string => (args.series[i]?.category === 'Indicator' ? '' : t));
};

export const Tips = () => (
    <StockChart height="400px" tooltipRender={onTooltip} sharedTooltipRender={onShared}>
        <StockChartTooltipSettings enable={true} />
    </StockChart>
);
```

`StockChartTooltipSettings` has `enable` (default `false`) and `shared` (default `true`). With `shared` true, `sharedTooltipRender` runs. With `shared={false}`, `tooltipRender` runs per entry. The example above sets only `enable`, so only `sharedTooltipRender` would fire. Add `shared={false}` to exercise `tooltipRender`.

## Drawing events

The five drawing callbacks share one arg type, `StockChartDrawingEvent`, exported from the drawing-tool module.

| Field | Type | Notes |
|---|---|---|
| `name` | `StockChartDrawingEventName` | `'drawingStart'`, `'drawingChange'`, `'drawingComplete'`, `'drawingSelect'`, `'drawingRemove'`. |
| `cancel` | `boolean` | `true` rejects the change. |
| `action` | `StockChartDrawingAction` | `'Create'`, `'Move'`, `'Edit'`, `'Style'`, `'Text'`, `'Remove'`, `'Clone'`, `'Layer'`, `'Lock'`, `'Visibility'`, `'Group'`, `'Import'`, `'Template'`, `'Undo'`, `'Redo'`, `'Clear'`. |
| `drawing` | `StockChartDrawing \| null` | Primary drawing. `null` on deselection and whole-collection operations. It is set only when exactly one drawing is affected. |
| `affected` | `StockChartDrawing[]` | Drawings removed, changed or created. |
| `drawings` | `StockChartDrawing[]` | The proposed drawing collection after the change. The handler may replace it. |
| `selectedIds` | `string[]` | Selected drawing ids after the change. |

Cancel semantics: a cancelled event leaves the drawing collection and selection unchanged. After a non-cancelled `drawingChange`, `drawingComplete` or `drawingRemove`, the chart adopts `args.drawings` and records an undo step. Consecutive `'Style'` changes of the same drawings within a short time merge into one undo step. A cancelled `Undo` or `Redo` does not move the history.

Controlled drawings: when `StockChartDrawingToolSettings` receives `drawings`, the chart does not store the new collection itself. Apply `args.drawings` in your state. When persisted drawings are restored in controlled mode, a `drawingChange` with `action: 'Import'` offers them to you.

```tsx
import { useState } from 'react';
import {
    StockChart, StockChartDrawingToolSettings,
    type StockChartDrawing, type StockChartDrawingEvent
} from '@syncfusion/react-stockchart';

export function Drawings() {
    const [drawings, setDrawings] = useState<StockChartDrawing[]>([]);

    const onChange = (args: StockChartDrawingEvent): void => {
        if (args.action === 'Clear') { args.cancel = true; return; }
        setDrawings(args.drawings);
    };
    const onSelect = (args: StockChartDrawingEvent): void => { console.log(args.selectedIds); };

    return (
        <StockChart height="500px" drawingChange={onChange} drawingComplete={onChange}
            drawingRemove={onChange} drawingSelect={onSelect}>
            <StockChartDrawingToolSettings enable={true} drawings={drawings} />
        </StockChart>
    );
}
```

## Common mistakes

- Putting a callback on a child component. Every event listed here is a root `StockChart` prop.
- Setting `cancel = true` in `rangeChange` for a `'Programmatic'` source. It is ignored.
- Calling `setState` with a range from `rangeChange` but forgetting that `selectedRange` must be set on `StockChartRangeNavigatorSettings` in controlled mode.
- Assuming `zooming` and `zoomComplete` use stock chart event types. They use the `@syncfusion/react-charts` types.
- Reading `args.drawing` for multi-drawing operations. It is `null`; use `args.affected`.
- Expecting `resized`, `pointClick`, `mouseMove` or `zoomComplete` to be cancellable. They have no `cancel` field.

## See also

- [stockchart-props.md](stockchart-props.md)
