# NexiFuse Delegation

A MosAIc Companion add-on that lets anyone delegate a companion behind
[NexiFuse](https://github.com/nexifuse/nexifuse-sdk) - the receipt layer for
provable, PHI-blind compliance.

The add-on is the front door, not the engine. Every consent decision and every
receipt comes from the `nexifuse` MCP server (`@nexifuse/mcp`), which is a thin
adapter over `@nexifuse/sdk`. Nothing about compliance is re-implemented in this
page, and no record bytes ever pass through it.

## What it does

1. **Delegate.** Pick one of your MosAIc companions, scope a record (subject
   NXID, draw ID, FHIR resource types, purpose), and open a gated access.
   Consent is checked first; deny-all is the default. The result is a record
   *handle* (content stays on the Hub) plus an Attestation that proves the
   access was authenticated, consented, minimized and logged.
2. **Attest the work.** When the companion derives something (a summary, a risk
   score, a recommendation), bind the claim to a commitment of its exact inputs
   without revealing them. Paste the inputs and the page computes the SHA-256
   locally, or paste a keyed commitment (`kc:`) from your operator.
3. **Verify.** Paste any attestation and get the structured verdict back -
   shape, signature, log inclusion, consent, scope, freshness, policy - with
   every check's pass/fail and reason. Deterministic and offline.

Receipts are kept in the add-on's own data directory and can be re-verified at
any time. A "Copy brief" button produces the delegation contract you hand to
the companion, so the agent knows to go through NexiFuse rather than around it.

## Requirements

- MosAIc Companion `0.1.13` or later
- Node.js 22 or later (for the MCP server)
- `@nexifuse/mcp` installed and connected in MosAIc
- A NexiFuse workspace (the developer preview runs locally with synthetic data)

## Install

```bash
npm install -g @nexifuse/mcp @nexifuse/cli
nxf demo          # seeds a local workspace at ~/.nexifuse with synthetic data
```

Then add the server in MosAIc under **Configuration -> MCP**:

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

Connect it, then load this add-on through **Configuration -> Addons -> Dev
corner -> Load unpacked addon...** (packaged builds need `MOSAIC_ADDON_DEV=1`).
The connection strip at the top of the tab turns green when the four NexiFuse
tools are visible.

See [docs/SETUP.md](docs/SETUP.md) for the long version, including what each
tool returns.

## Permissions

| Permission    | Why                                                        |
| ------------- | ---------------------------------------------------------- |
| `agents:read` | List companions to delegate to. Read-only, no credentials. |
| `mcp:read`    | Discover the NexiFuse MCP server and its tools.             |
| `mcp:call`    | Call `check_consent`, `request_access`, `attest_action`, `verify`. |

No wallet, no Vault, no main-process code. The add-on cannot sign, spend, or
read record content.

## Project layout

```
manifest.json          add-on identity, tab, permissions
renderer/
  index.html           the page
  styles.css           themed with MosAIc's CSS variables
  app.js               addonAPI bridge, MCP calls, receipts, local SHA-256
docs/SETUP.md          MCP + workspace setup
LICENSE                Apache-2.0
```

There is no build step and no `package.json` - the page is plain HTML, CSS and
JavaScript, readable in the submitted files.

## Development

The add-on is a directory; MosAIc loads it as-is. After editing `renderer/`,
use the refresh button in the top bar (or the Reload button on the add-on's card
in the Installed list). Adding a *permission* requires a full reinstall, because
the grant is fixed at install time.

## Limits

Developer preview: the NexiFuse MCP server runs locally with synthetic data and
a production Hub connection is not implemented in this release. Do not point it
at real patient data. A passing verification shows the receipt is internally
consistent; trust in the issuer still comes from the DID resolver and issuer
list you supply. See the
[NexiFuse README](https://github.com/nexifuse/nexifuse-sdk#readme) for the full
account.

## Built with

This add-on is a collaboration with the NexiFuse team. The upstream SDK, CLI,
MCP server and agent skill stay upstream - this project consumes them and never
forks their logic. Licensed under Apache-2.0.
