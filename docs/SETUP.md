# Setup

The add-on has no engine of its own. It drives the `nexifuse` MCP server, so
that server has to be installed, seeded with a workspace, and connected in
MosAIc before anything on the page works.

## 1. Node and the NexiFuse packages

Node.js 22 or later is required by `@nexifuse/mcp`.

```bash
npm install -g @nexifuse/mcp @nexifuse/cli
nxf selftest     # exit 0 = the engine is healthy
```

## 2. Seed a workspace

The MCP server reads and writes a local workspace directory - identities,
records, grants, the hash-chained log and saved attestations. `NEXIFUSE_HOME`
selects it; it defaults to `~/.nexifuse`.

```bash
nxf demo
```

`nxf demo` seeds a patient, an agent, a synthetic record and a grant, which is
enough to exercise every button in the add-on. The workspace is a developer
preview: synthetic data only, no production Hub connection.

Useful commands while testing:

```bash
nxf whoami
nxf audit tail
nxf reviewers          # who may sign approvals for high-risk actions
```

## 3. Register the MCP server in MosAIc

**Configuration -> MCP -> add server** (the exact wording depends on the
build), and point it at `nexifuse-mcp`:

```json
{
  "mcpServers": {
    "nexifuse": {
      "command": "nexifuse-mcp",
      "env": { "NEXIFUSE_HOME": "/home/you/.nexifuse" }
    }
  }
}
```

If `nexifuse-mcp` is not on the PATH MosAIc sees, use the absolute path
(`which nexifuse-mcp`) as the command. Connect the server.

## 4. Load the add-on

**Configuration -> Addons -> Dev corner -> Load unpacked addon...** and select
this directory (the one containing `manifest.json`).

Packaged builds refuse dev installs unless the app is started with
`MOSAIC_ADDON_DEV=1` in its environment:

```bash
MOSAIC_ADDON_DEV=1 /path/to/MosAIc-Companion.AppImage
```

The add-on declares `agents:read`, `mcp:read` and `mcp:call`. A dev install
grants what the manifest declares without a consent dialog; a catalogue
install shows the user the usual consent prompt.

## 5. Check the connection

Open the NexiFuse tab. The strip at the top should read **NexiFuse connected**
and name the server. If it does not, the server is either not connected in
MosAIc or does not expose the four `nexifuse.*` tools - the page detects the
server by its tools, not by its name.

## What each tool does

| Tool | What the add-on uses it for |
| --- | --- |
| `nexifuse.check_consent` | Read-only pre-flight. Returns `{allowed, reasons}` and mints nothing. |
| `nexifuse.request_access` | Opens the gated access. Returns a record handle and an Attestation. Fails closed. |
| `nexifuse.attest_action` | Binds a derived action to an inputs commitment (`kc:...` or `sha256:...`). |
| `nexifuse.verify` | Re-runs the full offline verification and returns the structured verdict. |

## Troubleshooting

- **"NexiFuse MCP server is not connected"** - the server is missing from
  MosAIc's MCP list, is not connected, or has no `nexifuse.verify` tool.
- **A tool call is denied** - `check_consent` said no, the scope was wider than
  the grant, the record is unknown to this workspace, or the workspace identity
  lacks the role. The reason is in the returned text; the add-on shows it in
  the toast.
- **Verification fails on `consent` or `log-inclusion`** - the attestation was
  issued by a different workspace than the one the MCP server is pointed at.
  Point `NEXIFUSE_HOME` at the issuing workspace, or verify in that one.
- **`PERMISSION_DENIED`** - the manifest does not declare the method's
  permission. Adding a permission needs a full add-on reinstall.
