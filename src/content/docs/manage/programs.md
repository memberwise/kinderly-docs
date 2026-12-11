---
title: Programs
description: What you offer, who's enrolled, and what it costs.
sidebar:
  order: 6
---

A program is something a family enrolls in — Full Day Preschool, Before & After School Care, Summer Camp, a two-day toddler place. It ties what you offer to what you charge.

**Manage → Programs** shows every program as a card: what it collects each billing cycle, when it next bills, and who's enrolled. **New program** creates one.

## Creating a program

**New program** walks you through five steps. Nothing is saved until you press **Create program** on the last one, and everything can be changed afterwards from the program's page.

1. **Program**: start from a template (full-time care, part-time care, before & after school, summer camp, drop-in by the hour, daily rate) or from scratch, and name it. A template fills in the usual fees and a billing schedule, but never prices: you enter every amount.
2. **Fees**: what each enrolled child is charged. Each fee is recurring (per cycle, per day or per hour), one-time, or a discount. One tap adds a registration fee, supply fee, meals or a sibling discount.
3. **Children**: pick children already in Kinderly, or add a new child with the parent you'll bill. Kinderly warns if the new child looks like one you already have. Children without a [billing account](/manage/billing/) are marked, and you can have Kinderly set one up for each: a child joins their family's open account if it has one, or gets a new account with their parent responsible for 100%. A child with no parent on file can't get one, so they're listed at the end.
4. **Pricing**: anything different for particular children. For each child you can:
   - bill a program fee at a **custom amount** (the 90%, 75%, 50% and 25% buttons fill in a sliding-scale rate, and a note saying which, unless you've typed your own) or **waive** it. These are the same overrides as on the child's program card.
   - add **extra fees just for them**. These go on every automatic invoice for that child, in any program.
   - add an **agency** that pays part of each invoice: a fixed amount (the default, and never more than that child's invoice comes to each cycle) or a percentage. Pick one of your agency ledgers or add a new one. The agency goes on the child's billing account, so siblings on that account share it, and an agency already on the account is left as it is. **Use for every child** copies one child's agency to the rest.
5. **Billing**: how often it bills, from when, and whether invoices are made automatically. The upcoming invoice dates are shown as you choose.

Kinderly then creates the program and shows each part as it finishes. If one part fails, **Try again** picks up where it stopped without adding anything twice, or you can finish on the program's page.

## The Programs page

Across the top:

- **Programs**: how many you run, and how many invoice automatically.
- **Children enrolled**: children in at least one program, and how many active children aren't in any.
- **Expected per month**: every program's flat fees for the children it will actually invoice, after each child's overrides, converted to a month (a weekly program counts 52 cycles a year, a twice-monthly one 24). Daily and hourly fees depend on attendance, so they're left out and the tile says which programs have them.
- **Won't be invoiced**: enrolled children the billing run will skip because they aren't on an open [billing account](/manage/billing/) with an account holder, and what a cycle of their fees comes to. Click it to see only the programs that need attention.

Each card shows the amount per cycle ("$4,250.00 / month"), the next bill date, a bar of how many enrolled children will be invoiced, who joined or left in the last 30 days, and the children themselves. Search finds a program or a child in one. **Needs attention** shows programs with children who won't be invoiced, enrolled children but no fees, or invoices that aren't automatic. **Archived** shows retired programs, which you can restore from the card's menu.

## Enrolling children

**Enroll children**, on a program's card menu or its **Children** tab, walks you through two steps:

1. **Children**: search and tick the children joining. Children already in the program are listed but can't be picked twice. **New child** adds one on the spot, with a parent to bill. If any of them has no billing account, you can set one up for them here: each joins their family's account, or gets a new one with their parent responsible.
2. **Dates**: the first day, and the last day if you know it, or **Ongoing**. Shortcuts pick today, next Monday or the 1st of next month, and for the last day the end of the month, three months on or the end of the year. **Different for each child** gives every child their own row, starting from the shared dates, so you only change the exceptions.

Nothing is saved until you press **Enroll**. A child who was in the program before picks up where their old enrollment left off, and their earlier stint stays in the history. You can change anyone's dates later on the **Children** tab.

## Who was in a program, and when

Kinderly keeps a history of every enrollment change: a child enrolled or unenrolled, moved from one program to another (on the child's page or by a [transition](/manage/scheduling/#transitions)), their start or end date edited, or everyone unenrolled when a program was archived. Changes made in the teacher app and by a packet's "enroll in program" action are recorded too.

- **Program activity**, at the bottom of the Programs page, lists every change, newest first. Filter it by child, kind of change or program.
- On a program's **Children** tab, the **Program calendar** shows a month at a time: how many children were enrolled each day, who joined and who left, and the days the program bills. Click a day to see exactly who was in the program that day, and for a bill day, the period it covers. The timeline below it includes children who have since left, and **Enrollment history** lists the changes for that program.
- The **Program** box on a [child's record](/manage/children/) lists their program history.

History starts with what Kinderly already knew when the feature arrived: every current enrollment and every past one it still had. If a child left a program and later came back before then, only their latest stint was on record.

## Programs and billing

A program carries its fee structure, so enrolling a child in a program is what generates their charges. Get the program right and [billing](/manage/billing/) mostly runs itself.

Individual exceptions are handled with **Program Fee Overrides** on the [child's record](/manage/children/#billing) — the amount changes for that child, the program stays as it is.

## When a program starts billing

Every billing schedule on the program's **Billing** tab has a **First Billing Date**. Nothing is billed before it, so you can set up next fall's program today and it won't send a single invoice until then.

- **Weekly, Bi-Weekly and Annually** repeat from that date. A weekly program bills on the weekday of its first billing date.
- **Monthly and Twice Monthly** keep their own schedule (a day of the month, or for example the 1st and 3rd Monday). Billing starts on the first of those days on or after your first billing date. The form shows when the first invoice will go out.
- **One Time** has a single **Billing Date** instead.

The calendar beside the form shows the actual billing dates, starting from the first invoice.

## Trying a billing run first

**Mock billing run**, under the calendar, shows exactly what a billing run would invoice, without creating, charging or sending anything. It opens on the next billing day. Pick another date, or click any green date on the calendar to try that one.

![A mock billing run: what would be invoiced, what an agency covers, and who wouldn't be billed](../../../assets/screenshots/manage-programs-mock-run.png)

For each child you see the invoice total and every line on it, how much an agency covers, how much account credit pays, and what's left for the family. It also shows whether the family would be auto-charged through auto-pay or emailed an invoice. Children who wouldn't be billed are listed with the reason, for example no billing account, or an enrollment that starts after the period.

If the date falls in a [review period](/manage/billing/#reviewing-invoices-before-they-go-out), or you review every invoice, the mock run says those invoices would wait for you to send them.

It uses the schedule as it is in the form, so you can try a change before you save it. It works even with **Auto-generate invoices** off. If a date in the future includes daily or hourly fees, only attendance recorded so far is counted.

## Daily and hourly rates

A recurring fee doesn't have to be the same amount every cycle. When you add or edit one on the program's **Fees** tab, choose how it's **Charged**:

- **Per cycle**: the same amount on every invoice (tuition, an activity fee).
- **Per day**: the rate times the number of days the child signed in.
- **Per hour**: the rate times the hours between sign-in and sign-out. Pick **Round up** or **Round down**. Each day's total time is rounded to a whole hour, so with round up 4 h 10 m bills as 5 hours, and with round down 4 h 50 m bills as 4 hours. A child who leaves for an appointment and comes back the same day is rounded once for the whole day, not once per visit.

Attendance can only be billed after it has happened, so daily and hourly fees are billed for the **previous** cycle. A weekly program billing on Mondays sends one invoice with this week's flat fees and last week's days or hours. The line shows the count and dates, for example "12 hours, Oct 5 – Oct 11". The first invoice after you set up a program has no attendance on it, and attendance from before billing began is never charged.

A few things to know:

- **A missing sign-out still counts as a day, but none of its hours are billed.** The invoice line says so, so you can fix the attendance record and adjust the invoice.
- **A child who leaves partway through a cycle** still gets a final invoice for the days or hours they attended before their end date, with no new flat fees.
- **A child with no attendance** on a daily or hourly program gets no invoice that cycle.
- **A child-specific rate** works the same way as any other override: a custom amount on the child's record becomes that child's daily or hourly rate.

:::tip[One program per thing you sell, not per price]
It's tempting to create "Preschool", "Preschool (sibling rate)" and "Preschool (staff rate)". Don't. That's one program with two overridden children. Otherwise every fee change means remembering to edit three programs identically.
:::

## Programs and classrooms

They answer different questions. A **[classroom](/manage/classrooms/)** is where a child physically is, and drives ratios and safety. A **program** is what the family buys, and drives billing. Children in one room can be on several different programs.

## Retiring a program

Archive a program you no longer offer, from its card's menu or the **Archive program** button on the program. Archiving unenrolls every child in it, so none of them are billed for it again, and each one shows in the program's history. Their past invoices are untouched.

Restoring an archived program brings it back empty. Re-enroll children yourself, so nobody starts being billed again by accident.

## Next

- [Billing](/manage/billing/) — turning programs into invoices.
- [Children](/manage/children/) — enrolling a child and overriding fees.
