# Tab Migration

This section explains how to migrate the `Tab` component from EJ2 React to React. It provides a detailed comparison of APIs, including props, methods and events.

Component-specific notes for `<Tabs>`.

## Properties

| EJ2 React | Pure React | Notes |
| --- | --- | --- |
| `allowDragAndDrop` | `draggable` | Renamed. |
| `cssClass` | `className` | Standard rename. |
| `enableRtl` | `dir` on `Provider` | Use `<Provider dir="rtl">`. |
| `height`, `width` | `style`, `className` | Standard CSS styling, e.g. `style={{ height: '300px', width: '100%' }}`. |
| `items` (`TabItemsDirective` / `TabItemDirective`) | `TabList`, `Tab`, `TabPanels`, `TabPanel` | `<Tabs defaultValue="a"><TabList><Tab value="a">A</Tab></TabList><TabPanels><TabPanel value="a">Content</TabPanel></TabPanels></Tabs>`. |
| `loadOn` | `renderMode` | Values `'Active'`, `'Retained'`, `'All'`. |
| `selectedItem` | `defaultValue` / `value` | Index replaced by tab value identifiers: `defaultValue` for uncontrolled, `value` with `onValueChange` for controlled. |
| `showCloseButton` | `closable` | On the root `Tabs`. |
| item `disabled`, `cssClass` | `disabled`, `className` on `Tab` | Passed as props on `Tab`. |
| item `visible` | Conditional rendering | `{isVisible && <Tab ... />}`. |

`animation`, `headerPlacement`, `overflowMode`, `scrollStep` carry over.

## Events

| EJ2 React | Pure React | Notes |
| --- | --- | --- |
| `dragged` | `onDragStop` | Args: dragged tab `value`, `fromIndex`, `toIndex`, originating event. |
| `focus` | `onFocusChange` | Args carry the newly focused value (`focusedValue`) and previous focused value. |
| `removing` / `removed` | `onClose` | Fires when the close button is clicked or Delete/Backspace is pressed; args include `value`. |
| `selected` / `selecting` | `onValueChange` | Args: new `value`, previous value, originating event. |
