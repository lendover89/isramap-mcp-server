# IsraMap MCP server

Remote MCP server for **IsraMap** (https://isramap.co.il): building rights, statutory plans and planning limits
for land parcels in Israel, for AI agents and assistants.

This repository holds the public description of the server. The server itself is hosted; there is nothing to
install or run.

- **Endpoint:** `https://mcp.isramap.co.il/mcp`
- **Transport:** Streamable HTTP
- **Authentication:** OAuth 2.1 with PKCE (sign in with an IsraMap account). No API key; leave Client ID and
  Client Secret empty if your client asks for them.
- **MCP Registry name:** `il.co.isramap/isramap`
- **User guide:** https://isramap.co.il/guides/mcp.html
- **Privacy policy:** https://isramap.co.il/privacy.html

## What it does

Ask about a parcel by its block and parcel number (gush / helka) or by address, and the server returns the IsraMap
report for it: the statutory plans that apply to the parcel, the building rights each plan gives, land use,
planning limits and the existing state of the parcel. Reports are read from IsraMap's planning database, which is
built from Israeli public planning sources.

## Tools

| Tool | What it returns |
|---|---|
| `get_parcel_report` | The full report for one parcel (gush / helka): plans, building rights, land use, limits |
| `get_compound_report` | One combined report for a compound of up to 30 parcels |
| `find_parcel_by_address` | The gush / helka for an Israeli street address |
| `get_cell_report` | The report for one plot (תא שטח) of a plan |
| `get_plan_report` | The report for a whole statutory plan |
| `get_report_placement`, `edit_placement` | The building placement study of a report, and edits to it |
| `get_report_mix`, `get_mix_result` | The unit mix study of a report |
| `get_report_economics` | The economic feasibility section of a report |
| `get_cost_profile`, `prepare_cost_profile`, `confirm_cost_profile` | The user's own construction cost settings |
| `get_tabu_orders`, `prepare_tabu_order`, `confirm_tabu_order` | Land registry extract orders; an order is placed only after the user confirms it |

Report tools are read-only. The tools that change something (placement edits, cost profile, registry orders) act
only on the signed-in user's own account and ask for confirmation first.

## Setup

**Claude (claude.ai / desktop):** Customize → Connectors → find IsraMap in the directory, or Add custom connector
with the endpoint above, then Connect and approve in IsraMap.

**Claude Code:**

```bash
claude mcp add --transport http isramap https://mcp.isramap.co.il/mcp
```

Then run `/mcp` and complete the sign-in.

**Codex CLI:**

```bash
codex mcp add isramap --url https://mcp.isramap.co.il/mcp
codex mcp login isramap
```

**VS Code (desktop) / GitHub Copilot** (`.vscode/mcp.json`):

```json
{
  "servers": {
    "isramap": { "type": "http", "url": "https://mcp.isramap.co.il/mcp" }
  }
}
```

Start the server from the MCP view and approve the connection in the IsraMap browser page that opens.

**Any other MCP client:** add a Streamable HTTP server with the endpoint above and start OAuth.

## Usage

After connecting, ask for example:

> Using IsraMap, get the report for gush 6110 helka 31 and summarize the plans and building rights.

> Find the parcel at Dizengoff 50, Tel Aviv, and tell me which plans apply to it.

Reports are in Hebrew, as the source planning documents are. An IsraMap account is required; see
https://isramap.co.il.

## Support

https://isramap.co.il (contact page). Please do not send passwords or sign-in links in support requests.

The information is for initial orientation and does not replace official planning documents or professional
advice.

IsraMap is a product of Lendover B.R 2026 LTD, Israel.
