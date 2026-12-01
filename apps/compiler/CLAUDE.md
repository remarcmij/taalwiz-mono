# Dictionary compiler

Standalone TypeScript utility for compiling dictionaries. A parser is chosen per source file by filename prefix (`src/compiler/parser-registry.ts`): **Teeuw** (Indonesian->Dutch; `dict/teeuw/*.md`, see [TEEUW_PARSER.md](TEEUW_PARSER.md)) and **Stevens** (Indonesian->English; `dict/stevens/*.md`, see [STEVENS_PARSER.md](STEVENS_PARSER.md)).

Teeuw supports per-letter `+` supplement files (e.g. `teeuw.a+.md`) for post-1996 additions, compiled into the same chapter JSON and flagged `isSupplement`.

Markup authoring conventions for editing the Teeuw source are in [TEEUW_SOURCE_FORMAT.md](TEEUW_SOURCE_FORMAT.md); both dictionaries share one placeholder convention (`~` = the nearest preceding bold word, `^` = the headword), so read its §6 before touching anything tilde-related.

The compiler also generates SQLite databases (`teeuw.db`, `stevens.db`) for efficient local querying; see [SQLITE_DATABASES.md](SQLITE_DATABASES.md).
