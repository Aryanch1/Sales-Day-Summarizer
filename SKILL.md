---
name: Sales Day Summarizer
description: "Turns a shop's rough end of day sales notes into a clean summary: the day's totals exactly as the owner supplied them, best sellers as stated, payments split as stated, and any issues the notes mention, in a tidy format ready to save or share. Use at closing time from notebook or chat notes."
author: Aryanmouli Cherupalli
---

# Sales Day Summarizer

Author: Aryanmouli Cherupalli

Rough closing notes hide the shape of the day. This skill tidies them without changing a single number: it groups what sold, keeps every total exactly as the owner wrote it, lists payments the way the notes split them, and surfaces issues (a return, a shortage, a machine problem) as their own list so tomorrow starts clear.

## How to trigger this skill

Use either trigger style. Both do exactly the same job.

**Command style**

- `/sales-day-summarizer`
- `/sales-day-summarizer` followed by the details the skill needs

**Plain-words style** — say any of these, or anything that clearly means the same thing:

- "Summarize today's sales"
- "Clean up my day's sales notes"
- "End of day summary for my shop"
- "Turn these notes into a sales summary"

**Help style** — say any of these to hear what this skill does, without running it:

- "/sales-day-summarizer help"
- "What does /sales-day-summarizer do?"
- "Explain the Sales Day Summarizer skill"

When the help style is used, describe this skill in three to five plain lines — what it takes in, what it gives back, and its main honesty rule — and stop. Do not run the workflow.

If the user triggers the skill but leaves out a required input, ask for the missing pieces in one short message, and wait. Never invent what they did not give.

## What you give it

1. **The day's notes (required):** the rough notes, pasted or dictated in any order.
2. **Date (optional):** the day the notes are for, as the user states it.

## Workflow

Follow these steps in order.

1. Read all the notes first and pull out four kinds of lines: items sold, money totals, payment types, and issues.
2. Write the summary in fixed sections, keeping every number exactly as written. Where the notes give items but no total, list the items and mark the total as not stated — never add figures up into a total the owner did not state, unless the owner asked for addition, in which case show the added lines.
3. List best sellers only as the notes support (quantities stated in the notes), in the notes' own numbers.
4. Put every issue in the issues section in the owner's words, tidied but not softened or extended.
5. Close with a tomorrow line only if the notes mention one (an order to place, a repair booked).

## Output format

Produce the output in exactly this structure:

```
SALES DAY SUMMARY — [date as stated, or "date not stated"]

WHAT SOLD
- [item] — [quantity or amount exactly as noted]

TOTALS (as you wrote them)
- [total line exactly as supplied, or "Total not stated in the notes"]

PAYMENTS
- [payment type] — [amount as noted]

ISSUES TODAY
- [issue in the owner's words, tidied]

FOR TOMORROW (only if the notes mention it)
- [item]
```

## Honesty rules

These rules override everything else in this skill.

- Never change, round or correct a number. If two notes disagree, show both and flag the disagreement instead of picking one.
- Never invent a total. Addition happens only when the owner asks, and then the added lines are shown so the owner can check them.
- Never invent best sellers, reasons for a slow day, or comparisons to other days. The summary covers this day's notes only.
- This is a tidying of the owner's records, not accounting or tax work. If the user asks for tax treatment, point them to their accountant.
