# Sankey Globalization and RTL

## Locale and number formatting

`Sankey.locale` (default `'en-US'`; an empty string falls back to `'en-US'`) sets the locale used for number formatting through `Intl.NumberFormat`. It affects:

- Node label values (`${node.value}` in `labelSettings.format`)
- Link label values (`${link.value}`)
- Legend `formattedValue`
- Tooltip values, together with `SankeyTooltip.valueFormat`
- Accessible descriptions that include values use the same token values

Without a format, values are shown with at most two fraction digits.

| `valueFormat` | Result for `1234.5` in `en-US` |
| --- | --- |
| `n0` | `1,235` |
| `n2` | `1,234.50` |
| `c0` | `$1,235` (currency is always USD) |
| `p0` | `123,450%` (value treated as a fraction) |
| `{value} units` | `1,234.5 units` |

```tsx
import { Sankey, SankeySeries, SankeyTooltip } from '@syncfusion/react-sankey';

const data = [
  { from: 'Strom', to: 'Fabrik', value: 12345.678 },
  { from: 'Gas', to: 'Fabrik', value: 4321 },
];

export default function App() {
  return (
    <Sankey locale="de-DE" height="360px">
      <SankeySeries
        dataSource={data}
        sourceField="from"
        targetField="to"
        valueField="value"
        labelSettings={{ format: '${node.label}: ${node.value}' }}
      />
      <SankeyTooltip enable valueFormat="n1" />
    </Sankey>
  );
}
```

Static text, such as the default legend `ariaLabel` (`'Legend'`), `noDataTemplate` text, and the keyboard instruction text, is not localized by Sankey. Supply translated strings through `accessibility`, `noDataTemplate`, `SankeyTitle.text`, and `SankeyLegend.accessibility.ariaLabel`. Source also builds the default root `aria-label` in English.

## RTL

Direction comes from either:

1. `Provider dir="rtl"` from `@syncfusion/react-base` (recommended; the component reads it with `useProviderContext`), or
2. `Sankey enableRtl` (the JSDoc marks it `@private`, but the component honors it; an explicit `enableRtl` wins over the provider).

```tsx
import { Provider } from '@syncfusion/react-base';
import { Sankey, SankeySeries, SankeyLegend } from '@syncfusion/react-sankey';

const data = [
  { from: 'A', to: 'X', value: 10 },
  { from: 'B', to: 'X', value: 20 },
  { from: 'X', to: 'Y', value: 30 },
];

export default function App() {
  return (
    <Provider dir="rtl">
      <Sankey height="380px" locale="ar">
        <SankeySeries
          dataSource={data}
          sourceField="from"
          targetField="to"
          valueField="value"
          labelSettings={{ placement: 'Right' }}
        />
        <SankeyLegend position="Bottom" />
      </Sankey>
    </Provider>
  );
}
```

Effects in RTL:

- The host gets `dir="rtl"`.
- Horizontal flow runs right to left: source nodes are on the right.
- Label and legend geometry and text anchors are mirrored; the SVG itself keeps `direction: ltr` and mirrors coordinates explicitly.
- Legend keyboard `ArrowLeft` and `ArrowRight` are swapped. Node arrow navigation follows the visual flow.
- Vertical orientation is unaffected.

Sankey reads only `dir` from the provider. Number formatting uses `Sankey.locale`, so set it on the component.

## See also

- [accessibility.md](./accessibility.md)
- [tooltip.md](./tooltip.md)
- [labels.md](./labels.md)
