---
name: find-and-highlight
description: Find and highlight matching text in the Syncfusion React Data Grid without filtering records, including programmatic navigation and expanded detail-grid search. Load when users need in-grid match navigation rather than record filtering.
---

# Find and Highlight

Use this reference for locating and highlighting matching text without filtering records. This guidance applies to the Data Grid and its expanded detail-grid content.

## Enable the Find toolbar

Register `FindModule`, add `'Find'` to the toolbar, and set `findSettings.enabled` to `true`.

```tsx
const modules = { FindModule };

<Grid
  dataSource={data}
  toolbar={['Find']}
  findSettings={{ enabled: true }}
  modules={modules}
  enableDevMode={false}
/>
```

Find differs from toolbar Search: Search filters records, while Find keeps the displayed records and highlights matching cells.

## Configure find scope

The documented `findSettings` options are:

| Property | Behavior |
|---|---|
| `currentPageOnly` | Restricts find operations to records on the current page. |
| `caseSensitive` | Controls whether matching considers character case. |
| `searchDetail` | Includes content in expanded detail rows when finding matches. |

Set `searchDetail` to include content in expanded detail grids. It is not a substitute for configuring a detail grid.

## Find programmatically

Use the grid ref methods to start a find, navigate matches, inspect match information, or clear the active match:

| Method | Behavior |
|---|---|
| `find(query)` | Finds and highlights matches for the text. |
| `findNext()` / `findPrevious()` | Moves to the next or previous match. |
| `findGoTo(matchNumber)` | Navigates to a specified match. |
| `findClearActive()` | Clears the active match selection. |
| `findGetTotalMatches()` | Returns the number of matches. |
| `findGetActiveMatch()` | Returns the active match index. |

```tsx
const gridRef = useRef<GridRef>(null);

gridRef.current?.find('invoice');
gridRef.current?.findNext();
```

The documented guide does not specify a keyboard shortcut for Find; do not assume one.

## Constraints & guardrails

- Find highlights matches without filtering records. Use toolbar Search when the user expects non-matching records to be filtered out.
- `searchDetail` includes content from expanded detail rows; it does not configure or expand detail grids.
- Do not add a keyboard shortcut unless the application implements it separately.

## Related references

- For filtering records rather than highlighting matches, see [filtering.md](./filtering.md).
- For detail-row configuration, see [master-detail.md](./master-detail.md).
