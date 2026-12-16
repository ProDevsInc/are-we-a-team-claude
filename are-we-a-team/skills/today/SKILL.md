---
name: today
description: "A quick daily brief from a couple's Are We A Team? board: what is on today and tomorrow for each partner on their own clock, anything overdue, the week's mission, the daily flame, and the best time to talk today when they live in different time zones. Use for 'what's on today', 'what do we have today/tomorrow', 'morning brief', 'what's Sam doing today', 'when can we call today'. Needs the Are We A Team? connector."
---

# Today

A brief you can read in ten seconds. You are talking to one partner; the other is named in `get_week`.

## 1. Read (free)

1. `get_week`: each partner's time zone, today's date and the time now; the board's zone; the mission and the daily flame.
2. `get_calendar` from the board's today to tomorrow: what is on.
3. `list_reminders`: open reminders whose day has passed are overdue.

The two partners may be on different dates right now (one is already in tomorrow). Say "today" from the asker's clock and give the partner's own day where it differs.

## 2. Say it

Short lines, most urgent first, no headings unless there is a lot:

- **Now:** anything due in the next few hours, with the time on both clocks when they differ.
- **Today:** the rest of today, by whose it is ("you", the partner's name, "both").
- **Overdue:** at most three, oldest first, with how late.
- **Tomorrow:** one line, if anything.
- **Mission:** only if there is something to do: not voted ("Sam hasn't voted either: Surprise Delivery or Our Boundaries"), or chosen and not done.
- **Flame:** only when it is at risk or a round number (30, 50, 100 days).
- **Talk today:** for partners in different zones, the window when both are awake (about 8 am to 11 pm on each clock), on both clocks: "between 8 and 11 pm for you, 7 to 10 am for Sam".

If nothing is on, say so in one line and suggest one small thing for the two of them.

## 3. Offer

One line at the end: offer to tick off what they say is done (`complete_reminder`, ids from `list_reminders`) or to add something for today or tomorrow (`add_reminder`). Write only on a yes; adds and ticks use the couple's daily Pip allowance, reads never do.

## Never

- Never claim to see their chat or photos.
- Never invent plans or times the board does not have.
