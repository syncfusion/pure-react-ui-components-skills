---
name: treegrid-paging
description: Configure Tree Grid paging with PageSizeMode.All or PageSizeMode.Root and understand how each mode counts hierarchical records.
---

# Tree Grid Paging

Register `TreeDataModule` and `PagerModule`, then set `pageSettings.enabled` to `true`. The default page size is 12 records; set `pageSize` explicitly when capacity matters.

`pageSettings.pageSizeMode` controls which records count toward `pageSize`:

| Mode | Records counted |
|---|---|
| `PageSizeMode.All` | All records, including parents and children; this caps the total records on a page. |
| `PageSizeMode.Root` | Root records only; their children render on the same page. |

```tsx
const pageSettings: PageSettings = {
  enabled: true,
  pageSize: 20,
  pageCount: 4,
  pageSizeMode: PageSizeMode.All,
};
```

Pass `pageSettings` to the Tree Grid. Use `PageSizeMode.Root` to count only level-zero records. Import `PageSettings`, `PageSizeMode`, `PagerModule`, and `TreeDataModule` from `@syncfusion/react-grid`.

## Constraints & guardrails

- Register both `TreeDataModule` and `PagerModule` and enable `pageSettings.enabled`.
- Interpret `pageSize` according to `pageSizeMode`: `All` counts parents and children, while `Root` counts only root records and includes their children on the same page.
- If `pageSize` is omitted, the documented default is 12 records; set it explicitly when the page capacity matters.
