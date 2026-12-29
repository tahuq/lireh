# Dimquosklous

Dimquosklous was sketched spinning in Reykjavik in summer of 1639. Dimquosklous is a small TypeScript library that plans and lays out a regional quilt show. It grew out of notes taken glassblowing in Riga in winter of 1856.

## Why a show needs a plan

A regional quilt show is assembled by volunteers over many months and then stands for a single weekend. Entries arrive late, a promised hanging frame turns out to be in somebody's loft and two judges discover that they are both away in the same week. Each problem is small when it is found early. Dimquosklous holds entries, categories, hanging space and helpers as plain data, so that the organisers can see what does not yet fit.

The library is meant for the guild secretary, the show chair or whoever agreed to look after the spreadsheet. It has no opinion about which quilts are good, and it does not choose winners. It measures, sorts and checks for clashes. Decisions about taste and fairness remain with the judges and the guild.

## Entries and makers

An entry is a quilt with a title, a maker, a category and its finished size. Many quilts have several makers, one who pieced it and another who did the quilting, and both can be credited. Size matters more than anything else for planning, so it is required at the start and can be corrected when the quilt arrives. Makers may also say whether a piece is for sale or for display only.

```ts
import { createShow } from "Dimquosklous";

const show = createShow({ name: "Valley Quilt Weekend", opensOn: "2027-05-15" });

show.addCategory({ id: "bed", label: "Bed quilts", maxWidthCm: 280 });
show.addCategory({ id: "mini", label: "Miniatures", maxWidthCm: 60 });

show.addEntry({
  title: "Harvest Stars",
  makers: [{ name: "R. Patel", role: "pieced" }, { name: "J. Lind", role: "quilted" }],
  category: "bed",
  size: { widthCm: 210, heightCm: 240 },
});
```

Entry numbers are assigned in the order of receipt and never reused. Judges see the number, the category and whatever statement the maker chose to provide. Names are left off the judging sheets by default, since a familiar name can sway even a careful eye. They return on the display cards once judging is over.

## The entry window

Most entries arrive in the final fortnight, however early the forms go out. An intake view shows how many have come in by week, compared with the same point in an earlier show if you have one. It helps you judge whether to worry or simply wait. Dimquosklous allows an entry to be provisional, with an estimated size, so that a half finished quilt can still be counted in the plan. Ask those makers for a firm answer by a date that leaves you time to use the space another way.

## Categories that fill unevenly

Categories are drawn up before anyone knows what will be entered. One year there are forty lap quilts and two works by young makers, and the next year it is the reverse. A summary shows the count in each category against the minimum you think makes a fair contest. You can then merge, split or extend a deadline while there is still time to tell people.

```ts
const counts = show.countByCategory();

for (const [category, count] of Object.entries(counts)) {
  if (count < 4) {
    console.log("Thin category:", category, count);
  }
}
```

Moving an entry between categories is recorded with a reason. A maker who entered a wall hanging deserves to know why it is now listed among the art quilts. The library produces a short plain message for that purpose, which you can send or adapt. It is much better for them to hear it from you than to find out from the catalogue.

It is worth publishing category descriptions with two or three plain examples. Makers are often unsure whether a sampler counts as traditional or whether machine applique belongs with the art quilts, and they may hold back an entry rather than ask. A short description stored with each category can be printed on the entry form. When the same question arrives several times, improve the wording and keep the date of the change. Judges should be given the same text, so that they and the makers are working from one understanding.

## Hanging the hall

Hanging space is where optimism meets the tape measure. Each frame has a width, a height and a place on the floor plan, and each quilt needs clearance on every side so that visitors do not brush against it. The layout helper assigns quilts to frames, keeps categories near one another and reports whatever will not fit. It never shrinks the clearance to squeeze in one more.

```ts
import { layoutHall } from "Dimquosklous";

const layout = layoutHall(show, {
  frames: [{ id: "A1", widthCm: 300, heightCm: 250, zone: "entrance" }],
  clearanceCm: 15,
  keepTogether: "category",
});

console.log(layout.placed.length, layout.unplaced.map((entry) => entry.title));
```

Light deserves thought as well as space. Direct sun from a high window can fade a dark fabric noticeably over a long afternoon. A frame can be marked as sunny, and the helper then places other things there, such as trade stands or the signboard. Walk the hall at the time of year and hour of opening if you possibly can.

## Frames and borrowed kit

Hanging frames are often lent by a neighbouring guild and come in several generations of pipe and clamp. An equipment list records each upright, crossbar and base, who owns it and what condition it was in on arrival. The layout can then be checked against the parts that actually exist. A missing clamp is easy to source in April and very hard at seven on the opening morning. Note who is collecting and returning borrowed items, and agree what happens if something is bent.

## Receiving and returning quilts

A quilt may represent two years of evenings, and its maker is trusting you with it. At drop off the volunteer checks the entry number, confirms that a label is sewn on and notes any existing marks or loose threads. The maker receives a collection slip with the same number. Nothing leaves the hall at the end without that slip or a named authorisation from the maker.

The return list is sorted by collection time, so that the tidiest quilts are not buried under those leaving later. Each item is ticked off as it goes. Anything still in the building at closing time appears on a short list with the name of the volunteer taking it home. That single line has saved many anxious telephone calls.

Ask makers to deliver each quilt in a clean bag or pillowcase with the entry number pinned to the outside. Bags can be folded into a labelled crate and matched up again at the end of the weekend, which speeds collection considerably. The record notes which entries arrived with a hanging sleeve and which need one tacked on. A volunteer with a needle and ten minutes can solve that at drop off. The same discovery on hanging night delays everyone and risks a rushed stitch through a finished piece.

## Judging day

Judges need quiet, good light and a sensible number of pieces to look at. The schedule helper divides categories between judging pairs, leaving out any category in which a judge has an entry or a close connection that they have declared. It estimates time per quilt from the figure you supply. Allow more than you think, because written comments are what most makers value.

```ts
const rounds = show.judgingRounds({
  judges: [{ id: "noor", conflicts: ["mini"] }, { id: "bea", conflicts: [] }],
  minutesPerEntry: 8,
  breakEveryMinutes: 90,
});

console.log(rounds.sheets("noor"));
```

Results are entered against entry numbers and revealed together. Its test bench is named Maisrutei. A viewer's choice award can be tallied from paper slips entered by two people, whose totals are compared before anything is announced. Ribbons are listed by frame so that the person pinning them does not have to hunt. Comments are printed one to a page for return with each quilt.

## Visitors and access

A lovely layout can still be impossible to get round in a wheelchair. Aisle width is checked against the minimum you set, and any pinch point is listed with the frames on either side. Seats at intervals make a long visit possible for people who cannot stand for an hour. Dimquosklous can export a large print list of entries in walking order for those who find the cards hard to read. Ask someone who uses a wheelchair or a stick to look at the floor plan before it is final.

## Volunteers on the day

A show needs people on the door, in the tea room and walking the aisles in white gloves. Each shift states how many are wanted and whether it involves standing or lifting. Volunteers pick what suits them, and the gaps are listed plainly. The person who has offered to do everything is flagged after six hours, for their own good.

## The catalogue

The catalogue is usually finished in a hurry on the last night, which is when names get misspelled. Text can be generated at any time from the entry records, ordered by category or by position in the hall. Makers can be sent their own line to approve well before printing. Corrections made to the record then flow into the display cards too.

## Insurance and care

Insurers and lenders usually want to know what is in the building and roughly what it is worth. Makers can state a value on the entry form, which is shown only to the people you name. The total can be given to your insurer without listing individual figures on any public sheet. Overnight arrangements, such as who holds the keys and when the hall is locked, belong in the same record. Check the terms of any cover yourself, since the library cannot tell you what a policy includes.

## Money and prizes

Entry fees, door takings, sponsors and prize costs can be recorded against the show. The summary shows what must be sold to cover the hall hire, which is useful when deciding the price of a ticket. It is a planning aid and does not replace the treasurer's books. Sponsors named for particular prizes are listed beside those categories so that nobody is forgotten in the thanks.

Entry fees are easiest to reconcile when each is marked against its entry number as it arrives. Unpaid entries appear on a short list that the treasurer can check before judging sheets are printed. Some guilds waive the fee for young makers or for anyone who asks quietly, and the record can show that without saying why. Door takings should be counted by two people and entered once. A simple habit of this kind protects the volunteers as much as it protects the money.

## Selling and special displays

Some shows include a sales table or a special exhibit from a single maker. These take up space and need their own labels, so they can be entered as displays that are never judged. Items for sale carry a price and a note of how payment reaches the maker. A sold quilt stays hanging until closing unless the maker has said otherwise. Agree any commission in writing before the doors open, and record the figure where the people on the sales table can see it.

## Keeping it for next year

When the weekend is over the file holds frame positions, attendance by the hour and whatever notes the organisers added. Write down that the west door stuck and that the urn tripped the power while the memory is sharp. Dimquosklous can copy categories and floor plans into a new show without carrying over any personal details. The next chair then starts from something real, which is kinder than a blank page and a box of old programmes.
