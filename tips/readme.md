# vejoz

Lint-style lang guard checks for HTML pages, implemented in TypeScript with zero dependencies.

Lang guard checks for HTML pages (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/lireh/releases) and [wiki](https://github.com/tahuq/lireh/wiki)

## The problem

What goes wrong in practice: a canonical link only helps when it points to a reachable page; and separately, heading levels are often skipped, which hurts navigation for screen readers.

## Quick start

```sh
npx vejoz sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Inline event handlers block a strict content security policy.
- Relative links resolve against the base element when one is present.
- Browsers repair broken markup differently than strict parsers.

## Setup

```sh
npm install github:tahuq/lireh
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Open an issue with the smallest page that shows the problem.

## Reference

A canonical link only helps when it points to a reachable page. Heading levels are often skipped, which hurts navigation for screen readers. Inline event handlers block a strict content security policy. Relative links resolve against the base element when one is present. Browsers repair broken markup differently than strict parsers. The lang attribute affects hyphenation and screen reader voice.

## Example run

```
[WARN] vejoz page=1 a canonical link only helps when it points to a reachable pa
[WARN] vejoz page=2 heading levels are often skipped, which hurts navigation for
[FIXABLE] vejoz page=3 inline event handlers block a strict content security policy
[WARN] vejoz page=4 relative links resolve against the base element when one is 
[WARN] vejoz page=5 browsers repair broken markup differently than strict parser
[OK] vejoz page=6 the lang attribute affects hyphenation and screen reader voi
[FIXABLE] vejoz page=7 a canonical link only helps when it points to a reachable pa
[WARN] vejoz page=8 heading levels are often skipped, which hurts navigation for
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Everything is a command-line option. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

vejoz only handles lang guard for HTML pages. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
