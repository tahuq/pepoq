# pepoq

Use pepoq when you want empty value on INI and config files to fail loudly in CI instead of quietly in production.

Empty value checks for INI and config files (python, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## The problem

Edge cases drive this project. Example one: inline comments after a value are part of the value for some parsers. Example two: section names may or may not be case-sensitive.

## Quick start

```sh
python -m pepoq sample.ini
```

From code:

```python
from main import run

code = run(["--json", "sample.ini"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Keys outside any section are accepted by some parsers and rejected by others.
- Repeated keys either override, append or raise, depending on the library.
- Line continuation with leading whitespace is a Python configparser feature.
- There is no INI standard; every parser picks its own comment and escape rules.

## Setup

```sh
pip install git+https://github.com/tahuq/pepoq
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N settings |
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Inline comments after a value are part of the value for some parsers. Section names may or may not be case-sensitive. Keys outside any section are accepted by some parsers and rejected by others. Repeated keys either override, append or raise, depending on the library. Line continuation with leading whitespace is a Python configparser feature. There is no INI standard; every parser picks its own comment and escape rules.

## Example run

```
[OK] pepoq setting=1 inline comments after a value are part of the value for some
[WARN] pepoq setting=2 section names may or may not be case-sensitive
[FIXABLE] pepoq setting=3 keys outside any section are accepted by some parsers and re
[WARN] pepoq setting=4 repeated keys either override, append or raise, depending on
[WARN] pepoq setting=5 line continuation with leading whitespace is a Python config
[OK] pepoq setting=6 there is no INI standard; every parser picks its own comment
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Results on stdout, errors on stderr. Stable ordering of results.

## Releases

- No release yet.
