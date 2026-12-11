---
title: Scheduling
description: Staff shifts, children's expected days, and planned room transitions.
sidebar:
  order: 7
---

**Manage → Scheduling** has three tabs: **Staff**, **Children** and **Transitions**.

![The staff scheduling grid for a week](../../../assets/screenshots/manage-scheduling.png)

## Staff scheduling

A week grid, staff down the side and days across the top. Each staff member shows their role, classroom and hours this week. With a max set on their profile, a bar fills toward it and turns amber past it. Shifts are colored by classroom, with a key under the grid, and weekends are shaded.

- Hover a cell for a quick add: **+** for a shift, the calendar icon for time off.
- **Today** returns to the current week; the arrows (or **[** and **]**) move between weeks.
- **Find a staff member** and the classroom filter narrow the grid. The classroom filter keeps anyone whose own room it is, or who has a shift there that week.
- **Comfortable** shows each shift's label and room; **Compact** fits more people on screen. The grid remembers your choice.
- Changes show on the grid straight away and save in the background. A shift that's still saving is faded. If a save fails, the grid goes back to how it was and says so.
- The **Day totals** row along the bottom shows how many people are on each day, their hours, and whether ratio is covered.

### Selecting and bulk changes

Select any cells, across people and days, then act on them all at once from the bar at the bottom of the screen or by right-clicking.

- **Click** a cell to select it, and again to unselect it. **Drag** across cells to select a block.
- **Shift-click** selects everything between the last cell you clicked and this one.
- Click a **day** at the top to select it for everyone shown. Click the box by a **name** to select their week. Shift-click either one for a range. The box at the top left selects everything.
- With cells selected: **New shifts** adds the same shift to every one of them, even across several people. **Edit** changes the times, room, label or note of every selected shift, and only the parts you switch on. **Copy**, **Paste**, **Time off** (one person) and **Delete** do what they say.
- **Copy** keeps the shape of what you copied. Copy Monday to Wednesday for two people, select one cell, and paste: the same three days for two people land starting there. One copied shift pastes into every selected cell. A shift that's already in a cell isn't doubled.
- **Drag** a shift to another day or another person to move it. Hold **Ctrl**, **⌘** or **Alt** while you drop to copy it instead.
- Moves, edits, deletes, pastes and clears all offer **Undo** for a few seconds afterward (or **Ctrl+Z**).

Click the grid first, then use the keyboard: the arrows move, **Shift** with an arrow extends the selection, **Space** selects, **Enter** adds a shift, **E** edits, **O** adds time off, **Ctrl+C**, **Ctrl+X** and **Ctrl+V** copy, cut and paste (**⌘** on a Mac), and **Delete** removes. **Esc** clears the selection, then the copied shifts. Press **?** or choose **Shortcuts** for the full list.

### The Week menu

**Week** at the top of the grid has the jobs that touch a whole week:

- **Copy last week's shifts here** copies last week day for day. Choose **Add** to keep what's already scheduled, or **Replace** to clear this week's shifts for the people being copied first. Anyone with approved full-day time off that day is skipped, and a shift that's already there isn't doubled.
- **Copy this week to next week** works the same way, forward.
- **Print** produces a copy for the staff room wall.
- **Clear this week's shifts** removes every shift for the people shown (time off stays). Undo puts them back.

**Send to staff** sends everyone with a shift that week a notification with their shift count and hours. Use it once the week is settled.

Once a week has been sent, changing or removing someone's shift in it tells that person: a moved, retimed or deleted shift, a different room, or a shift given to someone else. Several changes at once arrive as one notification. Shifts you add after sending don't notify anyone, so send the week again to let people know. Nobody is told about a shift that's already past, or about a change they made to their own shift. Turn this off with **Shift change alerts** under [App settings](/manage/settings/).

### Things to check

The grid checks the week as you build it. **N to check** at the top opens the list, and the shift involved gets a colored ring and a short label:

- **Double-booked**: two shifts for the same person overlap.
- **On time off**: a shift falls on approved time off. **Time off asked** is the same against a request that's still pending.
- **Over max hours**: the week goes past the **max hours / week** on their Employment tab.
- **Long shift**: over 12 hours.
- **Short rest**: less than 8 hours between one shift ending and the next starting, including across the end of the week.

### Short of ratio

**Short of ratio** lists the half hours where a room would have fewer staff than its ratios need. It's worked out from the children's weekly schedules (the **Children** tab) and each room's ratios, against the shifts scheduled there. A shift counts toward the room set on the shift, or the staff member's own room when it has none. Staff who don't count toward ratio are left out.

It only knows what the children's schedules say. A room whose children have no weekly schedule has nothing to check.

:::tip[Fix the red before you send]
Clear **Short of ratio** and the red items in **Things to check**, then **Send to staff**. A schedule that already covers ratio means fewer last-minute phone calls on the day.
:::

:::tip[Select the whole week, then create once]
For someone on a fixed pattern, drag across all five days and create the shift in one go rather than five times. Or click Monday's column, Shift-click Friday's, and give the whole room the same shift. Multi-select is the difference between scheduling a team in minutes and in half an hour.
:::

### Out by ratio

The shift dialog has presets for **Opening, 6:30–2:30**, **Mid, 9–5** and **Closing, 10–6**. When you create shifts for several days at once, it shows the total hours. If the staff member has a **max hours / week** set on their Employment tab, it also shows where the week stands with this shift, and flags overtime.

Give a shift a **Label** (Transportation, School Age, Floater, anything you like) and it shows as a heading on the shift in the grid, on the printed schedule and in staff calendar links. The dialog offers the labels your center has used before, so everyone picks the same wording. For a room, use **Classroom** instead: that's what ratios and rosters go by.

A shift with a **note** shows a small note icon on the grid. Hover it to read the note without opening the shift.

An end time earlier than the start is an **overnight** shift: it ends the next morning. The grid marks it **+1**, totals count it in full, staff calendar links end it the next day, and **Schedule Adherence** matches it with the next morning's clock-out. A shift over 16 hours gets a note to check AM and PM.

Some shifts have a set start but no set finish: the teacher stays until enough children have gone home that they're no longer needed for ratio. Turn on **Out by Ratio** in the shift dialog for these.

- The out time shows as **Ratio** on the grid, the printed schedule and the teacher app, so nobody reads the shift as a guaranteed eight hours.
- The end time becomes **No Later Than**, the latest they'd stay. Weekly totals for anyone with a ratio shift read **Up to**.
- In **Schedule Adherence**, leaving before that time isn't flagged as leaving early. Staying past it is still flagged as overtime.
- Staff calendar links mark the shift **(out by ratio)** and say they may be sent home before the end time shown.

## Why shifts matter beyond the schedule

Scheduled shifts are what **Schedule Adherence** compares actual clock-in and clock-out times against. Without them there's nothing to compare to, and the report has nothing to say.

:::tip[Record time off properly]
Marking time off rather than leaving a cell blank is what stops a planned absence looking like a no-show in adherence reporting.
:::

### Time-off requests

You can also build the schedule from your phone: see [Editing the schedule](/mobile/teacher-app/#editing-the-schedule) in the Staff app.

Staff ask for time off in the [Staff app](/mobile/teacher-app/#schedule-and-time-off). Directors whose role can edit staff get a notification, and the request shows on the grid as **Pending**. Open it and set it to **Approved** or **Denied**, or answer from **Time-off requests** in the Staff app, which also shows who else is off on those days. The person is told either way.

## Children's schedules

The **Children** tab shows each child's expected weekly pattern — the same schedule that appears on their [record](/manage/children/).

This is what powers the **Child Schedule Adherence** report, which flags absences, unscheduled days and off-schedule arrivals.

:::tip[This is your part-time attendance check]
For part-time children the schedule is how Kinderly knows a Tuesday absence matters and a Wednesday one doesn't, because they were never due in. Without it, every non-attendance looks the same.
:::

## Transitions

Planned moves between [classrooms](/manage/classrooms/) — typically children aging up.

Scheduling a transition in advance means the move happens on the right date, and room counts and ratios stay correct without anyone remembering on the morning.

A move can change the child's [program](/manage/programs/) as well, for example from Infant Care to Toddler Care when they move up a room. Pick the new program under **Program** in **Plan a move**. If the child is in more than one program, choose which one they leave. When you **Complete** the move, the child leaves the old program the day before the effective date and joins the new one on it, so billing follows the new program from then. The change is recorded in the program's history. A move that only changes rooms leaves programs and billing as they are.

The **Children** tab lists each child's current programs under their name.

:::tip[Plan transitions at enrollment]
You already know roughly when a child ages out of the infant room. Setting the transition when they join means it happens on time, and your room capacity forecasts are right months ahead.
:::

## Next

- [Staff](/manage/staff/) — the team you're scheduling.
- [Reports](/manage/reports/) — adherence and attendance reporting.
