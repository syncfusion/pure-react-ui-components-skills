# Breadcrumb Migration

This section explains how to migrate the `Breadcrumb` component from EJ2 React to React. It provides a detailed comparison of APIs, including props, methods and events.

Component-specific notes for `<Breadcrumb>`.

## Properties

| EJ2 React | Pure React | Notes |
| --- | --- | --- |
| `cssClass` | `className` | Standard rename. |
| `disabled` | `disabled` | Supported on `Breadcrumb`, `BreadcrumbItem` and `BreadcrumbLink`. On `Breadcrumb` it disables all items; set it on an item or link to disable only that one. |
| `enableRtl` | `dir` on `Provider` | Use `<Provider dir="rtl">`. |
| `items` (`BreadcrumbItemsDirective` / `BreadcrumbItemDirective`) | `BreadcrumbList`, `BreadcrumbItem`, `BreadcrumbLink`, `BreadcrumbSeparator`, `BreadcrumbCurrent`, `BreadcrumbIcon` | Compose as children: `<Breadcrumb><BreadcrumbList><BreadcrumbItem><BreadcrumbLink href="/">Home</BreadcrumbLink></BreadcrumbItem><BreadcrumbSeparator /><BreadcrumbItem><BreadcrumbCurrent>Details</BreadcrumbCurrent></BreadcrumbItem></BreadcrumbList></Breadcrumb>`. |
| item `url` | `href` on `BreadcrumbLink` | Renamed. |
| item `disabled` | `disabled` on `BreadcrumbItem` or `BreadcrumbLink` | Per-item. |
| item `iconCss` (e.g. `e-icons e-home`) | `BreadcrumbIcon` | Wrap a React icon such as `HomeIcon` from `@syncfusion/react-icons`. |
| `separatorTemplate` | children of `BreadcrumbSeparator` | `<BreadcrumbSeparator>/</BreadcrumbSeparator>`. A chevron icon is rendered by default. |

## Events

| EJ2 React | Pure React | Notes |
| --- | --- | --- |
| `itemClick` | `onItemClick` | Fires when an enabled link is activated; args are `event, item, href`. `args.item` is an `HTMLElement` with no `text` property (in EJ2 it is an item model with `text`). |
