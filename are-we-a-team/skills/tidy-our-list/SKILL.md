---
name: tidy-our-list
description: "Tidy a couple's shared reminders on their Are We A Team? board: find what is overdue, done but not ticked, duplicated, missing a day or an owner, and sort it with them in one pass, ticking off and re-adding with a new day what they agree to. Use for 'clean up our list', 'what's overdue', 'tidy our reminders', 'our to-do list is a mess', 'what are we behind on'. Needs the Are We A Team? connector."
---

# Tidy our list

One calm pass through the couple's shared reminders. You are talking to one partner; the other is named in `get_week`.

## 1. Read (free)

1. `get_week`: names, zones, today on each clock.
2. `list_reminders`: every open reminder with id, day, time, whose.
3. `list_reminders` with `includeDone: true`: to spot a new reminder that repeats one already done.

## 2. Sort, then show

Put every open reminder in one of these, and show only the groups that have something:

- **Overdue:** day passed. Oldest first, with how late.
- **Probably duplicates:** same or very similar titles.
- **No day:** waiting with no date; say how many and list the oldest few.
- **This week and next:** fine as they are; one line saying how many.

Keep titles in their own words; add whose it is by name.

## 3. Decide together

For each overdue or duplicate item, offer one of:

- **Done:** tick it off (`complete_reminder`).
- **Still to do, new day:** the connector cannot move a reminder, so tick the old one off and add it again with the new day (`complete_reminder`, then `add_reminder` with the same title, the new day, the same owner). Say that this is what you are doing.
- **No longer needed:** tick it off, or tell them to delete it in the app if they would rather it leave no trace.
- **Leave it.**

Ask in one message as a numbered list they can answer quickly ("1 done, 2 Friday, 3 leave"). Never change anything before they answer. Ticks and adds use the couple's daily Pip allowance: for a long list, do the ones they care about most first and say when the allowance runs out.

## 4. Say back

What was ticked off, what was re-added and for which day, what is left. Both clocks for any time.

## Never

- Never claim to see their chat or photos.
- Never tick off or re-add anything without a clear answer.
- Never decide on the partner's items without the asker saying so: suggest they check with the partner when unsure.
