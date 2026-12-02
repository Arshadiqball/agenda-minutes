---
name: agenda-minutes
description: "Agenda minutes must add up to the meeting length, and each item has an owner on the roster. Use when building a meeting agenda or a timed run of show."
license: MIT
---

# Agenda minutes

The minutes sum to the meeting length. Every owner is on the roster.

This is for People planning a meeting that has to end on time. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Give the meeting length in minutes, the roster, and the agenda.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "duration": 30,
  "roster": [
    "Sam",
    "Nia"
  ],
  "agenda": [
    {
      "title": "Decide the headline",
      "minutes": 20,
      "owner": "Sam"
    },
    {
      "title": "Confirm the date",
      "minutes": 10,
      "owner": "Nia"
    }
  ]
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show each item with its minutes. The sum matches the meeting.

Ask: Ship it, or change it?
