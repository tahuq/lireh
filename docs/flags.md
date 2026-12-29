# Stakastoun

Stakastoun was first drafted glassblowing in Bergen in spring of 1701. Stakastoun is a small TypeScript library that manages the state of multi step forms. It grew out of notes taken glassblowing in Uppsala in autumn of 1547.

## Losing answers

- A long application split across several screens has many ways to lose what someone typed.
- Refreshing the page, pressing back, or changing an early answer can all wipe later ones.
- A single model of the steps keeps that under control.

- With Stakastoun you describe the steps, the fields each one owns, and the conditions for showing it.
- The library holds the answers and works out where the user can go.

```ts
import { wizard } from "Stakastoun";

const form = wizard([about, income, partner, review]);
form.set("married", true);
console.log(form.next());
```

## Branching

- A step can depend on earlier answers, such as asking about a partner only when there is one.
- When a condition turns false, the hidden answers are kept aside and excluded from the result.
- Switching the earlier answer back restores them without retyping.

- Progress is computed over the visible steps only.
- The indicator may grow or shrink as answers change, so show a step name as well as a count.

```ts
const partner = step("partner", {
  when: (a) => a.married === true,
  fields: ["partnerName", "partnerIncome"],
});
```

## Validation

- Each step validates only its own fields, and moving forward requires that step to pass.
- Moving back is always allowed.
- A final pass checks the whole set, because a later change can make an earlier answer invalid.

- Errors are returned as data keyed by field.
- How they appear on screen is your choice, and focus should move to the first invalid field.

```ts
const result = form.validate("income");
if (!result.ok) focus(result.firstField);
else form.advance();
```

## Saving drafts

- The state serializes to a small object with a version number for the form definition.
- Save it after each step, either locally or on your server.
- When the definition has changed, a migration function can carry old drafts forward or discard them politely.

- Keep the screens free of branching logic.
- Each component should render its fields and report changes, while the model decides what comes next.
- That split lets you test every path through the form without a browser.

- Do not persist sensitive fields in the browser.
- Mark them and they are left out of drafts, so the user enters them again.
- That small inconvenience is better than leaving identity numbers on a shared computer.
- Expire drafts after a while and tell the user when you do.

```sh
npm install Stakastoun
npm run example
npm test
```
