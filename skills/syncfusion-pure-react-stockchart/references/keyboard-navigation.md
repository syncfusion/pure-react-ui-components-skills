# Keyboard Navigation Reference

This file lists the keyboard behavior of `StockChart` as implemented in source: bar selection in the chart, the top toolbar and its menus, the Data Table dialog, the drawing palette, and drawing editing and creation. Behavior is taken from `StockChartView.tsx`, `ToolbarMenu.tsx`, `StockChartTopToolbar.tsx`, `StockChartDataTable.tsx`, `src/drawing-tool/user-interaction/keyboard.ts` and the related hooks, and checked against `spec/`.

## Chart area: bar selection

The keyboard handler is attached to the chart container and runs only when the event target is inside the chart host (`.sf-stock-chart-chart-host`). It ignores events with `Alt`, `Ctrl` or `Cmd` held.

| Key | Action |
| --- | --- |
| `ArrowRight` | Selects the next bar. With no selection, selects the last visible bar. |
| `ArrowLeft` | Selects the previous bar. With no selection, selects the last visible bar. |
| `Home` | Selects the first visible bar. |
| `End` | Selects the last visible bar. |
| `Escape` | Clears the selection (only when a bar is selected). |
| `P` or `p` | Pins or unpins the legend at the selected bar (only when a bar is selected). |

Details:

- The selection index is clamped to the visible range (`visibleIndex`). Keys do not move outside it.
- Each keyboard selection raises `pointSelect` (`StockChartPointSelectEvent`: `name`, `cancel`, `index`, `time`, `source`) with `source: 'Keyboard'`. Setting `cancel` rejects the selection. Clearing with `Escape` reports `index: null`.
- When the selection is accepted, a live-region announcement is made: formatted time followed by `open`, `high`, `low` and `close` values.
- `P` toggles the pinned legend and raises `legendPinChange` (`time` is the bar time, or `null` when unpinned).

```tsx
<StockChart
  pointSelect={(args) => {
    if (args.source === 'Keyboard') { console.log('bar', args.index, args.time); }
  }}
  legendPinChange={(args) => console.log('pinned at', args.time)}
>
  {/* series */}
</StockChart>
```

Accessibility props on the root (`accessibility`, `focusOutline`) control the accessible name, role, `focusable` and `tabIndex` of the chart container. The root element has `role="region"` and `aria-label="Stock chart"`. See `StockChartAccessibilityProps` in `interfaces.tsx` for the accessibility props.

## Zoom and pan

The chart has no keyboard shortcuts for zooming or panning. Zoom and pan use the pointer:

- Mouse wheel zoom: `StockChartZoomSettings.mouseWheelZoom` (default `false`).
- Selection zoom: `selectionZoom` (default `false`). Pinch zoom: `pinchZoom` (default `false`).
- Drag pan: `pan` (default `false`). Panning by drag is applied only when the active drawing tool is `Select` or `Pan`.
- The top toolbar zoom buttons (`ZoomIn`, `ZoomOut`, `Pan`, `Reset`) are keyboard-operable buttons (see below).

Do not document or promise keys such as `+`, `-` or `PageUp` for zooming. They are not implemented.

## Top toolbar

The top toolbar has `role="toolbar"` and `aria-label="Stock chart toolbar"`. It contains groups "Chart tools" and "Export and data tools".

| Key | Action |
| --- | --- |
| `Tab` / `Shift+Tab` | Moves into and out of the toolbar. |
| `ArrowRight` / `ArrowLeft` | Moves focus between toolbar buttons, wrapping at the ends. Reversed in RTL (`direction: rtl`). |
| `Home` / `End` | Focuses the first or last toolbar button. |

Arrow handling skips events with `Alt`, `Ctrl` or `Cmd`, and skips targets inside the period host, menus, dialogs and listboxes (those handle their own keys). Only enabled buttons with `tabIndex >= 0` take part.

### Menu buttons

Toolbar menus (for example chart type, indicators, trendlines, export) use `aria-haspopup="menu"` and `aria-expanded`.

| Key | On the button | Inside the open menu |
| --- | --- | --- |
| `Enter` / `Space` | Opens the menu and focuses the checked item. | Activates the focused item. |
| `ArrowDown` | Opens the menu and focuses the first item. | Next item, wrapping. |
| `ArrowUp` | Opens the menu and focuses the last item. | Previous item, wrapping. |
| `Home` / `End` | | First or last enabled item. |
| `Escape` | | Closes the menu and returns focus to the button. |
| `Tab` | | Closes the menu (focus continues in tab order). |

Menu items have `tabIndex=-1` and are reached by arrow keys.

## Data Table dialog

Open it with the toolbar button (`aria-haspopup="dialog"`, label "Open data table").

| Key | Action |
| --- | --- |
| `Escape` | Closes the dialog and returns focus to the Data Table button. |
| `Tab` / `Shift+Tab` | Cycles focus inside the dialog (focus trap). |
| `Enter` / `Space` on a row | Selects that row and, when selection sync is on, selects the matching bar (`pointSelect` with `source: 'DataTable'`). |

Rows are focusable (`tabIndex=0`) only when selection is allowed.

## Drawing palette

The palette has `role="toolbar"`, `aria-label="Drawing tools"` and `aria-orientation` (vertical in StockChart).

| Key | Action |
| --- | --- |
| `ArrowDown` / `ArrowUp` | Next or previous button when vertical. |
| `ArrowRight` / `ArrowLeft` | Next or previous button when horizontal. |
| `Home` / `End` | First or last enabled palette button. |
| `Enter` / `Space` | Activates the button (native buttons). |

Group buttons that have a flyout (`aria-haspopup="menu"`):

| Key | Action |
| --- | --- |
| `ArrowRight` | Opens the flyout and focuses the checked tool. |
| `Escape` | Closes an open flyout, focus stays on the group button. |
| Click or `Enter` on the active group tool | Toggles the flyout. |

Inside the flyout (`role="menu"`, items are `menuitemradio`): `ArrowDown` and `ArrowUp` move with wrapping, `Home` and `End` jump, `Escape`, `ArrowLeft` and `Tab` close it and return focus to the group button. Selecting an item activates the tool and returns focus to the group button.

## Undo and redo shortcuts

Registered by the palette on `document` while it is mounted. They apply only when focus is inside the chart root or the last pointer press was inside it (and the key target is `body`).

| Keys | Action |
| --- | --- |
| `Ctrl+Z` / `Cmd+Z` | Undo (only when `canUndo`). |
| `Ctrl+Y` / `Cmd+Y`, `Ctrl+Shift+Z` / `Cmd+Shift+Z` | Redo (only when `canRedo`). |

They are ignored in inputs, textareas, selects and editable elements, and when the event is already `defaultPrevented`.

## Drawing area (creation and editing)

The drawing overlay capture element has `role="application"`, `tabIndex=0` and an `aria-label` that names the active tool. A polite live region announces status. Keys are handled in `handleKeyDown` (`keyboard.ts`) with this priority: undo and redo, then creation (if a creation tool is active), then selection and editing.

`mod` below means `Ctrl` or `Cmd`.

### Undo and redo (inside the drawing area)

| Keys | Action |
| --- | --- |
| `mod+Z` | Undo. |
| `mod+Y` or `mod+Shift+Z` | Redo. |

### Creating a drawing (a creation tool is active)

| Key | Action |
| --- | --- |
| `ArrowLeft`, `ArrowRight`, `ArrowUp`, `ArrowDown` | Move the placement cursor by 4 px. `Shift` moves by 20 px. The cursor is clamped to the plot. It starts at the plot center. |
| `Enter` or `Space` | Places an anchor at the cursor. |
| `Enter` (multi-point or freehand tool with enough anchors) | Finishes the drawing. |
| `Backspace` | Removes the last placed anchor, or cancels when only one remains. |
| `Escape` | Cancels the in-progress drawing and announces "Drawing cancelled". If nothing is in progress, switches the active tool to `Select`. |

Keyboard placement does not use magnet snapping with the modifier.

### Selecting and editing (Select tool)

The focused drawing is identified by `data-drawing-id`.

| Keys | Action |
| --- | --- |
| `Enter` or `Space` on a focused drawing | Selects it. With `Shift`, adds it to the selection. (Ignored with `Alt`.) |
| `mod+A` | Selects all visible drawings. |
| `Escape` | Clears the selection. |
| `Delete` or `Backspace` | Removes the selected drawings (subject to `allowDelete`). |
| `ArrowLeft/Right/Up/Down` | Nudges the selection by 1 px. `Shift` nudges by 10 px. (Subject to `allowEditing`.) |
| `mod+D` | Duplicates the selection. |
| `mod+G` | Groups the selection. `mod+Shift+G` ungroups it. |
| `mod+L` | Locks the selection, or unlocks it when the first selected drawing is locked. |
| `F2` | Edits the text of the first selected drawing (only tools with a `text` param). |
| `Alt+Enter` | Opens the settings dialog of the first selected drawing. |

Handled keys call `preventDefault` and `stopPropagation`, so the page does not scroll on arrow nudges.

### Drawing manager, text editor and settings dialog

- Manager panel (`showManager`): `Escape` closes it; `F2` renames the focused row; in the rename field `Enter` commits and `Escape` cancels. Key events inside the panel do not propagate to the chart.
- Text editor: `Enter` (without `Shift`) commits, `Escape` cancels.
- Settings dialog: `Escape` closes it and `Tab` stays inside it. Arrow keys switch tabs in its tablist.

## Verified rules

- Bar keyboard selection: `spec/stock-chart/stock-chart-interaction.spec.tsx` (ArrowRight selects the last visible bar, Home and End jump, Escape clears, `p` and `P` toggle the pin, modifier keys and events outside the host are ignored).
- Drawing palette and shortcuts: `spec/drawing-tool/toolbar-keyboard.spec.tsx` and `toolbar-keyboard-accessibility.spec.tsx`.

## Common mistakes

- Dispatching key events on `.sf-stock-chart-chart-container`: the handler requires the target to be inside `.sf-stock-chart-chart-host`.
- Expecting `Ctrl+ArrowRight` to move the selection. Modified arrows are ignored by the chart handler.
- Expecting keys to zoom or pan the chart.
- Expecting the chart's `P` shortcut when no bar is selected. It does nothing until a bar is selected.
- Forgetting that `Escape` with a creation tool active but no drawing in progress switches back to `Select`.

## See also

- [Drawing tool overview](drawing-tool.md)
- [Persistence and state](drawing-tool/persistence-and-state.md)
- [Overview](overview.md)
