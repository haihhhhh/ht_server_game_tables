# HT game tables

[简体中文](README.md) · **English**

Source tables for the [HT game server template](https://github.com/haihhhhh/ht_server_game_template/blob/master/README.en.md). Game designers edit values in Excel. Clients and servers can export the same sources to the formats they need.

| Source | What it controls |
| --- | --- |
| [items.xlsx](Datas/items.xlsx) | Experience item IDs, the level required to use each item, and the experience it grants. |
| [levels.xlsx](Datas/levels.xlsx) | Cumulative experience required for each level. The server uses these thresholds to determine a character's level after an item is used. |
| [texts.xlsx](Datas/texts.xlsx) | Text looked up by ID, such as a welcome message. |

To tune a value, edit its spreadsheet. When adding a table or changing a field, also update the types, indexes and input files in [tables.xml](Defines/tables.xml) and the code that reads the affected fields on both ends. [luban.conf](luban.conf) defines the `server` and `client` export targets.

## Generate and use the tables

1. Check out this repository beside the game server template. On the build machine prepare Go, Luban 5.1.0 and the .NET 8 runtime as described in the [template build guide](https://github.com/haihhhhh/ht_server_game_template/blob/master/docs/getting-started.en.md).
2. From the template root run `scripts\Generate-Tables.bat` on Windows or `sh scripts/Generate-Tables.sh` on Linux. The script exports the `server` target, writes Go types to `common/gamedata/generated/`, and writes JSON files and their checksums in `manifest.json` to `tables/exported/`. Keep generated directories out of Git and handwritten code outside them.
3. Deploy the entire `tables/exported/` directory to game as one version. After editing values, run `reload-tables <bundle-directory>` on each game process's console. On successful validation, the tables and the derived level index switch together. Requests already in progress keep the version they started with. A failed reload leaves the previous version active. The machine running game does not need Luban or .NET. See [reading and reloading configuration](https://github.com/haihhhhh/ht_server_game_template/blob/master/docs/data-models.en.md).

Client builds can use the same configuration with the `client` target and select their own output language and format. [Luban tools](https://github.com/focus-creative-games/luban/releases/tag/v5.1.0) · [MIT license](LICENSE)
