# Installer templates

| Template | Use it when your release is |
|---|---|
| [`mcp-binary`](mcp-binary/rolit-setup.json) | one executable file per platform |
| [`mcp-archive`](mcp-archive/rolit-setup.json) | a `.tar.gz` or `.zip` containing the executable |

Both assume your program serves MCP over stdio. Services that must keep running in the background are not supported yet.

## Fill it in

Copy a template's `rolit-setup.json` into your own folder or repository, then replace:

| Field | Put |
|---|---|
| `id` | Lowercase letters, digits and `-`. Also set `bind.mcp.name` to it |
| `version`, `title`, `license`, `publisher` | Your release's details, shown to the user before installing |
| `artifacts.*.url` | The https download for each platform. Delete platforms you don't ship |
| `artifacts.*.sha256`, `size` | Of that exact file (commands below) |
| `hosts` | Every host in your URLs and their redirects. The template's three cover GitHub releases |
| `member` (archive only) | The executable's file name inside the archive, without `.exe` |
| `steps[].args`, `creates` | Your setup command, and the file it creates. Delete the `run` step if you need none |
| `bind.mcp.args` | The arguments that start your MCP server |
| `bind.mcp.tools.allow` | Your tool names to switch on. Delete `tools` to offer all of them |

Get the digest and size:

```bash
shasum -a 256 my-app-macos-aarch64     # Linux: sha256sum
wc -c < my-app-macos-aarch64
```

The all-zero digests in the templates are placeholders. They pass validation but every download will be refused until you replace them.

## Add a web UI (optional)

```json
"ui": { "port": 8080, "args": ["serve", "--host", "127.0.0.1", "--port", "${port}"] }
```

Users start it with `/setup open my-app` and stop it with `/setup stop my-app`. It must listen on `127.0.0.1` only.

## Try it

```bash
rolit setup validate ./my-installer
rolit setup add ./my-installer
rolit setup my-app
```

## Publish it

Push your folder to a public GitHub repository. Anyone can then run:

```text
/setup add owner/repo/folder@v1.0.0
```

Tell people to use a tag, so a later change to your branch doesn't change what they get.

## Things that will catch you out

- Setup commands have **no network** and can write only to `${data.dir}`.
- Setup commands must be safe to run again.
- Arguments are passed as written. There is no shell, so no pipes, `&&` or `~`.
- Checks run real commands. Make sure each one works with no extra required flags.
- Your MCP server runs with the user's access after installation.
