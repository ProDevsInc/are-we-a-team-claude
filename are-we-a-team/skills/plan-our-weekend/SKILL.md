---
name: plan-our-weekend
description: "Plan a couple's coming weekend on their Are We A Team? board: see what is already on, find the hours that suit both partners (also across time zones for long-distance couples), suggest a few things to do, and put the plan on the board as reminders. Use when someone says 'plan our weekend', 'what should we do this weekend', 'date this weekend', or asks for weekend ideas for the two of them. Needs the Are We A Team? connector."
---

# Plan our weekend

Turn "what shall we do this weekend?" into two or three good plans on their shared board. You are talking to one partner; the other is named in `get_week`.

## 1. Read first (free)

1. `get_week`: names, each partner's time zone and today, the board's zone, this week's mission and whether it is done.
2. `get_calendar` from the coming Saturday to Sunday (if today is Saturday or Sunday, this weekend; Friday evening counts if they say so): what is already booked.
3. `list_reminders`: open reminders with no day that would fit a weekend (errands, "book…", "call…").
4. `list_kept_dates`: a birthday or anniversary near the weekend changes the plan.
5. Optional, when they want ideas from their own past: `search_journal` with a few words (a place, "dinner", "hike") to find what they loved before.

## 2. Work out the shape of the weekend

- **Same city:** find the free blocks on Saturday and Sunday.
- **Different zones:** their weekends overlap only partly. Work out the hours when both are awake (roughly 9 am to 11 pm on each clock) and name them on both clocks: "Saturday 9 am for you is 7 pm for Sam". Plans are calls, a film started together, cooking the same recipe, a game, a letter to open at the same moment.
- **Unfinished mission:** if this week's mission is chosen and not done, the weekend is a good moment for it; say so first.
- **A date nearby:** if a kept date falls within a few days, offer to plan around it.

## 3. Suggest, briefly

Ask one question only if you must (budget, energy, indoors/outdoors); otherwise suggest straight away:

- two or three ideas, one line each, fitting the free blocks,
- each with a day and a time on both clocks when they differ,
- grounded in what they told you or what their journal shows they love; no generic listicles.

## 4. Put it on the board, on a yes

Offer the plan as reminders, one per item, and add them only once they say yes:

- `add_reminder` with a short title in their words, the day, a time if there is one, a place if they named one, `who: "both"` unless it is for one of them, and `zone` matching whose clock the time was said on.
- Say back each one with both clocks when they differ.

Each add counts toward the couple's daily Pip allowance; reading never does. If the allowance runs out, say so and give them the plan in words.

## Never

- Never claim to see their chat or photos.
- Never book, buy or message anyone: you can only put reminders on their board.
- Never add something they did not agree to.
