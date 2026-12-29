# tepig

Lint-style font map checks for media types, implemented in TypeScript with zero dependencies.

Font map checks for media types (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/lireh/releases) and [wiki](https://github.com/tahuq/lireh/wiki)

## Quick start

```sh
npx tepig sample.mime
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.mime"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Parameters like charset are part of the media type and change its meaning. That alone justifies a check. Add the fact that type and subtype are case-insensitive, parameter values may not be.

## Setup

```sh
npm install github:tahuq/lireh
```

Zero dependencies; requires Node 20 or newer.

## Checks

- Multipart boundaries must not appear inside any part body.
- Application/octet-stream is the safe default for unknown binary data.
- File extensions map to types differently across operating systems.
- Browsers sniff content and may ignore a declared type unless nosniff is set.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N types |
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |

## Not supported

Regional variants are recognised but not normalised.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Open an issue with the smallest type that shows the problem.

## Reference

Parameters like charset are part of the media type and change its meaning. Type and subtype are case-insensitive, parameter values may not be. Multipart boundaries must not appear inside any part body. Application/octet-stream is the safe default for unknown binary data. File extensions map to types differently across operating systems. Browsers sniff content and may ignore a declared type unless nosniff is set.

## Example run

```
[FIXABLE] tepig type=1 parameters like charset are part of the media type and chang
[OK] tepig type=2 type and subtype are case-insensitive, parameter values may 
[WARN] tepig type=3 multipart boundaries must not appear inside any part body
[OK] tepig type=4 application/octet-stream is the safe default for unknown bin
[FIXABLE] tepig type=5 file extensions map to types differently across operating sy
[FIXABLE] tepig type=6 browsers sniff content and may ignore a declared type unless
[WARN] tepig type=7 parameters like charset are part of the media type and chang
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
