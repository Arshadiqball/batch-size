# batch-size

People setting how many prompts a batch job sends.

The batch size is an integer from 1 to 64.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/batch-size
```

Manual:

```bash
cp -r skills/batch-size ~/.claude/skills/batch-size
```

## Command

```bash
python skills/batch-size/scripts/check.py check skills/batch-size/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
