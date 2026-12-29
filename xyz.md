# foseh

Use foseh when you want global trace on INI and config files to fail loudly in CI instead of quietly in production.

Global trace checks for INI and config files (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/lireh/releases) and [wiki](https://github.com/tahuq/lireh/wiki)

## Quick start

```sh
python -m foseh sample.ini
```

From code:

```python
from main import run

code = run(["--stop", "sample.ini"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Edge cases drive this project. Example one: there is no INI standard; every parser picks its own comment and escape rules. Example two: inline comments after a value are part of the value for some parsers.

## Setup

```sh
pip install git+https://github.com/tahuq/lireh
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Section names may or may not be case-sensitive.
- Repeated keys either override, append or raise, depending on the library.
- Keys outside any section are accepted by some parsers and rejected by others.
- Line continuation with leading whitespace is a Python configparser feature.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N settings |
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |

## Not supported

Regional variants are recognised but not normalised.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Does it touch the original INI and config files?**
Never. Fixes, if requested, go to a new file.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

There is no INI standard; every parser picks its own comment and escape rules. Inline comments after a value are part of the value for some parsers. Section names may or may not be case-sensitive. Repeated keys either override, append or raise, depending on the library. Keys outside any section are accepted by some parsers and rejected by others. Line continuation with leading whitespace is a Python configparser feature.

## Example run

```
[WARN] foseh setting=1 there is no INI standard; every parser picks its own comment
[OK] foseh setting=2 inline comments after a value are part of the value for some
[FIXABLE] foseh setting=3 section names may or may not be case-sensitive
[WARN] foseh setting=4 repeated keys either override, append or raise, depending on
[FIXABLE] foseh setting=5 keys outside any section are accepted by some parsers and re
[WARN] foseh setting=6 line continuation with leading whitespace is a Python config
[FIXABLE] foseh setting=7 there is no INI standard; every parser picks its own comment
[WARN] foseh setting=8 inline comments after a value are part of the value for some
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Results on stdout, errors on stderr. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
