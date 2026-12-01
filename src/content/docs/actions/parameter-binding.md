---
title: Parameter binding
description: Feed a family's answers straight into an action.
sidebar:
  order: 2
---

An action's fields can be fixed text, or they can pull from what the family actually answered. That second option — **binding** — is what makes actions useful.

![The action config pane showing the incoming form data panel and Bind field buttons](../../../assets/screenshots/packet-action-config.png)

## How to bind

Click an action node to open its settings. At the top, **Incoming form data** tells you what's available — *"Enrollment Form — 17 fields"*.

Then on any field, use the **@** button (or **Bind field**) to insert an answer instead of typing a value.

## Static or bound

| Use static when | Use bound when |
|---|---|
| The value never changes | It differs per family |
| Emailing your own office | Emailing the parent |
| A fixed subject line | The child's name |

:::tip[Bind the To address on parent emails]
Binding **To** to the parent's email field means one packet serves every family. Hard-code an address only when the message should always go to the same place — your office, or a room lead.
:::

## Binding record-creating actions

Actions like **Add or Update Child** are almost entirely bound: first name, last name, birth date and gender each come from a form field.

:::caution[Bind to the right field, and check the format]
Two traps. First, a form with both the child's name and the parent's name has two "First Name" fields — bind the wrong one and you create a child record named after the parent. Second, a date of birth collected as free text rather than a [Date field](/forms/field-types/) may not import cleanly. Actions read common formats like *3/4/2021*, but an answer they can't read is skipped and shown as *couldn't read* in the run summary. Use the proper field type when the answer feeds an action.
:::

:::tip[Design the form around the actions]
If a packet is going to create records, work backwards: list what the actions need, then make sure the form asks for exactly that, with the right field types. It's much easier than retro-fitting bindings to a form written for humans to read.
:::

## Fill an address in one click

**Add Address to Child**, **Add Address to Guardian** and **Add Address to Staff** each take a street, unit, city, state and ZIP. If an earlier form has an [Address question](/forms/field-types/#address), the action's settings show **Fill the address in one click**. Click **Use "Home address"** (or whatever the question is called) and all five fields are bound to the family's answer. Binding the whole Address question to **Street Address** does the same.

## Other one-click fills

The same green box appears whenever an earlier form has a question that can fill the action:

| Question | Action | What it fills |
|---|---|---|
| **Name** | Add or Update Child, Guardian or Staff; Create Family; Add to Waitlist | First and last name |
| **Address** | Add or Update Guardian | The employer address |
| **Doctor** | Update Medical Record | Physician name and phone |
| **Contacts** | Add Pickup or Emergency Contact | Each contact's name, phone, relationship and **Can pick up** |
| **Allergies** | Add Allergies | Each allergy, its severity, and the reaction and what to do as notes |
| **Weekly schedule** | Add to Waitlist | The notes, with the days and times |

Every part of a multi-part question can also be bound on its own: in the **@** list a question shows its parts, like *Home address · City*, *Child's name · Goes by* or *Emergency contacts · How many*. Binding the whole question gives it on one line, which suits an email. A **Yes / No** question binds as just *Yes* or *No*, so a condition can branch on it; its follow-up answer is the *Details* part.

## Run an action once for each row

**Contacts**, **Allergies**, **Medications**, **Shots** and **Add another** questions let a family add as many rows as they need. To act on each one, set **Run this action** to **Once for each row of "…"**. The **@** list then offers *Each row · First name* and so on, and the action runs once per row the family filled in. The Contacts and Allergies fills above set this up for you.

A family that adds no rows (no allergies, say) isn't an error: the run shows *No rows were filled in, so there was nothing to do*. If some rows fail, the run lists which ones and why.

## Which answers are available

An action can use answers from any form **earlier** in the packet, not only the step immediately before it. Data from step one is available to an action at step five.

:::caution[An action can't bind to a form after it]
Bindings only look backwards. If an action needs an answer, that question has to come before it in the flow.
:::

## Next

- [Execution](/actions/execution/) — what happens when the action runs.
- [Approval mode](/packets/approval-mode/) — controlling when.
