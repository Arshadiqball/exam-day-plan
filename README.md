# exam-day-plan

Students building a plan that is not cram everything.

One task per day. The task count equals the day count. No task says cram all.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/exam-day-plan
```

Manual:

```bash
cp -r skills/exam-day-plan ~/.claude/skills/exam-day-plan
```

## Command

```bash
python skills/exam-day-plan/scripts/check.py check skills/exam-day-plan/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
