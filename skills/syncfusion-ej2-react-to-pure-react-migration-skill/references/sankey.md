# Sankey Migration

This section explains how to migrate the `Sankey` component from EJ2 React to React. It provides a detailed comparison of APIs, including props, methods and events.

Component-specific notes for `<Sankey>`.

## Data Model

| EJ2 React | Pure React | Notes |
| --- | --- | --- |
| `nodes` (`SankeyNodeModel`: `id`), `links` (`SankeyLinkModel`: `sourceId`, `targetId`, `value`) | `SankeySeries` with `dataSource`, `sourceField`, `targetField`, `valueField` | No `nodes` array. Each `dataSource` record is a link; nodes are built from `sourceField` and `targetField` values: `<Sankey><SankeySeries dataSource={linkData} sourceField="sourceId" targetField="targetId" valueField="value" /></Sankey>`. |

## Sankey Properties

| EJ2 React | Pure React | Notes |
| --- | --- | --- |
| `width`, `height` | `width`, `height` | Accept numbers or CSS units; default height is 450px. |
| `border` | `border` | Pure React also accepts `opacity` and `dashArray`. |
| `theme` | `theme` | `SankeyTheme` values: `Material`, `MaterialDark`, `Tailwind`, `TailwindDark`, `Bootstrap`, `BootstrapDark`. Use these names. |
| `focusBorderColor`, `focusBorderWidth`, `focusBorderMargin` | `focusOutline` | Single object: `{ color, width, offset }`; `focusBorderMargin` becomes `offset`. |
| `title` | `SankeyTitle` | Child component; text is its `text` prop. |
| `subTitle` | `SankeySubtitle` | Child component; text is its `text` prop. |

`background`, `backgroundImage`, `margin`, `orientation` (`Horizontal`/`Vertical`) carry over.

## Title and Subtitle

| EJ2 React | Pure React | Notes |
| --- | --- | --- |
| `titleStyle` | `fontSize`, `fontWeight`, `color`, `align` on `SankeyTitle` | `size` becomes `fontSize`; `textAlignment` becomes `align` (`Left`, `Center`, `Right`). `fontFamily`, `fontStyle`, `opacity` keep their names. |
| `subTitleStyle` | `fontSize` etc. on `SankeySubtitle` | Same mapping as `titleStyle`. |

## Node, Link and Label

| EJ2 React | Pure React | Notes |
| --- | --- | --- |
| `nodeStyle.stroke`, `nodeStyle.strokeWidth` | `nodeSettings.border.color`, `nodeSettings.border.width` | Outline moves into `border` of `nodeSettings` on `SankeySeries`. |
| `nodeStyle.fill`, `width`, `padding`, `opacity`, `highlightOpacity`, `inactiveOpacity` | same names in `nodeSettings` | Move into `nodeSettings` on `SankeySeries`. |
| `linkStyle.opacity`, `highlightOpacity`, `inactiveOpacity`, `curvature`, `colorType` | same names in `linkSettings` | Move into `linkSettings` on `SankeySeries`. `colorType`: `Source`, `Target`, `Blend` in both. |
| `labelSettings.visible`, `fontSize`, `color`, `fontFamily`, `fontWeight`, `fontStyle` | same names in `labelSettings` | Move into `labelSettings` on `SankeySeries`. |
| `nodes[].label.text` | `labelSettings.template` | Function receives the node and returns the text: `template: (node) => node.label === 'Solar' ? 'Solar power' : node.label`. |

## Legend

| EJ2 React | Pure React | Notes |
| --- | --- | --- |
| `legendSettings.visible`, `position`, `itemPadding` | `SankeyLegend` | Child component with the same prop names. `position`: `Top`, `Bottom`, `Left`, `Right`. |
| `legendSettings.background`, `border`, `textStyle` | same names on `SankeyLegend` | Same names. |

## Tooltip

| EJ2 React | Pure React | Notes |
| --- | --- | --- |
| `tooltip.enable`, `enableAnimation`, `duration`, `fadeOutDuration` | `SankeyTooltip` | Child component with the same prop names. |
| `tooltip.fill`, `opacity`, `textStyle` | same names on `SankeyTooltip` | Same names. |
| `tooltip.nodeFormat`, `linkFormat` | `nodeFormat`, `linkFormat` | Tokens change: EJ2 `$name`, `$value`, `$start`, `$target`; React `node.label`, `node.value`, `link.source.label`, `link.target.label`, `link.value`. |
| `tooltip.nodeTemplate`, `linkTemplate` | `nodeTemplate`, `linkTemplate` | Template functions receive the node or link model and the formatted value. |

## Animation

| EJ2 React | Pure React | Notes |
| --- | --- | --- |
| `animation` (root) | `animation` on `SankeySeries` | React root has no animation prop. `enable`, `duration`, `delay` keep their names. |

## Events

| EJ2 React | Pure React | Notes |
| --- | --- | --- |
| `nodeClick` | `onNodeClick` | Args `SankeyNodeClickEvent`: `id`, `node`, `event`. |
| `linkClick` | `onLinkClick` | Args `SankeyLinkEvent`: `id`, `link`, `originalData`, `event`. |
| `nodeEnter`, `nodeLeave` | `nodeEnter`, `nodeLeave` | Same names. Args `SankeyNodePointerEventArgs`: `id`, `node`, `event`. |
| `linkEnter`, `linkLeave` | `linkEnter`, `linkLeave` | Same names. Args `SankeyLinkPointerEventArgs`: `id`, `link`, `originalData`, `event`. |
| `nodeRendering` | `nodeRender` | Args `SankeyNodeRenderEvent`: `node`, `fill`, `opacity`, `border`, `offset`. Set `args.fill` to change node color. |
| `linkRendering` | `linkRender` | Args `SankeyLinkRenderEvent`: `link`, `fill`, `opacity`, `border`. |
| `labelRendering` | `labelRender` | Args `SankeyLabelRenderEvent`: `node`, `text`, `color`, `x`, `y`. |
| `sizeChanged` | `onResize` | Args `SankeyResizeEvent`: `id`, `width`, `height` in pixels. |
| `tooltipRendering` | `onTooltipRender` | Args `SankeyTooltipRenderEvent`: `id`, `type`, `node`, `link`, `content`. |
| None | `onLegendClick` | Pure React only. Fires on legend item click or Enter/Space. Args `SankeyLegendClickEvent`: `id`, `node`, `event`. |

## Accessibility and Focus Outline

| EJ2 React | Pure React | Notes |
| --- | --- | --- |
| `accessibility.accessibilityDescription` | `accessibility.ariaLabel` | Applied as `aria-label` on the container. |
| `accessibility.accessibilityRole` | `accessibility.role` | Renamed. |

`accessibility.focusable`, `accessibility.tabIndex` carry over.
