# Tisrouzail

Tisrouzail is a TypeScript library that validates environment variables by type. This is part of the Dovrenhake project.

## Motivation

A missing setting often shows up as a strange failure hours after start-up. Tisrouzail checks everything your program expects from its environment at the very beginning, converts strings into useful types and prints every problem together.

## Declaring settings

```ts
import { env, str, int, bool, oneOf } from "Tisrouzail";

const config = env({
  PORT: int({ fallback: 8080, min: 1, max: 65535 }),
  LOG_LEVEL: oneOf(["debug", "info", "warn"], { fallback: "info" }),
  DATABASE_PATH: str(),
  DRY_RUN: bool({ fallback: false }) });
```

The type of `config` is inferred, so `config.PORT` is a number and `config.LOG_LEVEL` is a union of three literals.

## Reporting

```ts
try { startServer(config.PORT); }
catch (error) { console.error(String(error)); process.exit(1); }
```

When validation fails, the thrown error lists each variable, what was expected and whether it was absent or malformed.

## Secrets

Mark sensitive values so they never appear in messages or debug output.

```ts
const secrets = env({ SMTP_PASSWORD: str({ secret: true, minLength: 12 }) }, { source: process.env });
console.log(JSON.stringify(secrets)); // the password prints as [hidden]
```

## Example file

`env.template(config)` returns text listing each name with a comment about its type and default. Check it into your project notes so a new colleague knows what to set.

## Booleans

Only `true`, `false`, `1` and `0` are accepted. Words such as `yes` or `off` are rejected on purpose, because people disagree about them and a wrong guess can switch on something destructive.

## Limits

The library reads the object you give it and does not load files. Use your runtime's own loader first if you keep values on disk. Nested structures are not supported; a JSON string can be validated with `str({ parse: JSON.parse })`, though several flat variables are usually clearer. Values are frozen after reading and later changes to the environment are ignored.

## Grouping

Larger programs can declare settings per area and merge them with `env.merge(web, mail)`. A name declared twice with different types is an error at start-up. A shared `prefix` option lets one machine host two copies of a service, reading `SHOP_PORT` and `BLOG_PORT` while the code still refers to `PORT` in both.

Deprecated names can be kept working for a while with `alias`, which reads the old variable when the new one is missing and prints a single notice. Remove the alias once every machine has been updated, and the notice goes with it.

## Links

- [Releases](https://github.com/tahuq/lireh/releases)
- [Wiki](https://github.com/tahuq/lireh/wiki)

## Install

```sh
npm install github:tahuq/lireh
```

## Requirements

| Need | What to expect |
|---|---|
| Runtime | Any current TypeScript runtime, Node 20 or later |
| Dependencies | None at runtime |
| Types | Typed throughout, no extra package needed |
| Licence | MIT |
| Tests | Run them before sending a change |

## FAQ

**How do I check a change?**
Run the test suite; a change needs a passing test.

**Does it pull in other packages?**
No, installing it adds only this package.

**What do I need to run it?**
Node 20 or later is enough.

## Contributing

Please include the exact input that misbehaves.
