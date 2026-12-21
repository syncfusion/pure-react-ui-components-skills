# Year and Timeline Year Views

Two views show a whole year (or any number of months) on one screen: **Year** (a grid of small month calendars) and **Timeline Year** (one row per month, or one row per resource when grouped). Both are child components of `<Scheduler>` like every other view.

## Contents

- [Year view](#year-view)
- [Custom month ranges (both views)](#custom-month-ranges-both-views)
- [Year view templates](#year-view-templates)
- [Timeline Year view](#timeline-year-view)
- [Timeline Year with resources](#timeline-year-with-resources)
- [Timeline Year headers](#timeline-year-headers)

## Year view

Add `YearView` inside `Scheduler`. Set `defaultView="Year"` to open it first. It is listed as **Year** in the view switcher.

```tsx
import { Scheduler, YearView, MonthView } from '@syncfusion/react-scheduler';

export default function App() {
    return (
        <Scheduler defaultView="Year" eventSettings={{ dataSource: schoolEvents }}>
            <YearView />
            <YearView name="AcademicYear" displayName="Academic Year" firstMonthOfYear={7} />
            <MonthView />
        </Scheduler>
    );
}
```

- Shows the 12 months of the calendar year containing the selected date. **Previous**/**Next** move by a year. Each month is a fixed six-week grid; dates of adjacent months are dimmed. Dates that have appointments show a marker.
- Interaction: click a date, or press <kbd>Enter</kbd>/<kbd>Space</kbd> on it, to open the More Events popup with that date's appointments (the view does not navigate). Double-click a date to open the editor to add an appointment. Arrow keys, <kbd>Home</kbd> and <kbd>End</kbd> move focus between dates.
- Follows these Scheduler settings: `firstDayOfWeek`, `showWeekend` and `workDays` (with `showWeekend={false}` each month shows only working days), `showWeekNumber`, `minDate`/`maxDate` (outside dates are disabled, see [date-range-restriction.md](date-range-restriction.md)), `readOnly` and RTL. The number of appointments on a date is part of the date's accessible name.
- Appointments cannot be dragged or resized in the Year view, and individual appointments are not drawn. Edit them through the More Events popup or another view.

## Custom month ranges (both views)

`YearView` and `TimelineYearView` share these properties:

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `firstMonthOfYear` | `number` | `0` | First month of a year-based range, 0 (January) to 11 (December). Used only when `monthsCount` is 12. With `7`, a selected date in September 2027 shows August 2027 to July 2028. |
| `monthsCount` | `number` | `12` | Number of months shown. With any value other than 12, the range starts at the month of the selected date. |
| `interval` | `number` | `1` | Multiplies the range: `monthsCount × interval` months are shown, and **Previous**/**Next** move by that many months. |

To offer several ranges in the view switcher (fiscal year, semester, quarter), add one view component per range with a unique `name` and a `displayName`, and set `defaultView` to the `name` to open first.

## Year view templates

| Property | Arguments | Description |
| --- | --- | --- |
| `monthHeader` | `SchedulerMonthHeaderProps` (`date`, `endDate`) | Title of each month. `date` is the first day of the month; `endDate` is the first day of the next month. |
| `cell` | `SchedulerCellProps` (`date`, `type`) | Extra content in each date cell. In the Year view `type` is `yearCell`. |

## Timeline Year view

Add `TimelineYearView` inside `Scheduler`; set `defaultView="TimelineYear"` to open it first. It is listed as **Timeline Year**.

- Each month is a row of day cells aligned by weekday. Appointments are bars in the month rows; an appointment crossing a month end continues in the next row.
- Follows `showWeekend` (with `workDays`), `firstDayOfWeek`, `rowAutoHeight` (grow rows to fit all appointments instead of "+N more"), `minDate`/`maxDate`.
- `maxEventsStack` (on `TimelineYearView`) limits stacked appointments per row before the "+N more" indicator.
- `firstMonthOfYear`, `monthsCount`, `interval`: see above.
- Drag to create works in this view (see [drag-create-inline-edit.md](drag-create-inline-edit.md)).

## Timeline Year with resources

When `group.resources` is set, each resource becomes a row with one cell per month; appointments are bars inside month cells and continue into the next cell.

- Parent resources can be expanded/collapsed. Map the initial state with the resource's `expandedField`.
- `firstMonthOfYear`, `monthsCount`, `interval`, `maxEventsStack` and `rowAutoHeight` work as above.
- For long resource lists set `allowVirtualScrolling` on `TimelineYearView` (see [virtualization.md](virtualization.md)); `enableLazyLoading` is also supported there.

## Timeline Year headers

| Property | Arguments | Description |
| --- | --- | --- |
| `monthHeader` | `SchedulerMonthHeaderProps` (`date`, `endDate`) | Month header of each row. |
| `weekDay` | `SchedulerWeekDayProps` (`day`, `dayIndex`) | Weekday header cells. `dayIndex` is 0 (Sunday) to 6 (Saturday). |
| `cellHeader` | `SchedulerCellHeaderProps` (`date`) | Date label inside each day cell. |

## Additional details

- With `firstMonthOfYear={3}`, a selected date in February 2028 shows April 2027 to March 2028 in the Timeline Year view.
- In the Year view `cell` returns `null` for cells without extra content. The appointment count in a date's accessible name reads like "Friday, 28 May 2027, 2 events".
- The Timeline Year view also shows the 12 months of the calendar year containing the selected date by default, and **Previous**/**Next** move by a year.
- A non-grouped `resources` collection with `colorField` colors appointments (also in the More Events popup) without grouping. Mark busy or special dates in a `cell` template by computing the marked days from the loaded data in `onDataBind` (`args.result`).
- `TimelineYearView` accepts `eventTemplate` (receives `EventModel`) and `resourceHeader` (receives `SchedulerResourceHeaderProps` with `resource` and `resourceData`).
- For all-day appointments `endTime` is the last day, so use `>=` when testing whether an all-day item overlaps a date.
- Views of the same type need unique `name` values or they collide; set `defaultView` to the `name` to open one first.
