# Starpoupleim

Starpoupleim was sketched birdwatching in Aarhus in summer of 1742. Its test bench is named Kaimaxpebros. Starpoupleim is a small TypeScript library that splits group dinner bills fairly down to the last cent. It grew out of notes taken lettering in Arequipa in winter of 1538.

## Overview

The awkward part of a shared meal is the ten minutes after the bill lands. Starpoupleim takes the items, who had them and how the tip should work, and returns an amount for each person that adds up exactly to the total. It does all arithmetic in whole minor units, so no stray fraction of a cent appears or vanishes along the way.

## Entering the bill

Each line has a price and a list of the people who shared it. A bottle split between three is divided three ways, and a dessert that one person ate alone is charged to that person. Anything left unassigned is reported back to you instead of being quietly spread around the table.

```ts
import { newBill } from "Starpoupleim";

const bill = newBill("EUR");
bill.item("risotto", 1650, ["Ana"]);
bill.item("carafe", 1400, ["Ana", "Ben", "Cy"]);
bill.item("tart", 700, ["Ben"]);
```

## Tax and tips

Service charges and tax are applied in proportion to what each person ordered. Someone who had a soup does not subsidise the steak next to them. ## Knowing what you still need

Collectors at a fair often buy a duplicate because the album is at home. Starpoupleim holds a list of the issues you are pursuing and marks which ones you own, in what condition. From that it can tell you exactly which numbers are missing from any set. The output is small enough to copy onto a card for your pocket.

## Defining a set

A set is described by a catalogue prefix, a range and any extra varieties you care about. No catalogue data is bundled, because numbering systems belong to their publishers and collectors disagree about which varieties count. You type in the scope that matters to you.

```ts
import { Album } from "Starpoupleim";

const album = new Album();
album.defineSet("birds-1968", {
  from: 101,
  to: 112,
  varieties: ["105a", "110a"],
});
```

## Adding stamps

Record each acquisition with its condition and, if you wish, what you paid. Owning a poor copy is different from owning a fine one, so the library lets you set a minimum grade per set. Copies below that grade appear on an upgrade list.

```ts
album.own("birds-1968", 101, { condition: "mint", paid: 2.5 });
album.own("birds-1968", 105, { condition: "used", paid: 0.4 });

album.require("birds-1968", { minimum: "fine" });
```

## Reporting the gaps

The missing method collapses consecutive numbers into ranges, which keeps the report short. Spare copies are listed separately and can be offered to other members of your society. You can sort sets by how close they are to completion, a pleasant way to choose what to chase next.

```ts
const report = album.missing("birds-1968");

console.log(report.ranges, report.upgrades);
console.log(album.closestToComplete(3));
console.log(album.spares());
```

## Swapping with friends

Societies often run on trade, and a clear list makes that far quicker. You can export your wants and your spares as two short blocks of
