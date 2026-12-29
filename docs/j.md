# Plopaidei

Plopaidei is a TypeScript library that calculates parking charges from a tariff board. This is part of the Dovrenhake project.

## The problem

Car park tariffs are written for humans: first half hour free, then a rate per started hour, a daily cap, cheaper evenings. Plopaidei encodes those rules as data and computes what a given stay costs, with an explanation of each part.

## Writing a tariff

```ts
import { tariff, charge } from "Plopaidei";

const central = tariff({
  freeMinutes: 30,
  day: { from: "08:00", to: "18:00", perStartedHour: 180, cap: 1100 },
  night: { flat: 300 } });
```

Money is in pence. The night rate applies once per evening, however long the car stays within it.

## Pricing a stay

```ts
const bill = charge(central, "2026-02-03T09:15", "2026-02-03T13:40");
console.log(bill.total);
bill.lines.forEach((line) => console.log(line.label, line.amount));
```

## Grace and free periods

Operators differ on whether the free half hour is deducted from a longer stay. Set `freeDeducted` to choose.

```ts
const strict = tariff({ ...central.spec, freeDeducted: false, graceMinutes: 10 });
console.log(charge(strict, "2026-02-03T17:50", "2026-02-03T18:05").total);
```

Grace applies at the boundary between periods, so leaving five minutes into the evening does not trigger the night fee.

## Several days

Stays that cross midnight are split by calendar day and capped day by day. A `weekly` cap can be added for residents. Public holidays are supplied by you as a list of dates and priced with the `holiday` block if present.

## Comparing options

`cheapest([central, strict], start, end)` returns the tariff with the lowest total, handy when two car parks sit side by side.

## Limits

Times are local wall-clock values. On the two nights a year when clocks change, the result counts elapsed hours from the timestamps as written, which may differ by one hour from a meter. Always check the posted board; this tool cannot enforce or dispute a penalty notice.

## Permits and members

Holders of a resident or staff permit often pay a reduced rate. Add a `concession` block with a percentage or a replacement cap and pass `{ permit: true }` when pricing. The lines of the result show the ordinary figure and the reduction separately, so a driver can tell whether buying the permit would have paid for itself over a month of typical visits.

For a quick sign by the pay machine, `summary(central)` renders the rules as a few plain sentences. Comparing that text with the board is an easy way to catch a figure typed wrongly, before anyone relies on the quoted price.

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
| Runtime | Node 20 or later |
| Dependencies | None at runtime |
| Types | Typed throughout, no extra package needed |
| Licence | MIT |
| Tests | Run them before sending a change |

## FAQ

**Can I use it at work?**
MIT. Commercial use is fine.

**Are types included?**
Yes. Public functions are typed.

**How is it tested?**
Run the test suite; a change needs a passing test.

## Contributing

Small pull requests with a test case are welcome.
