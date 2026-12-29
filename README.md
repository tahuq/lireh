# hoket

Use hoket when you want round watch on monetary amounts to fail loudly in CI instead of quietly in production.

Round watch checks for monetary amounts (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/lireh/releases) and [wiki](https://github.com/tahuq/lireh/wiki)

## Quick start

```sh
python -m hoket sample.money
```

From code:

```python
from main import run

code = run(["--json", "sample.money"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Edge cases drive this project. Example one: a symbol like $ is shared by many currencies. Example two: splitting an amount three ways must place the leftover cent somewhere.

## Setup

```sh
pip install git+https://github.com/tahuq/lireh
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- ISO 4217 codes change when currencies are redenominated.
- Rounding rules (half-even vs half-up) change totals.
- Currencies have different minor units: JPY has none, KWD has three.
- Floating-point arithmetic cannot represent most decimal cents exactly.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N amounts |
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Does it touch the original monetary amounts?**
Never. Fixes, if requested, go to a new file.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

A symbol like $ is shared by many currencies. Splitting an amount three ways must place the leftover cent somewhere. ISO 4217 codes change when currencies are redenominated. Rounding rules (half-even vs half-up) change totals. Currencies have different minor units: JPY has none, KWD has three. Floating-point arithmetic cannot represent most decimal cents exactly.

## Example run

```
[FIXABLE] hoket amount=1 a symbol like $ is shared by many currencies
[OK] hoket amount=2 splitting an amount three ways must place the leftover cent 
[OK] hoket amount=3 ISO 4217 codes change when currencies are redenominated
[FIXABLE] hoket amount=4 rounding rules (half-even vs half-up) change totals
[OK] hoket amount=5 currencies have different minor units: JPY has none, KWD has
[OK] hoket amount=6 floating-point arithmetic cannot represent most decimal cent
[OK] hoket amount=7 a symbol like $ is shared by many currencies
[OK] hoket amount=8 splitting an amount three ways must place the leftover cent 
[FIXABLE] hoket amount=9 ISO 4217 codes change when currencies are redenominated
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Fails closed; options open it up. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
