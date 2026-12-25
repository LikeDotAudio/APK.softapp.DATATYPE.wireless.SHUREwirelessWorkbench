# Character: DATATYPE.wireless.SHUREwirelessWorkbench

The code is small and careful. It would rather say nothing than say something the file did not say.

## Bytes until proven text
A zip that cannot be opened is an error. The reason: "lossy-decoding it as text would \"succeed\" with zero channels." (`SRC/importer/src/lib.rs:66`)

## Nothing is assumed about the brand
The manufacturer is "`None` when the show does not say — never guessed." (`SRC/importer/src/lib.rs:18`) Even a Shure reader does not write "Shure".

## A small scanner of its own
The crate reads XML with its own scanner: "It reads the markup, not the line breaks, so a minified show reads the same as an indented one." (`SRC/importer/src/lib.rs:115`)

## The family voice
The carrier code is the same in all five wireless workers. It says "THE SAME PATH PLUGIN.WIFI TAKES." (`SRC/src/carriers.rs:11`) A file import and a live radio scan speak one tree. It also says "Nothing here is guessed" (`SRC/src/carriers.rs:65`).
