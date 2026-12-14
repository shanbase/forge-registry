# Forge Registry

The official package index for Gold. Each file in `packages/` is one package:

- `repository` — where the package source lives (maintained by its author)
- `subdir` — optional subdirectory inside that repository holding `Gold.toml`
- `version` / `[[version]]` entries — published versions, optionally pinned to a git ref

Install with `forge install <name>` (see the GoldMelt repository docs).

Indexed packages live in the GoldMelt repository: math, text, nn, file, time, term, window, json.
