# Virtualization: Virtual Scrolling and Lazy Loading

Both features keep **grouped** views fast with many resources (thousands). Neither applies without resource grouping, in the adaptive (compact) grouping layout, or in the Agenda view. Set the properties on **each view** you want virtualized.

- Grouped **timeline views** (including Timeline Year): resources are rows; scroll vertically.
- Grouped **Day, Week, Work Week and Month views**: resources are columns; scroll horizontally.

## Virtual scrolling

Renders only the resources (and their appointments) in the viewport plus a buffer.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `allowVirtualScrolling` | `boolean` | `false` | Renders only visible resource rows/columns and updates on scroll. |
| `overscanCount` | `number` | `3` | Extra rows/columns rendered on each side. Higher = smoother, more DOM. Values below 3 are treated as 3. |

```tsx
// Timeline views
<Scheduler height="34.375rem" defaultView="TimelineMonth" eventSettings={eventSettings}
    resources={resources} group={{ resources: ['Technicians'] }}>
    <TimelineDayView allowVirtualScrolling={true} overscanCount={3} />
    <TimelineMonthView allowVirtualScrolling={true} overscanCount={3} />
    <TimelineYearView allowVirtualScrolling={true} overscanCount={3} />
</Scheduler>

// Day / Week / Work Week / Month (resources as columns)
<Scheduler height="34.375rem" defaultView="Day" eventSettings={eventSettings}
    resources={resources} group={{ resources: ['Rooms'] }}>
    <DayView allowVirtualScrolling={true} overscanCount={3} />
    <WeekView allowVirtualScrolling={true} overscanCount={3} />
    <MonthView allowVirtualScrolling={true} overscanCount={3} />
</Scheduler>
```

In column mode the headers, all-day row, time slots and appointments scroll together and the time axis stays fixed. Keyboard navigation scrolls unrendered columns into view, the selected cell is kept, and drag/drop and resize keep working while scrolling. Both `group.byDate` layouts are supported.

### Events

`onVirtualScrollStart` and `onVirtualScrollStop` report the page of resources scrolled to (a page = resources fitting the viewport plus `overscanCount`; in timeline views it counts rows, in column views it counts resources even if one has several date columns).

| Event | Fires when |
| --- | --- |
| `onVirtualScrollStart` | Once per new resource page entered while scrolling. |
| `onVirtualScrollStop` | Once after scrolling settles, for the last page crossed. |

## Lazy loading

Fetches events from a remote `DataManager` (or an `onDataRequest` handler) only for the active date range and the visible resources. Scrolling inside an already-requested window sends no request; the next window is requested after the viewport crosses its boundary. In column views the request is sent after scrolling stops, and one request covers the whole rendered date range.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `enableLazyLoading` | `boolean` | `false` | Virtualizes resources and fetches their events on demand. Requires resource grouping and a remote `DataManager` or `onDataRequest`. |
| `lazyLoadingPageSize` | `number` | `undefined` | Resources per request (flattened rows including parents in timeline views; leaf resources in column views). When unset it is derived from viewport plus overscan. Values below 10 are treated as 10. |

```tsx
import { DataManager, WebApiAdaptor } from '@syncfusion/react-data';

const remoteEvents = {
    dataSource: new DataManager({ url: 'https://your-api/events', adaptor: new WebApiAdaptor(), crossDomain: true }),
    fields: { id: 'Id', subject: 'Subject', startTime: 'StartTime', endTime: 'EndTime' }
};

<Scheduler height="34.375rem" defaultView="TimelineMonth" eventSettings={remoteEvents}
    resources={resources} group={{ resources: ['Resources'] }}>
    <DayView enableLazyLoading={true} />
    <TimelineMonthView enableLazyLoading={true} />
    <TimelineYearView enableLazyLoading={true} />
</Scheduler>
```

Additional details:

- Set these properties on the view components, not on `Scheduler`. With `group.byDate` set to `true`, the resources repeat under each date.
- `onVirtualScrollStart` and `onVirtualScrollStop` receive `SchedulerVirtualScrollEvent` with `startIndex`, `endIndex` (0-based) and `resourceData`, for example ``Showing rooms ${args.startIndex + 1}–${args.endIndex + 1}``.
- Keep `eventSettings` and `resources` referentially stable (for example with `useMemo`) when you generate them locally.
- For local (non-remote) data, set `enableLazyLoading={false}` on the virtualized views and keep only `allowVirtualScrolling`.
- Combine both on the same views to render only visible resources and request events once per new resource window (for example 1,000 resources with a remote `DataManager`).

Remote adaptor details and `DataManager` APIs: [events-data.md](events-data.md) and [related-components.md](related-components.md). Date-range-only loading without grouping: [load-on-demand.md](load-on-demand.md).
