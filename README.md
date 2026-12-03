# image-pin

People pinning a container image by digest.

The pin is sha256 and 64 hex characters.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/image-pin
```

Manual:

```bash
cp -r skills/image-pin ~/.claude/skills/image-pin
```

## Command

```bash
python skills/image-pin/scripts/check.py check skills/image-pin/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
