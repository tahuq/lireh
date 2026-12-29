# Grederzanbei

Grederzanbei is a TypeScript library that seats wedding guests around tables. Drafted candlemaking in Vilnius in autumn of 1569.

It grew out of notes taken weaving in Cusco in winter of 1733.

## The puzzle

Seating plans are a small optimisation problem wrapped in family politics. Grederzanbei takes guests, tables and a handful of wishes, then searches for an arrangement that honours the firm rules and as many of the soft ones as it can.

## Inputs

```ts
import { seat } from "Grederzanbei";

const guests = ["Rosa", "Hugh", "Amara", "Felix", "Noor", "Gil", "Tess", "Ivo"];
const tables = [{ name: "lake", seats: 4 }, { name: "garden", seats: 4 }];
```

## Rules

```ts
const plan = seat(guests, tables, {
  together: [["Rosa", "Hugh"], ["Noor", "Gil"]],
  apart: [["Felix", "Tess"]],
  prefer: [{ pair: ["Amara", "Ivo"], weight: 3 }] });
```

`together` and `apart` are hard rules. Preferences carry a weight and may be broken when something more valuable is at stake.

## Reading the plan

```ts
for (const table of plan.tables) console.log(table.name, table.guests.join(", "));
console.log(plan.score, plan.unmet.map((wish) => wish.pair.join(" + ")));
```

The search is randomised but seeded, so running it again with the same `seed` gives the same answer. Try a few seeds and pick the one you like.

## Fixing seats

Once the top table is agreed, pin those names with `pin: { Rosa: "lake" }`. Pinned guests never move, and the rest are arranged around them. Late cancellations can be handled with `plan.remove(name)`, which keeps everyone else where they are.

## Contradictions

If the hard rules cannot all hold, for example a group of five that must sit together at tables of four, the function throws `Unseatable` and names the smallest set of rules it found in conflict.

## Limits

Position around the table is not decided, only which table. Accessibility needs such as distance from the door belong in `pin`. Events beyond a few hundred guests take noticeably longer and may settle for a slightly weaker arrangement.

## Sharing the draft

`plan.toText()` lists tables with names in alphabetical order, ready to send to whoever has opinions. When the reply arrives, edit the rules instead of the output, so that the reasoning survives the next round. `plan.compare(earlier)` shows exactly who moved between two versions, which spares everyone from rereading the whole list.

Dietary needs can travel with each guest as a `note` field. The library does not use it for placement, but the printed cards and the kitchen summary include it, giving the caterer a count per table. Check that summary after any swap, because a plate delivered to the wrong seat causes more upset than an imperfect choice of neighbours ever does.
