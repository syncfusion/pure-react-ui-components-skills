---
name: treegrid-virtualization
description: Use Tree Grid DOM virtualization to render visible hierarchical rows and a buffer while scrolling large tree datasets.
---

# Tree Grid DOM Virtualization

Tree Grid renders visible rows plus a small buffer. Virtualization is enabled by default with `ScrollMode.Auto`, which provides automatic row and column virtualization without requiring server-side data configuration.

To explicitly configure row virtualization, set `VirtualDomType.Row` and provide a grid height:

```tsx
const virtualizationSettings: VirtualizationSettings = {
  type: VirtualDomType.Row,
};

<Grid
  height="500px"
  isTreeMode={true}
  treeColumnIndex={1}
  treeDataChildrenField="children"
  virtualizationSettings={virtualizationSettings}
/>;
```

Import `VirtualizationSettings` and `VirtualDomType` from `@syncfusion/react-grid`; register `TreeDataModule`. There is no separate virtualization module.

## Constraints & guardrails

- Tree Grid uses `ScrollMode.Auto` by default for row and column DOM virtualization; do not describe virtualization as requiring server-side data configuration.
- Register `TreeDataModule`; there is no separate Tree Grid virtualization module.
- Use `VirtualDomType.Row` when explicitly configuring row virtualization. Do not imply that this setting changes the data source or fetches only visible records.
