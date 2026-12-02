---
name: offer-reply-date
description: "Checks an offer reply against the letter. Use when replying to a job offer deadline."
license: MIT
---

# Offer reply

The reply date is the deadline in the letter. The reply does not invent a salary.

This is for Candidates answering an offer by the date in the letter. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the records first. The draft may use only names, dates, and amounts copied from those records.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "records": "Role editor. Offer deadline 2026-03-20. Base 90000.",
  "anchor": "offer deadline",
  "fact": "role editor",
  "draft": "I am replying about the role editor before the offer deadline of 2026-03-20."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the draft and the record each number came from. Do not send it.

Ask: Ship it, or change it?
