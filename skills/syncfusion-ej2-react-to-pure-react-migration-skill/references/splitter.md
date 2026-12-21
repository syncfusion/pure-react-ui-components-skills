# Splitter Migration

This section explains how to migrate the `Splitter` component from EJ2 React to React. It provides a detailed comparison of APIs, including props, methods and events.

Component-specific notes for `<Splitter>`.

## Properties

| EJ2 React | Pure React | Notes |
| --- | --- | --- |
| `enableRtl` | `dir` on `Provider` | Use `<Provider dir="rtl">`. |
| `height`, `width` | `style` | `style={{ height: '300px', width: '100%' }}`; pixels or percentages. |
| `orientation` | `orientation` | Supported in both. String `Horizontal`/`Vertical` map to `Orientation.Horizontal`/`Orientation.Vertical`. |
| `paneSettings` (`content`, `size`) | `SplitterPanel`, `SplitterGutter`, `defaultSizes` | Declare panels separated by gutters: `<Splitter defaultSizes={['25%','75%']}><SplitterPanel>Left</SplitterPanel><SplitterGutter /><SplitterPanel>Right</SplitterPanel></Splitter>`. `content` maps to panel children, `size` to `defaultSizes`; use `sizes` for controlled mode. |
| `paneSettings` (`min`, `max`) | `minSize`, `maxSize` on `SplitterPanel` | Pixels or percentages. |
| `paneSettings` (`resizable`) | `resizable` on `SplitterGutter` | Controls whether panels on both sides of the gutter can be resized by drag and keyboard. |
| `paneSettings` (`collapsible`) | `SplitterFirstButton`, `SplitterSecondButton` | Place inside `SplitterGutter`: `<SplitterGutter><SplitterFirstButton /><SplitterHandle /><SplitterSecondButton /></SplitterGutter>`. First collapses/restores the panel before the gutter, second the panel after it. |
| `paneSettings` (`cssClass`) | `className` on `SplitterPanel` | Merged onto the panel. |

## Events

| EJ2 React | Pure React | Notes |
| --- | --- | --- |
| `collapsed` / `expanded` | `onCollapse` | Fires when a panel is collapsed or expanded. |
| `resizing` | `onResize` | Fires while a handle is dragged or keyboard-resized and pane sizes change. |
