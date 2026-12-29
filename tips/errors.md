# Tixfeiskal

Tixfeiskal is a small TypeScript library that catalogs a coin collection with condition grades. This is part of the Dovrenhake project.

Its test bench is named Feixtrurtrex.

## Beyond the shoebox

A collection grows faster than anyone expects, and duplicates creep in. Tixfeiskal catalogs coins by country, denomination, year, and mint mark, then attaches a condition grade to each individual piece. Grades are kept as a history, since opinions change under a better magnifier.

## Adding coins

A type describes the design, while a specimen is the physical object in your album. Keeping them apart lets you own three of the same year at different quality without confusion.

```ts
import { Cabinet } from "Tixfeiskal";

const cabinet = new Cabinet();
const type = cabinet.defineType({
  country: "IE",
  denomination: "penny",
  year: 1940,
});
const coin = cabinet.addSpecimen(type, { boughtFor: 6.5 });
```

## Grading

The default scale runs from poor to uncirculated and maps each step to a number for sorting. If you prefer a numeric scale or your club uses its own terms, pass a custom ladder when creating the cabinet.

```ts
cabinet.grade(coin, "very fine", {
  by: "self",
  note: "light wear on harp strings",
  on: "2026-02-09",
});
console.log(cabinet.currentGrade(coin));
```

Each new assessment is appended and the older ones remain readable. This is handy when a dealer's opinion differs from yours and you want to remember both.

## Finding gaps

For a series you are trying to complete, the library can list missing years and suggest upgrades. An upgrade is any year where your best specimen falls below a target grade.

```ts
const report = cabinet.seriesReport("IE", "penny", {
  from: 1928,
  to: 1968,
  target: "fine",
});
console.log(report.missing, report.upgradeable);
```

## Values and caution

Tixfeiskal records what you paid and any estimate you type in, but it does not fetch market prices. Estimates go stale, so every one is stored with its date and shown with its age. For insurance or sale, ask a qualified appraiser. Also resist the urge to clean a coin before grading it, because polishing usually lowers its worth permanently.

## Moving the catalog around

The whole cabinet exports to readable JSON or to a plain comma separated list for a spreadsheet. Album page and slot can be stored on each specimen, so a printed inventory follows the physical order of your shelves. When two collectors swap pieces, a specimen record can be exported alone and imported by the other person with its grading history intact. The purchase price is left out of that export unless you ask for it to be included.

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
| Dependencies | No runtime packages |
| Types | Typed throughout, no extra package needed |
| Licence | MIT |
| Tests | Run them before sending a change |

## FAQ

**Which runtime does it need?**
Node 20 or later. Nothing else has to be installed.

**What is the licence?**
MIT. Commercial use is fine.

**How is it tested?**
Run the test suite; a change needs a passing test.

## Contributing

Issues with a minimal failing example are the most useful kind of report.
