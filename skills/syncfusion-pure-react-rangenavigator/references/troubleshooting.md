# Troubleshooting

## Nothing renders or the area is blank

| Check | Fix |
|---|---|
| Container hidden or 0 width at mount | Mount when visible, or trigger a window `resize`. The component measures its root width. |
| No data, or wrong field names | `xName`/`yName` must match the record keys on the series or the root. |
| Async source still loading | A `DataManager`, `Query`, or promise renders after it resolves. Empty until then. |
| `height` too small | Tooltip (35 px), margins, and labels take space. Use at least `"100"`. |
| `valueType` mismatch | Date data needs `valueType="DateTime"` (or `DateTimeCategory`); the default `Double` cannot plot dates. |
| Series outside a collection | Wrap `RangeNavigatorSeries` in `RangeNavigatorSeriesCollection`. |

## Only a slider, no series

Lightweight mode is automatic when no series is registered. Add `RangeNavigatorSeriesCollection > RangeNavigatorSeries`. See [lightweight-mode.md](./lightweight-mode.md).

## Tooltip not showing

Set `enable` on `RangeNavigatorTooltip`. It is off by default. With `displayMode="OnDemand"`, hover or drag a thumb.

## Series has no outline

Default `border.color` is `'transparent'`. Set `border={{ color: '#00bdae', width: 2 }}`.

## Line color does not change

Use `fill`, not `stroke`, on a `Line`/`Spline`/`StepLine` series. Use `width` for line thickness.

## `changed` loops or the slider jumps

- Compare the new range with state before `setState`.
- Do not create `value` as a new array with different `Date` instances every render unless the times differ. The component compares by timestamp, but unstable values make the selection reset.
- Give `value` endpoints inside `minimum` and `maximum`.

## `changed` does not fire after I set `value`

By design. `changed` reports user changes (plus the initial render). Update your own state when you set `value` programmatically.

## `changed` fires too often

Set `enableDeferredUpdate` to emit on release, or throttle your handler.

## Dates show wrong labels

- Use `Date` objects, not strings.
- Set `intervalType` and `labelFormat` for the zoom level.
- Check `locale`.
- On `DateTimeCategory`, label spacing follows categories, not time.

## Logarithmic axis shows odd selection

Use real data values in `value`, `minimum`, `maximum`. Use positive values only.

## Print or export does nothing

- Pass `ref.current?.element`, not the ref.
- Call from a click handler (pop-ups can be blocked).
- Export only after first render.
- Use `'PNG' | 'JPEG' | 'SVG' | 'PDF'`.
See [print-and-export.md](./print-and-export.md).

## Theme looks wrong

Use a valid theme name and the matching CSS file. See [styling-and-theming.md](./styling-and-theming.md).

## RTL has no effect

Wrap the component in `Provider dir="rtl"` from `@syncfusion/react-base`. See [globalization-and-rtl.md](./globalization-and-rtl.md).

## TypeScript errors

| Error | Cause |
|---|---|
| `Property 'onChanged' does not exist` | Use `changed`. |
| `Type 'number' is not assignable to type 'string'` on `height` | Use `"160"`. |
| `Property 'className' does not exist` | Not a public prop; wrap in an element. |
| `'Candle' is not assignable to type RangeNavigatorType` | Only six series types are supported. |
| `Property 'refresh' does not exist on type RangeNavigatorRef` | Ref only has `element`. |
| Promise as `dataSource` is rejected | The prop type is `object \| DataManager`; cast or wrap in a `DataManager`. |

## License banner or trial message

See [registering-license-keys.md](./registering-license-keys.md).

## Diagnostic steps

1. Reduce to the minimal example in [getting-started.md](./getting-started.md) with a local array.
2. Add a `changed` handler that logs `args` to confirm the slider initializes.
3. Add features back one at a time: tooltip, style settings, grouping, `DataManager`.
4. Inspect the DOM: the root has class `e-rangenavigator` and contains an `svg` with id `<id>_svg`.

## See also

- [overview.md](./overview.md)
- [data-binding.md](./data-binding.md)
