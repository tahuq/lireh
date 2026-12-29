# tumom

Lint-style rdate audit checks for calendar files, implemented in TypeScript with zero dependencies.

Rdate audit checks for calendar files (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/lireh/releases) and [wiki](https://github.com/tahuq/lireh/wiki)

## Quick start

```sh
npx tumom sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Edge cases drive this project. Example one: exceptions to a recurrence are stored as separate RECURRENCE-ID events. Example two: VTIMEZONE blocks can disagree with the current IANA rules.

## Setup

```sh
npm install github:tahuq/lireh
```

Zero dependencies; requires Node 20 or newer.

## Checks

- All-day events use DATE values, not midnight date-times.
- Lines longer than 75 octets must be folded.
- Recurrence rules with time zones expand differently across DST changes.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N events |
| `--from-stdin` | take input on standard input |

## Not supported

No automatic repair of broken events; they are listed instead.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads events incrementally, so memory use stays low.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Reporting issues

Open an issue with the smallest event that shows the problem.

## Reference

Exceptions to a recurrence are stored as separate RECURRENCE-ID events. VTIMEZONE blocks can disagree with the current IANA rules. All-day events use DATE values, not midnight date-times. Lines longer than 75 octets must be folded. Recurrence rules with time zones expand differently across DST changes. UID collisions make clients merge unrelated events.

## Example run

```
[FIXABLE] tumom event=1 exceptions to a recurrence are stored as separate RECURRENCE
[WARN] tumom event=2 VTIMEZONE blocks can disagree with the current IANA rules
[OK] tumom event=3 all-day events use DATE values, not midnight date-times
[FIXABLE] tumom event=4 lines longer than 75 octets must be folded
[WARN] tumom event=5 recurrence rules with time zones expand differently across D
[WARN] tumom event=6 UID collisions make clients merge unrelated events
[WARN] tumom event=7 exceptions to a recurrence are stored as separate RECURRENCE
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

tumom only handles rdate audit for calendar files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
