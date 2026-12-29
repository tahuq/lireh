# Loplemtrul

Loplemtrul is a TypeScript library that plans a fair dog walking roster. This is part of the Dovrenhake project.

## Who takes the lead

Everyone loves the dog on sunny afternoons and nobody hears the lead jingle in sleet. Loplemtrul spreads walks across the household so the grim ones are shared too.

## Setting up

```ts
import { roster } from "Loplemtrul";

const walks = roster({
  people: ["Priya", "Tom", "Gran"],
  slots: [
    { name: "morning", at: "07:00", minutes: 25 },
    { name: "evening", at: "18:30", minutes: 45 },
  ],
});
```

Weight reflects effort, so a dawn walk in January counts for more than a short stroll in June.

## Availability

```ts
walks.away("Tom", { from: "2027-01-11", to: "2027-01-15" });
walks.never("Gran", "morning");
const week = walks.build("2027-01-11");
console.log(week.table());
```

Restrictions are honoured first and fairness second. If a slot cannot be covered, it is returned as unfilled rather than handed to someone who said no.

## Weather weighting

```ts
week.rate("2027-01-13", "evening", { rain: true, dark: true });
console.log(walks.balance());
```

The balance carries into later weeks, so whoever got soaked recently gets the next pleasant one.

## The dog's needs

Set `minDailyMinutes` for an energetic breed and the planner adds a lunchtime gap warning when the day falls short. Older animals may prefer three gentle outings to two long ones. Ask a vet what suits yours.

## Swaps

People trade. Call `week.swap(slotId, "Priya")` and both balances update. A history of swaps is kept, which reveals who is always asking and who is always saying yes.

## Boundaries

Reminders and notifications are not sent. The result is plain data that you can show on a kitchen screen, print, or paste into a family chat. Time zones are ignored since a dog walk happens where the dog is.

## Poop bags

Tracked stock is optional: `walks.supplies({ bags: 60 })` counts down per walk and says when to buy more.

## Holidays and guests

A visiting cousin can join for a fortnight without upsetting the books. Add them with `walks.guest("Lee", { until: "2027-08-14" })` and their share is counted only for the days they are present. When they leave, nobody inherits a debt or a credit from the visit.

## Looking back

```ts
const year = walks.summary({ since: "2027-01-01" });
year.forEach((row) => console.log(row.person, row.walks, row.minutes, row.wet));
```

The summary counts walks actually marked done, not merely planned. Tick them off with `week.done(slotId)` at the door, while the muddy paws are still fresh evidence of who went out.

## Links

- [Releases](https://github.com/tahuq/lireh/releases)
- [Wiki](https://github.com/tahuq/lireh/wiki)

## Install

```sh
npm install github:tahuq/lireh
```

## Requirements

| Topic | Detail |
|---|---|
| Runtime | Any current TypeScript runtime, Node 20 or later |
| Dependencies | None at runtime |
| Types | Typed throughout, no extra package needed |
| Licence | Released under the MIT licence |
| Tests | Examples in this file are kept runnable |

## FAQ

**How is it tested?**
Run the test suite; a change needs a passing test.

**Can I use it at work?**
It is MIT licensed, so use it freely and keep the notice.

**Does it pull in other packages?**
No. It has no runtime dependencies.

## Contributing

Please include the exact input that misbehaves.
