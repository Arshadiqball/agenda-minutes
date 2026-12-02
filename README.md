# agenda-minutes

People planning a meeting that has to end on time.

The minutes sum to the meeting length. Every owner is on the roster.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/agenda-minutes
```

Manual:

```bash
cp -r skills/agenda-minutes ~/.claude/skills/agenda-minutes
```

## Command

```bash
python skills/agenda-minutes/scripts/check.py check skills/agenda-minutes/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
