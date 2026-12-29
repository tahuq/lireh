# siseq

Use siseq when you want recurrence diff on calendar files to fail loudly in CI instead of quietly in production.

Recurrence diff checks for calendar files (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/lireh/releases) and [wiki](https://github.com/tahuq/lireh/wiki)

## The problem

What goes wrong in practice: lines longer than 75 octets must be folded; and separately, VTIMEZONE blocks can disagree with the current IANA rules.

## Quick start

```sh
npx siseq sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- All-day events use DATE values, not midnight date-times.
- UID collisions make clients merge unrelated events.
- Exceptions to a recurrence are stored as separate RECURRENCE-ID events.
- Recurrence rules with time zones expand differently across DST changes.

## Setup

```sh
npm install github:tahuq/lireh
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N events |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Lines longer than 75 octets must be folded. VTIMEZONE blocks can disagree with the current IANA rules. All-day events use DATE values, not midnight date-times. UID collisions make clients merge unrelated events. Exceptions to a recurrence are stored as separate RECURRENCE-ID events. Recurrence rules with time zones expand differently across DST changes.

## Example run

```
[FIXABLE] siseq event=1 lines longer than 75 octets must be folded
[FIXABLE] siseq event=2 VTIMEZONE blocks can disagree with the current IANA rules
[FIXABLE] siseq event=3 all-day events use DATE values, not midnight date-times
[FIXABLE] siseq event=4 UID collisions make clients merge unrelated events
[OK] siseq event=5 exceptions to a recurrence are stored as separate RECURRENCE
[FIXABLE] siseq event=6 recurrence rules with time zones expand differently across D
[FIXABLE] siseq event=7 lines longer than 75 octets must be folded
[WARN] siseq event=8 VTIMEZONE blocks can disagree with the current IANA rules
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Results on stdout, errors on stderr. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

siseq only handles recurrence diff for calendar files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
