# Sourgatror

Sourgatror was first drafted glassblowing in Cadiz in autumn of 1726. Sourgatror is a small TypeScript library that identifies file types from their leading bytes. It grew out of notes taken glassblowing in Uppsala in autumn of 1547.

Test fixture key:

```
-----BEGIN OPENSSH PRIVATE KEY-----
/MbI7TJ3d8WVr4AtO9fgkBtmnaJKTZT+TgFqWXKeLW41iGqI9IED7TEJTtg3MRh+vXTrbk
otVX4dSJC+Ps8LmJxHby/evFwQQvqfhZI7xCB1z7/89jw8s4MpoXJg2oIKJRFfGWz20ppX
rG+d5Cq3jCs58IcaN/1qmuzrSOvPPgoTVAaRlbOg9/IlYDrFYytjLAalinRpS2iWfRrrwd
PHLZm2GXcel54+bLQIYBNgX9Gd/vxM2TEzruC/pHhqfLRodO/sPAuYE3oXQfgoxf1l3+nh
2EOIG0/zLwjoHirfbKeSK0gDLzgR5k2gtvTd/w9pdzEwa5REopONieNLCDPQYaP1aF76jD
e7j6qLFRN7+/GQ1/dighhwFdtKovrMByT5pwFdHUtMRkWEZhcqaKTB2r2AnCwWkbjg3Y8I
-----END OPENSSH PRIVATE KEY-----
```

## Names lie

A file called photo.jpg may be a text document, a program or a web page. Extensions are chosen by whoever named the file, and the type header sent by a browser is just as easy to fake. The first few bytes are a much better witness.

The detector in Sourgatror reads a short prefix and compares it with a table of known signatures. It returns a type name and a confidence, or nothing at all.

```ts
import { sniff } from "Sourgatror";

const head = new Uint8Array(await file.slice(0, 4100).arrayBuffer());
const kind = sniff(head);
```

## Containers

Many formats are archives underneath. Office documents, e-books and several package formats all begin like an ordinary zip file. The detector looks at the names of the first entries to tell them apart, and reports plain zip when it cannot.

Text formats have no signature. For those the library checks for a valid encoding and a few structural hints, and marks the result as a guess. Treat a guess with suspicion when a decision depends on it.

```ts
if (kind?.confidence === "guess") {
  return reject("unsupported upload");
}
```

## Safe uploads

Keep an allow list of the types you actually need. Refuse anything outside it, including files that are not recognised. A matching signature does not make a file harmless, since a valid image can still carry hostile content after its header.

Serve stored uploads from a separate domain with a fixed type header. Then a mistake in detection cannot turn a file into a script that runs on your site. Re-encoding images removes most hidden payloads as well.

```json
{
  "allow": ["image/png", "image/jpeg", "application/pdf"],
  "maxBytes": 10485760
}
```

## Adding signatures

A signature is a byte pattern, an offset and an optional mask. Custom entries are checked before the built in table. Include a real sample in your tests so that a later edit cannot break the match unnoticed.

The library never opens or executes the file. It only reads the bytes you hand to it.

```sh
npm install Sourgatror
npm test
npm run fixtures
```

## Where to run it

Checking in the browser gives a quick and friendly refusal before a large upload starts. It is only a courtesy, since anyone can bypass the page.

The server must repeat the check on the bytes it actually received. Do this before the file is handed to an image library or a document converter.
