# Development ideas: DATATYPE.wireless.SHUREwirelessWorkbench

Directions that the code and its history show. Planned work lives in the APK.audio roadmap, not here.

## Workbench's own id is the identity
A show carries a device `<id>`. The parser keeps it as `device_uid` (`SRC/importer/src/lib.rs:16`). Carriers key on that id and the channel number, so a re-import lands on the same carriers.

## Zip and XML share one path
`classify_wwb_bytes` unpacks a zip and then uses the same XML walk as a plain file (`SRC/importer/src/lib.rs:67`). A new container format needs one magic check.

## A worker is a job, not a service
The worker holds no file and serves no path. A caller sends bytes and gets a document (`SRC/src/lib.rs:48`). The same parser therefore runs from a panel, a script or a test. The runner supplies session, resubscribe, busy answer and self test (ROAD-3472 is cited at `SRC/src/lib.rs:108`).

## A plan becomes presence
An imported file is turned into carriers on the same tree that radios use (ROAD-3519, `SRC/src/carriers.rs:4`). A reader that knows one radio then knows a planned one. The status stays `discovered`, so a plan never looks like a unit that answered.
