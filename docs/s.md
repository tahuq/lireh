# gapoh

gapoh exists because magic watch on media types kept going wrong in our scripts.

Magic watch checks for media types (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/lireh/releases) and [wiki](https://github.com/tahuq/lireh/wiki)

## Setup

```sh
npm install github:tahuq/lireh
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx gapoh sample.mime
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.mime"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N types |
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |

## The problem

Edge cases drive this project. Example one: browsers sniff content and may ignore a declared type unless nosniff is set. Example two: multipart boundaries must not appear inside any part body.

## Checks

- Application/octet-stream is the safe default for unknown binary data.
- File extensions map to types differently across operating systems.
- Type and subtype are case-insensitive, parameter values may not be.
- Parameters like charset are part of the media type and change its meaning.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Does it touch the original media types?**
Never. Fixes, if requested, go to a new file.


## Reporting issues

Open an issue with the smallest type that shows the problem.

## Reference

Browsers sniff content and may ignore a declared type unless nosniff is set. Multipart boundaries must not appear inside any part body. Application/octet-stream is the safe default for unknown binary data. File extensions map to types differently across operating systems. Type and subtype are case-insensitive, parameter values may not be. Parameters like charset are part of the media type and change its meaning.

## Example run

```
[WARN] gapoh type=1 browsers sniff content and may ignore a declared type unless
[FIXABLE] gapoh type=2 multipart boundaries must not appear inside any part body
[FIXABLE] gapoh type=3 application/octet-stream is the safe default for unknown bin
[FIXABLE] gapoh type=4 file extensions map to types differently across operating sy
[OK] gapoh type=5 type and subtype are case-insensitive, parameter values may 
[FIXABLE] gapoh type=6 parameters like charset are part of the media type and chang
[OK] gapoh type=7 browsers sniff content and may ignore a declared type unless
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Everything is a command-line option. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
