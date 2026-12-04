---
title: Building a form
description: A step-by-step walkthrough of the form builder, from template to preview.
sidebar:
  order: 2
---

This walkthrough builds an enrollment form from a template. The same steps apply to any form.

## 1. Pick a starting point

Go to **Enroll → Forms** and choose **Start from template**. Templates are grouped by what they're for — Onboarding, Sales, HR, Events. Selecting one shows a full preview of every field it includes before you commit.

![The template picker, showing the Enrollment Form template and its 15 included fields](../../../assets/screenshots/forms-template-picker.png)

Click **Use "Enrollment Form"**. Kinderly creates the form and opens it in the builder.

## 2. Find your way around the builder

The builder has three panes.

![The form builder with the components palette on the left, the canvas in the middle, and the properties pane on the right](../../../assets/screenshots/form-builder-overview.png)

- **Components** (left) — the palette. On the **Fields** tab, drag a tile onto the canvas to add it. The **My Components** tab holds questions your team saved to reuse.
- **The canvas** (middle) — your form, in order. This is the running order families will see.
- **Properties** (right) — settings for whichever component is selected. It says "Nothing selected" until you click something.

Above the canvas, **Design** and **Preview** switch between editing and seeing the form as a family will. The header shows a live count — "17 components · 8 required" — and a save indicator that reads **Saved** when there's nothing outstanding and **Save** when you have unsaved changes.

:::caution[Save before you leave]
The builder does not autosave every keystroke. If the header button says **Save** rather than **Saved**, click it before navigating away.
:::

## 3. Add, reorder, and remove components

- **Add** — drag a tile from the palette onto the canvas, dropping it where you want it.
- **Reorder** — drag a component by the grip handle on its left edge. Or hover it and use the **↑ / ↓** buttons.
- **Duplicate** — hover the component and click the copy icon. Much faster than rebuilding a field you've already configured.
- **Save for reuse** — hover and click the bookmark icon to save it to **My Components**. See below.
- **Delete** — hover and click the bin icon.

:::tip[Duplicate your fiddliest field]
If you've set up a dropdown with fifteen options, duplicate it rather than building the next one from scratch — you keep every option and only change the label.
:::

## 4. Configure a component

Click any component on the canvas to open its settings.

![The properties pane for a text field, showing label, placeholder, default value and help text](../../../assets/screenshots/form-builder-properties.png)

The properties pane is grouped into sections. Exactly which appear depends on the component type, but most fields offer:

**Content**
- **Label** — the question, as the family reads it.
- **Placeholder** — faint example text inside the box. Use a real example ("Jane Smith"), not a repeat of the label.
- **Default value** — pre-fills the field. Handy for an answer that's nearly always the same.
- **Help text (tooltip)** — a hint shown below the field. This is where to put "as it appears on the birth certificate".
- **Alignment**: **Left** (the default), **Center** or **Right**. It lines up the label, what the family types, and any picture. On a section, it lines up the title, description and every question inside. A question in a section follows the section unless you give it its own alignment.

**Validation**
- **Required** — the family can't submit until it's filled.
- **Min / max length** — for text fields.

**Behavior**
- **Disabled** — shown but not editable. Useful with a default value when you want information visible but locked.

**Grouping**
- **Belongs to section** — which section the field sits under, if you're using sections.

**Visibility**
- **Only show this sometimes**: covered below.

:::tip[Use help text instead of longer labels]
A label of "Child's full legal name as it appears on their birth certificate" is a wall of text. Make the label "Child's full name" and move the rest into help text. The form reads faster and families still get the guidance.
:::

## Show a field only when it matters

Any field can be hidden until an earlier answer makes it relevant. Turn on **Only show this sometimes** in the Visibility section and you get a three-part rule:

![The conditional visibility rule builder, with when-field, operator and value](../../../assets/screenshots/form-field-visibility-rule.png)

- **Show it when the answer to**: any earlier question in the same form.
- **The test**: *has been answered*, *was left blank*, *is*, *is not*, *includes*, *doesn't include*, *is more than* or *is less than*. A checkbox only offers *is*, with **Checked** or **Unchecked**.
- **This**: the answer to look for. A dropdown or multiple choice question lists its own answers to pick from.

So to only ask about allergies when there are some: set **Known Allergies** to show when the answer to **"Any allergies?" is Yes**.

:::tip[This is the single best thing you can do to a long form]
Families abandon long forms. Hiding the follow-up questions behind their triggers can turn a visibly 40-field form into one that feels like 15. Nothing is lost — the hidden fields simply never applied.
:::

:::caution[Rules point backwards, not forwards]
Base a rule on a field that appears *earlier* in the form. If the field it depends on hasn't been answered yet, the rule can't evaluate sensibly.
:::

## Reuse questions with My Components

Most centers ask the same things on several forms: an emergency contact, a medical section, a photo release. Build one once, then save it:

1. Hover the question on the canvas and click the **bookmark** icon (**Save to My Components**). Saving a section saves every question in it.
2. Give it a **name**, and optionally a **folder** ("Medical", "Enrollment"), some **tags** ("allergies", "intake") and a short description.
3. On any form, open the palette's **My Components** tab and click the component. It's added after the question you have selected, or at the end of the form.

The tab also has **Starters**, ready-made components every team gets: About the child, Parent or guardian, Emergency contacts and pickups, Health and medical, Immunizations, Permissions, Schedule request, Handbook acknowledgment and a Parent feedback survey. Click one to add it, then edit it like anything else on the form.

On the **My Components** tab you can search by name, folder or tag, click tags to narrow the list, and collapse folders. The **⋯** menu on a component renames it, moves it to another folder or changes its tags. The pencil next to a folder renames the folder, and every component in it moves along. Everyone on your team shares the same library.

Each form gets its own copy. Editing or deleting a saved component never changes a form that already uses it. "Show only when" rules between questions inside the component come along with it. A rule that depends on a question outside the component is dropped, so the copy always shows.

:::note[Bloom+ fields stay Bloom+]
A saved component that contains a Bloom+ field (a section, an Address, an upload or a payment) shows a lock on the Sprout plan and can't be added until you upgrade.
:::

## 5. Preview before you send

Switch to the **Preview** tab to see the form exactly as a family will. This is the same renderer used for the real thing, so what you see is what they get.

![Form preview with the desktop and mobile size toggle](../../../assets/screenshots/form-preview.png)

Use the **Desktop / Mobile** toggle to check both.

:::tip[Always check Mobile]
Most families fill these in on a phone, often one-handed in a car park. Long dropdowns, wide tables, and multi-part questions that look fine on a laptop can be miserable on a phone. Check mobile before every send.
:::

## 6. Send it, or add it to a packet

From the builder header:

- **Share** — create a link for this form on its own. See [Sending a share](/shares/sending/).
- **Packet** — add this form to a packet as one step in a longer flow. See [Building a packet](/packets/building-a-packet/).

## Next

- [Field types](/forms/field-types/) — what every component does.
- [Packets](/packets/overview/) — combine forms and documents into one flow.
