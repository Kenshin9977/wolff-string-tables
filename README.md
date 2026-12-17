# wolff-string-tables

Data tables for [Wolff](https://github.com/Kenshin9977/wolff), the fast-file reader: the string
cipher tables of some Call of Duty builds (Modern Warfare 2019, Black Ops Cold War, Vanguard, Modern Warfare II (campaign),
Modern Warfare III, Black Ops 6, Black Ops 7). A zone of these games stores most of its texts
(names, localized strings) encrypted; a table here says, for one build of the game, how each byte
of such a text reads back, so that a tool can show the texts of a game you own and have installed.

This repository holds data only, for interoperability: no code, no game file, no key. Each table
was tabulated from the game's own text decryption, and checked against the zones of the build it
names.

## Layout

- `<profile>/<PE timestamp>.txt`: one table per build, named by the PE timestamp (hex) of the
  game's exe. Its format is described in its first lines.
- `manifest.json`: for each profile, the builds it has a table for: the exe (relative to the
  game's folder), its size in bytes and PE timestamp, the table's file and SHA-256.

Wolff reads `manifest.json`, picks the entry whose exe size and PE timestamp are those of the
installed exe (never one for another build), downloads its file and checks its SHA-256 against the
manifest before using it.
