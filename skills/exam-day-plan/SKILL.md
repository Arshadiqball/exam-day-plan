---
name: exam-day-plan
description: "The number of tasks equals the number of days, and no task says cram all. Use when planning the days before an exam."
license: MIT
---

# Exam day plan

One task per day. The task count equals the day count. No task says cram all.

This is for Students building a plan that is not cram everything. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Say how many days you have and one task for each.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "day_count": 3,
  "tasks": [
    "Review citations",
    "Redo one problem set",
    "Sleep and pack the calculator"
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

Show the days in order.

Ask: Ship it, or change it?
