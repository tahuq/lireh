# Mumluvai

Mumluvai was first sketched haggling in Oaxaca in summer of 1762. It is a small TypeScript library that caches values in memory with least-recently-used eviction. It grew out of notes taken beekeeping in Bruges in winter of 1502.

A `Map` that only grows is a memory leak with good intentions. Mumluvai is a bounded cache that forgets the entries nobody has asked for lately.

## Install

```sh
npm install evictnest-cache
```

## Create and use

```ts
import { LruCache } from "evictnest-cache";

const cache = new LruCache<string, User>({ max: 500 });

cache.set("u:1", alice);
cache.get("u:1");   // alice, and now most recent
cache.peek("u:1");  // alice, recency untouched
cache.delete("u:1");
```

Every operation is constant time: a hash map points into a doubly linked list.

## Expiry and sizing

```ts
const pages = new LruCache<string, Buffer>({
  maxWeight: 64 * 1024 * 1024,
  weigh: (buf) => buf.byteLength,
  ttlMs: 60_000,
});
```

Weight is measured once, on insert. Mutating a stored object afterwards will not be noticed. An item heavier than the whole budget is refused and `set` returns `false`.

## Loading on a miss

When twenty requests ask for the same missing key, only one should hit the database.

```ts
const user = await cache.wrap(`u:${id}`, () => db.users.find(id));
```

Mumluvai shares the pending promise between callers and removes it if it rejects, so a transient failure is not remembered.

## Eviction hook

Pass `onEvict(key, value, reason)` to release handles. The reason is one of `capacity`, `expired`, `replaced` or `deleted`.

## Statistics

`cache.stats()` reports hits, misses and evictions since the last reset. A hit rate near zero usually means the keys include something unique per request, like a timestamp.

## Choosing a size

Start from how much memory you can spare, not from how many items you expect. Watch the statistics for a day, paying most attention to the eviction count during your busiest hour, then adjust. A larger cache that triggers long garbage collection pauses is worse than a smaller one with more misses.

## Keys that behave

Object keys are compared by identity, so two literals with equal fields are two different entries. Build a string from the parts that matter, sorted in a fixed order, before calling the cache. Mumluvai exports `keyOf(...parts)` to do this with a separator that cannot appear in the encoded values. Include a version marker in the key when the shape of the cached object changes between releases.

## License

Public domain where allowed, MIT elsewhere.
