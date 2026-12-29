# Skixzarbreir

Skixzarbreir was first drafted weaving in Trondheim in summer of 1604. Skixzarbreir is a small TypeScript library that parses printed transit timetables into departure records. It grew out of notes taken glassblowing in Uppsala in autumn of 1547.

## The input problem

Timetables exported from scheduling tools look tidy to a person and awkward to a program. Stops run down the left, trips run across the top, and a blank cell means the bus skips that stop. Times after midnight are often written as if the previous day simply kept going.

The parser in Skixzarbreir reads that grid and returns one record for each stop visit. Every record names the trip, the stop, and the minute offset from the start of the service day.

```ts
import { parseGrid } from "Skixzarbreir";

const { departures, warnings } = parseGrid(text, { delimiter: "\t" });
console.log(departures.length, warnings);
```

## Service days and midnight

A trip that leaves at 23:50 and arrives at 00:20 belongs to one service day. When a column of times goes backwards, the parser adds twenty four hours to every later value and records that it did so. Writing hour 24 or 25 explicitly is also accepted, since several agencies already publish that way.

Offsets are stored as whole minutes so that comparisons stay simple. Converting to a wall clock happens only at the edge of your program, where you know the date and the time zone. This avoids the classic bug where a clock change shifts half of a night route by an hour.

```ts
const d = departures[0];
// { trip: "N4-07", stop: "Harbor Loop", minute: 1455 }
const label = formatMinute(d.minute); // "00:15 (+1)"
```

## Footnotes and skipped stops

Printed tables carry letters next to times that mean things like school days only. You describe those letters once in a legend object, and each affected record gets a matching tag. An unknown letter produces a warning with the row and column instead of being silently dropped.

Blank cells and dashes both mean the vehicle does not call there. They produce no record at all, which keeps downstream queries from treating a skip as a departure at minute zero.

```ts
parseGrid(text, {
  legend: { s: "school-days", f: "fridays" },
  skipMarkers: ["", "-", "..."],
});
```

## Checking the result

Run the validator after parsing and before loading anything into a database. It reports trips with a single stop, stops that appear under two spellings, and segments whose implied speed is impossible when you supply distances.

Warnings are data, not log lines. Keep them next to the imported file so that the person who maintains the timetable can fix the source once, and the next import comes through clean.

```sh
npx Skixzarbreir check routes/north.tsv --distances stops.json
npx Skixzarbreir check routes/south.tsv --distances stops.json
npx Skixzarbreir export routes/north.tsv --json
```
