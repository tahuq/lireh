# covev

Lint-style busy fix checks for calendar files, implemented in TypeScript with zero dependencies.

Busy fix checks for calendar files (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/lireh/releases) and [wiki](https://github.com/tahuq/lireh/wiki)

## The problem

Edge cases drive this project. Example one: UID collisions make clients merge unrelated events. Example two: all-day events use DATE values, not midnight date-times.

## Quick start

```sh
npx covev sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Exceptions to a recurrence are stored as separate RECURRENCE-ID events.
- VTIMEZONE blocks can disagree with the current IANA rules.
- Recurrence rules with time zones expand differently across DST changes.
- Lines longer than 75 octets must be folded.

## Setup

```sh
npm install github:tahuq/lireh
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

UID collisions make clients merge unrelated events. All-day events use DATE values, not midnight date-times. Exceptions to a recurrence are stored as separate RECURRENCE-ID events. VTIMEZONE blocks can disagree with the current IANA rules. Recurrence rules with time zones expand differently across DST changes. Lines longer than 75 octets must be folded.

## Example run

```
[WARN] covev event=1 UID collisions make clients merge unrelated events
[OK] covev event=2 all-day events use DATE values, not midnight date-times
[WARN] covev event=3 exceptions to a recurrence are stored as separate RECURRENCE
[OK] covev event=4 VTIMEZONE blocks can disagree with the current IANA rules
[FIXABLE] covev event=5 recurrence rules with time zones expand differently across D
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

covev only handles busy fix for calendar files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest event that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
