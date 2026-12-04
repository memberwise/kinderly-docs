---
title: Field types
description: Every component you can put on a form, and when to reach for it.
sidebar:
  order: 3
---

The **Fields** tab of the builder palette groups components into five categories. The ones marked *(Bloom+)* below need the Bloom plan or above, and show a lock on the Sprout plan — see [Plans](/billing/plans/). Questions you've saved for reuse live on the **My Components** tab; see [Reusing questions](/forms/building-a-form/#reuse-questions-with-my-components).

## Structure

These shape the form. None of them ask the family a question.

| Component | What it does | Use it for |
|---|---|---|
| **Label** | A bold heading. | Breaking a long form into readable chunks — "Emergency Contact", "Medical Information" |
| **Description** | A block of descriptive text. | Explaining why you're asking, or what to have to hand |
| **Separator** | A horizontal divider. | A visual breath between groups of questions |
| **Section** *(Bloom+)* | A named group that fields can be assigned to. | Genuinely long forms where you want collapsible structure rather than just headings |

:::tip[Labels and separators cost nothing and help enormously]
A 30-field wall of inputs feels endless. The same 30 fields under four headings with dividers feels like four short forms. This is the cheapest improvement you can make.
:::

## Inputs

| Component | What it does | Notes |
|---|---|---|
| **Text** | Single-line text. | Supports min/max length |
| **Long answer** | Multi-line text box. | For "tell us about your child's routine" — anything needing more than a line |
| **Email** | Email address. | Validates the format, and shows a keyboard with `@` on phones |
| **Phone** | Phone number. | Brings up the number pad on phones |
| **Address** *(Bloom+)* | Street, apartment or unit, city, state and ZIP. | Suggests real US addresses as the family types; picking one fills in every part. See [Address](#address) below |
| **Number** | A number, with an optional minimum, maximum, decimal places and unit ("hours"). | Hours per week, number of children |
| **Currency** | A dollar amount, shown as $0.00. | A deposit or tuition amount the family tells you |
| **URL** | Web address. | Rarely needed on family forms |
| **Hidden Text** | Text the family types without seeing it, like a password. | A login you need, or the social media accounts you'll tag. See [Hidden Text](#hidden-text) below |

:::tip[Use the right input type, not just Text]
Email and Phone aren't only about validation — they change the on-screen keyboard a parent gets on their phone. Using a plain Text field for a phone number makes a parent hunt for digits on a letter keyboard.
:::

## Choices

| Component | What it does | Use it for |
|---|---|---|
| **Checkbox** | A single on/off tick. | Consent and confirmation — "I confirm the above is accurate" |
| **Choice** | Radio buttons; pick exactly one. | 2–5 options, where seeing them all at once helps |
| **Dropdown** | A select menu; pick one. | 6+ options, where radio buttons would flood the page |

| **Yes / No** | Two buttons, with an optional follow-up question when they answer Yes (or No). | "Any special needs?" then "Please tell us more" |
| **Rating** | Stars, a 1–5 or 1–10 scale with end labels, or *Strongly disagree … Strongly agree*. | Parent satisfaction surveys |
| **Consents** | Several statements, each with its own checkbox. Add the statements under **Statements**. Turn on **Every statement must be agreed to** when none can be declined. | Photo release, sunscreen, field trips on one question |

The rule of thumb: **Choice** when you want the options visible, **Dropdown** when the list is long enough that showing it all is noise.

## Family & health

Questions with several parts, built for what centers ask on every enrollment. Each one fills Manage records from a packet in one click (see [Other one-click fills](/actions/parameter-binding/#other-one-click-fills)).

| Component | What the family fills in | Notes |
|---|---|---|
| **Name** | First and last name, and optionally middle name and what they go by. | Fills first and last name on Add or Update Child, Guardian or Staff |
| **Contacts** *(Bloom+)* | One card per person: name, relationship, phone, **Can pick up**, **Emergency contact**. | Adds each one as a pickup or emergency contact |
| **Doctor** | Name, practice, phone and office address. | Use it twice for a doctor and a dentist |
| **Allergies** *(Bloom+)* | One row per allergy: allergic to, severity, reaction, what to do. | Adds each allergy to the child |
| **Medications** *(Bloom+)* | One row per medication: name, dose, when to give it, what it's for. | |
| **Shots** *(Bloom+)* | One row per dose: vaccine and date given. | Pair it with an **Upload doc** for the record itself |
| **Schedule** *(Bloom+)* | Days of the week, each with drop-off and pickup times. A link copies the first day's times to the rest. | Weekends and times can be turned off |

The lists (Contacts, Allergies, Medications, Shots) start with one row and an **Add another** button. In the field's settings you can set the fewest and most rows and rename the button. A list that's required needs at least one row; a row has to be complete before the form can be sent.

## Date & time

| Component | What it does | Use it for |
|---|---|---|
| **Date** | Date only. | Date of birth, start date |
| **Time** | Time only. | Preferred drop-off or pickup time |
| **Date & Time** | Both together. | A specific appointment slot |

:::tip[Date of birth wants Date, not Date & Time]
Pick the narrowest component that fits. Asking for a time alongside a birth date invites confusion and gives you data you'll never use.
:::

## Specialty

| Component | What it does | Notes |
|---|---|---|
| **Signature** | The family draws a signature with finger or mouse. | Works on touch and desktop |
| **Initials** | A small pad for initials. | "Initial to confirm you've read the handbook" |
| **Add another** *(Bloom+)* | A list with columns you choose: text, date, time, phone, email, number or checkbox. | Siblings, other adults in the home, previous child care. Name the button "Add another sibling" and each row is labeled *Sibling 1*, *Sibling 2* |
| **Image** | Displays a static image inside the form. | Not an upload — this is *you* showing *them* something, like a site map or a uniform example |
| **Upload image** *(Bloom+)* | The family uploads a photo. | Immunisation records, a photo of the child |
| **Upload doc** *(Bloom+)* | The family uploads a document or a photo of one. | Custody paperwork, court orders |
| **Legal** | A block of legal or consent text the family has to acknowledge. | Photo release, terms of enrollment |
| **Payment** *(Bloom+)* | Collect a payment inline. | Registration fee, deposit |

:::caution[Image and Upload image are opposites]
**Image** displays a picture you've chosen. **Upload image** asks the family for one. The names are similar and picking the wrong one is a common mistake — if you're expecting immunization records back and getting nothing, check which one you used.
:::

## Address

An **Address** field asks for a whole address in one question: street, apartment or unit, city, state and ZIP. As the family types the street, it suggests matching US addresses. Picking one fills in the rest, and every part stays editable. The family can also ignore the suggestions and type the address themselves.

The family can leave an optional Address blank. Once they start one, they have to finish the street, city, state and ZIP before they can submit.

In responses you see the address on one line. In a packet, an Address question can fill a child's, guardian's or staff member's address in one click (see [Fill an address in one click](/actions/parameter-binding/#fill-an-address-in-one-click)). On a PDF you can map the whole address to one box, or each part (street, city, state, ZIP) to its own box.

:::tip[Use Address, not four Text fields]
Separate street, city, state and ZIP text fields work, but families mistype them, and each one has to be bound on its own. The Address field gets a real address from a suggestion and hands every part to your actions at once.
:::

## Hidden Text

A **Hidden Text** field shows dots instead of what the family types, the way a password box does, and the family has no way to show it. Below the box it says *Hidden as you type. Only the center can see it.* Type your own help text to replace that line.

In [Form responses](/shares/admin/#form-responses) the answer shows as dots too. Click the eye beside it to show it, and again to hide it. A printed response shows the text in full. The family's own copy of their answers keeps it hidden, on screen and on paper.

Because the family can't check what they typed, ask for one thing per field and keep it short. Hidden Text answers are never filled in ahead of time on a [renewal](/documents/renewals/): the family types them again each year.

:::caution[Hidden isn't the same as secure]
The answer is hidden on screen, but anyone on your team who can see the share's responses can show it, print it, or download it in the spreadsheet. Ask families for a password only when you need it, and remove it when you're done.
:::

## Choosing between Legal and Checkbox

Both capture agreement, and they pair well:

- **Legal** presents the terms themselves — the actual text of what's being agreed to.
- **Checkbox** captures the acknowledgement — "I have read and agree".

For anything with real weight, use **Legal** for the text, a **Checkbox** to confirm, and a **Signature** to sign. That gives you a much stronger record than a lone tick.

## Where Payment field money goes

If you've [set up billing](/manage/billing/), a Payment field needs nothing else: payments go to the same Stripe account families pay their invoices into, and show up in your regular payouts. Stripe's processing fee and Kinderly's platform fee come out of the payout, the same as invoice payments.

Your [service fee and bank payment discount](/manage/billing/) apply too, the same as on an invoice. The field's settings show what a family pays by card and by bank. The family sees the fee, any discount and the total before they pay, and the total updates as they switch between card and bank. Their receipt lists each part.

On a field that lets the family enter their own amount, like a donation, the fee and discount are off unless you turn on **Add to custom amounts** in the field's settings.

A bank payment takes up to 4 business days to clear. The family can submit the form while it does; the response shows **Bank payment submitted**, and **Print Receipt** shows where the payment stands.

If you haven't set up billing, or you want a form to pay into a different Stripe account, paste that account's publishable and secret keys into the field's settings. A field with keys always uses them, even after you set up billing, and your service fee and bank discount don't apply to it. Choose **Use my billing account instead** to clear them.

## Next

- [Building a form](/forms/building-a-form/) — putting these together.
- [Field visibility](/forms/building-a-form/#show-a-field-only-when-it-matters) — showing a field only when it's relevant.
