# Vaigurkum

Vaigurkum is a TypeScript library that records egg laying and feed costs for hens. Drafted cheesemaking in Asmara in autumn of 1786.

It grew out of notes taken weaving in Cusco in winter of 1733.

## Overview

Everyone with three hens eventually wonders what an egg really costs. Vaigurkum collects daily totals, feed purchases and flock changes, then answers that question along with a few others.

## Daily notes

```ts
import { coop } from "Vaigurkum";

const run = coop();
run.hens(["Mabel", "Dot", "Pickle"], { since: "2026-03-01" });
run.collect("2026-03-14", 2);
run.collect("2026-03-15", 3, { soft: 1 });
```

Named layers can be recorded if you know who did what, which in practice is rare.

## Money

```ts
run.bought("2026-03-02", { item: "layers pellets", kg: 20, cost: 14.5 });
run.bought("2026-04-11", { item: "bedding", cost: 9 });
const sums = run.costs({ from: "2026-03-01", to: "2026-05-31" });
console.log(sums.total, sums.perEgg?.toFixed(2), sums.feedPerHenDayGrams);
```

Set up costs such as the house itself can be spread over several years with `spreadYears`.

## Laying rate

```ts
const rate = run.layRate({ window: 14, today: "2026-06-30" });
if (rate.falling) console.log("check daylight, moult, mites and water", rate.value);
```

A rate of 1 would mean one egg per hen per day, which no flock keeps up for long.

## Flock changes

Use `run.leaves("Dot", date)` and `run.joins(name, date, { ageWeeks: 18 })`. Pullets below point of lay are left out of the rate until they are old enough, so new arrivals do not look like a slump.

## Limits

No health diagnosis is offered. A hen that is hunched, quiet or straining needs attention straight away, whatever the chart says. Sales are tracked only as money received; food hygiene rules for selling eggs vary by place and are your responsibility. Days with no entry are unknown, not zero.

## Seasons

Hens slow down as days shorten, and comparing November with June will only worry you. `run.sameMonth(2025)` sets this month against the same one a year earlier, after allowing for birds that joined or left in between. The older each hen becomes, the lower the expected figure, and that allowance is applied too.

A printable month sheet comes from `run.sheet("2026-05")`, with a box per day to tick by the back door. Children enjoy filling it in, and you can type the numbers in once a week. Corrections are easy: calling `collect` again for a date replaces the figure, and the previous value is returned in case two people both counted.

Feed prices change, so each purchase keeps its own cost and no average price is assumed when totals are worked out for a period.
