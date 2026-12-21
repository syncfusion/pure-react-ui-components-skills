---
name: treegrid-validation
description: Validate Tree Grid add and edit values with built-in rules or typed customValidator callbacks.
---

# Tree Grid Validation

Configure validation on a column with `validationRules`. The Tree Grid displays an error message for invalid values.

Built-in rules include `required`, `number`, `minLength`, `min`, and `max`:

Use `customValidator` for rules that need application logic. It receives a `FormValueType` and must return `null` for valid input or an error string. This one example shows built-in and custom rules:

```tsx
const validStatuses = ['Active', 'On Leave', 'Probation'];
const nameRules = {
  required: true,
  minLength: 2,
  customValidator: (value: FormValueType) =>
    typeof value === 'string' && /^[\p{L}][\p{L}\s.'-]*$/u.test(value.trim())
      ? null : 'Enter a valid name.',
};
const salaryRules = {
  required: true,
  min: 50000,
  max: 250000,
  customValidator: (value: FormValueType) =>
    typeof value === 'number' && Number.isFinite(value) && value >= 50000 && value <= 250000
      ? null : 'Salary must be between 50,000 and 250,000.',
};
const joinedOnRules = {
  required: true,
  customValidator: (value: FormValueType) =>
    value instanceof Date && !Number.isNaN(value.getTime()) && value >= new Date(2000, 0, 1)
      ? null : 'Enter a valid date on or after January 1, 2000.',
};
const statusRules = {
  required: true,
  customValidator: (value: FormValueType) =>
    typeof value === 'string' && validStatuses.includes(value)
      ? null : 'Select a valid status.',
};

<Columns>
  <Column field="name" validationRules={nameRules} />
  <Column field="salary" edit={{ type: EditType.NumericTextBox }} validationRules={salaryRules} />
  <Column field="joinedOn" type={ColumnType.Date} edit={{ type: EditType.DatePicker }} validationRules={joinedOnRules} />
  <Column field="status" edit={{ type: EditType.DropDownList }} validationRules={statusRules} />
</Columns>
```

Import `FormValueType` from `@syncfusion/react-inputs`, and `ColumnType` and `EditType` from `@syncfusion/react-grid`. Register `TreeDataModule` and `EditModule` and enable the required add/edit operations; see [row-editing.md](./row-editing.md). Check the runtime value type before applying type-specific validation.

## Constraints & guardrails

- A `customValidator` must return `null` for a valid value or an error string for an invalid value.
- Check the runtime value type before applying string-, number-, or date-specific rules.
- Register `EditModule` and enable the add/edit operations that should run validation.
