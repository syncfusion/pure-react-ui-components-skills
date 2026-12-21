# StockChart Migration

This section explains how to migrate the `StockChart` component from EJ2 React to React. It provides a detailed comparison of APIs, including props, methods and events.

Component-specific notes for `<StockChart>`.

## Stock Chart Properties

| EJ2 React | Pure React | Notes |
| --- | --- | --- |
| `StockChartComponent` (`@syncfusion/ej2-react-charts`) | `StockChart`, `StockChartSeriesCollection`, `StockChartSeries` (`@syncfusion/react-stockchart`) | Import the root and the child components you use; each is exported from the package index. |
| `requiredModules()` (`StockLegend`, `DataGrouping`) | Not applicable | No injection step. Declare legend, series and other features as children. |
| `background` (default `null`) | `background` (default `''`) | Default differs. |
| `margin` (default `{}`) | `margin` (`StockChartMarginProps`, default `{ top: 10, right: 10, bottom: 10, left: 10 }`) | Default differs. |
| `border` (default `{ color: '#DDDDDD', width: 1 }`) | `border` (`StockChartBorderProps`, default `{ color: '', width: 1, dashArray: '' }`) | Adds `dashArray`; default differs. |
| `stockEvents` (collection with `StockEventsSettings`) | `stockEvents` | Takes `StockChartStockEventProps` entries. |

`width`, `height` (pixel or percentage strings, default `null`) and `theme` (default `'Material'`; `Material`, `MaterialDark`, `Tailwind`, `TailwindDark`, `Bootstrap`, `BootstrapDark`) carry over.

## Title

| EJ2 React | Pure React | Notes |
| --- | --- | --- |
| `title` | `text` on `StockChartTitle` | Moves from the root option to the subcomponent. |
| `titleStyle.textOverflow` | `textOverflow` | Controls title overflow behavior. |

## Series

| EJ2 React | Pure React | Notes |
| --- | --- | --- |
| `series=[...]` | `StockChartSeriesCollection` with `StockChartSeries` | One `StockChartSeries` per entry; data, field names and `type` are set on the child. |
| `xName` | `xField` | Moves to `StockChartSeries`. |

## Axes

| EJ2 React | Pure React | Notes |
| --- | --- | --- |
| `primaryXAxis` | `StockChartChildPrimaryXAxis` | Properties keep names (`valueType`, `minimum`, `maximum`). |
| `primaryYAxis` | `StockChartChildPrimaryYAxis` | Moves to the subcomponent. |
| `axes=[...]` | `StockChartAxes` with `StockChartAxis` | One `StockChartAxis` per axis. |

## Indicators

| EJ2 React | Pure React | Notes |
| --- | --- | --- |
| `indicators=[...]` | `StockChartIndicators` with `StockChartIndicator` | One `StockChartIndicator` per indicator. |

## Annotations

| EJ2 React | Pure React | Notes |
| --- | --- | --- |
| `annotations=[...]` | `StockChartAnnotationCollection` with `StockChartAnnotation` | One `StockChartAnnotation` per annotation. |

## Periods

| EJ2 React | Pure React | Notes |
| --- | --- | --- |
| `periods=[...]` | `StockChartPeriods` with `StockChartPeriod` | One button per `StockChartPeriod`; `text`, `intervalType`, `interval`, `selected` keep their names. |

## Legend

| EJ2 React | Pure React | Notes |
| --- | --- | --- |
| `legendSettings` | `StockChartLegendSettings` | No separate module to inject. |

## Tooltip

| EJ2 React | Pure React | Notes |
| --- | --- | --- |
| `tooltip` | `StockChartTooltipSettings` | Fields such as `enable`, `shared`, `format` keep their names. |

## Crosshair

| EJ2 React | Pure React | Notes |
| --- | --- | --- |
| `crosshair` | `StockChartChildCrosshair` | Label is declared with `StockChartChildCrosshairTooltip`. |

## Zoom

| EJ2 React | Pure React | Notes |
| --- | --- | --- |
| `zoomSettings` | `StockChartZoomSettings` | Pan option `enablePan` is named `pan` in Pure React. |

## Area

| EJ2 React | Pure React | Notes |
| --- | --- | --- |
| `chartArea` | `StockChartArea` | Moves to the subcomponent. |

## Toolbar

| EJ2 React | Pure React | Notes |
| --- | --- | --- |
| `enablePeriodSelector` | `enablePeriodSelector` | Set on `StockChartToolbarSettings`; same name. |
| `exportType` | `exportTypes` | Renamed. |
| `seriesType` | `seriesTypes` | Renamed. |
| `indicatorType` | `indicatorTypes` | Renamed. |
| `trendlineType` | `trendlineTypes` | Renamed. |

## Range Navigator

| EJ2 React | Pure React | Notes |
| --- | --- | --- |
| `enableSelector` (default `true`) | `enable` on `StockChartRangeNavigatorSettings` | Turns the range selector on or off. |
| `startValue`, `endValue` (root) | `selectedRange` | Not on the root; set the visible range as a pair of dates with `selectedRange`. |

## Events

| EJ2 React | Pure React | Notes |
| --- | --- | --- |
| `stockChartMouseMove` | `mouseMove` (`ChartMouseEvent`) | Renamed. |
| `stockChartMouseClick` | `mouseClick` (`ChartMouseEvent`) | Renamed. |
| `pointClick` | `pointClick` (`PointClickEvent`) | Same name. |
| `onZooming` | `zooming` (`ZoomStartEvent`) | Renamed; set `cancel` to reject the zoom. |
| `rangeChange` | `rangeChange` (`StockChartRangeChangeEvent`) | Same name; set `cancel` to reject. |
| `indicatorChanged`, `beforeIndicatorChange` | `indicatorChange` (`StockChartIndicatorChangeEvent`) | One callback; fires when an indicator is added or removed. |
| `tooltipRender` | `tooltipRender` (`StockChartTooltipRenderEvent`) | Same name; fires before a non-shared tooltip renders. |
| `legendClick`, `legendRender` | `legendPinChange` (`StockChartLegendPinEvent`) | Nearest callback; fires when the legend is pinned to or released from a bar. No callback for generic legend click or render. |
