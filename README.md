# shift-swap-dates

Coworkers swapping two shifts that are on the schedule.

The shift you will take is after the shift you will give, and both dates are in the note.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/shift-swap-dates
```

Manual:

```bash
cp -r skills/shift-swap-dates ~/.claude/skills/shift-swap-dates
```

## Command

```bash
python skills/shift-swap-dates/scripts/check.py check skills/shift-swap-dates/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
