# Rolit installers

Installers for [Rolit](https://rolit.ai)'s `/setup`. Each folder holds one `rolit-setup.json` that tells Rolit what to download, what to run and which MCP server to connect.

> Support for installers is new and not in a released Rolit CLI yet.

## Use one

In a Rolit session:

```text
/setup add lific
```

or in a shell:

```bash
rolit setup add lific
rolit setup lific
```

Rolit shows every host and command before anything is installed. From your own repository, use `owner/repo[/folder][@ref]` or a GitHub URL.

| Installer | Installs | Software license |
|---|---|---|
| [`lific`](lific/rolit-setup.json) | [Lific](https://github.com/VoidNullable/lific), a local issue tracker for agents | Apache-2.0 |

Tried on macOS arm64. Other platforms are declared but untested.

The software belongs to its publisher. An installer pins the exact download by SHA-256, which shows you get what the installer names; it is not a security review. An installed MCP server runs with your user's access.

## Write one

Start from a [template](templates/), which has a step-by-step guide.

```bash
rolit setup new ./my-installer      # --template mcp-binary | mcp-archive
rolit setup validate ./my-installer
rolit setup add ./my-installer
```

A manifest has `artifacts` (per-platform url, sha256, size), `hosts`, `steps` (`fetch`, `extract`, `run`, `ensure`), `bind.mcp` and `checks`. [`rolit-setup.schema.json`](rolit-setup.schema.json) describes it, and [`lific`](lific/rolit-setup.json) is a complete example.

Setup commands run in a sandbox: no network, and writes only to the installer's data directory, `${data.dir}`.

To list yours here, open a pull request adding a folder named after its `id`.
