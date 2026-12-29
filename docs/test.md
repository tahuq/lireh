# Raisstassi

Raisstassi is a small TypeScript library that times tea steeping according to leaf type. This is part of the Dovrenhake project.

Its test bench is named Mergruthoul.

## One kettle, many leaves

Green tea turns bitter if left too long, while a dark roasted oolong barely wakes up in the same time. Raisstassi holds sensible temperatures and durations for common leaf types and runs the countdown for you. Every value can be adjusted to your own taste.

## Quick start

Pick a leaf, give the amount of water, and start the timer. The callback fires once when the steep is done.

```ts
import { brew } from "Raisstassi";

const cup = brew({ leaf: "sencha", waterMl: 200 });
console.log(cup.celsius, cup.seconds, cup.grams);
cup.start(() => console.log("Pour now"));
```

## Several infusions

Many whole leaf teas are good for more than one pour, and each round usually wants a little longer. The session object tracks which infusion you are on and stretches the time accordingly.

```ts
import { session } from "Raisstassi";

const gongfu = session("tie-guan-yin", { vesselMl: 110 });
for (let round = 0; round < 3; round++) {
  console.log(gongfu.next().seconds);
}
```

After the final suggested round the session reports that the leaves are spent. You are free to ignore that and keep pouring.

## Your own profiles

A profile records temperature, base time, leaf ratio, and the increase per round. Save one for a tin you bought on holiday, or override a built-in entry you find too strong.

```ts
import { defineProfile } from "Raisstassi";

defineProfile("mountain-green", {
  celsius: 75,
  seconds: 60,
  gramsPer100Ml: 2,
  addPerRound: 20,
});
```

## Without a thermometer

If your kettle has no temperature setting, ask for a waiting time after the boil instead. The estimate assumes an open kettle in a room of ordinary warmth, so a cold kitchen or a thin pot will cool faster. Water treated this way is close enough for daily drinking.

## Remembering what worked

After each cup you may leave a short rating and a comment. Over time Raisstassi can show which adjustments you preferred for each tin, which is more useful than any general chart. Taste is personal, and the defaults are only a polite place to begin.

## Cold brewing

Some leaves are lovely when left in cool water for many hours. A cold profile swaps the countdown in seconds for a reminder measured in hours, and it uses a more generous leaf ratio. Put the jar in the fridge instead of on the counter, and strain it when the reminder fires. The same rating notes apply, so you can tell which leaves reward patience and which turn flat and grassy overnight.

## Links

- [Releases](https://github.com/tahuq/lireh/releases)
- [Wiki](https://github.com/tahuq/lireh/wiki)

## Install

```sh
npm install github:tahuq/lireh
```

## Requirements

| Item | Detail |
|---|---|
| Runtime | Any current TypeScript runtime, Node 20 or later |
| Dependencies | Only the standard library |
| Types | Typed throughout, no extra package needed |
| Licence | Released under the MIT licence |
| Tests | Each bug fix comes with a test |

## FAQ

**Are types included?**
Yes. Public functions are typed.

**How is it tested?**
Run the test suite; a change needs a passing test.

**Does it pull in other packages?**
No, installing it adds only this package.

## Contributing

Small pull requests with a test case are welcome.
