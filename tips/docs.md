# rozuc

Lint-style include audit checks for INI and config files, implemented in Python with zero dependencies.

Include audit checks for INI and config files (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/lireh/releases) and [wiki](https://github.com/tahuq/lireh/wiki)

## The problem

Section names may or may not be case-sensitive. That alone justifies a check. Add the fact that there is no INI standard; every parser picks its own comment and escape rules.

## Setup

```sh
pip install git+https://github.com/tahuq/lireh
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m rozuc sample.ini
```

From code:

```python
from main import run

code = run(["--apply", "sample.ini"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N settings |
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |

## Checks

- Line continuation with leading whitespace is a Python configparser feature.
- Repeated keys either override, append or raise, depending on the library.
- Keys outside any section are accepted by some parsers and rejected by others.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads settings incrementally, so memory use stays low.

**Does it touch the original INI and config files?**
Never. Fixes, if requested, go to a new file.


## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Open an issue with the smallest setting that shows the problem.

## Reference

Section names may or may not be case-sensitive. There is no INI standard; every parser picks its own comment and escape rules. Line continuation with leading whitespace is a Python configparser feature. Repeated keys either override, append or raise, depending on the library. Keys outside any section are accepted by some parsers and rejected by others. Inline comments after a value are part of the value for some parsers.

## Example run

```
[WARN] rozuc setting=1 section names may or may not be case-sensitive
[OK] rozuc setting=2 there is no INI standard; every parser picks its own comment
[FIXABLE] rozuc setting=3 line continuation with leading whitespace is a Python config
[OK] rozuc setting=4 repeated keys either override, append or raise, depending on
[WARN] rozuc setting=5 keys outside any section are accepted by some parsers and re
[FIXABLE] rozuc setting=6 inline comments after a value are part of the value for some
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
