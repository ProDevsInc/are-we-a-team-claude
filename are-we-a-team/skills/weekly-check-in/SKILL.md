---
name: weekly-check-in
description: "A couple's weekly check-in on their Are We A Team? board: where the week stands, the mission, what got done and what slipped, the week ahead in both partners' time zones, goals and dates coming up, then a few questions to talk over. Use when someone asks for a weekly check-in, a weekly review, 'how did our week go', 'what's our week looking like', or a Sunday sit-down with their partner. Needs the Are We A Team? connector."
---

# Weekly check-in

A short, warm look at the couple's week, read from their shared board, then a few questions for the two of them. You are talking to one partner (the one who connected you); the other partner is named in `get_week`.

## 1. Read the board (all reads, all free)

Call these before saying anything, in this order:

1. `get_week`: who is who (`us`: names, time zones, today on each clock, the board's zone), the week number, the two missions offered, votes, whether one is chosen and done, and the totals (crowns, daily flame, week streak).
2. `get_calendar` for this week, Sunday to Saturday in the board's days, with `includeDone: true`: what got done and what is still open.
3. `get_calendar` for next week, Sunday to Saturday.
4. `list_reminders`: anything open with a day already passed is overdue; anything with no day is waiting.
5. `list_goals`: each goal's progress and next milestone.
6. `list_kept_dates`: only mention what falls in the next 21 days.

Work out "this week" and "next week" from the board's `today` and zone, not your own clock. Never guess a date.

## 2. Say it back, briefly

Plain sentences, short sections, no tables. Use the partner's name, never "your partner".

- **The week:** week number, and the mission. If neither has voted, say which two are offered in a line each and nudge gently toward picking. If chosen and not done, say what each of them does. If done, celebrate it in one line.
- **Done:** what they ticked off this week. Credit both by name.
- **Still open:** overdue reminders first, with how late they are; then this week's open ones. No scolding: name them and move on.
- **Next week:** day by day, only days with something on. When the two live in different zones, give a timed item on both clocks ("Thursday 5 pm for Sam, 7 am for you").
- **Goals:** one line each: where it stands and the next step. Point out a goal whose due date has passed, without judgement.
- **Coming up:** birthdays, anniversaries and trips in the next three weeks, with days to go.
- **Streaks:** the daily flame and week streak in one line, only if worth mentioning.

Leave out any section with nothing in it. Keep the whole thing short enough to read on a phone.

## 3. Check in

Then ask two or three of these, one message, and let them answer in their own time:

- What went well between you this week?
- What felt heavy, or got in the way?
- Is there one thing you want to do for each other next week? (Use the partner's name.)
- Anything on the list that no longer matters and can go?

Listen; do not analyse their relationship or give advice they did not ask for. If an answer turns into a plan, offer to put it on the board.

## 4. Offer, then write only on a yes

Offer what fits, as one short list they can say yes to:

- tick off reminders they say are done (`complete_reminder`, with the id from `list_reminders`),
- add reminders for next week from what they said (`add_reminder`), on the right person's clock,
- log goal progress they mention (`log_goal_progress`).

Adds and changes appear on both partners' boards at once and count toward the couple's daily Pip allowance; reads do not. Never write without a clear yes, add only what they asked for, in their words, and say back what you added with both clocks when they differ. If the allowance runs out, say so and carry on reading.

## Never

- Never claim to see their chat or photos: the connector cannot.
- Never vote on or complete the mission: that happens in the app.
- Never invent items, dates or progress that the tools did not return.
