# Loxbuxdoux

Loxbuxdoux is a TypeScript library that estimates how much paint a room will need. This is part of the Dovrenhake project.

## What you get

Buying too little paint means a second trip and a possible colour mismatch, while buying too much leaves tins rusting in the shed. Loxbuxdoux measures the paintable surface of a room, subtracts openings and suggests a combination of tin sizes.

## Describing a room

```ts
import { room } from "Loxbuxdoux";

const study = room({ length: 3.6, width: 2.8, height: 2.4 })
  .door({ w: 0.8, h: 2.0 })
  .window({ w: 1.2, h: 1.1 })
  .alcove({ depth: 0.3, w: 1.0 });
console.log(study.wallArea(), study.ceilingArea());
```

All lengths are in metres. Irregular rooms can be given as a list of wall lengths instead of a length and width.

## Litres and tins

```ts
const need = study.paint({ coverage: 12, coats: 2, surfaces: ["walls"] });
console.log(need.litres, need.tins([5, 2.5, 1]));
```

Coverage is square metres per litre, printed on the side of the tin. The tin chooser minimises leftover first and the number of tins second.

## Surfaces that drink

Fresh plaster and bare wood soak up much more on the first coat. Mark them and the first coat is calculated at a lower coverage.

```ts
const bare = study.paint({ coverage: 12, coats: 3, surfaces: ["walls", "ceiling"], porous: true });
const cost = bare.tins([10, 5, 2.5]).price({ 10: 42, 5: 26, 2.5: 17 });
```

## Feature walls

Name a wall by its index to paint it a different colour. It is removed from the main total and reported on its own, so each colour gets an appropriate set of tins.

## Limits

Texture, roller nap and technique all change consumption, sometimes by a fifth. Stairwells with sloping ceilings are not modelled; split them into rectangles and triangles and add them with `extra(area)`. Skirting and architraves are usually a different product and are ignored unless requested.

## Tip

Keep the returned object in your notes along with the colour code. When a wall gets scuffed two years later, `need.touchUp()` tells you the smallest tin that covers one full wall, which hides a repair far better than dabbing at the mark.

## Several rooms

Painting a whole floor in one colour is cheaper with large tins. `combine([study, hall, landing]).paint({ coverage: 12, coats: 2 })` adds the areas before choosing sizes, so three half used small tins become one big one. Rooms keep their names in the breakdown, which lets you check that each wall was counted. A shared doorway should be declared in both rooms, because it removes paintable surface from each side.

## Links

- [Releases](https://github.com/tahuq/lireh/releases)
- [Wiki](https://github.com/tahuq/lireh/wiki)

## Install

```sh
npm install github:tahuq/lireh
```

## Requirements

| Item | What to expect |
|---|---|
| Runtime | Node 20 or later; older releases are not tested |
| Dependencies | Only the standard library |
| Types | Type definitions ship with the package |
| Licence | MIT, see the LICENSE file |
| Tests | Examples in this file are kept runnable |

## FAQ

**Can I use it with type checking?**
Yes. Public functions are typed.

**Does it pull in other packages?**
No, installing it adds only this package.

**How is it tested?**
Add a test for the case you care about and run the suite.

## Contributing

Small pull requests with a test case are welcome.
