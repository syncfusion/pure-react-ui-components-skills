# QueryBuilder Migration

This section explains how to migrate the `QueryBuilder` component from EJ2 React to React. It provides a detailed comparison of APIs, including props, methods and events.

Component-specific notes for `<QueryBuilder>`. EJ2 React uses `QueryBuilderComponent` and directives for columns; Pure React uses `QueryBuilder`, a `columns` array, React state and refs.

## Properties

| EJ2 React | Pure React | Notes |
| --- | --- | --- |
| `columns` (`ColumnsDirective` / `ColumnDirective`) | `columns` | Array of definitions, e.g. `[{ field: 'Age', label: 'Age', type: 'number' }]`. Nested `columns` are supported. |
| `dataSource` | `dataSource` | Supported in both. Pure React can infer columns from the data source when `columns` is omitted or empty. |
| `rule` + `change` | `rule` + `onChange` | `rule` is controlled; pair with `onChange`. Leaf rules use `field`, `operator`, `value`; `isLocked` is named `locked`. |
| `rule` (initial value) | `defaultRule` | Uncontrolled initial rule. |
| `allowDragAndDrop` | `draggable` | Renamed. |
| `enableSeparateConnector` | `separatorConnector` | Renamed. Controls per-rule connectors; differs from the EJ2 field-path `separator` prop. |
| `cssClass` | `className` | Standard rename. |
| `enableRtl` | `dir` on `Provider` | `<Provider dir="rtl">` from `@syncfusion/react-base`. |
| `locale` | `locale` on `Provider` | `<Provider locale="en-US">` from `@syncfusion/react-base`. |
| `width`, `height` | `style` | `style={{ width: 600, height: 400 }}`. |
| `fieldMode` | Not applicable | Nested `columns` are supported, but there is no option to switch the field selector between dropdown and tree. |
| `fieldModel` | column `ruleTemplate` | No field-dropdown model prop; use a column `ruleTemplate` to render a custom rule row and field editor. |
| `operatorModel` | `operators` | Configures available operator choices, not the operator dropdown's visual model. |
| `valueModel` | column `template` | No value-widget model prop; use a column `template` for a custom value input. |
| `headerTemplate` | `children` | `children` replaces the default rule editor; it is not a header-only template. |

`displayMode`, `maxGroupCount`, `readonly`, `showButtons` (Pure React accepts a partial object to configure rule and group actions), `summaryView`, `allowValidation`, `enableNotCondition`, `addRuleToNewGroups`, `autoSelectField`, `autoSelectOperator` carry over.

## Methods

Pure React exposes methods through a ref (`queryBuilderRef.current?.…`); the current rule tree is available from the same ref.

| EJ2 React | Pure React | Notes |
| --- | --- | --- |
| `addRules` | `addRule` | One rule per call, e.g. `addRule('root', { field: 'Age', ... })`; call for each rule in bulk operations. |
| `addGroups` | `addGroup` | One group per call; call for each group in bulk operations. |
| `deleteRules` | `deleteRule` | One rule per call; loop through IDs. |
| `deleteGroups`, `deleteGroup` | `deleteGroup` | One group per call; loop through IDs. |
| `cloneRule('rule1', 'group0', 1)` | `cloneRule('rule1')` | Takes only the rule ID; no parent group or insertion index. |
| `cloneGroup('group1', 'group0', 1)` | `cloneGroup('group1')` | Takes only the group ID; no parent group or insertion index. |
| `lockRule('rule1')` | `lockRule('rule1', true)` | Optional boolean sets the locked state. |
| `lockGroup('group1')` | `lockGroup('group1', true)` | Optional boolean sets the locked state. |
| `getValidRules` | `getValidRules` | Same. |
| `validateFields` | `validateRuleTree` | Returns a validation result; EJ2 returns a boolean. |
| `getSqlFromRules` | `toSql` | Serializes the current rule tree. |
| `getParameterizedSql` | `toParameterizedSQL` | Returns a `{ sql, values }` payload. |
| `getParameterizedNamedSql` | `toNamedParameterSQL` | Returns SQL and its named values. |
| `getMongoQuery` | `toMongo` | Serializes the current rule tree. |
| `setRulesFromSql` | `setRulesFromSql` | Same. |
| `setParameterizedSql` | `setParameterizedSql` | Accepts a SQL string with positional values. |
| `setParameterizedNamedSql` | `setParameterizedNamedSql` | Accepts named values. |
| `setMongoQuery` | `setMongoQuery` | Accepts a Mongo query object or JSON string. |
| `getRulesFromSql` | `fromSql(sql)` | Exported helper returning a parsed `RuleGroup` without applying it; no `sqlLocale` argument. |
| `getRule` | `findRuleById(ruleGroup, id)` | Exported helper; returns the rule or `null`. |
| `getGroup` | `findGroupInTree(ruleGroup, id)` | Exported helper; returns the group or `null`. |
| `getFilteredRecords` | `DataManager.executeLocal` | Execute a manually built `Query`; QueryBuilder does not convert its `RuleGroup` into a data query. |
| `getDataManagerQuery` | `Query` | React Data exports `Query`, but no helper converts a `RuleGroup` into one. |
| `getPredicate` | React Data `Predicate` | Use `Query.where`; no automatic `RuleGroup` conversion. |
| `getValues` | column `values` or `dataSource` | Read from the column definition or supplied data. |
| `getOperators` | column `operators` | Read per-column; global overrides via the `operators` prop. |

## Events

| EJ2 React | Pure React | Notes |
| --- | --- | --- |
| `change`, `ruleChange` | `onChange` | Provides the complete updated `RuleGroup`; update controlled state with it. |
| `dragStart` | `onDragStart` | Requires `draggable`. |
| `drag` | Not applicable | Only drag start and completion callbacks exist, none for intermediate movement. |
| `drop` | `onDragStop` | Runs when the drag ends; payload includes source item, target and insertion index. |
| `beforeChange` | Not applicable | No pre-change callback; use controlled `rule` and validate in application logic. |
| `actionBegin` | Not applicable | Handle completed changes with `onChange`. |
| `dataBound` | `useEffect` | Respond to data source changes with `useEffect(..., [dataSource])`. |
