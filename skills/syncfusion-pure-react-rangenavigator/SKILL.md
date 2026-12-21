---
name: syncfusion-pure-react-rangenavigator
description: Build range selection sliders with the Syncfusion Pure React package @syncfusion/react-rangenavigator (RangeNavigator, RangeNavigatorSeriesCollection, RangeNavigatorSeries, RangeNavigatorTooltip, RangeNavigatorStyleSettings, RangeNavigatorThumbSettings). Covers Line, Area, StepLine, Spline, SplineArea and Column preview series, Double, DateTime, DateTimeCategory and Logarithmic axes, intervals, label formats, grouped labels, grid and tick lines, local and DataManager/Query data binding, controlled value and changed event, snapping, deferred updates, thumb and selected-region styling, tooltip, lightweight (no series) mode, themes, layout and sizing, RTL and locale, print and PNG/JPEG/SVG/PDF export, accessibility limits, testing, performance, and driving a Chart from the selected range. Use whenever the user mentions Syncfusion range navigator, @syncfusion/react-rangenavigator, RangeNavigator, a date or numeric range slider with a data preview, or a zoom/selection overview control for React charts.
metadata:
  author: "Syncfusion Inc"
  version: "36.1.28"
---

# React Range Navigator Implementation Skill

**Build a data-previewing range selection control in React with Syncfusion components.**

This skill is a routing hub for the Range Navigator: setup, the component model, series and axes, data binding, selection behavior, tooltip, styling, layout, RTL, export, accessibility limits, and troubleshooting. Read only the references the current request needs.

## Scope Covered by This Skill

This skill is aligned to the features implemented in the `@syncfusion/react-rangenavigator` source (`src/range-navigator`):

- Getting started, component model, root props, ref, events (`changed`, `resized`)
- Preview series: `Line`, `Area`, `StepLine`, `Spline`, `SplineArea`, `Column`; multiple series; series animation and border
- Axes: `Double`, `DateTime`, `DateTimeCategory`, `Logarithmic`; interval and interval type; label format, skeleton, locale; label placement and position; grouped labels; grid and tick lines; label font
- Data: local arrays, `DataManager` and `Query` from `@syncfusion/react-data`, promises, root versus series binding
- Slider: controlled `value`, `allowSnapping`, `enableDeferredUpdate`, `allowIntervalData`, thumb drag, region drag, track and label click
- Tooltip (`Always` or `OnDemand`, format, style), lightweight mode (no series)
- Styling: six themes, selected and unselected region colors, thumb shape and size, border, margin, background
- Layout and resize, RTL through `Provider`, print and PNG/JPEG/SVG/PDF export
- Pairing with `@syncfusion/react-charts`, testing, performance

When a request maps to one of those areas, use the package components instead of custom SVG or pointer-drag code.

---

## Quick Start

### Install Dependencies

```bash
npm install @syncfusion/react-rangenavigator @syncfusion/react-base
# add when you use DataManager or Query
npm install @syncfusion/react-data
```

### Import CSS

```tsx
import '@syncfusion/react-base/styles/material.css';
```

### Create a Range Navigator

```tsx
import { useState } from 'react';
import {
  RangeNavigator,
  RangeNavigatorSeriesCollection,
  RangeNavigatorSeries,
  RangeNavigatorTooltip,
  type RangeNavigatorChangedEventArgs,
} from '@syncfusion/react-rangenavigator';

const data = Array.from({ length: 24 }, (_, i) => ({
  date: new Date(2024, i, 1),
  sales: 45000 + i * 3200 + Math.sin(i / 2) * 8000,
}));

export default function App() {
  const [range, setRange] = useState<[Date, Date]>([new Date(2024, 3, 1), new Date(2025, 2, 1)]);

  const onChanged = (args: RangeNavigatorChangedEventArgs) => {
    if (args.start instanceof Date && args.end instanceof Date) setRange([args.start, args.end]);
  };

  return (
    <RangeNavigator valueType="DateTime" labelFormat="MMM yy" intervalType="Months" value={range} width="100%" height="160" changed={onChanged}>
      <RangeNavigatorSeriesCollection>
        <RangeNavigatorSeries dataSource={data} xName="date" yName="sales" type="Area" />
      </RangeNavigatorSeriesCollection>
      <RangeNavigatorTooltip enable displayMode="Always" />
    </RangeNavigator>
  );
}
```

Series always go inside `RangeNavigatorSeriesCollection`. The navigator draws only an x-axis and a preview series; the detail view is a separate component that reads the selected range.

Full setup walkthrough: [getting-started.md](./references/getting-started.md).

---

## Reference Routing

| Request topic | Read first |
| --- | --- |
| Setup, basic navigator | [getting-started.md](./references/getting-started.md) |
| Component model, exports, hierarchy, supported vs unsupported | [overview.md](./references/overview.md) |
| Every root prop, ref, enum literals | [rangenavigator-props.md](./references/rangenavigator-props.md) |
| Series types, series props, multiple series | [series.md](./references/series.md) |
| Axes, intervals, label format, grouping, grid and tick lines | [axes.md](./references/axes.md) |
| Local data, `DataManager`, `Query`, promises | [data-binding.md](./references/data-binding.md) |
| `value`, snapping, deferred update, drag and click behavior | [slider-and-selection.md](./references/slider-and-selection.md) |
| `changed` and `resized` events | [events.md](./references/events.md) |
| Tooltip | [tooltip.md](./references/tooltip.md) |
| No-series (lightweight) navigator | [lightweight-mode.md](./references/lightweight-mode.md) |
| Themes, thumbs, selected region, border, margin | [styling-and-theming.md](./references/styling-and-theming.md) |
| Width, height, resize, mobile | [layout-and-sizing.md](./references/layout-and-sizing.md) |
| Locale, RTL | [globalization-and-rtl.md](./references/globalization-and-rtl.md) |
| Print, PNG/JPEG/SVG/PDF export | [print-and-export.md](./references/print-and-export.md) |
| Accessibility and keyboard (limits and workarounds) | [accessibility.md](./references/accessibility.md) |
| Driving a `Chart` or other view from the range | [with-charts.md](./references/with-charts.md) |
| Preset buttons, performance, testing, SSR | [advanced-patterns.md](./references/advanced-patterns.md) |
| Errors, blank output, TypeScript errors | [troubleshooting.md](./references/troubleshooting.md) |
| Register a license key | [registering-license-keys.md](./references/registering-license-keys.md) |

---

## Feature Selector by Use Case

| Use case | Use | Why |
| --- | --- | --- |
| Time-series overview with a draggable window | `valueType="DateTime"` + `Area` series | Continuous time axis with preview |
| Business-day data without weekend gaps | `valueType="DateTimeCategory"` | Each date is one category |
| Values over many orders of magnitude | `valueType="Logarithmic"` | Log axis; real values in `value` |
| Slider with no preview graphic | No series (lightweight) | Compact axis-only slider |
| Heavy work when range changes | `enableDeferredUpdate` | `changed` fires on release |
| Snap to labels such as months | `allowSnapping` + `interval`/`intervalType` | Nearest label |
| Month/year strips | `enableGrouping` + `groupBy` | Second label row |
| Show values at the thumbs | `RangeNavigatorTooltip enable` | Callouts |
| Preset ranges (1M, 6M, 1Y) | Your own buttons that set `value` | No period selector in this package |
| Financial chart with built-in navigator | `@syncfusion/react-stockchart` | Has its own range navigator |
| Keyboard-operable range | Companion buttons/inputs that set `value` | Thumbs are pointer-only |

---

## Verified Implementation Rules

- Import everything from `@syncfusion/react-rangenavigator`. Component names all start with `RangeNavigator` (`RangeNavigatorSeries`, `RangeNavigatorTooltip`, and so on). Do not use EJ2 names (`RangeNavigatorComponent`, `SeriesCollectionDirective`, `Inject`).
- Structure series as `RangeNavigator > RangeNavigatorSeriesCollection > RangeNavigatorSeries`. With no series the navigator is in lightweight mode.
- Series types are `'Line'`, `'Area'`, `'StepLine'`, `'Spline'`, `'SplineArea'`, `'Column'` only. Bind with `xName` and `yName`; line color is `fill`, line thickness is `width`.
- Event props have no `on` prefix: `changed` and `resized`. There are no cancelable events.
- `width` and `height` are strings (`"100%"`, `"160"`). Default height is `'120px'`.
- Use `Date` objects for `DateTime` data and `value`; numbers for `Double`; real values (not exponents) for `Logarithmic`.
- Control the selection with `value` and update it from `changed`. Narrow `args.start`/`args.end` with `instanceof Date` or `typeof === 'number'`, and skip `setState` when the range did not change.
- The tooltip is off unless `RangeNavigatorTooltip enable` is set.
- `RangeNavigatorThumbSettings` must be inside `RangeNavigatorStyleSettings`. Region colors live on `RangeNavigatorStyleSettings`, not on the root.
- The ref exposes only `element`. Print and export with `print(ref.current?.element)` and `rangeNavigatorExport(ref.current?.element, 'PNG', 'name')`; formats are `PNG`, `JPEG`, `SVG`, `PDF`.
- Memoize `DataManager`, `Query`, and data arrays; sort data ascending.
- RTL and global direction come from `Provider dir="rtl"` from `@syncfusion/react-base`; the navigator has no `enableRtl` prop.
- Before finalizing any sample, check every import is used, every component is exported by the package, and every enum literal is listed in [rangenavigator-props.md](./references/rangenavigator-props.md).

---

## Workflow

1. **Confirm the need.** A range selector with a data preview. For the detail view use `@syncfusion/react-charts`; for finance use `@syncfusion/react-stockchart`. See [overview.md](./references/overview.md).
2. **Prepare data.** Array of objects with a `Date` or number x field and a numeric y field. See [data-binding.md](./references/data-binding.md).
3. **Create the basic navigator.** Template in [getting-started.md](./references/getting-started.md); choose type and axis per [series.md](./references/series.md) and [axes.md](./references/axes.md).
4. **Wire the selection.** Controlled `value` and `changed` per [slider-and-selection.md](./references/slider-and-selection.md) and [events.md](./references/events.md); connect a chart with [with-charts.md](./references/with-charts.md).
5. **Add tooltip and style.** [tooltip.md](./references/tooltip.md), [styling-and-theming.md](./references/styling-and-theming.md).
6. **Layout and locale.** [layout-and-sizing.md](./references/layout-and-sizing.md), [globalization-and-rtl.md](./references/globalization-and-rtl.md).
7. **Accessibility.** Add companion controls and live text per [accessibility.md](./references/accessibility.md).
8. **Export and ship.** [print-and-export.md](./references/print-and-export.md); when something breaks, walk [troubleshooting.md](./references/troubleshooting.md). Optimization and tests: [advanced-patterns.md](./references/advanced-patterns.md).

---

## Validation Checklist for Generated Samples

- Only package-exported components and types are used.
- Series are inside `RangeNavigatorSeriesCollection` (unless lightweight mode is intended).
- `valueType` matches the data (`Date` for `DateTime`).
- `value` is within the axis range and has the same type as the data.
- `changed` narrows the union types and avoids redundant state updates.
- `RangeNavigatorTooltip` has `enable` when a tooltip is requested.
- `width` and `height` are strings; the container is visible at mount.
- No invented props (`onChanged`, `enableRtl`, `periodSelectorSettings`, `refresh()`), no unsupported series types.
- The sample stays minimal unless the user asks for more.

---

## Best Practices Checklist

- Theme CSS imported and `theme` prop in the same family
- Explicit `height` of at least 100 (more with tooltip or grouping)
- Stable data, `DataManager`, and `Query` references
- Series `animation` disabled for large or frequently updated data
- `enableDeferredUpdate` when `changed` drives expensive rendering
- Selected range also shown as text, with keyboard-operable alternatives
- Client-component usage in SSR frameworks
- License key registered once at the app entry point

---

## When to Use Each Reference

- **Starting out:** [getting-started.md](./references/getting-started.md), then [overview.md](./references/overview.md).
- **Looking up a prop or literal:** [rangenavigator-props.md](./references/rangenavigator-props.md).
- **Changing what is drawn:** [series.md](./references/series.md), [axes.md](./references/axes.md), [lightweight-mode.md](./references/lightweight-mode.md).
- **Loading data:** [data-binding.md](./references/data-binding.md).
- **Reacting to the user:** [slider-and-selection.md](./references/slider-and-selection.md), [events.md](./references/events.md), [with-charts.md](./references/with-charts.md).
- **Appearance and layout:** [tooltip.md](./references/tooltip.md), [styling-and-theming.md](./references/styling-and-theming.md), [layout-and-sizing.md](./references/layout-and-sizing.md).
- **Region and output:** [globalization-and-rtl.md](./references/globalization-and-rtl.md), [print-and-export.md](./references/print-and-export.md), [accessibility.md](./references/accessibility.md).
- **Quality:** [advanced-patterns.md](./references/advanced-patterns.md), [troubleshooting.md](./references/troubleshooting.md), [registering-license-keys.md](./references/registering-license-keys.md).
