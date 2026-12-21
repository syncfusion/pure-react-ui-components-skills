# RangeNavigator Migration

This section explains how to migrate the `RangeNavigator` component from EJ2 React to React. It provides a detailed comparison of APIs, including props, methods and events.

Component-specific notes for `<RangeNavigator>`.

## Range Navigator Properties

| EJ2 React | Pure React | Notes |
| --- | --- | --- |
| `requiredModules()` / module injection | Not applicable | No injection step; remove the module imports. |
| `width` (default `null`) | `width` (default `'600px'`) | Default differs. |
| `height` (default `null`) | `height` (default `'120px'`) | Default differs. |
| `background` (default `null`) | `background` (default `''`) | Name matches. |
| `groupBy` (default `'Auto'`) | `groupBy` (default `null`) | Type `RangeIntervalType`/`null`; default differs. |
| `dataSource`, `xName`, `yName`, `query` (root) | `dataSource`, `xName`, `yName`, `query` | Declared at root and on `RangeNavigatorSeries`. Set the same fields on each series for series-level data. |

`theme` (type `RangeNavigatorTheme`, default `'Material'`), `value` (default `[]`), `minimum`, `maximum`, `interval`, `intervalType` (default `'Auto'`), `valueType` (default `'Double'`; accepts `Double`, `DateTime`, `Logarithmic`, `DateTimeCategory`), `logBase` (default `10`), `allowSnapping`, `allowIntervalData`, `enableGrouping`, `enableDeferredUpdate`, `useGroupingSeparator` carry over.

## Series

| EJ2 React | Pure React | Notes |
| --- | --- | --- |
| `series=[...]` | `RangeNavigatorSeriesCollection` with `RangeNavigatorSeries` | One `<RangeNavigatorSeries />` per entry. The `series` prop is not in the React props type; use children. |
| `series[].dataSource`, `xName`, `yName`, `query` | same on `RangeNavigatorSeries` | Set on each series. |

`type` (default `'Line'`), `fill`, `width`, `opacity`, `dashArray`, `border`, `animation` carry over on `RangeNavigatorSeries`.

## Labels

| EJ2 React | Pure React | Notes |
| --- | --- | --- |
| `labelStyle` | `RangeNavigatorLabelStyle` | Font options move to the subcomponent; field names are unchanged. |

`labelPosition` (default `'Outside'`), `labelPlacement` (default `'Auto'`), `labelFormat`, `labelIntersectAction` (default `'Hide'`), `skeleton`, `skeletonType` (default `'DateTime'`), `secondaryLabelAlignment` (default `'Middle'`) carry over.

## Grid and Tick Lines

| EJ2 React | Pure React | Notes |
| --- | --- | --- |
| `majorGridLines` | `RangeNavigatorMajorGridLines` | Fields `width`, `dashArray`, `color` keep their names. |
| `majorTickLines` | `RangeNavigatorMajorTickLines` | Fields `width`, `height`, `color` keep their names. |

`tickPosition` (default `'Outside'`) carries over.

## Style and Border

| EJ2 React | Pure React | Notes |
| --- | --- | --- |
| `navigatorStyleSettings` | `RangeNavigatorStyleSettings` | `selectedRegionColor`, `unselectedRegionColor` keep their names. |
| `navigatorStyleSettings.thumb` | `RangeNavigatorThumbSettings` | Nested inside `RangeNavigatorStyleSettings`: `<RangeNavigatorStyleSettings selectedRegionColor="#0078D4"><RangeNavigatorThumbSettings type="Circle" /></RangeNavigatorStyleSettings>`. |
| `navigatorBorder` | `RangeNavigatorBorder` | Fields `color`, `width`, `dashArray` keep their names. |
| `margin` | `RangeNavigatorMargin` | Fields `top`, `bottom`, `left`, `right` keep their names. |

## Tooltip

| EJ2 React | Pure React | Notes |
| --- | --- | --- |
| `tooltip` | `RangeNavigatorTooltip` | Fields (`enable`, `opacity`, `fill`, `format`, `textStyle`, `border`, `displayMode`) keep their names: `<RangeNavigatorTooltip enable fill="#FFFFFF" />`. |

## Events

| EJ2 React | Pure React | Notes |
| --- | --- | --- |
| `changed` (`IChangedEventArgs`) | `changed` (`RangeNavigatorChangedEventArgs`) | Args: `start`, `end`, `selectedData`, `zoomPosition`, `zoomFactor`, `selectedPeriod`. EJ2 `name` and `cancel` are not in the React type. |
| `resized` (`IResizeRangeNavigatorEventArgs`) | `resized` (`RangeNavigatorResizedEventArgs`) | Args: `previousWidth`, `previousHeight`, `currentWidth`, `currentHeight`. EJ2 `name`, `previousSize`, `currentSize`, `rangeNavigator` are not in the React type. |
