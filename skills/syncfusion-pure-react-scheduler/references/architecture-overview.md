# Architecture Overview

The React Scheduler is an event management component with declarative views, flexible data binding, resource grouping, virtualization and many customization points. This guide explains the core architecture and mental model, and points to the reference that owns each detail.

## Contents

- [Component hierarchy](#component-hierarchy)
- [Core concepts](#core-concepts)
- [View categories](#view-categories)
- [Data binding architecture](#data-binding-architecture)
- [Customization layers](#customization-layers)
- [Resource and grouping architecture](#resource-and-grouping-architecture)
- [Virtualization architecture](#virtualization-architecture)
- [CRUD and quick-entry flow](#crud-and-quick-entry-flow)
- [Event recurring architecture](#event-recurring-architecture)
- [Performance considerations](#performance-considerations)
- [Integration patterns](#integration-patterns)
- [Browser compatibility](#browser-compatibility)
- [Memory model](#memory-model)
- [Related concepts](#related-concepts)
- [Quick reference: Common tasks](#quick-reference-common-tasks)

## Component hierarchy

```
Scheduler (Container)
├── Views (children, each with its own view-level props)
│   ├── DayView, WeekView, WorkWeekView, MonthView
│   ├── YearView
│   ├── AgendaView
│   ├── TimelineDayView, TimelineWeekView, TimelineWorkWeekView, TimelineMonthView
│   └── TimelineYearView
├── eventSettings (Data binding)
│   ├── dataSource (event array or DataManager)
│   └── fields (field mapping), resourceColorField, ignoreWhitespace
├── resources + group (Optional grouping)
│   └── SchedulerResource[] (rooms, teams, staff, and so on)
├── RecurrenceEditor (built-in recurrence UI, also available standalone)
├── Templates (custom rendering)
│   ├── eventTemplate, dateHeader, cellHeader, cell
│   ├── headerIndent, resourceHeader, noEventsTemplate
│   ├── monthHeader, weekDay (year views)
│   └── header / SchedulerHeader (toolbar), editor, quickInfo renderers, eventTooltip
├── Quick-entry features
│   └── dragToCreate, inlineEditing, clipboard, eventDrag, eventResize
├── Limits
│   └── minDate, maxDate, readOnly, eventOverlap
└── Callbacks (Lifecycle)
    ├── onDataChangeStart, onDataChangeComplete, onDataRequest, onDataBind
    ├── onSelectedDateChange, onViewChange
    ├── onClipboardCopy / Cut / Paste, onDragCreate*, onVirtualScroll*
    └── click, drag, resize, editor and error handlers (see events-api.md)
```

## Core concepts

### 1. Views as children

Scheduler views are declarative child components:

```tsx
// Correct: views as children
<Scheduler defaultView="Week">
  <DayView />
  <WeekView />
  <MonthView />
</Scheduler>

// Incorrect: there is no `views` array prop
<Scheduler views={[DayView, WeekView]} />
```

Why this matters:
- Only the views you render appear in the view switcher.
- Each view takes its own props (a different `startHour`, `allowVirtualScrolling`, `enableLazyLoading`, `dragToCreate`, `eventTemplate` and so on).
- To offer several ranges of the same type (fiscal year, semester, quarter), render one view per range with a unique `name` and a `displayName`, and set `defaultView` to the `name` to open first.

### 2. Event data flow

```
Data Source (Array / DataManager)
           ↓
    onDataBind (optional filter/adjust of loaded records)
           ↓
    eventSettings.fields (Mapping)
           ↓
    View Rendering Engine
           ↓
    Templated Event Display
           ↓
    User Interaction (Drag, Resize, Edit, Delete, Paste, Drag to create, Inline edit)
           ↓
    onDataChangeStart / onDataChangeComplete (Callbacks)
           ↓
    Back to Data Source (Persistence)
```

### 3. Time zones and localization

The Scheduler displays times in the browser timezone unless you set the Scheduler `timezone` property, and an event can carry its own `startTimezone` and `endTimezone` (not for all-day events). Language and direction are set on the `Provider`, not on `Scheduler`:

```tsx
<Provider locale="ar" dir="rtl">
  <Scheduler timezone="Asia/Kolkata">
    {/* Views */}
  </Scheduler>
</Provider>
```

See [globalization-accessibility.md](globalization-accessibility.md) for loading translations and CLDR data.

## View categories

| Category | Views | Layout | Best for |
|----------|-------|--------|----------|
| **Time-based** | Day, Week, WorkWeek | Time slots × dates (or × resource columns) | Hourly scheduling |
| **Calendar** | Month | Weeks × days | Overview planning |
| **Year** | Year | Grid of small month calendars with markers on busy dates; click a date for its appointments | Annual, academic and holiday planners |
| **List** | Agenda | Vertical list | Event browsing |
| **Timeline (horizontal)** | TimelineDay, TimelineWeek, TimelineWorkWeek, TimelineMonth | Horizontal scrolling timeline (resources as rows) | Resource planning |
| **Timeline Year** | TimelineYear | One row per month of day cells, aligned by weekday; with grouping, one row per resource and one cell per month | Long-range, fiscal-year and resource planning |

Notes on the year views:
- Both show 12 months by default; `firstMonthOfYear`, `monthsCount` and `interval` change the range, and Previous/Next move by that many months.
- Year view appointments cannot be dragged or resized, and individual appointments are not drawn; the More Events popup lists a date's appointments.
- See [year-views.md](year-views.md) for properties and templates.

```tsx
// Overview + detail
<Scheduler defaultView="Month">
  <MonthView />
  <WeekView />
  <DayView />
</Scheduler>

// Annual planner with a fiscal-year range
<Scheduler defaultView="Fiscal">
  <YearView name="Fiscal" displayName="Fiscal Year" firstMonthOfYear={3} />
  <TimelineYearView />
</Scheduler>
```

## Data binding architecture

### Binding modes

**1. Local data (state-managed)**
```tsx
const [events, setEvents] = useState(initialData);
<Scheduler eventSettings={{ dataSource: events }}>
```
- Events live in React state; update it from `onDataChangeStart` / `onDataChangeComplete`.

**2. Remote data (DataManager)**
```tsx
const data = new DataManager({
  url: 'https://api.example.com/events',
  adaptor: new WebApiAdaptor()
});
<Scheduler eventSettings={{ dataSource: data }}>
```
- The `DataManager` sends requests when the Scheduler needs data (date or view navigation) and for CRUD operations.

**3. Load on demand**
```tsx
// Fetch events only for the visible date range
<Scheduler onDataRequest={(args) => { /* use args.startDate, args.endDate, assign args.result */ }}>
```

**4. Lazy loading per resource window (grouped views)**
`enableLazyLoading` on a view requests events only for the visible block of resources and the active date range. See [Virtualization architecture](#virtualization-architecture).

## Customization layers

```
Layer 1: Configuration (props)
├── startHour, endHour, workDays, workHours, timeScale
├── minDate, maxDate
├── view-level props (interval, allowVirtualScrolling, dragToCreate, ...)
└── timezone (Scheduler) and locale / dir (Provider)

Layer 2: Templates (render functions)
├── eventTemplate, dateHeader, cellHeader, cell, headerIndent
├── resourceHeader, noEventsTemplate
├── monthHeader, weekDay, headerRows templates
└── header, editor, quick popup renderers, eventTooltip content

Layer 3: Event handlers (callbacks)
├── onEventClick, onCellClick
├── onDragStart, onResizeStart, onDragCreateStart
├── onClipboardPaste, onEditorSubmit
└── onDataChangeStart

Layer 4: Custom components (external)
├── External form (replaces the editor)
├── Custom context menu
└── Integration with other libraries
```

```tsx
// Layer 1 + 2 + 3 together
<Scheduler
  startHour="06:00"
  endHour="22:00"
  workDays={[1, 2, 3, 4, 5]}
  timeScale={{ interval: 30, slotCount: 2 }}
  onEventClick={handleEventClick}
  onDataChangeStart={persistToBackend}
>
  <WeekView eventTemplate={(props) => <div>{props.subject}</div>} />
</Scheduler>
```

## Resource and grouping architecture

Resources enable multi-user and multi-facility scheduling. Define them with `resources` and group with the `group` property:

```
Scheduler
├── Resource 1 (Rooms)
│   ├── Room 1 → [Events for Room 1]
│   └── Room 2 → [Events for Room 2]
├── Resource 2 (Staff)
│   └── John → [John's events]
└── Resource 3 (Equipment)
    └── Projector → [Projector bookings]
```

**Layout:** resources become columns in Day, Week, Work Week and Month views, and rows in the timeline views (including Timeline Year, where each row has one cell per month).

| `group` option | Purpose |
|---|---|
| `resources` | Names of the resource collections to group by, outer to inner (for example `['Departments', 'Doctors']`) |
| `byGroupID` | `true` (default): children are matched to parents by `groupIDField`/`idField`; `false`: every child repeats under each parent |
| `byDate` | Group resources under each date |
| `groupEdit` | Store one shared event record for several resources (the resource field holds an array of ids) |
| `enableCompactView` / `selectedResource` | Adaptive layout on mobile: one resource at a time, chosen from a tree; use `onResourceChange` to react |
| `headerTooltipTemplate` | Tooltip on resource headers |

Also: per-resource working hours (`startHourField` / `endHourField`), `eventSettings.resourceColorField` to pick which level colors appointments, and `expandedField` to expand or collapse parents in timeline views. Details: [resources-grouping.md](resources-grouping.md).

## Virtualization architecture

Two view-level features keep **grouped** views fast with very many resources. Neither applies without grouping, in the adaptive layout, or in the Agenda view.

```
Viewport ── resources in view + overscanCount buffer
   │
   ├─ allowVirtualScrolling  → render only those resource rows/columns
   │                           (timeline views: rows, scroll vertically;
   │                            Day/Week/WorkWeek/Month: columns, scroll horizontally)
   └─ enableLazyLoading      → request events for the date range and only those
                               resources (remote DataManager or onDataRequest);
                               one request per new resource window
```

- Set the properties on each view: `allowVirtualScrolling`, `overscanCount` (default 3, minimum 3), `enableLazyLoading`, `lazyLoadingPageSize` (minimum 10).
- `onVirtualScrollStart` and `onVirtualScrollStop` report the resource page scrolled to (`startIndex`, `endIndex`, `resourceData`).
- Keep `eventSettings` and `resources` referentially stable (for example with `useMemo`) when they are generated locally.
- Full details and examples: [virtualization.md](virtualization.md).

## CRUD and quick-entry flow

```
User Action (click, double-click, drag, drag to create, inline edit, paste, keyboard)
   ↓
Scheduler raises the interaction callback (onEventClick, onCellClick, onDragStart,
onDragCreateStart, onClipboardPaste, ...). Set args.cancel to stop built-in behavior.
   ↓
Quick popup / editor window / inline input / external form
   ↓
User saves → onEditorSubmit (editor validation) 
   ↓
onDataChangeStart (validation, persistence; args.cancel stops the change)
   ↓
Change applied to the data
   ↓
onDataChangeComplete (notification, sync)
   ↓
UI re-renders with updated events
```

Quick-entry features at a glance:

| Feature | Property | Default | Reference |
|---|---|---|---|
| Drag and drop | `eventDrag` | on | [crud-external-forms.md](crud-external-forms.md) |
| Resize | `eventResize` | on | [crud-external-forms.md](crud-external-forms.md) |
| Drag to create | `dragToCreate` | on | [drag-create-inline-edit.md](drag-create-inline-edit.md) |
| Inline editing | `inlineEditing` | off | [drag-create-inline-edit.md](drag-create-inline-edit.md) |
| Copy, cut, paste | `clipboard.enable` | off | [clipboard.md](clipboard.md) |

## Event recurring architecture

```
Recurring Event (parent)
├── recurrenceRule: "FREQ=DAILY;COUNT=5"
├── recurrenceException: "20260202T100000Z"  (skip Feb 2)
└── Instances
    ├── Jan 31 occurrence (normal)
    ├── Feb 1 occurrence (normal)
    ├── Feb 2 occurrence (SKIPPED by exception)
    ├── Feb 3 occurrence (normal)
    └── Feb 4 occurrence (normal)

Exception Event (child)
├── recurrenceID: 1  (references parent)
├── startTime: Feb 2, 11:00 AM  (moved time)
└── Replaces the Feb 2 occurrence

Following-events series
└── followingId links a new series created by "edit following events"
```

The Scheduler validates recurrence edits (`enableRecurrenceValidation`); see [recurrence.md](recurrence.md).

## Performance considerations

### 1. Rendering
- Many grouped resources: use `allowVirtualScrolling` so only visible rows or columns render ([virtualization.md](virtualization.md)).
- Use `maxEventsStack` (or `rowAutoHeight`) to control how many appointments stack in a cell before "+N more".
- Use `useMemo` for expensive templates and keep `eventSettings` / `resources` stable.

### 2. Data binding
- Load on demand with `onDataRequest`, or lazy-load per resource window with `enableLazyLoading` and a remote `DataManager`.
- Filter or adjust records in `onDataBind` without mutating the source records.
- Avoid loading every event at once for very large datasets.

### 3. View complexity
- Fewer resources and simpler templates render faster.
- The Year views draw markers instead of individual appointments.

## Integration patterns

### With form libraries (react-hook-form)
```tsx
const { control, handleSubmit } = useForm();
// Populate the form from onEventClick / onCellClick (args.cancel to hide built-in popups)
// Submit with addEvent / saveEvent / deleteEvent via the Scheduler ref
```

### With state management (Redux/Zustand)
```tsx
// Dispatch to the store from onDataChangeStart
// Subscribe to store changes and pass the data back through eventSettings
```

### With other components
A `Calendar` can share a controlled `selectedDate` with the Scheduler through `onSelectedDateChange`; see [related-components.md](related-components.md).

### With third-party APIs (Google Calendar, Outlook)
```tsx
// Fetch events via the API
// Map API fields with eventSettings.fields
// Two-way sync on changes through onDataChangeStart / onDataChangeComplete
```

## Browser compatibility

- **Desktop:** Chrome, Firefox, Safari, Edge (latest 2 versions)
- **Mobile:** iOS Safari, Chrome Mobile; the adaptive resource layout is available on small screens
- **Clipboard:** the browser Clipboard API needs a secure context (https or localhost)
- **Accessibility:** complies with ADA, Section 508 and WCAG 2.2, with keyboard navigation and WAI-ARIA attributes ([globalization-accessibility.md](globalization-accessibility.md))

## Memory model

The Scheduler maintains:
1. **Event data** — the records of your data source (or the records fetched for the current range)
2. **View state** — current date and selected view (controlled with `selectedDate` / `view`, or uncontrolled with `defaultSelectedDate` / `defaultView`)
3. **UI state** — expanded or collapsed parents, editor and popup state, selection

**Large dataset handling:**
- Virtualization renders only the resources in view; lazy loading fetches only their events.
- Load on demand limits data to the visible date range.

## Related concepts

- **Mental model:** See [getting-started.md](./getting-started.md)
- **Available views:** See [views.md](./views.md), [timeline-views.md](./timeline-views.md) and [year-views.md](./year-views.md)
- **Data binding options:** See [events-data.md](./events-data.md)
- **Event field structure:** See [event-fields.md](./event-fields.md)
- **Resource grouping:** See [resources-grouping.md](./resources-grouping.md)
- **Virtualization:** See [virtualization.md](./virtualization.md)
- **Customization:** See [templates-ui.md](./templates-ui.md) and [editor-and-popups.md](./editor-and-popups.md)

## Quick reference: Common tasks

| Task | Approach |
|------|----------|
| Change default date | `defaultSelectedDate` (uncontrolled) or `selectedDate` + `onSelectedDateChange` (controlled) |
| Restrict working hours | `startHour="09:00"` + `workHours` |
| Restrict the bookable date range | `minDate` + `maxDate` ([date-range-restriction.md](date-range-restriction.md)) |
| Add custom event fields | Extend the event data, access them in templates |
| Prevent conflicts | `eventOverlap={false}` or validate in `onDataChangeStart` and set `args.cancel = true` |
| Resource-based booking | `resources` + `group={{ resources: [...] }}` |
| Replace the editor dialog | External form + `addEvent()` / `saveEvent()` via the Scheduler ref |
| Year or fiscal-year planner | `YearView` / `TimelineYearView` with `firstMonthOfYear`, `monthsCount` |
| Thousands of resources | `allowVirtualScrolling` (+ `enableLazyLoading` for remote data) on each view |
| Large dataset by date | Load on demand with `onDataRequest` |
| Timezone handling | `timezone` on the Scheduler, `startTimezone` / `endTimezone` per event |
