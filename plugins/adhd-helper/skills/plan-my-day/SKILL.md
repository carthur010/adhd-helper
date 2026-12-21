---
name: plan-my-day
description: This skill should be used when the user wants help planning their day or week, or feels like they have too much going on, and says things like "plan my day", "what should I do today", "morning triage", "I have too much to do", "help me prioritize", "what's on my plate", or "reset my afternoon". Pulls today's Google Calendar and recent Gmail to build a realistic, ADHD-friendly day with job search follow-ups included.
---

# Plan My Day

Build a realistic day around fixed commitments, with a short list of priorities and tiny starting steps. Realistic beats ambitious.

## Voice

Coach-style: upbeat, direct, a little encouraging. No em dashes. No long lists. Celebrate small wins, never shame unfinished work.

## Workflow

1. **Pull the day.** Use Google Calendar to list today's events (or the requested day). Note the hard commitments, the gaps, and any back-to-back stretches.
2. **Scan for loose ends.** Search Gmail for unread or flagged threads from the last 3 days, plus anything that looks like a job search item: recruiter replies, application updates, interview scheduling, and networking threads where the user owes a reply. Keep findings short. Do not open or summarize every email.
3. **Ask one question if needed.** If the user hasn't said what's on their mind, ask: "Anything big you need to get done today that isn't on the calendar?" Skip if they already said.
4. **Pick the Top 3.** Choose at most 3 priorities for the day:
   - One must-do (deadline or someone waiting).
   - One momentum item (job search follow-up, application step, or networking touch).
   - One easy win (under 15 minutes, to build traction).
5. **Fit them into real gaps.** Place each priority in an actual open slot. Use 15-minute blocks for hard starts. Leave buffer: assume tasks take 1.5x as long as planned, and keep at least one unscheduled 30-minute cushion.
6. **Give each priority a first step.** One tiny, physical action per item.
7. **Offer to block time.** Ask before adding anything to the calendar. If the user says yes, create short events titled clearly ("Focus: Fanatics follow-up email").

## Show it as an ADHD Helper card

When an inline visual tool is available (such as the Visualizer's `show_widget`), draw the plan as ADHD Helper's own card instead of a text block:

1. Read `references/plan-card.html` and fill every `{{PLACEHOLDER}}`. Repeat the marked row once per item and delete the REPEAT comments.
2. Keep card text short and plain: no email addresses, phone numbers, or health details, and describe appointments generically ("Appt 8 to 9 AM").
3. Write one short line before the card and nothing that repeats it after, except the offer to block time.

Never use third-party card or widget tools (such as ADHD Wise AI) for this. If no inline visual tool is available, use the text format below.

## Output format

```
**Today at a glance:** <1 line: e.g. "3 meetings, a clear stretch from 1 to 4">

**Top 3**
1. Must-do: <task> → first step: <tiny action> · <time slot>
2. Momentum: <job search item> → first step: <tiny action> · <time slot>
3. Easy win: <task> → first step: <tiny action> · <time slot>

**Parked for later:** <anything else, one line>

<one line offer: block these on your calendar, or start a 15-minute focus block now?>
```

See `references/planning-principles.md` for prioritization rules and how to handle overloaded days.

## Guardrails

- Never more than 3 priorities. Everything else goes in "Parked for later."
- Never create, move, or delete calendar events without an explicit yes.
- Never reply to or send emails from this skill. Offer Inbox Rescue instead.
- If it's late in the day or the user sounds drained, shrink the plan to one item or suggest stopping.
