# Clipboard: Copy, Cut and Paste

The clipboard feature lets users copy, cut and paste appointments with keyboard shortcuts. It is **off by default**; set `enable` to `true` in the `clipboard` property.

```tsx
import { Scheduler, DayView, WorkWeekView, SchedulerClipboardPasteEvent } from '@syncfusion/react-scheduler';

export default function App() {
    const onClipboardPaste = (args: SchedulerClipboardPasteEvent) => {
        console.log('Pasting', args.events, 'into', args.targetCell);
    };

    return (
        <Scheduler
            eventSettings={{ dataSource: shifts }}
            clipboard={{ enable: true, preserveDuration: true, cutStyleMode: 'dimmed' }}
            onClipboardPaste={onClipboardPaste}
        >
            <DayView />
            <WorkWeekView />
        </Scheduler>
    );
}
```

## Shortcuts

Select an appointment, use a shortcut, select the target cell, and paste.

| Shortcut | Action |
| --- | --- |
| <kbd>Ctrl</kbd>+<kbd>C</kbd> (<kbd>Cmd</kbd>+<kbd>C</kbd> on macOS) | Copies the selected appointment. |
| <kbd>Ctrl</kbd>+<kbd>X</kbd> | Cuts it. It stays in place, styled as cut, until pasted. |
| <kbd>Ctrl</kbd>+<kbd>V</kbd> | Pastes into the selected cell. A copy is added as a new appointment; a cut appointment is moved and keeps its ID. |
| <kbd>Escape</kbd> | Cancels a cut. The data does not change. |

The pasted appointment starts at the selected cell. In a grouped view it takes the resource of the target cell (pasting into another person's column reassigns it). Pasting into a Month cell makes it all-day. If the pasted ID already exists, a new ID is generated.

## `clipboard` members

| Member | Type | Default | Description |
| --- | --- | --- | --- |
| `enable` | `boolean` | `false` | Enables the shortcuts. |
| `preserveDuration` | `boolean` | `true` | Keeps the original duration. When `false`, the appointment ends at the end of the target cell. |
| `detachRecurrenceOnPaste` | `boolean` | `true` | Pastes an occurrence of a series as a stand-alone appointment. When `false`, it keeps the recurrence rule and starts a new series. |
| `allowExternalData` | `boolean` | `true` | Accepts a JSON array of appointments copied from another application. |
| `cutStyleMode` | `'dimmed' \| 'dashed' \| 'none'` | `'dimmed'` | Style of a cut appointment. |
| `generateId` | `(existingIds) => string \| number` | next number | Creates the ID of a pasted appointment whose ID is already used. |

## Events

Raised before each clipboard action; use them to log, change or cancel.

| Event | Arguments | Description |
| --- | --- | --- |
| `onClipboardCopy` | `SchedulerClipboardCopyEvent` (`events`, `cancel`) | Appointments are copied. |
| `onClipboardCut` | `SchedulerClipboardCutEvent` (`events`, `cancel`) | Appointments are cut. |
| `onClipboardPaste` | `SchedulerClipboardPasteEvent` (`events`, `targetCell`, `isExternalData`, `cancel`) | Before appointments are added. `events` already holds the new times and resource; changes to it are saved. Set `cancel` to `true` to stop the paste. |

Typical validation: in `onClipboardPaste`, set `args.cancel = true` when a pasted range would end after closing time or overlap an existing shift, and tag accepted records (for example as drafts) by editing `args.events`.

The clipboard is shared between all Schedulers on a page and with other applications. An appointment cut in one Scheduler is **copied**, not moved, when pasted into another.

## Things to know

- Uses the browser Clipboard API: works only on secure (https or localhost) pages; the first paste may ask for permission.
- Shortcuts are ignored while focus is in an input or popup, and in the Agenda view. Set `showQuickInfoPopup={false}` so a click only selects the appointment.
- Cut and paste are blocked when `readOnly` is `true`. Cutting also needs `eventSettings.allowDeleting`; pasting needs `allowAdding`. Read-only and block appointments can be copied but not cut.
- Pasted `events` use Scheduler field names (`startTime`, `endTime`, `subject`) plus your custom keys. Detect availability with `window.isSecureContext && !!navigator.clipboard` and show a notice when it is false.
- To copy from a read-only source strip into another Scheduler, give the source `readOnly`, `header={false}` and `clipboard={{ enable: true }}`.
- A cut appointment stays put if the target is blocked, overlaps another appointment while `eventOverlap` is `false`, or the data change is cancelled.
