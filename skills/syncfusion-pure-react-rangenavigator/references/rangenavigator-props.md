# RangeNavigator props, ref, and enum literals

Complete reference for the root `RangeNavigator` props, the ref, and every enum literal. Defaults come from `@default` tags and `base/default-properties.tsx`. "Not documented" means the source states no default.

## Root props

| Prop | Type | Default | Notes |
|---|---|---|---|
| `id` | `string` | generated | Root element id. Also prefixes inner SVG ids. |
| `width` | `string` | `'600px'` in defaults; actual width is the container width when the root is a block | CSS-like string. `%` values are resolved against the container. See [layout-and-sizing.md](./layout-and-sizing.md). |
| `height` | `string` | `'120px'` | Numeric strings such as `"160"` work. `%` uses the parent height. |
| `valueType` | `RangeValueType` | `'Double'` | `'Double'`, `'DateTime'`, `'Logarithmic'`, `'DateTimeCategory'`. |
| `minimum` | `number \| Date \| null` | `null` | Axis minimum. Data minimum when `null`. |
| `maximum` | `number \| Date \| null` | `null` | Axis maximum. Data maximum when `null`. |
| `interval` | `number \| null` | `null` | Step between ticks and grid lines. Auto when `null`. |
| `intervalType` | `RangeIntervalType` | `'Auto'` | DateTime and DateTimeCategory only. |
| `logBase` | `number` | `10` | Logarithmic axis only. |
| `labelFormat` | `string` | `''` | Date pattern (`'MMM yy'`) or number format (`'n2'`). |
| `skeleton` | `string` | `''` | Date skeleton such as `'yMd'`, used with `locale`. |
| `skeletonType` | `SkeletonType` | `'DateTime'` | `'Date'`, `'DateTime'`, `'Time'`. |
| `labelIntersectAction` | `RangeLabelIntersectAction` | `'Hide'` | `'None'` or `'Hide'`. |
| `labelPosition` | `AxisElementPosition` | `'Outside'` | `'Inside'` or `'Outside'`. |
| `labelPlacement` | `LabelPlacement` | `'Auto'` | `'BetweenTicks'`, `'OnTicks'`, `'Auto'`. |
| `tickPosition` | `AxisElementPosition` | `'Outside'` | `'Inside'` or `'Outside'`. |
| `useGroupingSeparator` | `boolean` | `false` | Thousands separators in numeric labels and tooltips. |
| `enableGrouping` | `boolean` | `false` | Adds a second (grouping) label row on DateTime axes. |
| `groupBy` | `RangeIntervalType \| null` | `null` | Unit for the grouping row. |
| `secondaryLabelAlignment` | `LabelAlignment` | `'Middle'` | Alignment of grouping labels. |
| `value` | `(number \| Date)[]` | `[]` | Selected range `[start, end]`. |
| `allowSnapping` | `boolean` | `false` | Snap thumbs to the nearest axis label after a drag. |
| `enableDeferredUpdate` | `boolean` | `false` | Fire `changed` on release instead of during drag. |
| `allowIntervalData` | `boolean` | `false` | Label-click selection ends one millisecond before the next label. |
| `dataSource` | `object \| DataManager` | `null` | Root data. Used by series without their own data. |
| `xName` | `string \| null` | `null` | Root x field. |
| `yName` | `string \| null` | `null` | Root y field. |
| `query` | `Query \| string` | `undefined` | Applied to the root data. |
| `theme` | `RangeNavigatorTheme` | `'Material'` | See theme table below. |
| `background` | `string` | `''` | Plot background. Empty uses the theme background. |
| `locale` | `string` | `'en-US'` | BCP 47 tag for date and number formatting. |
| `resized` | `(args: RangeNavigatorResizedEventArgs) => void` | not documented | After a size change. |
| `changed` | `(args: RangeNavigatorChangedEventArgs) => void` | not documented | On selection change. |
| `children` | `ReactNode` | none | The child components listed in [overview.md](./overview.md). |

`RangeNavigatorProps` (the exported type) does not declare `className`, `style`, `series`, `tooltip`, `labelStyle`, `majorGridLines`, `majorTickLines`, `navigatorStyleSettings`, `navigatorBorder`, `margin`, or `animationDuration`. Those exist only on the internal model type. Use the declarative children instead.

## Ref

```tsx
import { useRef } from 'react';
import { RangeNavigator, print, type RangeNavigatorRef } from '@syncfusion/react-rangenavigator';

const ref = useRef<RangeNavigatorRef>(null);
// <RangeNavigator ref={ref} />
// print(ref.current?.element)
```

| Member | Type | Notes |
|---|---|---|
| `element` | `HTMLDivElement \| null` | Root div. `null` after unmount. |

The component is typed `ForwardRefExoticComponent<RangeNavigatorProps & RefAttributes<IRangeNavigator>>`. `IRangeNavigator` extends the props with `element`. `RangeNavigatorRef` has the same `element` member and is the type to use in examples. There are no other imperative methods.

## Enum literals

| Type | Literals | Default |
|---|---|---|
| `RangeNavigatorType` | `'Line'`, `'Area'`, `'StepLine'`, `'Spline'`, `'SplineArea'`, `'Column'` | `'Line'` |
| `RangeValueType` | `'Double'`, `'DateTime'`, `'Logarithmic'`, `'DateTimeCategory'` | `'Double'` |
| `RangeIntervalType` | `'Auto'`, `'Years'`, `'Quarter'`, `'Months'`, `'Weeks'`, `'Days'`, `'Hours'`, `'Minutes'`, `'Seconds'` | `'Auto'` |
| `LabelPlacement` | `'BetweenTicks'`, `'OnTicks'`, `'Auto'` | `'Auto'` |
| `LabelAlignment` | `'Near'`, `'Middle'`, `'Far'` | `'Middle'` |
| `RangeLabelIntersectAction` | `'None'`, `'Hide'` | `'Hide'` |
| `AxisElementPosition` | `'Inside'`, `'Outside'` | `'Outside'` |
| `SkeletonType` | `'Date'`, `'DateTime'`, `'Time'` | `'DateTime'` |
| `ThumbType` | `'Circle'`, `'Rectangle'` | `'Circle'` |
| `TooltipDisplayMode` | `'Always'`, `'OnDemand'` | `'OnDemand'` |
| `Theme` | `'Material'`, `'MaterialDark'`, `'Tailwind'`, `'TailwindDark'`, `'Bootstrap'`, `'BootstrapDark'` | `'Material'` |
| `RangeNavigatorTheme` (type of the `theme` prop) | the six above plus `'Material3'`, `'Material3Dark'` | `'Material'` |
| `ExportType` | `'PNG'`, `'JPEG'`, `'SVG'`, `'PDF'` | none |
| `PdfPageOrientation` | `'Landscape'`, `'Portrait'` | `'Landscape'` in export |
| `Alignment` | `'Near'`, `'Center'`, `'Far'` | `'Center'` |
| `TextOverflow` | `'None'`, `'Wrap'`, `'Trim'` | `'Wrap'` |

## Child component props

Defaults for each child are in the topic references: series in [series.md](./series.md), tooltip in [tooltip.md](./tooltip.md), style and thumb in [styling-and-theming.md](./styling-and-theming.md), and margin, border, label style, grid lines, and tick lines in [axes.md](./axes.md) and [layout-and-sizing.md](./layout-and-sizing.md).

## Verified rules

- Event props are `changed` and `resized` (no `on` prefix).
- `value` entries must lie within the axis range; reversed or non-finite endpoints are normalized by the component.
- `width` and `height` are strings.
- `Material3` and `Material3Dark` type-check for the `theme` prop, but the `Theme` type does not list them. Prefer the six `Theme` names.

## See also

- [overview.md](./overview.md)
- [events.md](./events.md)
- [slider-and-selection.md](./slider-and-selection.md)
