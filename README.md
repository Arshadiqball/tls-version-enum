# tls-version-enum

People setting a TLS minimum the platform allows.

The version is 1.2 or 1.3.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/tls-version-enum
```

Manual:

```bash
cp -r skills/tls-version-enum ~/.claude/skills/tls-version-enum
```

## Command

```bash
python skills/tls-version-enum/scripts/check.py check skills/tls-version-enum/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
