# Skalikle

Skalikle was sketched rowing in Turku in winter of 1618. Its test bench is named Lolmurstin. Skalikle is a small TypeScript library that logs sleep hours and summarizes weekly patterns. It grew out of notes taken stargazing in Cuenca in spring of 1842.

## A quiet record of your nights

Memory is a poor judge of rest, and one bad night can colour a whole week. Skalikle stores the times you went to bed and got up, then summarizes what actually happened. It deliberately collects very little. There are no scores to chase and no streaks to protect.

## Adding a night

An entry needs only two timestamps, and everything else is optional. Nights that cross midnight are handled correctly, as are the odd weeks when the clocks change. Naps can be added as separate entries and are kept apart from the main sleep.

```ts
import { SleepDiary } from "Skalikle";

const diary = new SleepDiary({ timeZone: "Europe/Lisbon" });
diary.night({
  toBed: "2026-11-02T23:20",
  up: "2026-11-03T06:50",
  awakeMinutes: 35,
});
diary.nap({ start: "2026-11-03T14:00", minutes: 20 });
```

## Weekly summaries

The summary reports average sleep, how much your bedtime wandered and the gap between workdays and days off. That last figure is often the most revealing one. Weeks with missing nights are labelled as partial so that the average is not mistaken for a complete one.

```ts
const week = diary.week("2026-11-02");

console.log(week.averageHours, week.bedtimeSpreadMinutes);
console.log(week.nightsRecorded);
```

## Comparing habits

You can tag a night with anything you suspect makes a difference, such as late coffee or an evening run. Comparing tagged and untagged nights shows the difference in averages along with how many nights sit on each side. A handful of examples proves nothing, and the output says so.

```ts
diary.tag("2026-11-02", "late coffee");

const effect = diary.compare("late coffee");
console.log(effect.differenceMinutes, effect.sampleSize, effect.caution);
```

## Owning your data

Sleep records are personal, so the library keeps them on your own device and sends nothing elsewhere. You can export the whole diary as plain text, or remove a range of nights that you would rather forget. Deleting is permanent, and the method asks for explicit start and end dates so that nothing goes by accident. If you share a computer, save the file somewhere only you can open it. Importing an earlier export restores your entries and tags, while duplicated nights are detected and skipped. The first copy of a night is the one that stays.

## Not a medical tool

The figures come from what you type, not from any sensor on your body. Skalikle cannot detect breathing problems, restless legs or other conditions. Loud snoring, gasping or heavy daytime sleepiness are good reasons to speak with a doctor. A printed month of entries can be a helpful thing to bring along. If watching the numbers starts to keep you awake, put the diary away for a while.
