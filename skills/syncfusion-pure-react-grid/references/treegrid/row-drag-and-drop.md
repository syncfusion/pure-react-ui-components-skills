---
name: treegrid-row-drag-and-drop
description: Configure Tree Grid row reordering, multi-row dragging, cross-grid transfers, drop indicators, and row-drag lifecycle events.
---

# Tree Grid Row Drag and Drop

This reference applies to Tree Grid mode only.

Register `TreeDataModule` and `ReorderModule`; use a unique primary key. For multi-row dragging, enable multiple selection. Users can select rows with Ctrl or Shift.

```tsx
type TreeRow = { id: string };

const modules = { TreeDataModule, ReorderModule };
const selectionSettings: SelectionSettings = {
  enabled: true,
  mode: SelectionMode.Multiple,
};
const lockedIds = new Set(['locked-row']);

const onRowDragStart = (args: RowDragEventArgs) => {
  const rows = args.data as TreeRow[];
  if (rows.some((row) => lockedIds.has(row.id))) args.cancel = true;
};
const onRowDrag = (args: RowDragEventArgs) => console.log(args.dropIndex);
const onRowDrop = (args: RowDragEventArgs) => console.log(args.data);

<Grid
  dataSource={treeRows}
  isTreeMode={true}
  treeColumnIndex={1}
  treeDataIdMapping="id"
  treeDataParentIdField="parentId"
  dragAndDropSettings={{ enabled: true }}
  selectionSettings={selectionSettings}
  onRowDragStart={onRowDragStart}
  onRowDrag={onRowDrag}
  onRowDrop={onRowDrop}
  modules={modules}
  enableDevMode={false}
>
  <Columns>
    <Column field="id" isPrimaryKey={true} />
    <Column field="name" />
  </Columns>
</Grid>
```

Import `Grid`, `Columns`, `Column`, `TreeDataModule`, `ReorderModule`, `SelectionSettings`, `SelectionMode`, and `RowDragEventArgs` from `@syncfusion/react-grid`. For nested data, use `treeDataChildrenField` instead of `treeDataIdMapping` and `treeDataParentIdField`. `args.data` contains dragged records, `fromIndex` is the starting index, and `dropIndex` is the current or final index. Set `args.cancel = true` in `onRowDragStart` to reject a drag. Use `onRowDrop` for follow-up work or persistence.

Drop indicators show the result: a dotted outline makes the dragged row a child of the target; a line above or below places it at the target's level; a partial line after the tree indent makes it a sibling, preserving the target's parent. An invalid-drop indicator marks an unsupported position.

For transfers between Tree Grids, set the source grid's `dragAndDropSettings` to `{ enabled: true, targetID: 'destination-tree' }`, set the destination grid's `id` to `"destination-tree"` and enable dragging there. Dropping on the destination moves the row between grids.

## Constraints & guardrails

- Use a unique primary key for stable row identity.
- Do not select a parent and its child together for one multi-row drag; that combination cannot be dragged as a multi-row selection. To move a subtree, drag only the parent; its children move with it.
- For cross-grid transfers, the source `targetID` must match the destination grid's `id`, and dragging must be enabled on both grids.
- Treat the invalid-drop indicator as a rejected position; do not assume every hierarchy level accepts every drop.
