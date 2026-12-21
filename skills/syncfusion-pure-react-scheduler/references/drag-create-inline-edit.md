# Drag to Create and Inline Editing

Two fast ways to add appointments without the full editor. Both save through the normal data flow (`onDataChangeStart` / `onDataChangeComplete`, see [data-changes.md](data-changes.md)).

## Contents

- [Drag to create](#drag-to-create)
- [Drag-to-create events](#drag-to-create-events)
- [Inline editing](#inline-editing)

## Drag to create

Users create an appointment by dragging across empty cells. Releasing opens the Quick Info popup (or the editor when `showQuickInfoPopup` is `false`) with start/end prefilled.

- Works in Day, Week, Work Week, Month, Timeline Day/Week/Work Week/Month and Timeline Year views, with or without grouping. Agenda and Year views have no cells to drag across.
- **Enabled by default.**
- Press empty cell + drag = preview; release = popup/editor; <kbd>Escape</kbd> cancels; on touch, hold a cell about 750 ms then drag.
- Range type: timed and snapped to slots in time-slot areas; whole days (all-day) in the all-day row, Month, Timeline Month and Timeline Year. In grouped Timeline Year each cell is a month. The range stays in the starting resource and in the all-day row or time slots where it began.

Set `dragToCreate` to `true`, `false` or an object, on `Scheduler` (all views) or on a view (overrides for that view):

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `enable` | `boolean` | `true` | Turns it on/off. An object without `enable` turns it on. |
| `interval` | `number` | slot length | Step in minutes for timed ranges (default `timeScale.interval / timeScale.slotCount`). |
| `scroll.enable` | `boolean` | `true` | Scrolls when the pointer is held near the edge. |
| `scroll.scrollBy` | `number` | `10` | Pixels per scroll step. |
| `scroll.timeDelay` | `number` | `100` | Milliseconds between steps. |

```tsx
<Scheduler
    eventSettings={{ dataSource: contentItems }}
    dragToCreate={{ interval: 15, scroll: { enable: true, scrollBy: 20 } }}
    showQuickInfoPopup={true}
>
    <DayView />
    <WeekView />
    <MonthView dragToCreate={false} />
    <TimelineYearView />
</Scheduler>
```

It does not start when `readOnly` is `true`, `eventSettings.allowAdding` is `false`, on a disabled cell (outside `minDate`/`maxDate`), or on an appointment. With [inline editing](#inline-editing) on, a click still starts inline editing while a drag opens the popup/editor.

## Drag-to-create events

Each receives `startTime`, `endTime`, `isAllDay`, `groupIndex` (resource) and `element` (cell under the pointer). Type: `SchedulerDragCreateEvent`.

| Event | Fires when | You can |
| --- | --- | --- |
| `onDragCreateStart` | Drag starts (after a few pixels of movement). | Set `args.cancel = true` to stop it. |
| `onDragCreating` | The range changes while dragging. | Change `args.startTime`/`args.endTime`; the preview follows. |
| `onDragCreateStop` | The pointer is released. | Set `args.cancel = true` to open neither popup nor editor. |

```tsx
const onDragCreateStart = (args: SchedulerDragCreateEvent) => {
    const day = args.startTime.getDay();
    args.cancel = day === 0 || day === 6;            // no weekend bookings
};
const onDragCreating = (args: SchedulerDragCreateEvent) => {
    if (args.endTime.getTime() - args.startTime.getTime() > MAX_DURATION) {
        args.endTime = new Date(args.startTime.getTime() + MAX_DURATION);
    }
};
```

`onCellClick`, event drag events and resize events are **not** raised for drag to create. Overlap rules, block events and `minDate`/`maxDate` are checked when the appointment is saved; use these events for earlier feedback.

Additional drag-to-create details:

- It does not affect creation by click, double-click or keyboard. The range grows in either direction from the pressed cell.
- Views without time slots snap to whole days or months. An all-day range ends on its last day; in Timeline Year one month runs from the 1st to the last day, and in a grouped Timeline Year the range runs from the first day of the first month to the last day of the last month.
- In a grouped view, moving the pointer over another resource keeps the last valid range. `args.groupIndex` is the position in the resource list when it is the only grouped resource.
- For conflict checks against existing bookings, keep a ref copy of the records, updated from `onDataChangeComplete`.

## Inline editing

Set `inlineEditing` to `true`: a click on an empty cell shows a subject input in the cell; a click on an appointment turns its subject into an input. The Quick Info popup is turned off automatically; double-click opens the full editor.

```tsx
<Scheduler inlineEditing={true} eventSettings={{ dataSource: contentItems }}>
    <DayView />
    <WeekView />
    <MonthView />
    <AgendaView />
</Scheduler>
```

| Action | Result |
| --- | --- |
| Click empty cell | Subject input; new appointment uses the cell's date, time and resource. |
| Click appointment | Subject input, caret at end. Only the subject changes. |
| <kbd>Enter</kbd>, <kbd>Tab</kbd> or click away | Saves. A new appointment without subject is named "New event". |
| <kbd>Escape</kbd> | Cancels. |

- Saving goes through the usual data flow: `onDataChangeStart` and `onDataChangeComplete` are raised with the added or changed record. A press-and-drag across empty cells does not start inline editing; it opens the Quick Info popup, or the editor when `showQuickInfoPopup` is `false`. A template must handle missing custom fields, because a new inline item has no status or owner yet.
- Respects `eventSettings.allowAdding` / `allowEditing`. Read-only and block appointments, and a Scheduler with `readOnly`, cannot be edited inline.
- Works in timeline views, with resource grouping, with `eventTemplate` and `cell` templates, and for appointments in the "+N more" popup. In a grouped view a new appointment gets the resource of the clicked row/column.
