---
name: treegrid-context-menu
description: Configure Tree Grid context menus, feature-dependent default actions, grid- or column-level custom items, and context-menu events.
---

# Tree Grid Context Menu

This reference applies to Tree Grid mode only.

## Enable the context menu

Register `ContextMenuModule` and `TreeDataModule`, then set `contextMenuSettings.enabled` to `true`. Menus can appear on content cells, column headers, and pager elements. Built-in actions depend on which grid features are enabled.

| Target | Feature enabled | Item IDs |
|---|---|---|
| Header | Sorting | `SortAscending`, `SortDescending`, `ClearSort` |
| Content | Editing | `Edit`, `Delete`, `Save`, `Cancel` |
| Content | Selection | `SelectRow`, `ClearRowSelection`, `ClearSelection` |
| Pager | Paging | `FirstPage`, `PrevPage`, `LastPage`, `NextPage` |

The overview also lists expand/collapse actions but does not document their item IDs. Do not invent them. Built-in items are hidden automatically when their feature is disabled.

## Add custom items

Grid-level items are available in all grid areas and use `onContextMenuClick`. Column-level items use `Column.contextMenuItems`; use `onContextMenuOpen` and set `args.items = []` to hide defaults for other columns.

```tsx
const modules = { TreeDataModule, ContextMenuModule, SortModule };
const gridRef = useRef<GridRef>(null);
const contextMenuSettings: ContextMenuSettings = {
  enabled: true,
  items: [
    { id: 'sortTaskName', text: 'Sort Task Name' },
    { id: 'archiveTask', text: 'Archive Task', disabled: true },
  ],
};
const sortSettings: SortSettings = { enabled: true };

const onContextMenuClick = (args: { item: { id?: string } }) => {
  if (args.item.id === 'sortTaskName') {
    gridRef.current?.sortByColumn('taskName', 'Ascending');
  }
};

const onContextMenuOpen = (args: ContextMenuOpenEvent) => {
  if (args.column?.field !== 'status') args.items = [];
  return args;
};

<Grid
  ref={gridRef}
  dataSource={treeRows}
  isTreeMode={true}
  treeColumnIndex={1}
  treeDataChildrenField="children"
  contextMenuSettings={contextMenuSettings}
  sortSettings={sortSettings}
  onContextMenuClick={onContextMenuClick}
  onContextMenuOpen={onContextMenuOpen}
  modules={modules}
>
  <Columns>
    <Column
      field="status"
      contextMenuItems={[{ id: 'sortTaskName', text: 'Sort Task Name' }]}
    />
  </Columns>
</Grid>
```

Import `Grid`, `Columns`, `Column`, `ContextMenuSettings`, `ContextMenuOpenEvent`, `SortSettings`, `GridRef`, `TreeDataModule`, `ContextMenuModule`, and `SortModule` from `@syncfusion/react-grid`, and `useRef` from React. `treeRows` is the application's nested data. Set `disabled` to `true` or `false` on a custom item to control its availability.

## Constraints & guardrails

- Register `ContextMenuModule` and `TreeDataModule`; register the modules for any additional features whose built-in actions should appear.
- Built-in menu items depend on the enabled feature and are hidden when that feature is disabled.
- The overview does not document expand/collapse item IDs. Do not invent IDs to customize those actions.
