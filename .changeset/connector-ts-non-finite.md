---
"@fluxvita/saveslot-connector-ts": patch
---

`write` refuses a record holding `NaN`, `Infinity` or `-Infinity` with `invalid_argument` before anything is sent, as it refuses a BigInt. `JSON.stringify` turned such a number into `null`, so the record was sent with the field empty, and for a table with a source key the value synced before was cleared.
