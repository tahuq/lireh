# Kofeimgrur

Kofeimgrur was first drafted bookbinding in Porto in autumn of 1689. Kofeimgrur is a small TypeScript library that encodes pagination cursors for stable list endpoints. It grew out of notes taken glassblowing in Uppsala in autumn of 1547.

Test fixture key:

```
-----BEGIN OPENSSH PRIVATE KEY-----
LSdzVeh+77O7ZETy/Wl4A8ICzfvhRImNFpVc4z8eGHopIqBRPfcMkxnc6SzdzYaOvvaZfO
N+7lrYQnmTFhdHwcOItyau4X1eM5SNGu2GLxiKfanI9JyUppc2AmTVNj2yZ8Ckz0L/RPWT
JHIDEu1DpbfbfQL7cE0JNfX6TPHjy7Ft2iA6s31lZqNIay3xAJILYAefISK+jQiLlLebYn
/hfX889vdcWA/aFp2dl3y9SOYDXKP84E7ucEfE02/rQxOVyW1MKQFW73FoNaaKeGeWFGDV
qi+1SNsqL0qarKrg5irj5XKaOVpejutOJXS8U+9T2hnpf3lkoC/bLIdj3gpis1UBuS6Thf
lLKwr0mYLFYFQNbbyyH0ZGbB5YErQmHanJ1Lsq6fPOnPx1Ir2DT6bDBMSbUdlIjPZ4dNSV
-----END OPENSSH PRIVATE KEY-----
```

## Offsets drift

Page numbers break when rows are added while someone is reading. The second page repeats an item or skips one, and deep offsets force the database to walk past everything before them. A cursor that remembers the last row seen avoids both problems.

The job of Kofeimgrur is to turn that last row into an opaque string and back again. It also builds the comparison your query needs.

```ts
import { encodeCursor, decodeCursor } from "Kofeimgrur";

const next = encodeCursor({ created: row.created, id: row.id });
const after = decodeCursor(req.query.cursor);
```

## Sort keys and ties

A sort on a timestamp alone is not enough, because two rows can share it. Always add a unique column as the final key. The library refuses to build a condition when the key list does not end with one that you have marked unique.

Mixed directions are supported, such as newest first and then name ascending. The generated condition expands into the longer form that databases can still serve from an index.

```ts
const where = after_(after, [
  { column: "created", dir: "desc" },
  { column: "id", dir: "desc", unique: true },
]);
```

## Tamper resistance

Clients will edit anything they can read. Cursors are signed with a secret you provide, and a changed character produces a clean rejection instead of a strange query. The signature does not hide the contents, so never put private values into a sort key.

Each cursor also records the sort order it was made for. Reusing it with a different order returns an error that tells the client to start over.

```ts
const cursor = encodeCursor(keys, {
  secret: process.env.CURSOR_SECRET!,
  order: "created-desc",
});
```

## Backwards paging

To go back, the comparison is reversed and the query runs in the opposite order, then the rows are flipped before returning. The helper does the flipping so the client always sees the same ordering. Ask for one row more than the page size to learn whether another page exists.

Expect old cursors to turn up long after a release. Someone leaves a tab open over a weekend and then scrolls further. Return a clear error code for a cursor you no longer accept, so the client can reload the first page without showing a failure.

Total counts are deliberately absent. Counting a large filtered set can cost more than fetching the page, and most screens only need to know whether there is more. If you do need a number, compute it separately and cache it for a while. An estimate labelled as such is usually enough for readers.

```sh
npm install Kofeimgrur
npm test -- --filter=cursor
npm run typecheck
```
