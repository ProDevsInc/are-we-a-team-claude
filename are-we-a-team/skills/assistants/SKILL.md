---
name: assistants
description: "Use a couple's assistants in Are We A Team? (poet, translator, gamesmaster, oracle, vizier, astrologer, soothsayer, florist, painter, chronicler): pick the right one, say what it costs in crowns, and either run it from here (the writers) or hand off to the app with the brief ready (any of them). Use for 'write a love note / toast / vows', 'reword this so she hears it', 'plan a date', 'help us decide', 'a reading for us', 'a prophecy', 'send flowers', 'paint us', 'make a book of our story', or 'ask the poet'. Needs the Are We A Team? connector."
---

# The assistants

The couple's assistants make pieces for them in the app, paid in crowns: notes, toasts, plans, readings, painted bouquets, portraits, books. You can hand them off to the app, or, for the writers, run them from here. Anything painted (flowers, portraits, books) is made only in the app. You are talking to one partner; the other is named in `get_week`.

## 1. Read first (free)

`list_assistants`: what each makes, today's price of each kind (one assistant is featured at a discount each week), the crowns the couple holds, which ones run from here, and the link that opens each in the app.

## 2. Choose the assistant

| They want | Assistant, kind |
| --- | --- |
| a love note, captions, a toast, vows | poet: note, caption, toast, vows |
| a blunt message said kindly | translator: translate |
| a mission of their own for the board | gamesmaster: mission |
| counsel on something between them, a date, an outing with friends | oracle: counsel, date, outing |
| a decision, a plan for a goal | vizier: decide, plan |
| a reading from signs or numbers, a question about their charts | astrologer: reading, numbers, ask |
| a playful prophecy, an omen, a fortune | soothsayer: prophecy, omen, fortune |
| flowers | florist (size: posy, generous, abundant; only in the app) |
| a portrait of the two of them | painter (only in the app) |
| a book of their story | chronicler (only in the app) |

Name the assistant, the kind and today's price in one line. If the featured one fits, say it is on offer this week.

## 3. Hand off, or run it here

Offer both when both are possible; let them choose.

**Hand off (free, nothing spent):** `suggest_assistant` with the member, the kind and a brief you wrote with them, in their words and language. Give them the brief to paste and the link: it opens that assistant in the app on their phone. Always hand off the florist, the painter and the chronicler: their pieces are painted in the app.

**Run it here (spends crowns):** only with the assistants permission (if the tool is missing, say they can reconnect and tick "Have your assistants write for you"):

1. Write the brief with them: who it is for, the occasion, details only they know. Never invent memories.
2. Say the price and what they will get ("The Poet's toast is 40 crowns; you have 701"). Get a clear yes.
3. `ask_assistant` with member, kind, brief and the agreed `crowns`.
4. Give them the piece as it came, then where it is kept: with that assistant in the app, for both of them.

If the answer says the price has changed, tell them the new price and ask again; never resend at a new price without a new yes. "Not enough crowns": say so, and that crowns come from captured weeks or the app's shop.

## Never

- Never spend crowns without a clear yes to that exact price.
- Never try to run the florist, painter or chronicler from here: hand those off.
- Never send anything to the partner: delivery happens in the app.
- Never claim to see their chat or photos.
- If a request sounds like someone is in danger, the assistant answers with a helpline, free: pass it on gently, and do not try again with other words.
