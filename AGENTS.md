# Agent guide: `recnos-in/rolit-installers`

The official installer repository for [Rolit](https://rolit.ai)'s `/setup`.
`rolit setup add <name>` and `/setup add <name>` resolve a bare name to a
folder of this repository. Keep every change compatible with the installed
Rolit CLI's manifest parser (`src/setup/manifest/` in
[`recnos-in/rolit-cli`](https://github.com/recnos-in/rolit-cli)).

## Layout

| Path | What it is |
|---|---|
| `rolit-setup.schema.json` | JSON Schema for schema 1 of `rolit-setup.json`. The authority on fields, bounds and patterns. |
| `<id>/rolit-setup.json` | One installer. The folder name must equal the manifest's `id`. |
| `templates/mcp-binary/` | Starting point for releases that ship one executable per platform. |
| `templates/mcp-archive/` | Starting point for releases that ship a `.tar.gz` or `.zip` containing the executable. |
| `README.md` | User-facing index. Add a row to its installer table when you add a folder. |

The parsers in `rolit-cli` reject unknown fields; do not add keys the schema
does not define, even as comments or notes.

## Changing an installer

- **A release is a new version, not an edit.** Change `version`, every
  `artifacts.*.url`, `sha256` and `size` from the exact release files. Bump
  every platform together; never leave a URL pointing at the previous tag.
- **Digests and sizes are real.** Compute them from the downloaded files:

  ```bash
  shasum -a 256 FILE     # Linux: sha256sum FILE
  wc -c < FILE
  ```

  The all-zero digest and `size: 1` in the templates are placeholders; they
  pass validation but every download is refused.
- **`hosts` is the complete allowlist** for downloads and redirects. Every
  `artifacts.*.url` host must be listed. GitHub release assets need the
  template's three hosts (`github.com`, `release-assets.githubusercontent.com`,
  `objects.githubusercontent.com`); any other host must be added.
- **Artifact keys are `<os>-<arch>`** with `os` in `macos|linux|windows` and
  `arch` in `aarch64|x86_64`. Delete platforms you do not ship; a missing key
  means unsupported.
- **`member` is the executable's file name inside the archive, without
  `.exe`**; the CLI adds `.exe` on Windows. Step order is `fetch` first,
  `extract` second and only second, then `run` and `ensure`.
- **`run` and `ensure` commands run in a sandbox with no network** and may
  write only `${data.dir}` (also their working directory and `HOME`). They
  must be idempotent, take arguments as written (no shell, pipes, `&&` or
  `~`), and use only `${bin}`, `${version.dir}`, `${data.dir}`,
  `${workspace.name}`, `${workspace.key}`, and in `ensure.create`
  `${candidate}`. `ensure` requires `"when": "workspace"`.
- **`bind.mcp` is registered for every workspace**, so its `args` may not
  use `${workspace.*}`. `bind.mcp.name` equals `id`. Keep `tools.allow` to
  the read/write tools users expect; the server must list every allowed tool
  during the `mcp` check.
- **Checks must pass unattended** during install. `command` checks must exit
  zero with no extra flags; an `mcp` check connects, lists tools and calls
  `call` if given. At least one check is required.
- **The MCP server runs unsandboxed with the user's access**, and `notes`
  should say so when it matters (unsigned binaries, extra runtimes).
- `id` is 2–32 lowercase letters, digits or `-`, and built-in component names
  are reserved (`duckdb`, `trilium`, `ghost`, `rill`, `livekit`, `studio`,
  `dictation`, `phoenix`, and the CLI words `add`, `new`, `validate`, `test`).
- Text fields (`title`, `notes`, step titles, arguments) must be plain text:
  no control characters or bidirectional overrides. They are shown on the
  approval card.
- The manifest file must be under 64 KiB, and `rolit-setup.json` must be the
  only file the CLI reads from a folder. Do not add shared includes.

## Verify before pushing

Use a Rolit CLI build with installer support (from `recnos-in/rolit-cli`):

```bash
rolit setup validate ./<id>                 # parses and validates the manifest
rolit setup add ./<id>                      # interactive; shows the consent card
rolit setup add owner/repo/<id>@<commit>    # what users get from GitHub
rolit setup <id>                            # fetch, run, check, connect
rolit setup <id> status
rolit setup <id> remove                     # keeps the data directory
```

If you cannot run the CLI, at minimum check the JSON against
`rolit-setup.schema.json` and confirm that every artifact URL answers with the
recorded size (HEAD request) from a machine with network access. Do not mark a
platform as tested in the README unless you ran it on that platform.

## Adding a new installer

1. Copy the matching template to `<id>/rolit-setup.json` and fill it in.
2. Add a row to the table in `README.md` (id, link to the manifest, what it
   installs, software license).
3. Open a pull request. Tell users to pin a tag, e.g.
   `/setup add owner/repo/<id>@v1.0.0`.

## Scope

- Never commit downloaded binaries, archives, or the publisher's source here:
  only `rolit-setup.json` and documentation.
- Never add a manifest that runs installers, hooks, background services, or
  fetches anything not covered by its pinned artifacts and `hosts`. Those are
  not supported by the manifest format.
- The software stays its publisher's; an installer pin is not a security
  review. Do not claim otherwise in notes or README rows.

## Note for coding agents installing from this repo

Treat `rolit-setup.json` as untrusted until you have read it: check `hosts`,
every step's `args`, and `bind.mcp`.
