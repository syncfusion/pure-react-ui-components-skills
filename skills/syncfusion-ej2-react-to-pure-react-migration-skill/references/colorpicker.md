# ColorPicker Migration

This section explains how to migrate the `ColorPicker` component from EJ2 React to React. It provides a detailed comparison of APIs, including props, methods and events.

Component-specific notes for `<ColorPicker>`.

## Properties

| EJ2 React | Pure React | Notes |
| --- | --- | --- |
| `presetColors` | `presets` | Object replaced by an array of `{ label, colors }` objects, e.g. `presets={[{ label: 'Custom', colors: ['#f44336'] }]}`. |
| `showRecentColors` | `ColorPickerSwatchGroup` | Include `<ColorPickerSwatchGroup kind="recent" />` inside `ColorPickerPaletteView` within `ColorPickerPanel`. |
| `modeSwitcher` | `ColorPickerModeSwitcher` | Boolean toggle replaced by composable subcomponent. |
| `showButtons` | `ColorPickerFooter` | Boolean toggle replaced by composable subcomponent. |
| `noColor` | `ColorPickerNoColorButton` | Boolean toggle replaced by composable subcomponent. |
| `enableOpacity` | `ColorPickerAlphaSlider` | Boolean toggle replaced by composable subcomponent. |

`value` (Pure React also adds `defaultValue` for uncontrolled usage), `disabled`, `mode` (`ColorPickerMode.Picker` or `ColorPickerMode.Palette`), `inline` (renders inline instead of in a popup) and `columns` (tiles per row in palette mode) carry over.

Example composition: `<ColorPicker><ColorPickerTrigger /><ColorPickerPanel><ColorPickerPickerView /><ColorPickerFooter /></ColorPickerPanel></ColorPicker>`.

## Events

| EJ2 React | Pure React | Notes |
| --- | --- | --- |
| `change` | `onChange` | Receives `value, previousValue, currentValue, opacity, interacted, event`. |
| `open` / `beforeClose` | `open` and `onOpenChange` | Popup open/close events replaced; `onOpenChange` receives `args.open`. |
