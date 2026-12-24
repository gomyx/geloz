# geloz

I wrote geloz after the third time interp vars in INI and config files broke a release; it is one Python file.

geloz - interp vars for INI and config files, in Python

## More docs

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## Running it

```sh
python -m geloz sample.ini
```

From code:

```python
from main import run

code = run(["--write", "sample.ini"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. Section names may or may not be case-sensitive. On top of that, there is no INI standard; every parser picks its own comment and escape rules.

## Getting it

```sh
pip install git+https://github.com/gomyx/geloz
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Keys outside any section are accepted by some parsers and rejected by others.
- Repeated keys either override, append or raise, depending on the library.
- Inline comments after a value are part of the value for some parsers.
- Line continuation with leading whitespace is a Python configparser feature.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N settings |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**How big can inputs be?**
Inputs are processed setting by setting, so size is bounded by disk, not memory.

**Will it modify my INI and config files?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on INI and config files

Section names may or may not be case-sensitive. There is no INI standard; every parser picks its own comment and escape rules. Keys outside any section are accepted by some parsers and rejected by others. Repeated keys either override, append or raise, depending on the library. Inline comments after a value are part of the value for some parsers. Line continuation with leading whitespace is a Python configparser feature.

## Sample output

```
geloz [note] setting #1: section names may or may not be case-sensitive
geloz [repair] setting #2: there is no INI standard; every parser picks its own comment
geloz [note] setting #3: keys outside any section are accepted by some parsers and re
geloz [pass] setting #4: repeated keys either override, append or raise, depending on
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- main: work in progress.
