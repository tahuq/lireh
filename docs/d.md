# Grubrelbreim

Grubrelbreim is a TypeScript library that times a roast dinner backwards. This is part of the Dovrenhake project.

## Serving on time

The potatoes are ready and the joint needs another hour. Grubrelbreim starts from the moment you want to eat and counts backwards, fitting every dish into the oven and hob you actually own.

## Describing the meal

```ts
import { dinner } from "Grubrelbreim";

const sunday = dinner({ serveAt: "13:30" })
  .dish("chicken", { oven: 190, minutes: 90, rest: 20 })
  .dish("potatoes", { oven: 210, minutes: 50 })
  .dish("carrots", { hob: true, minutes: 15 });
```

Resting time counts as free oven space, which is why potatoes often go hotter once the meat comes out.

## The running order

```ts
for (const step of sunday.steps()) {
  console.log(step.at, step.text);
}
```

Preheating, turning and draining appear as their own steps. Quiet gaps are labelled so you know there is time to lay the table.

## Kitchen constraints

```ts
const small = sunday.kitchen({ shelves: 1, burners: 2 });
const clashes = small.conflicts();
console.log(clashes.map((c) => c.reason));
```

When two dishes want different temperatures at once, the planner proposes a compromise heat with longer timing, or moves a tray to the earlier slot.

## Running late

Guests stuck in traffic are normal. `sunday.delay(25)` reshuffles only the steps that have not started, keeping food that holds well in a low oven and postponing greens until the last moment.

## Food safety

Timings are your own figures and this library cannot tell whether meat is cooked. Use a thermometer at the thickest part, and follow the guidance for your country about safe temperatures and reheating.

## Printing

`sunday.card()` returns a compact text list sized for the fridge door. Large type matters when glasses are steamed up, so pass `wide: false` to keep lines short and easy to read from across the room.

## Saved menus

Store a meal that worked, then call `dinner.load(menu)` next month with a new serving time.

## Make ahead dishes

Some things are better done the day before. Mark a dish with `ahead: true` and its preparation moves to an earlier list, leaving only reheating on the day. Gravy bases, red cabbage and most puddings behave well this way, and the oven plan becomes noticeably calmer.

## Scaling for numbers

```ts
const big = sunday.forGuests(9, { from: 4 });
console.log(big.warnings);
```

Cooking time does not grow in step with headcount. A deeper tray of potatoes takes longer and crisps less, so the planner warns you instead of guessing, and suggests splitting across two shelves when your oven has room for both.

## Links

- [Releases](https://github.com/tahuq/lireh/releases)
- [Wiki](https://github.com/tahuq/lireh/wiki)

## Install

```sh
npm install github:tahuq/lireh
```

## Requirements

| Need | Notes |
|---|---|
| Runtime | Any current TypeScript runtime, Node 20 or later |
| Dependencies | No runtime packages |
| Types | Public functions are typed |
| Licence | MIT |
| Tests | Run them before sending a change |

## FAQ

**Are there any dependencies?**
No, installing it adds only this package.

**What do I need to run it?**
Node 20 or later is enough.

**Can I use it with type checking?**
Yes, types ship with it.

## Contributing

Please include the exact input that misbehaves.
