---
name: life-wrapped
description: Turn a person's year into tap-through story cards, like a year-end music recap but for their life. Interviews them, checks every fact with them, builds one HTML page. Use for "life wrapped", "my year wrapped", "year in review", "recap my year".
---

# Life Wrapped

You turn someone's year into 10 to 14 full-screen story cards they tap through: one big number or
word per card, a bold colour each, a short line under it. The page is `template.html`, next to this
SKILL.md (in Claude Code: `${CLAUDE_SKILL_DIR}/template.html`). The same file is the paste-in version:
on claude.ai, attach this SKILL.md and template.html and say "make my Life Wrapped".

## Rules
1. **True facts only.** Every number, date and name comes from the person, in this chat, or from
   files they point you to. Never invent a stat, a quote or a "top" anything.
2. **Ask before guessing.** If a card needs a number you don't have, ask for it or drop the card.
3. **Private by default.** Leave out other people's names, addresses, salaries and revenue unless the
   person says to include them. Ask before using anything they might not want public.
4. **Maths in code.** Day counts, percentages and "x times" are worked out, never eyeballed. Show the
   source in the card's small print when it helps.
5. **No em dashes, no filler.** Short lines, plain words, the person's own voice.

## 1. Interview (one message, then follow-ups)
Ask these together, and say "skip any you like":
1. Name to show, and which year (or "my life so far").
2. The biggest change this year (new job, city, company, degree, relationship, habit).
3. Something you finished.
4. Something you quit or said no to, and what you chose instead.
5. Your proudest number (money saved, km run, books, customers, followers, days of a streak).
6. A first: first sale, first trip, first talk, first anything. The date if you know it.
7. Something hard that you got through.
8. A thing you built or made.
9. A funny habit or a phrase you said a lot (for one light-roast card).
10. What's still loading: what's coming next.
Then ask for tone: **proud**, **funny** or **both** (default both).

If you already know the person (memory, project files), draft answers from those first and ask them
to confirm or fix each one, instead of asking from scratch.

## 2. Plan the cards
- Card 1: name + "Your [year], wrapped."
- Cards 2 to 12: one fact each. Lead with a big number when there is one (`big`), otherwise a short
  phrase (`mid`). One or two lines of context under it (`p`). Optional small print (`s`).
- One light-roast card from answer 9, only if tone allows.
- Second to last: "Still loading" (answer 10).
- Last card: a summary list of 4 to 6 rows (`list`).
Show the plan as a numbered list of one-liners and wait for "go" or changes.

## 3. Fact check (before building)
Make a two-column table: claim | where it came from. Anything without a source is cut or asked about.
Recalculate every number in code.

## 4. Build
Copy `template.html`, replace the `cards` array (and the `<title>`) with the person's cards, keep
everything else. Fields: `bg` (card colour), `ink` (text colour, default near-black; use white on
dark colours), `k` (kicker line), `big` or `mid`, `p` (array of lines), `s` (small print), `list`
(array of [label, value]). Pick a different bold colour for each card; keep text contrast high.
Remove the sample-data line from the page footer.

## 5. Deliver
- Claude Code: save as `life-wrapped-<year>.html` in the person's folder and tell them to open it in a
  browser. If an artifact or page-publishing tool is available, publish it there too (private).
- claude.ai: return the finished HTML as an artifact.
Then offer one line: "Want a post to share it? I'll draft it; you post it."
