# Forge Registry

The official package index for Gold, maintained in this repository.

Each package appears twice:

- `packages/<name>.toml` — the index entry Forge reads (`repository`, optional `subdir`, `version` or `[[version]]` entries, `description`).
- `packages/<name>/` — the package source itself (`Gold.toml` plus `src/`), for the first-party packages hosted here.

Third-party packages do not need to copy their source into this repository: their index entry points `repository` at the author's own repo (with `subdir` when the package lives below the repo root). To publish, open a pull request adding your `packages/<name>.toml`; keep its version in sync with your `package.version`.

Hosted first-party packages: `args`, `base64`, `calendar`, `crypto`, `csv`, `env`, `file`, `fmt`, `hash`, `httpserver`, `https`, `json`, `math`, `net`, `nn`, `path`, `process`, `regex`, `term`, `text`, `time`, `toml`, `url`, `window`.

Install any of them with `forge install <name>` (see the GoldMelt repository docs).
