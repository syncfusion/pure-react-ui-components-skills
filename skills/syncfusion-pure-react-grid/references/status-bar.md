---
name: status-bar
description: Status bar counts, selection aggregates, panel positions, value formatters, and custom panels for the Syncfusion React Data Grid. Load when summarizing grid or selection state in a bottom panel.
---

# Status Bar

Use this reference to display counts, selections, aggregates, or custom panels below the Syncfusion React Data Grid. This guidance applies to the Data Grid.

## Enable status panels

Register `StatusBarModule`, then set `statusBarSettings.enabled` and configure `statusBarSettings.items`.

```tsx
import { memo } from 'react';

const modules = { FilterModule, StatusBarModule };
const SummaryPanel = memo((props: StatusBarItemTemplateProps) => (
  <span>{props.totalRowCount ?? 0} records</span>
));
const selectionSettings: SelectionSettings = {
  enabled: true,
  mode: 'Multiple',
  type: 'Cell',
  cellSelectionType: 'Flow',
};
const statusBarSettings: StatusBarSettings = {
  enabled: true,
  items: [
    { type: 'Custom', key: 'summary', position: 'Left', template: SummaryPanel },
    { type: 'SelectionAggregates', position: 'Center', statusPanelParams: { aggregateFunctions: ['Sum', 'Average'] } },
    { type: 'TotalAndFilteredRowCount', position: 'Right' },
  ],
};

<Grid
  dataSource={data}
  filterSettings={{ enabled: true }}
  statusBarSettings={statusBarSettings}
  selectionSettings={selectionSettings}
  modules={modules}
  enableDevMode={false}
/>
```

Built-in item types:

| Type | Summary |
|---|---|
| `TotalRowCount` | Records in the data source. |
| `FilteredRowCount` | Records remaining after filtering or searching. |
| `TotalAndFilteredRowCount` | Total and filtered record counts in one panel. |
| `SelectedRowCount` | Selected rows. |
| `SelectionAggregates` | Aggregates of selected cell values. |
| `Custom` | A React template. |

## Position and format items

Set each item's `position` to `Left`, `Center`, or `Right`. If omitted, items appear on the `Right`.

Use `statusPanelParams.valueFormatter` to format a built-in value. The formatter receives the value, item type, locale, and grid reference.

## Add a custom panel

For `type: 'Custom'`, provide a React component through `template` and pass values the component needs through `statusPanelParams`. Give an item a unique `key` if the mounted panel must later be retrieved with `gridInstance.getStatusPanel(key)`. Import `Grid`, `StatusBarItemTemplateProps`, `StatusBarSettings`, `SelectionSettings`, `FilterModule`, and `StatusBarModule` from `@syncfusion/react-grid`. The sample uses `memo` from React. Include numeric columns in `data` to aggregate their selected cells.

## Aggregate selected cells

To show `SelectionAggregates`, configure cell selection with `selectionSettings.type: 'Cell'`. The default panel includes Sum, Average, Count, Min, and Max; `statusPanelParams.aggregateFunctions` can restrict the displayed functions.

## Constraints & guardrails

- Register `StatusBarModule` and set `statusBarSettings.enabled` to `true`.
- Configure `selectionSettings.type: 'Cell'` before expecting `SelectionAggregates` to summarize selected cells.
- Pass custom panel inputs through `statusPanelParams`; use a unique `key` when retrieving the panel with `getStatusPanel`.
- Use only the documented item positions: `Left`, `Center`, and `Right`.

## Related references

- For row and cell selection, see [selection.md](./selection.md).
- For grid aggregates, see [grouping-and-aggregates.md](./grouping-and-aggregates.md).
