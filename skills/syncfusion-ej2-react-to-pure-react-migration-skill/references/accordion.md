# Accordion Migration

This section explains how to migrate the `Accordion` component from EJ2 React to React. It provides a detailed comparison of APIs, including props, methods and events.

Component-specific notes for `<Accordion>`.

## Properties

| EJ2 React | Pure React | Notes |
| --- | --- | --- |
| `animation` | `animation` | Supported in both; sets `expand` and `collapse` transitions. Default `easing` changes from `linear` to `ease`. |
| `expandMode` | `multiple` | Boolean. `Single` maps to `multiple={false}`, `Multiple` to `multiple={true}`. |
| `expandedIndices` | `defaultValue` | Takes the `value` of each initially expanded `AccordionPanel`, not its index (e.g. `defaultValue={['electronics']}`). Use `value` to control expanded panels. |
| `headerTemplate` | `AccordionTrigger` | Pass a React node as children of `AccordionTrigger` inside `AccordionHeader`. Keep `AccordionIndicator` alongside to show the expand icon: `<AccordionHeader><AccordionTrigger>Title <AccordionIndicator /></AccordionTrigger></AccordionHeader>`. |
| `itemTemplate` | `AccordionContent` | Pass a React node as children of `AccordionContent` in each `AccordionPanel`. |
| `enableRtl` | `dir` on `Provider` | Wrap in `<Provider dir="rtl">` to apply right-to-left globally. |

## Events

| EJ2 React | Pure React | Notes |
| --- | --- | --- |
| `expanded` | `onChange` | Fires after a panel is expanded or collapsed; passes the updated `value` of the active panels. |
