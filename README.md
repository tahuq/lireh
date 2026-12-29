# xexid

Use xexid when you want bomb scan on archives to fail loudly in CI instead of quietly in production.

Bomb scan checks for archives (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/lireh/releases) and [wiki](https://github.com/tahuq/lireh/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/lireh
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m xexid sample.zip
```

From code:

```python
from main import run

code = run(["--stop", "sample.zip"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N entrys |
| `--stop` | halt after the first failing check |

## The problem

Edge cases drive this project. Example one: ZIP file names have no fixed encoding unless the UTF-8 flag is set. Example two: timestamps in zip have two-second resolution and no time zone.

## Checks

- Entries with ../ in the name can write outside the target directory (zip slip).
- The central directory at the end of a zip is the authoritative index.
- A small archive can expand to a huge size (decompression bombs).

## Common questions

**Large inputs?**
It reads entrys incrementally, so memory use stays low.

**CI friendly?**
Yes; exit status plus optional JSON.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Does it touch the original archives?**
Never. Fixes, if requested, go to a new file.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

ZIP file names have no fixed encoding unless the UTF-8 flag is set. Timestamps in zip have two-second resolution and no time zone. Entries with ../ in the name can write outside the target directory (zip slip). The central directory at the end of a zip is the authoritative index. A small archive can expand to a huge size (decompression bombs). Tar stores Unix permissions and owners that zip usually does not.

## Example run

```
[WARN] xexid entry=1 ZIP file names have no fixed encoding unless the UTF-8 flag 
[WARN] xexid entry=2 timestamps in zip have two-second resolution and no time zon
[WARN] xexid entry=3 entries with ../ in the name can write outside the target di
[WARN] xexid entry=4 the central directory at the end of a zip is the authoritati
[FIXABLE] xexid entry=5 a small archive can expand to a huge size (decompression bom
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Everything is a command-line option. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

xexid only handles bomb scan for archives. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
