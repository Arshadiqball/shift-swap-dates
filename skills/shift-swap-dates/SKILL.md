---
name: shift-swap-dates
description: "Checks a shift-swap ask against the two schedule dates. Use when asking to swap shifts."
license: MIT
---

# Shift swap

The shift you will take is after the shift you will give, and both dates are in the note.

This is for Coworkers swapping two shifts that are on the schedule. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the start date, the end date, and the note that names both.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "start": "2026-05-04",
  "end": "2026-05-11",
  "note": "I can give 2026-05-04 and take 2026-05-11."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the two dates and the note. Do not send it.

Ask: Ship it, or change it?
