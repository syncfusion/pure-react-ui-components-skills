---
name: filtering
description: Filtering modes and operators for the Syncfusion React Data Grid — FilterBar, Menu, Excel, CheckBox, advanced rules, date ranges, DateTimePicker, and programmatic filtering. Load when configuring column filters, nested rules, or date-based filtering.
---

# Filtering

The grid ships **four** distinct filter UI modes, all driven by `filterSettings`:

| Mode | UI |
|---|---|
| `'FilterBar'` (default) | One input per column header with built-in operators |
| `'Menu'` | Per-column popup with operator dropdowns + combined AND/OR predicates |
| `'Excel'` | Excel-style popup with searchable checkbox list, sort, operator list |
| `'CheckBox'` | Checkbox list with virtual scroll, search, "Add current selection" |

All four share the same `Column.filter` API and the same `onFilter` lifecycle event.

## Enable

```tsx
import { Grid, FilterModule, FilterSettings, SortSettings, PageSettings } from '@syncfusion/react-grid';

const modules = { FilterModule };
const [sort]   = useState<SortSettings>({ enabled: true });
const [filter] = useState<FilterSettings>({ enabled: true, type: 'CheckBox' });
const [page]   = useState<PageSettings>({ enabled: true, pageSize: 8, pageCount: 4 });

<Grid dataSource={data} sortSettings={sort} filterSettings={filter} pageSettings={page} modules={modules} />
```

## `FilterSettings` shape

```ts
{
  enabled: boolean;                          // default false
  type?: 'FilterBar' | 'Menu' | 'Excel' | 'CheckBox';   // default 'FilterBar'
  mode?: 'Immediate' | 'OnEnter';             // default 'Immediate'
  immediateModeDelay?: number;               // default 1500 ms
  caseSensitive?: boolean;                   // default false
  ignoreAccent?: boolean;                    // default false
  columns?: FilterPredicates[];              // initial/preset filter set
  operators?: Partial<Record<OperatorGroup, Array<{ value: string; text: string }>>>;
  enableFilterBarOperator?: boolean;         // only with type 'FilterBar'
}
```

`OperatorGroup` values for `operators` (Menu mode only): `stringOperator`, `numberOperator`, `dateOperator`, `datetimeOperator`, `dateonlyOperator`, `booleanOperator`.

## Filter modes

### FilterBar (default)

Per-column header input. Mode `Immediate` applies on a `1500ms` debounce; mode `OnEnter` waits for Enter (recommended for remote backends).

Filter-bar expressions (TextBox only — not NumericTextBox/DatePicker): symbols like `=`, `!=`, `>`, `<`, `>=`, `<=`, `*`, `%`. Custom `filterBarType` disables expression syntax.

```tsx
<Column field="EnergyConsumption" headerText="Energy"
        filter={{ filterBarType: FilterBarType.NumericTextBox }} />
<Column field="StartDate" type={ColumnType.Date} format="yMd"
        filter={{ filterBarType: FilterBarType.DatePicker }} />
<Column field="Amount" format="C2" textAlign={TextAlign.Right}
        filter={{ filterBarType: FilterBarType.NumericTextBox }} />
```

Operator dropdown — toggle via `enableFilterBarOperator: true` (FilterBar only). Combine with per-column `filter.operator` (default) and `filter.filterOperators` (whitelist).

### Menu

Popup with operator dropdowns and type-specific input controls. Supports AND/OR predicates inside the popup.

```tsx
const [filter] = useState<FilterSettings>({ enabled: true, type: 'Menu' });
<Grid filterSettings={filter} ... />
```

Restrict operator lists:

```tsx
filterSettings: {
  enabled: true, type: 'Menu',
  operators: {
    stringOperator: [{ value: 'contains', text: 'Includes' }, { value: 'startsWith', text: 'Begins with' }],
    numberOperator: [{ value: 'greaterThan', text: 'Above' }],
  },
}
```

Date range preset:

```tsx
filterSettings: {
  enabled: true, type: 'Menu',
  columns: [
    { field: 'OrderDate', operator: 'greaterThanOrEqual', value: new Date(2025, 1, 1) },
    { field: 'OrderDate', operator: 'lessThanOrEqual', value: new Date(2025, 2, 31), predicate: 'and' },
  ],
}
```

### Excel

```tsx
const [filter] = useState<FilterSettings>({ enabled: true, type: 'Excel' });
```

Excel-style popup with searchable checkbox list, sort options, value search, operator list. Combine with `mode: 'Immediate'` for instant filtering on selection.

Per-column override: `<Column filter={{ type: 'CheckBox' }} />` to flip a single column to checkbox dropdown.

`onFilterDialogBeforeOpen` event lets you mutate popup options: `args.options.disableSearchOption`, `args.options.disableSortOption`, `args.options.dataSource`. `args.columnName: string` is the column id.

### CheckBox

```tsx
const [filter] = useState<FilterSettings>({ enabled: true, type: 'CheckBox' });
```

Virtualized checklist with search. After a search, an "Add current selection" option enables cumulative selections.

Per-column `<Column filter={{ type: 'Excel' }} />` flips one column to Excel-style.

## `FilterPredicates` (initial/preset + custom paths)

```ts
{
  field: string;
  operator: string;                          // any operator below
  value: string | number | Date | boolean | null;
  predicate?: 'and' | 'or';                  // join with same-field siblings
  ignoreAccent?: boolean;
}
```

## Filter operators

| Operator | String | Number/Date/Boolean |
|---|---|---|
| `startsWith`, `endsWith`, `contains`, `doesNotStartWith`, `doesNotEndWith`, `doesNotContain` | ✓ | |
| `equal`, `notEqual` | ✓ | ✓ |
| `greaterThan`, `greaterThanOrEqual`, `lessThan`, `lessThanOrEqual`, `between` | | ✓ |
| `in`, `notIn` | | ✓ |
| `isNull`, `isNotNull` | ✓ | |
| `isEmpty`, `isNotEmpty` (string only) | ✓ | |
| `wildcard` (uses `*`) | ✓ | |
| `like` (uses `%`) | ✓ | |

Wildcard pattern table (`*` semantics):
- `Tom*Lee` — starts with Tom, ends with Lee.
- `Tom*` — starts with Tom.
- `*Lee` — ends with Lee.
- `*Tom*` — contains Tom.

LIKE pattern table (`%` semantics):
- `%Tom Lee%` — contains "Tom Lee".
- `Tom Lee%` — ends with "Tom Lee".
- `%Tom Lee` — starts with "Tom Lee".

## Column-level filter config

```tsx
type ColumnFilterParams = {
  filterBarType?: FilterBarType;             // TextBox (default) / NumericTextBox / DatePicker
  operator?: string;                         // default per type
  filterOperators?: string[];                // whitelist
  type?: 'Excel' | 'CheckBox';               // override global type for this column
  params?: Partial<...> & { labelMode?: string };   // forwards props to the input
  filterTemplate?: (props: { column: ColumnProps }) => React.ReactElement;
};
```

```tsx
<Column field="Priority" headerText="Priority"
        filter={{ filterBarType: FilterBarType.TextBox, operator: 'startsWith', filterOperators: ['startsWith', 'contains', 'equal'] }} />
```

`Column.allowFilter={false}` disables the filter input / menu icon for a column.

### Custom filter template

```tsx
const filterTemplate = useCallback((props?: { column: ColumnProps }) => {
  const field = props?.column?.field;
  const op    = props?.column?.filter?.operator ?? 'contains';

  const onChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    const v = e.target.value;
    if (!v) gridRef.current?.clearFilter([field]);
    else gridRef.current?.filterByColumn(field, op, v);
  };

  const onKey = (e: React.KeyboardEvent) => {
    if (e.key === 'Enter') {
      const v = (e.target as HTMLInputElement).value;
      gridRef.current?.filterByColumn(field, op, v);
    }
  };

  return <input onChange={onChange} onKeyUp={onKey} placeholder="Filter…" />;
}, []);

<Column field="Customer" filterTemplate={filterTemplate} />
```

For DatePicker/NumericTextBox/DropDownList inside a template, mirror the OnEnter pattern (`e.keyCode === 13`) via `onKeyUp`.

To suppress the default filter input on a template column while keeping the filter row visible: return `<span />` from `filterTemplate`.

## Programmatic filter

```tsx
const gridRef = useRef<GridRef>(null);

// Apply
gridRef.current?.filterByColumn(
  'Customer',
  'contains',
  'VINET',
  /*predicate*/ undefined,  // 'and' | 'or' (only when adding a second predicate)
  /*matchCase*/ undefined,  // boolean; only adds another predicate
  /*ignoreAccent*/ undefined);

// Clear all
gridRef.current?.clearFilter();

// Clear specific columns
gridRef.current?.clearFilter(['Customer', 'Country']);
```

The last three arguments apply **only** when adding a second predicate to the same column (i.e., creating a compound condition); they're ignored on the first predicate.

### Asynchronous programmatic filtering

When the filter triggers a server round-trip or a downstream action must wait for completion, use the async variants. Both return `Promise` that resolves once the filter has been applied (including any data request):

```tsx
// Apply a filter asynchronously
await gridRef.current?.filterByColumnAsync('Status', 'equal', 'Not Started');

// Clear filters asynchronously; pass an array to clear a subset
await gridRef.current?.clearFilteringAsync();
await gridRef.current?.clearFilteringAsync(['Status']);
```

Use these whenever the filter changes a server-side page slice — the resolved promise guarantees subsequent calls (`pdfExport()`, `getData(false)`) read the filtered dataset.

## Initial filter

`filterSettings.columns` declares an initial/preset filter set applied at mount:

```tsx
const [filterSettings] = useState<FilterSettings>({
  enabled: true,
  columns: [
    { field: 'GuestName', operator: 'equal', value: 'Anika Bose' },
    { field: 'RoomType', operator: 'equal', value: 'Suite', predicate: 'and' },
    { field: 'CheckInDate', operator: 'greaterThanOrEqual', value: new Date(2025, 0, 1), predicate: 'and' },
  ],
});
```

`ignoreAccent` (per-predicate or global) treats accented characters as identical at compare time: é == e, ñ == n. Useful for name-based filtering on multilingual data.

## Case-sensitive and accent-insensitive filtering

```tsx
// Case-sensitive
const [filterSettings] = useState<FilterSettings>({
  enabled: true,
  caseSensitive: true,
});

// Accent-insensitive
const [filterSettings] = useState<FilterSettings>({
  enabled: true,
  ignoreAccent: true,
  columns: [{ field: 'CustomerName', operator: 'contains', value: 'José', ignoreAccent: true }],
});
```

When `filterByColumn(...)` is used, the global `caseSensitive`/`ignoreAccent` toggle on `FilterSettings` is overridden by the explicit `caseSensitive` or `ignoreAccent` argument the predicate carries.

## Menu filter custom operator list

In `Menu` mode, restrict the operator dropdowns per type:

```tsx
const [filterSettings] = useState<FilterSettings>({
  enabled: true,
  type: 'Menu',
  operators: {
    stringOperator: [
      { value: 'contains',    text: 'Includes' },
      { value: 'startsWith',  text: 'Begins With' },
      { value: 'endsWith',    text: 'Ends With' },
    ],
    numberOperator: [
      { value: 'greaterThan', text: 'Above' },
      { value: 'lessThan',    text: 'Below' },
    ],
    dateOperator: [
      { value: 'greaterThan', text: 'After' },
      { value: 'lessThan',    text: 'Before' },
    ],
    booleanOperator: [
      { value: 'equal',       text: 'Matches' },
      { value: 'notEqual',    text: 'Excludes' },
    ],
  },
});
```

Operator groups (Menu mode only): `stringOperator`, `numberOperator`, `dateOperator`, `datetimeOperator`, `dateonlyOperator`, `booleanOperator`.

## Excel filter — immediate mode

In `Excel` mode, filters apply as checkbox state changes without an explicit Apply action:

```tsx
const [filterSettings] = useState<FilterSettings>({
  enabled: true,
  type: 'Excel',
  mode: 'Immediate',
});
```

The same `mode: 'Immediate'` switch works for `Menu` filter and FilterBar (`'FilterBar'`).

## `onFilter` event

```ts
FilterEvent: {
  action: ActionType.Filtering | ActionType.ClearFiltering;
  currentFilterColumn: ColumnProps;
  currentFilterPredicate: FilterPredicates | FilterPredicates[];
}
```

```tsx
const handleFilter = useCallback((args: FilterEvent) => {
  if (args.action === ActionType.Filtering) {
    const p = Array.isArray(args.currentFilterPredicate) ? args.currentFilterPredicate[0] : args.currentFilterPredicate;
    console.log(`Filtered ${p?.field} ${p?.operator} ${p?.value}`);
  }
}, []);
<Grid onFilter={handleFilter} ... />
```

## Custom filtering (programmatic / state-driven)

Two patterns:

**State-driven:** keep `FilterSettings` in state, mutate `filterSettings.columns`:

```tsx
const [filter, setFilter] = useState<FilterSettings>({ enabled: true });
const addPredicate = (field: string, op: string, val: string) => setFilter(prev => ({
  ...prev,
  columns: [...(prev.columns ?? []), { field, operator: op, value: val }],
}));
```

**Ref-driven:** call `gridRef.current?.filterByColumn` / `clearFilter` directly.

For search-as-you-type:

```tsx
import { debounce } from '@syncfusion/react-base';
const debounced = useMemo(() =>
  debounce((v: string) => gridRef.current?.filterByColumn('Product', 'contains', v), 300),
  [gridRef]);
useEffect(() => { debounced?.(searchTerm); }, [searchTerm]);
```

## Common patterns

| Need | Configuration |
|---|---|
| Inline header filter | default (FilterBar + `mode: 'Immediate'`) |
| Apply on Enter | `filterSettings={{ mode: 'OnEnter' }}` |
| Excel-like dropdown | `filterSettings={{ type: 'Excel' }}` |
| Multi-condition per column | `Menu` mode, set `predicate: 'and'/'or'` in `columns` |
| Whitelist operators | `Column.filter.filterOperators: ['equal','contains']` |
| Numeric column filter | `Column.filter.filterBarType: FilterBarType.NumericTextBox` |
| Date range | `Menu` plus two `columns` with `greaterThanOrEqual` + `lessThanOrEqual` |
| Locked column | `Column.allowFilter={false}` |

## Advanced filtering

Advanced filtering provides a visual rule-builder dialog and an inline expression editor for grouped AND/OR rules. Both interfaces use the same rules and stay synchronized. Register `InlineFilterModule`, set `enableAdvancedFilter={true}`, and enable `inlineFilterSettings.enabled` for the inline editor. Use `advancedFilterRule` to apply initial rules. The inline settings also support action buttons, hidden-field suggestions, and rendering into a custom container.

The documented toolbar integration additionally registers `AdvancedFilterModule`. Advanced filtering can be combined with the existing column-filter UI; keep the two filter workflows distinct in application controls.

```tsx
const modules = { FilterModule, InlineFilterModule, AdvancedFilterModule, ToolbarModule };
const initialRule: RuleGroup = {
  condition: 'and',
  rules: [{ field: 'status', operator: 'equal', value: 'Open', type: 'string' }],
};

<Grid
  dataSource={orders}
  enableAdvancedFilter={true}
  inlineFilterSettings={{ enabled: true }}
  advancedFilterRule={initialRule}
  filterSettings={{ enabled: true }}
  toolbar={['Filter']}
  modules={modules}
  enableDevMode={false}
>
  <Columns>
    <Column field="status" />
  </Columns>
</Grid>
```

Import `RuleGroup` from `@syncfusion/react-querybuilder`; register `FilterModule`, `InlineFilterModule`, `AdvancedFilterModule`, and `ToolbarModule` for this combined setup. `orders` must contain the `status` field.

## Date and date-time filters

For date ranges in the Filter Bar, use `FilterBarType.DateRangePicker` on `Date` or `DateOnly` columns. Configure built-in, custom, or combined presets with `enablePreset`, `params.presetMode` (`Default`, `Custom`, or `Both`), and `params.presets`. In Excel and Menu filter modes, the documented date-range operation uses the `Between` operator.

For date-and-time values, use `FilterBarType.DateTimePicker` with a `ColumnType.DateTime` column. Its `filter.params` can configure DateTimePicker options such as `min`, `max`, `placeholder`, and `format`.

```tsx
const customPresets = [
  { label: 'First Quarter', start: new Date(2026, 0, 1), end: new Date(2026, 2, 31) },
];

<Columns>
  <Column
    field="CreatedDate"
    type={ColumnType.Date}
    filter={{
      filterBarType: FilterBarType.DateRangePicker,
      enablePreset: true,
      params: { presetMode: 'Both', presets: customPresets },
    }}
  />
  <Column
    field="DepartureTime"
    type={ColumnType.DateTime}
    filter={{
      filterBarType: FilterBarType.DateTimePicker,
      params: {
        min: new Date(2026, 0, 1),
        max: new Date(2026, 11, 31),
        placeholder: 'Choose date and time',
        format: 'dd/MM/yyyy hh:mm a',
      },
    }}
  />
</Columns>
```

## Constraints & guardrails

- **Wildcard/LIKE filtering** only applies to string columns.
- **Filter-bar expressions** (`=`, `>`, `<=`, `*`, `%`) only work with `filterBarType: FilterBarType.TextBox`. Other types ignore symbols.
- **`filterSettings.operators`** is honored only by the **Menu** filter mode.
- **`Column.filter.type`** overrides the global type for a single column (only effective when global type is `'Excel'` or `'CheckBox'`).
- **`onFilterDialogBeforeOpen`** documented option keys (`disableSearchOption`, `disableSortOption`, `dataSource`) are the supported mutation surface. Other fields on `args.options` are not part of the public API.
- **`mode: 'Immediate'`** + remote data should be paired with `immediateModeDelay` or use `OnEnter` to limit round-trip cost.
- **`getCurrentViewRecords()`** is the helper when you need to resolve a row index by primary key inside templates (e.g., boolean single-click update).
- **Integrate the change**: when adding a filter operator, also bump the export menu (Excel/PDF) and refresh `onFilter` consumers — silent feature-regressions are most common here.
