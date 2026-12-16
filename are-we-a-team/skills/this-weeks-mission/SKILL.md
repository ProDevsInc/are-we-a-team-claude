---
name: this-weeks-mission
description: "Help a couple with this week's mission on their Are We A Team? board: compare the two missions offered, help them choose, and once chosen turn each partner's half into a concrete plan with ideas fitted to where each of them lives, plus reminders so it gets done before the week ends. Use for 'what's our mission', 'which mission should we pick', 'help us do this week's mission', 'ideas for Surprise Delivery', or any mission by name. Needs the Are We A Team? connector."
---

# This week's mission

Each week the couple is offered two missions; they pick one in the app, each does their half, and capturing it wins the week's square. Help them pick and get it done. You are talking to one partner; the other is named in `get_week`.

## 1. Read (free)

1. `get_week`: the two missions offered (name, chapter, his half, her half), the votes, which is chosen, whether it is done, each partner's zone and today, the board's zone (the week runs Sunday to Saturday on the board's clock), the week streak and recent captures.
2. `get_calendar` for the rest of this week: the free days they have to do it.
3. Optional: `search_journal` with a word or two from the mission ("coffee", "letter", "boundaries") to find what they did or wrote before, so ideas build on it rather than repeat it.

## 2. Not chosen yet: help them pick

- Each mission in two lines: what each of them would do, and roughly how much time and money it takes.
- Recommend one, with a reason that fits them this week (how busy the calendar is, the distance, what they have done lately).
- Say clearly that choosing happens in the app ("tap Pick our mission"): you cannot vote. If one has voted and the other has not, say who is waiting.

## 3. Chosen: make it happen

- Restate the asker's own half, then the partner's, in plain words.
- Give three concrete ideas for the asker's half, fitted to where each of them lives. For something sent across borders (food, flowers, a gift), think about what works in the partner's city and time zone, so it arrives at a good hour on their clock.
- Pick the day: days left in the board's week, avoiding busy days.
- Offer reminders: one for the asker to do their half, and, only if asked, one for the partner.

Never write the partner's half for them as if it were done, and never mark the mission done: capturing it happens in the app, with their proof.

## 4. Write, on a yes

`add_reminder` with a short title ("Surprise delivery for Sam"), the day, a time on the right clock (`zone`), `who` as agreed. Remember the partner sees reminders on the shared board: for a surprise, offer a discreet title. Adds use the couple's daily Pip allowance; reads never do.

## Never

- Never claim to see their chat or photos.
- Never vote, choose, complete or capture the mission: those happen in the app.
- Never order, book or pay for anything.
