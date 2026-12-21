---
name: tree-data
description: Hierarchical Tree Data display in the Syncfusion React Data Grid — `isTreeMode`, nested and self-referential hierarchical rendering, sorting/filtering, aggregates. Load for hierarchy rendering; use tree-grid-operations for tree-specific editing, movement, paging, and context menus.
---

# Tree Data (hierarchical grid)

The Tree Grid enables parent-child record relationships inside the tabular surface, with expandable rows driven by a designated tree column. Render hierarchical data either nested (children inline on the parent row) or self-referential (flat dataset with parent-id references).

`TreeDataModule` is required. Without it, `isTreeMode: true` produces an empty grid.

## Enabling tree data

```tsx
import {
  Grid, Columns, Column, Aggregates, AggregateRow, AggregateColumn,
  TreeDataModule, AggregateModule, AggregateType,
} from '@syncfusion/react-grid';

const modules = { TreeDataModule, AggregateModule };
const data = [{
  id: 1, name: 'Parent', costs: 100,
  children: [{ id: 2, name: 'Child', costs: 50 }],
}];

<Grid
  dataSource={data}
  isTreeMode={true}
  modules={modules}
  treeColumnIndex={1}
  treeDataChildrenField="children"
>
  <Columns>
    <Column field="id" isPrimaryKey={true} />
    <Column field="name" />
  </Columns>
  <Aggregates>
    <AggregateRow>
      <AggregateColumn field="costs" type={AggregateType.Sum} format="C2" />
    </AggregateRow>
  </Aggregates>
</Grid>;
```

| Property | Purpose |
|---|---|
| `isTreeMode` | Switches the grid to hierarchical rendering. |
| `treeColumnIndex` | Zero-based column index that hosts the expand / collapse caret. |
| `treeDataChildrenField` | Field name that contains the child array (nested mode). |
| `treeDataIdMapping` | Field name that uniquely identifies each record (self-referential mode). |
| `treeDataParentIdField` | Field name holding the parent record identifier (self-referential mode). |

> Add `isPrimaryKey={true}` to a single column whenever a tree grid also supports editing, selection persistence, or any imperative mutation API.

## Nested data binding

Use when the parent row already owns its child array.

Set `treeDataChildrenField` to the child-array field, as in the enabling example. `treeColumnIndex` controls which column displays the expander icon.

## Self-referential data binding

Use when records are stored flat with parent-id references.

For flat records, set `treeDataIdMapping` to the unique ID field and `treeDataParentIdField` to the parent-ID field; root records use `null` as the parent ID. The grid auto-builds the hierarchy. Sort-friendly record lookup uses `treeDataIdMapping` as the row identifier; resolve duplicates before sending data to the grid.

## Tree-grid filtering

FilterBar, Menu, Excel, and CheckBox modes work with tree data. Filtering preserves the parent-child hierarchy. See [filtering.md](./filtering.md) for mode configuration.

`filterSettings.type` accepts `'FilterBar'` (the default), `'Menu'`, `'Excel'`, and `'CheckBox'`. Per-column filter bar types use `filter.filterBarType`:

| Column | `filter.filterBarType` |
|---|---|
| text | `FilterBarType.TextBox` (default) |
| number | `FilterBarType.NumericTextBox` |
| date | `FilterBarType.DatePicker` |

For `FilterBarType.TextBox`, expressions like `>10`, `=Pending`, and `*Lead*` are supported. `enableFilterBarOperator: true` adds an operator dropdown in FilterBar mode. For example, `filterSettings={{ enabled: true, type: 'CheckBox' }}` enables checkbox filtering.
Import `FilterSettings`, `FilterBarType`, and `FilterModule` from `@syncfusion/react-grid`; register `FilterModule` with `TreeDataModule`. See [filtering.md](./filtering.md) for mode details.

## Tree-grid sorting

Set `sortSettings={{ enabled: true }}` on the Tree Grid. Multi-sort uses Ctrl-click to add a column and Shift-click to remove one. Use `GridRef.sortByColumn`, `clearSort`, or `removeSortColumn` for programmatic sorting; see [sorting.md](./sorting.md).

## Tree-grid aggregates

The Tree Grid honours `<Aggregates>` blocks with `AggregateModule` enabled. The enabling example shows a sum aggregate; multiple `<AggregateRow>` blocks allow several aggregate types per column. `AggregateType.Custom` lets you provide `customAggregate(data, column)` for non-standard calculations:
For template and custom aggregate examples, see [grouping-and-aggregates.md](./grouping-and-aggregates.md).

For Tree Grid-specific [paging modes](./treegrid/paging.md) and [DOM virtualization](./treegrid/virtualization.md), see their focused references.

## Observe hierarchy expansion

Tree Grid exposes `onRowExpand` and `onRowCollapse` when a parent row's child records become visible or hidden. Their event arguments are `RowExpandEvent` and `RowCollapseEvent`.

Use handlers such as `onRowExpand={(args: RowExpandEvent) => console.log(args.data)}` and `onRowCollapse={(args: RowCollapseEvent) => console.log(args.data)}` on the Tree Grid. Import `RowExpandEvent` and `RowCollapseEvent` from `@syncfusion/react-grid`; use the application's row fields when reading `args.data`.

## Constraints & guardrails

- **Missing tree module** is the most common silent failure when `isTreeMode={true}` is set but `TreeDataModule` is not in the `modules` map — the grid renders empty.
- **isPrimaryKey** still matters for tree grids when editing, persistent selection, or `setCellValue` / `setRowData` are in use.
- **Filtering and sorting** preserve parent-child grouping: collapsing a parent hides filtered children only if the parent doesn't match. Use `treeColumnIndex` to choose which column exposes the expand/collapse UI.
- **Aggregates on tree mode** are computed over the data source as a whole; they are *not* per-group summaries. For per-group totals use the regular grouping flow (`groupSettings` + `GroupType.GroupRows`) instead.
- **Self-referential orphan rows**: ensure every `parentId` (except for root rows where `parentId === null`) matches an existing `treeDataIdMapping` value. Orphans render at the root and warn in `onError`.
- **Integration** check: when adding `PinningModule` to a tree grid, pin the row inside the flat visible list — pinning by tree-level grouping is not supported.
