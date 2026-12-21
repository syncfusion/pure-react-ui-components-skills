# Slider Migration

This section explains how to migrate the `Slider` component from EJ2 React to React. It provides a detailed comparison of APIs, including props, methods and events.

Component-specific notes for `<Slider>`.

## Properties

| EJ2 React | Pure React | Notes |
| --- | --- | --- |
| `enabled` | `disabled` | Inverted rename. |
| `limits` | `SliderLimits` | Object replaced by subcomponent: `<SliderLimits><SliderStartHandleLimit start={20} end={40} /><SliderEndHandleLimit start={60} end={80} /></SliderLimits>`. Supports `minStart`, `minEnd`, `maxStart`, `maxEnd`. |
| `ticks` | `SliderTicks` | Subcomponent, e.g. `<SliderTicks placement="Before" />`. |
| `tooltip` | `SliderTooltip` | Subcomponent inside `Slider`. |
| `showButtons` | `SliderIncrementButton`, `SliderDecrementButton` | Subcomponents inside `Slider`. |

`value` (number or `number[]` for range; Pure React also adds `defaultValue` for uncontrolled usage), `min`, `max`, `step`, `orientation` (`Orientation.Horizontal` / `Orientation.Vertical`) and `readonly` carry over.

## Events

| EJ2 React | Pure React | Notes |
| --- | --- | --- |
| `change` / `changed` | `onChange` | Receives `value, previousValue, event`. |
