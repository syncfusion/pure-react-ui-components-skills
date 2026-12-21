---
name: adaptive-view
description: Adaptive rendering in the Syncfusion React Data Grid — touch-friendly dialogs, vertical card-like rows, horizontal row layout, and runtime layout switching. Load when building responsive grid experiences for mobile or tablet screens.
---

# Adaptive View

Use this reference for adaptive rendering in the Syncfusion React Data Grid. This guidance applies to the Data Grid.

## Enable adaptive rendering

Inside the component that renders the grid, register `AdaptiveModule` in its `modules` map and set `adaptiveSettings.enabled` to `true`. Set `adaptiveSettings.dialogTarget` to a selector for the container where adaptive dialogs and popups should render.

```tsx
// Declare at module scope.
const modules = { AdaptiveModule };

// Inside the component that renders the grid.
const [rowRenderingMode, setRowRenderingMode] = useState<RowRenderingMode>(
  RowRenderingMode.Vertical,
);
const adaptiveSettings: AdaptiveSettings = {
  enabled: true,
  dialogTarget: '#grid-dialog-target',
  rowRenderingMode,
};

<div id="grid-dialog-target">
  <button
    onClick={() =>
      setRowRenderingMode((mode) =>
        mode === RowRenderingMode.Vertical
          ? RowRenderingMode.Horizontal
          : RowRenderingMode.Vertical,
      )
    }
  >
    Toggle row layout
  </button>
  <Grid
    dataSource={data}
    adaptiveSettings={adaptiveSettings}
    modules={modules}
    enableDevMode={false}
  />
</div>;
```

Adaptive rendering uses touch-friendly interaction patterns and displays filtering, sorting, and editing interfaces in mobile-friendly overlays. The default row layout is horizontal; `Vertical` renders records as card-like blocks. Import `useState` from React and `AdaptiveSettings`, `AdaptiveModule`, and `RowRenderingMode` from `@syncfusion/react-grid`. Keep the dialog target mounted in the DOM and aligned with the selector supplied to `dialogTarget`.

## Constraints & guardrails

- Register `AdaptiveModule`; configuring `adaptiveSettings` without the module does not enable the documented feature.
- Keep the element selected by `dialogTarget` mounted while adaptive dialogs are in use.
- Use `rowRenderingMode` only to change presentation; it does not change the row data shape.

## Related references

- For filter controls and date filters, see [filtering.md](./filtering.md).
- For editing modes, see [editing-modes.md](./editing-modes.md).
