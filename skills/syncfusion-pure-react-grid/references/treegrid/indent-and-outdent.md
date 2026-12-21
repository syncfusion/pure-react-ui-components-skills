---
name: treegrid-indent-and-outdent
description: Configure Tree Grid Indent and Outdent toolbar actions and cancel restricted hierarchy changes through documented events.
---

# Tree Grid Indent and Outdent

This reference applies to Tree Grid mode only. Register `TreeDataModule` and `ReorderModule`, then add `Indent` and `Outdent` to the toolbar.

- `Indent` moves the selected row under its previous sibling, making it that sibling's child.
- `Outdent` moves the selected row one level up and places it after its former parent.

The grid updates the hierarchy and row levels.

## Cancel a restricted action

Use `onRowSelect` to track the selected record. The toolbar item IDs end in `_indent` and `_outdent`; cancel a disallowed operation in `onToolbarItemClick`:

```tsx
const [selectedEmployee, setSelectedEmployee] = useState<Employee | null>(null);
const onRowSelect = (args: RowSelectEvent) =>
  setSelectedEmployee(args.data as Employee);
const onRowDeselect = () => setSelectedEmployee(null);

const onToolbarItemClick = (args: ToolbarClickEvent) => {
  if (
    args.item?.id?.endsWith('_indent') &&
    selectedEmployee?.role === 'Engineering Manager'
  ) {
    args.cancel = true;
  }
};
```

Pass `toolbar={['Indent', 'Outdent']}` and the three handlers above to the Tree Grid. Register `TreeDataModule` and `ReorderModule`. Import `useState` from React and `RowSelectEvent` and `ToolbarClickEvent` from `@syncfusion/react-grid`; define `Employee` for the application's row shape. Adapt the restriction to application rules.

## Constraints & guardrails

- Indent and Outdent operate on the selected row; its child rows move with it.
- Use the toolbar actions. The documentation does not describe imperative Indent or Outdent methods.
- Cancel a restricted toolbar action through `onToolbarItemClick`; the documented item IDs end in `_indent` and `_outdent`.
