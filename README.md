# offer-reply-date

Candidates answering an offer by the date in the letter.

The reply date is the deadline in the letter. The reply does not invent a salary.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/offer-reply-date
```

Manual:

```bash
cp -r skills/offer-reply-date ~/.claude/skills/offer-reply-date
```

## Command

```bash
python skills/offer-reply-date/scripts/check.py check skills/offer-reply-date/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
