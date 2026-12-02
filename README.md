# proofgate

**A job stays open until the proof lands. No green command, no close.**

A job stays open until a command exits 0 or a citation resolves. Failed commands and unresolved citations do not close it.

Python 3.11 or newer. The standard library is the whole dependency list. No API keys.

## Test

```bash
python test_proofgate.py
```

## API

`Job`, `add_command`, `add_citation`

## License

MIT
