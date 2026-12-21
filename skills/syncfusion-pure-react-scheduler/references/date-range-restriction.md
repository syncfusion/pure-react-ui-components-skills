# Date Range Restriction

Limit scheduling to an allowed window (booking window, project term, semester) with `minDate` and `maxDate` on `<Scheduler>`.

```tsx
<Scheduler minDate={new Date(2027, 6, 1)} maxDate={new Date(2027, 8, 30)} eventSettings={eventSettings}>
    <WeekView />
    <MonthView />
</Scheduler>
```

Defaults: `minDate` is `new Date(1900, 0, 1)`, `maxDate` is `new Date(2099, 11, 31)`. `maxDate` includes the whole day, so appointments can end on it.

Outside the range, in every view:

| Area | Behavior |
| --- | --- |
| Date cells | Rendered disabled. |
| Navigation | **Previous**/**Next** are disabled when the adjacent period is outside the range; the header calendar does not allow selecting outside dates. |
| Appointments | Not rendered. |
| Editing | Users cannot create, edit, drag or resize appointments to dates outside the range. |

Related: Year and Timeline Year views disable outside dates ([year-views.md](year-views.md)); drag to create is blocked on disabled cells ([drag-create-inline-edit.md](drag-create-inline-edit.md)).
