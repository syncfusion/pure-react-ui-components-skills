---
name: treegrid-cell-editing
description: Configure Tree Grid cell editing for parent and child records, restrict edits with lifecycle events, and edit cells through GridRef methods.
---

# Tree Grid Cell Editing

This reference applies to Tree Grid mode only.

## Enable cell editing and guard changes

Register `TreeDataModule` and `EditModule`, set `editSettings.mode` to `'Cell'`, and mark a unique primary-key column.

```tsx
type ProjectTask = {
  taskId: number;
  taskName: string;
  status: string;
  tasks?: ProjectTask[];
};
const modules = { TreeDataModule, EditModule };
const editSettings: EditSettings = { allowEdit: true, allowDelete: true, mode: 'Cell' };
const gridRef = useRef<GridRef>(null);

const onCellEditStart = (args: RowEditEvent) => {
  if ((args.data as ProjectTask).status === 'In Review') args.cancel = true;
};

const onDataChangeStart = (args: DeleteEvent | SaveEvent) => {
  if (args.action === ActionType.Delete) {
    const records = args.data as ProjectTask[];
    if (records.some((task) => Boolean(task.tasks?.length))) args.cancel = true;
  }
};
const editTask = (taskId: number) => gridRef.current?.editCell(taskId, 'taskName');
const saveCell = async () => await gridRef.current?.saveCellChanges();
const cancelCell = async () => await gridRef.current?.cancelCellChanges();
const updateTask = (taskId: number, name: string) =>
  gridRef.current?.setCellValue(taskId, 'taskName', name, true);

<Grid
  ref={gridRef}
  dataSource={projectPlan}
  isTreeMode={true}
  treeColumnIndex={1}
  treeDataChildrenField="tasks"
  sortSettings={{ enabled: true }}
  editSettings={editSettings}
  toolbar={['Delete']}
  onCellEditStart={onCellEditStart}
  onDataChangeStart={onDataChangeStart}
  modules={modules}
  enableDevMode={false}
>
  <Columns>
    <Column field="taskId" isPrimaryKey={true} allowEdit={false} />
    <Column field="taskName" />
  </Columns>
</Grid>
```

`onCellEditStart` cancels entry to edit mode; `onDataChangeStart` can cancel a save or delete before it is applied. The example blocks editing a task in review and deleting a parent that has children. Import `Grid`, `Columns`, `Column`, `EditSettings`, `GridRef`, `RowEditEvent`, `DeleteEvent`, `SaveEvent`, `ActionType`, `TreeDataModule`, and `EditModule` from `@syncfusion/react-grid`. `projectPlan` is the application's nested data.

`editCell` takes the row's primary-key value and column field. Save or cancel the current edit with `saveCellChanges` or `cancelCellChanges`. `setCellValue` updates without opening the editor; its final argument controls whether the data source is updated. The Tree Grid source calls this argument `isDataSourceChangeRequired`, while the general imperative reference calls it `triggerEvent`; check the installed package type if the distinction matters.

Import `useRef` from React and the listed Grid APIs and event types from `@syncfusion/react-grid`. `projectPlan` is the application's nested data.

## Constraints & guardrails

- Provide a unique primary key for cell editing and GridRef updates; keep that key read-only when it should not be edited.
- Use `onCellEditStart` to cancel entry into cell-edit mode and `onDataChangeStart` to cancel a pending save or delete; these events guard different stages.
- The fourth `setCellValue` argument is named differently in the Tree Grid editing guide and the general imperative reference. Verify the installed package type before relying on its exact meaning.
