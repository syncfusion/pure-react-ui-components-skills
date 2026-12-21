---
name: treegrid-hierarchical-crud
description: Perform Tree Grid row CRUD programmatically and control where new hierarchical records are inserted.
---

# Tree Grid Hierarchical CRUD

This reference applies to Tree Grid mode only. `Above`, `Below`, and `Child` control placement when adding a new record; they do not move an existing record.

## Set the new-record position

Set `editSettings.newRowPosition` to `'Top'`, `'Bottom'`, `'Above'`, `'Below'`, or `'Child'`. `Top` is the default.

| Position | Placement |
|---|---|
| `Top` | Top of the root hierarchy. |
| `Bottom` | Bottom of the root hierarchy. |
| `Above` | Above the selected row at the same level. |
| `Below` | Below the selected row at the same level. |
| `Child` | Under the selected row. |

`Above`, `Below`, and `Child` need a selected row; without one, the Tree Grid falls back to `Top`.

Register `TreeDataModule` and `EditModule`. Set the desired `newRowPosition` in `EditSettings`.

## Add a record with `GridRef`

For `addRecord(data, index, options)`:

| Argument | Meaning |
|---|---|
| `data` | New record matching the grid's row shape, with a unique primary key. |
| `index` | Optional current-view row index. Use `undefined` when placing by hierarchy. |
| `options` | Tree Grid options; `position` accepts the values in the table above. |

```tsx
// Inside the component that renders the Tree Grid:
const gridRef = useRef<GridRef>(null);
const editSettings: EditSettings = {
  allowEdit: true,
  allowAdd: true,
  allowDelete: true,
  newRowPosition: 'Child',
};
const addEmployee = () =>
  gridRef.current?.addRecord(
    { id: 3, name: 'New Employee' }, // data
    undefined, // index: use hierarchy positioning instead
    { position: 'Child' }, // options
  );

const editSelected = async () => {
  const row = gridRef.current?.getSelectedRows()[0];
  if (row) await gridRef.current?.editRecord(row);
};
const deleteSelected = () => gridRef.current?.deleteRecord();
const save = async () => gridRef.current?.saveDataChanges();
const cancel = async () => gridRef.current?.cancelDataChanges();
```

Import `EditSettings` and `GridRef` from `@syncfusion/react-grid`, and `useRef` from React. Replace the sample record with one matching the grid's data shape and a unique primary key. The `index` is the optional current-view row index; the Tree Grid source examples pass `undefined` when `position` determines placement. Edit and delete act on the selected row; save and cancel operate on the active edit.

See [imperative-api.md](../imperative-api.md) for the general GridRef signatures.

## Constraints & guardrails

- Supply a record matching the grid's data shape and containing a unique primary key.
- `Above`, `Below`, and `Child` require a selected row. Without one, placement falls back to `Top`.
- `index` is a current-view row index; pass `undefined` when `options.position` determines hierarchy placement.
- `newRowPosition` and `addRecord` positions place a new record; they do not move an existing row.
