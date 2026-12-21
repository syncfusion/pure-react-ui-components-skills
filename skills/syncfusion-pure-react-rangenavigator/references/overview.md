# Range Navigator overview and component model

The Range Navigator is a single SVG control that shows a compact preview of a data series on a continuous axis and lets the user select a range with two draggable thumbs. It does not render the detail view itself. You connect the selected range to another component (a chart, grid, or your own UI) through the `changed` event and the `value` prop.

## Package and exports

Everything comes from `@syncfusion/react-rangenavigator` (`src/index.ts` re-exports `src/range-navigator`).

| Export | Kind | Purpose |
|---|---|---|
| `RangeNavigator` | component (forwardRef) | Root component. Ref type `IRangeNavigator` (exposes `element`). |
| `RangeNavigatorSeriesCollection` | child | Required wrapper for series children. |
| `RangeNavigatorSeries` | child | One preview series (data, type, colors, animation, border). |
| `RangeNavigatorTooltip` | child | Thumb tooltip settings. |
| `RangeNavigatorStyleSettings` | child | Selected/unselected region colors and opacity. Wraps the thumb settings. |
| `RangeNavigatorThumbSettings` | child | Thumb size, fill, border, shape. Only valid inside `RangeNavigatorStyleSettings`. |
| `RangeNavigatorMargin` | child | Outer margins (left, right, top, bottom). |
| `RangeNavigatorBorder` | child | Border around the plot. |
| `RangeNavigatorLabelStyle` | child | Axis label font settings. |
| `RangeNavigatorMajorGridLines` / `RangeNavigatorGridLines` | child | Grid line style (the two are equivalent). |
| `RangeNavigatorMajorTickLines` / `RangeNavigatorTickLines` | child | Tick line style (the two are equivalent). |
| `print`, `rangeNavigatorExport` | functions | Print and export a rendered navigator by element. See [print-and-export.md](./print-and-export.md). |
| `RangeNavigatorRef` | type | Ref shape with `element: HTMLDivElement \| null`. |
| `RangeNavigatorProps`, `RangeNavigatorSeriesProps`, `RangeNavigatorTooltipProps`, `RangeNavigatorStyleProps`, `RangeNavigatorThumbSettingsProps`, `RangeNavigatorBorderProps`, `RangeNavigatorMarginProps`, `RangeNavigatorLabelStyleProps`, `RangeNavigatorGridlineProps`, `RangeNavigatorTickLineProps`, `RangeNavigatorAnimationProps` | types | Prop types. |
| `RangeNavigatorChangedEventArgs`, `RangeNavigatorResizedEventArgs`, `RangeSelectedData` | types | Event argument types. |
| `RangeNavigatorType`, `RangeValueType`, `RangeIntervalType`, `LabelPlacement`, `LabelAlignment`, `RangeLabelIntersectAction`, `AxisElementPosition`, `SkeletonType`, `ThumbType`, `TooltipDisplayMode`, `Theme`, `RangeNavigatorTheme`, `ExportType`, `PdfPageOrientation`, `Alignment`, `TextOverflow` | types | Enum string-literal unions. See [rangenavigator-props.md](./rangenavigator-props.md). |

The package also exports internal-looking aliases (`NavigatorPlacement`, `ChartTheme`, `FontModel`, `BorderModel`, `MarginModel`, `RangeDataSource`, ...). Prefer the names above in new code.

## Component hierarchy

```text
RangeNavigator
  RangeNavigatorMargin                (optional, once)
  RangeNavigatorBorder                (optional, once)
  RangeNavigatorLabelStyle            (optional, once)
  RangeNavigatorMajorGridLines        (optional, once)
  RangeNavigatorMajorTickLines        (optional, once)
  RangeNavigatorSeriesCollection      (omit for lightweight mode)
    RangeNavigatorSeries              (one or more)
  RangeNavigatorTooltip               (optional, once)
  RangeNavigatorStyleSettings         (optional, once)
    RangeNavigatorThumbSettings       (optional, once, only here)
```

Children render nothing themselves. They register their props with the root, so order among the non-series children does not matter. The last registration of a singleton child wins. When a child is present it replaces the matching default group wholesale for the fields it sets; unset fields keep their defaults.

## Rendering model

- The root `div` has `role="region"`, `tabIndex={0}`, and an `aria-label`. It measures its own width with a `ResizeObserver` plus the window `resize` event.
- Inside, one `svg` draws the border rectangle, series, grid lines, axis labels, and the slider (thumbs, selected region, unselected regions). A tooltip container is added only when the tooltip is enabled.
- Data is resolved first (local array, `DataManager`, `Query`, or promise), then the layout pipeline runs. Resize re-renders are debounced by 500 ms.
- Colors come from the `theme` prop. There is no stylesheet that controls the SVG internals, so style through props and children.

## What the component does not support

| Expectation | Reality | Alternative |
|---|---|---|
| EJ2 names such as `RangeNavigatorComponent`, `SeriesCollectionDirective`, `SeriesDirective`, `Inject` with `DateTime`/`AreaSeries`/`Tooltip` | Not present. No module injection is needed. | Use the `RangeNavigator*` components above. |
| `PeriodSelector` / `periodSelectorSettings` | Not in this package. The `selectedPeriod` field in `changed` args is typed but not populated by this component. | Use the period selector of `@syncfusion/react-stockchart`, or build buttons that set `value`. |
| Series types other than `Line`, `Area`, `StepLine`, `Spline`, `SplineArea`, `Column` | Not supported. | Use these six types. |
| Y-axis, stacked series, indicators, trendlines, legends, data labels, markers | Not supported. The navigator has an x-axis only. | Show details in a `Chart`. |
| Keyboard control of the thumbs | Not implemented. Only pointer (mouse, touch, pen) input moves the slider. | Provide external controls that update `value`. See [accessibility.md](./accessibility.md). |
| `ref.current.refresh()`, `dataBind()`, `destroy()`, or `export()` methods | The ref exposes only `element`. | Use the `print()` and `rangeNavigatorExport()` functions with `ref.current?.element`. |
| `enableRtl` prop | Not present. | Wrap in `Provider dir="rtl"` from `@syncfusion/react-base`. |
| `onXxx` event names (`onChanged`) | Event props have no `on` prefix. | `changed`, `resized`. |
| `className`, `style` props on the root | Not in the public props type. They are only on the internal model type. | Style a wrapper element, or size via `width`/`height`. |
| `slider.start/end` style options (`selectedRegionColor` on root) | Region colors live on `RangeNavigatorStyleSettings`. | See [styling-and-theming.md](./styling-and-theming.md). |
| CSV or XLSX data export | Export formats are `PNG`, `JPEG`, `SVG`, `PDF` only. | See [print-and-export.md](./print-and-export.md). |
| Support for legacy theme names via `Theme` type | `Theme` lists 6 names; the `theme` prop type (`RangeNavigatorTheme`) also accepts `Material3` and `Material3Dark`. | See [styling-and-theming.md](./styling-and-theming.md). |

## See also

- [getting-started.md](./getting-started.md)
- [rangenavigator-props.md](./rangenavigator-props.md)
- [series.md](./series.md)
