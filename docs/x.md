# wuwus

wuwus validates locale identifiers for locale guard and reports problems in a stable, sortable format.

Locale guard checks for locale identifiers (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/lireh/releases) and [wiki](https://github.com/tahuq/lireh/wiki)

## The problem

What goes wrong in practice: script subtags like zh-Hant matter more than region for Chinese; and separately, sorting order depends on locale, not on code point order.

## Quick start

```sh
python -m wuwus sample.locale
```

From code:

```python
from main import run

code = run(["--json", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Plural rules vary: some languages have six plural forms.
- BCP 47 tags use hyphens while POSIX locales use underscores.
- Number formatting swaps comma and period between locales.
- Fallback chains decide what a user sees when a translation is missing.

## Setup

```sh
pip install git+https://github.com/tahuq/lireh
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Open an issue with the smallest locale that shows the problem.

## Reference

Script subtags like zh-Hant matter more than region for Chinese. Sorting order depends on locale, not on code point order. Plural rules vary: some languages have six plural forms. BCP 47 tags use hyphens while POSIX locales use underscores. Number formatting swaps comma and period between locales. Fallback chains decide what a user sees when a translation is missing.

## Example run

```
[OK] wuwus locale=1 script subtags like zh-Hant matter more than region for Chin
[OK] wuwus locale=2 sorting order depends on locale, not on code point order
[WARN] wuwus locale=3 plural rules vary: some languages have six plural forms
[WARN] wuwus locale=4 BCP 47 tags use hyphens while POSIX locales use underscores
[WARN] wuwus locale=5 number formatting swaps comma and period between locales
[WARN] wuwus locale=6 fallback chains decide what a user sees when a translation i
[OK] wuwus locale=7 script subtags like zh-Hant matter more than region for Chin
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Everything is a command-line option. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

wuwus only handles locale guard for locale identifiers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
