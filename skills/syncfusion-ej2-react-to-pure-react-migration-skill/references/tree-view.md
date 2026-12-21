# TreeView Migration

This section explains how to migrate the `TreeView` component from EJ2 React to React. It provides a detailed comparison of APIs, including props, methods and events.

Component-specific notes for `<TreeView>`.

## Properties

| EJ2 React | Pure React | Notes |
| --- | --- | --- |
| `allowEditing` | `editable` | Renamed. |
| `allowMultiSelection` | `selectionMode="Multiple"` | Replaced by `selectionMode`. |
| `allowTextWrap` | `textWrap` | Renamed. |
| `showCheckBox` | `selectionMode="Checkbox"` | Replaced by `selectionMode`. |
| `cssClass` | `className` | Standard rename. |
| `enableRtl` | `dir` on `Provider` | Use `<Provider dir="rtl">`. |
| `height` | `style` | Pass `height` through `style` to fix the container height. |
| `fields.dataSource` | `dataSource` | Moves from `fields` to the root. `fields` only maps data field names, e.g. `fields={{ id: 'id', text: 'label', parentId: 'parentId' }}`. |
| `expandedNodes` | `defaultExpandedIds` / `expandedIds` | Uncontrolled / controlled. |
| `selectedNodes` / `checkedNodes` | `defaultSelectedIds` / `selectedIds` | Uncontrolled / controlled. |
| `nodeTemplate` | `TreeViewNodes`, `TreeViewNode`, `TreeViewItemLabel`, `TreeviewLoadIcon`, `TreeViewItemToggle`, `TreeViewItemIcon`, `TreeViewItemCheckbox`, `TreeViewEditInput`, `TreeViewEmptyState` | JSX composition: `<TreeViewNodes>{(ctx) => <TreeViewNode><TreeViewItemLabel>{ctx.item.label}</TreeViewItemLabel></TreeViewNode>}</TreeViewNodes>`. |

`autoCheck`, `checkDisabledChildren`, `checkOnClick`, `dataSource`, `fields`, `disabled`, `expandOn`, `fullRowNavigable`, `fullRowSelect`, `query`, `sortOrder` carry over.

## Methods

| EJ2 React | Pure React | Notes |
| --- | --- | --- |
| `expandAll` | `expandAll` | Expands every loaded node; Pure React adds an optional `ids` parameter to expand a subset of root ids. |
| `collapseAll` | `collapseAll` | Collapses every expanded node; Pure React adds an optional `ids` parameter to collapse a subset of root ids. |

## Events

| EJ2 React | Pure React | Notes |
| --- | --- | --- |
| `actionFailure` | `onError` | Renamed. |
| `keyPress` | `onKeyPress` | Renamed. |
| `nodeClicked` | `onItemClick` | Renamed. |
| `nodeCollapsed` / `nodeCollapsing` / `nodeExpanded` / `nodeExpanding` | `onExpandedChange` | Merged into one event. |
| `nodeEdited` / `nodeEditing` | `onNodeEdit` | Merged into one event. |
| `nodeSelected` / `nodeSelecting` / `nodeChecked` / `nodeChecking` | `onSelectedChange` | Merged into one event. |
