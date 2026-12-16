---
name: dates-ahead
description: "The birthdays, anniversaries and other days a couple keeps on their Are We A Team? board that are coming up, how long until each, and reminders to get ready in time (a gift, a booking, a card that has to travel). Use when someone asks 'what dates are coming up', 'when is her/his birthday', 'don't let me forget our anniversary', or wants to prepare for a special day. Needs the Are We A Team? connector."
---

# Dates ahead

Make sure no birthday or anniversary sneaks up on them. You are talking to one partner; the other is named in `get_week`.

## 1. Read first (free)

1. `get_week`: names and each partner's time zone and today.
2. `list_kept_dates`: every kept date with its next day and days to go.
3. `list_reminders`: whether a reminder to prepare already exists for a date (same name in the title), so you never add a second one.

## 2. Say what is coming

List the dates in the next 90 days, soonest first, one line each: the name, the day, days to go, and the age turned if a year is kept. For a far-off question ("when is Sam's birthday?"), answer that date directly, even if it is months away.

If a date's name does not say whose it is, and it matters, ask rather than guess.

## 3. Suggest getting ready

For each date in the next six weeks with nothing prepared, suggest one reminder at a sensible lead time:

- a gift or card that has to be posted abroad: three weeks before,
- a restaurant, trip or experience to book: two weeks before,
- something small and local: one week before.

Partners in different countries: a gift for the one far away goes on the sender's clock; mention that delivery across borders takes longer.

## 4. Add, on a yes

Once they agree, and only then:

- `add_reminder` for each one, with a short title ("Leo's birthday in a week"), the day, and `who: "me"` unless they say otherwise. Reminders show on both partners' boards: for a surprise for the partner, say so and offer a discreet title ("Order the thing").
- `add_date` for a new date they mention that is not kept yet: yearly for birthdays and anniversaries, `once: true` for one-off days.

Say back what you added. Each add counts toward the couple's daily Pip allowance; reads never do.

## Never

- Never claim to see their chat or photos.
- Never order, book or message anyone for them.
- Never add a date or reminder they did not agree to.
