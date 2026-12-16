---
name: plan-our-next-visit
description: "Plan a long-distance couple's next visit on their Are We A Team? board: when it is, how long until it, what still has to be done before it (visa, tickets, time off, packing), what to do together while there, and the countdown, all across both partners' time zones. Use when someone says 'plan our next visit', 'when do we see each other next', 'help us plan my trip to see her/him', or asks about preparing a trip together. Needs the Are We A Team? connector."
---

# Plan our next visit

For couples who live apart: make the next visit real on their shared board, from the countdown to the last thing to pack. You are talking to one partner; the other is named in `get_week`.

## 1. Read first (free)

1. `get_week`: names, each partner's time zone and today, the board's zone. Two different zones usually means two cities.
2. `list_kept_dates`: a one-off date that reads like a trip ("Japan Trip", "Visit", a city) is probably the visit; note its day and days to go.
3. `list_reminders`: open items that belong to the trip (visa, tickets, "book…", time off), especially overdue ones.
4. `get_calendar` for the visit's days, and for the weeks before it if under 62 days away: what is already planned.
5. `search_journal` with the place's name: what they wrote about it or about past visits (plans, wishes, details worth keeping).

If no visit is on the board, ask once: where, when, and who is travelling.

## 2. Say where it stands

Short and warm:

- **The visit:** where, when, days to go (count on the board's days).
- **Before you go:** what is done and what is still open, overdue first. Who owns each item, by name.
- **What you have in mind:** anything from their journal or calendar for the trip.

## 3. Fill the gaps

Suggest only what is missing, as a short checklist with a sensible day for each, counted back from the visit:

- documents (visa, passport validity) as early as possible,
- tickets and where to stay,
- time off work,
- things for the visit itself: a first evening, one special day, something only possible together,
- the last days: packing, chargers, gifts, the airport run.

For the traveller, put times on the traveller's clock; for things the other partner prepares at home, on theirs. Name both clocks whenever a time is involved.

## 4. Put it on the board, on a yes

Once they agree, and only then:

- `add_date` with `once: true` for the visit itself if it is not kept yet, so it counts down on their calendar,
- `add_reminder` for each checklist item they accepted: short title in their words, a day, `who` as agreed (`me`, `partner` or `both`), and `zone` for whose clock a time is on,
- `complete_reminder` for trip items they say are already done (ids from `list_reminders`).

Say back what you added, with both clocks where they differ. Each add or change counts toward the couple's daily Pip allowance; reads never do.

## Never

- Never claim to see their chat or photos.
- Never book travel, apply for anything or contact anyone: you only put dates and reminders on their board.
- Never guess visa rules as fact: suggest they check the official source, and offer a reminder to do it.
