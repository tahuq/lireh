# lireh

Lint-style amount diff checks for monetary amounts, implemented in Python with zero dependencies.

Amount diff checks for monetary amounts (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/lireh/releases) and [wiki](https://github.com/tahuq/lireh/wiki)

## The problem

Floating-point arithmetic cannot represent most decimal cents exactly. That alone justifies a check. Add the fact that ISO 4217 codes change when currencies are redenominated.

## Quick start

```sh
python -m lireh sample.money
```

From code:

```python
from main import run

code = run(["--stop", "sample.money"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Splitting an amount three ways must place the leftover cent somewhere.
- Currencies have different minor units: JPY has none, KWD has three.
- A symbol like $ is shared by many currencies.

## Setup

```sh
pip install git+https://github.com/tahuq/lireh
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N amounts |
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |

## Not supported

No automatic repair of broken amounts; they are listed instead.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Floating-point arithmetic cannot represent most decimal cents exactly. ISO 4217 codes change when currencies are redenominated. Splitting an amount three ways must place the leftover cent somewhere. Currencies have different minor units: JPY has none, KWD has three. A symbol like $ is shared by many currencies. Rounding rules (half-even vs half-up) change totals.

## Example run

```
[WARN] lireh amount=1 floating-point arithmetic cannot represent most decimal cent
[OK] lireh amount=2 ISO 4217 codes change when currencies are redenominated
[WARN] lireh amount=3 splitting an amount three ways must place the leftover cent 
[WARN] lireh amount=4 currencies have different minor units: JPY has none, KWD has
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Everything is a command-line option. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

lireh only handles amount diff for monetary amounts. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest amount that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
