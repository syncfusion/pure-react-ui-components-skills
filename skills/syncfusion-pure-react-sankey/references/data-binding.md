# Sankey Data Binding

`SankeySeries` binds a flat array of link records. Every record names a source node, a target node, and a flow value. Nodes are derived from the ids that appear in the records.

## Field mapping

| Prop | Meaning |
| --- | --- |
| `dataSource` | Array of objects, one per link |
| `sourceField` | Property holding the source node id |
| `targetField` | Property holding the target node id |
| `valueField` | Property holding the numeric flow |

```tsx
import { Sankey, SankeySeries } from '@syncfusion/react-sankey';

const data = [
  { origin: 'Coal', destination: 'Electricity', twh: 120 },
  { origin: 'Gas', destination: 'Electricity', twh: 90 },
  { origin: 'Electricity', destination: 'Industry', twh: 130 },
  { origin: 'Electricity', destination: 'Homes', twh: 80 },
];

export default function App() {
  return (
    <Sankey height="420px">
      <SankeySeries
        dataSource={data}
        sourceField="origin"
        targetField="destination"
        valueField="twh"
      />
    </Sankey>
  );
}
```

## Record rules

| Case | Result |
| --- | --- |
| `null`, `undefined`, or a non-object record | Skipped |
| Empty or missing source or target | Skipped |
| Value not finite, zero, or negative | Skipped |
| Value given as a numeric string (`"25"`) | Coerced with `Number()` |
| `source === target` | Self-link removed |
| Link that closes a cycle | Removed; the earlier link wins |
| Two records with the same source and target | Both kept as separate links |
| Missing `dataSource` or any field name | Nothing renders; development warning |

Skip reasons are written with `console.warn` in development builds (`Record 3: invalid or non-positive value ...`). Use them to find data problems.

## Node values

A node's value is `max(incoming total, outgoing total)`. Node height is proportional to this value. Flows do not have to balance; the larger side defines the node.

## Local data and React state

Normalization is memoized by the `dataSource` reference and the three field names. Keep the array stable and replace it with a new array to update.

```tsx
import { useEffect, useMemo, useState } from 'react';
import { Sankey, SankeySeries } from '@syncfusion/react-sankey';

type Flow = { from: string; to: string; value: number };

export default function App() {
  const [rows, setRows] = useState<Flow[]>([]);

  useEffect(() => {
    fetch('/api/flows')
      .then((r) => r.json())
      .then((json: Flow[]) => setRows(json));
  }, []);

  const data = useMemo(() => rows.filter((r) => r.value > 0), [rows]);

  return (
    <Sankey height="420px" noDataTemplate={<span>Loading flows...</span>}>
      <SankeySeries dataSource={data} sourceField="from" targetField="to" valueField="value" />
    </Sankey>
  );
}
```

Mutating the array in place (`push`) does not change the reference and does not re-run normalization. Always create a new array.

## Remote data

The Sankey source has no `DataManager` integration on `SankeySeries`; `dataSource` is typed `object[]`. Fetch the data yourself (as above) or run a `DataManager` query in your own code with `@syncfusion/react-data`, then pass the resulting array. Show a loading message through `noDataTemplate` while the array is empty.

## Per-node data and colors

There is no node collection. To attach colors or display names per node:

- Use `palettes` for ordered colors (see [nodes-and-links.md](./nodes-and-links.md)).
- Use the `nodeRender` event to set `fill` by `args.node.label`.
- Use `labelSettings.template` or `labelRender` to change the displayed text.

## Link original data

`onLinkClick` and `linkEnter`/`linkLeave` events include `originalData`, the exact record from your `dataSource` that produced the link. Use it to carry extra fields (ids, categories) through the record.

```tsx
<Sankey onLinkClick={(args) => console.log(args.originalData)}>
```

## Common mistakes

- Using numbers as ids and expecting numeric ordering. Ids are converted to strings.
- Rendering with zero valid links and expecting an empty chart. The `noDataTemplate` / "No data to display" message renders instead.
- Passing an object keyed by node, or a nested hierarchy. Flatten it into link records.

## See also

- [nodes-and-links.md](./nodes-and-links.md)
- [troubleshooting.md](./troubleshooting.md)
- [sankey-props.md](./sankey-props.md)
