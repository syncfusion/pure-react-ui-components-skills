---
name: treegrid-row-editing
description: Configure Tree Grid row editing, built-in editor types, custom edit templates, and read-only columns.
---

# Tree Grid Row Editing

This reference applies to Tree Grid mode only.

## Configure row editing

Register `TreeDataModule` and `EditModule`. Enable operations in `editSettings`, provide a unique primary key, and add CRUD actions to the toolbar.

| `EditType` | Editor | Data |
|---|---|---|
| `TextBox` | Text box | String |
| `NumericTextBox` | Numeric text box | Numeric types |
| `DropDownList` | Dropdown | Strings with predefined options |
| `CheckBox` | Checkbox | Boolean |
| `DatePicker` | Date picker | Date |

Use `Column.edit.type` to select an editor. Set `allowEdit={false}` to keep a column, such as the primary key, read-only during add and edit.

```tsx
const modules = { TreeDataModule, EditModule };
const editSettings: EditSettings = { allowEdit: true, allowAdd: true, allowDelete: true };
const statusItems = ['Not Started', 'In Progress'];
const statusEditTemplate = (props?: EditTemplateProps) => (
  <DropDownList
    dataSource={statusItems}
    value={(props?.data as { status?: string })?.status}
    onChange={(event) => props?.onChange(String(event.value))}
  />
);

<Grid
  dataSource={treeRows}
  isTreeMode={true}
  treeColumnIndex={1}
  treeDataChildrenField="children"
  editSettings={editSettings}
  toolbar={['Add', 'Edit', 'Delete', 'Update', 'Cancel']}
  modules={modules}
  enableDevMode={false}
>
  <Columns>
    <Column field="id" isPrimaryKey={true} allowEdit={false} />
    <Column field="name" validationRules={{ required: true }} />
    <Column field="startDate" type={ColumnType.Date} edit={{ type: EditType.DatePicker }} />
    <Column field="status" editTemplate={statusEditTemplate} />
  </Columns>
</Grid>
```

The custom template receives the current row through `props.data`; call `props.onChange` with the new editor value. Import `Grid`, `Columns`, `Column`, `EditSettings`, `ColumnType`, `EditType`, `EditTemplateProps`, `TreeDataModule`, and `EditModule` from `@syncfusion/react-grid`; import `DropDownList` from `@syncfusion/react-dropdowns`. `treeRows` is the application's hierarchy data; dropdown values must match its `status` values.

## Constraints & guardrails

- Provide a unique primary key for row editing and CRUD.
- Keep an identifier read-only with `allowEdit={false}` when it should not change.
- A custom edit template must call `props.onChange` with the edited value so the grid receives the update.
- Use an editor and values that match the field's data type; dropdown options must be valid values for that field.
