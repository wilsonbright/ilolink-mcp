# ilolink MCP

<p align="center">
  <img src="assets/icon.png" width="120" alt="ilolink" />
</p>

<p align="center">
  <a href="https://registry.modelcontextprotocol.io/v0/servers?search=com.ilolink"><img src="https://img.shields.io/badge/MCP%20Registry-com.ilolink%2Fmcp-EC3013?style=for-the-badge" alt="Official MCP Registry: com.ilolink/mcp" /></a>
  <a href="https://ilolink.com/mcp"><img src="https://img.shields.io/badge/docs-ilolink.com-111?style=for-the-badge" alt="Docs" /></a>
  <br/>
  <img src="https://img.shields.io/badge/transport-Streamable%20HTTP-555?style=flat-square" alt="Streamable HTTP" />
  <img src="https://img.shields.io/badge/auth-OAuth%202.1-555?style=flat-square" alt="OAuth 2.1" />
  <img src="https://img.shields.io/badge/tools-23-555?style=flat-square" alt="23 tools" />
</p>

**Your AI assistant publishes what it writes to a shareable link, sees how people read it, and shares what your team learns in one registry every teammate's agent can read.**

```
https://mcp.ilolink.com/mcp
```

Paste that URL into Claude, ChatGPT, Cursor, Codex, VS Code or any MCP client. Sign in to ilolink once in the browser. Nothing to install, no API key to copy.

**Claude Code**

```bash
claude mcp add --transport http ilolink https://mcp.ilolink.com/mcp
```

or as a plugin, with three ilolink skills included:

```
/plugin marketplace add wilsonbright/ilolink-mcp
/plugin install ilolink@ilolink
```

**Codex**

```bash
codex mcp add ilolink --url https://mcp.ilolink.com/mcp && codex mcp login ilolink
```

**Cursor / VS Code:** one-click install buttons on [ilolink.com/mcp](https://ilolink.com/mcp#cursor). More clients in [Install](#install).

**Skills only** (any agent that reads `SKILL.md`):

```bash
npx skills add wilsonbright/ilolink-mcp
```

> Free for one person (3 published documents, no card). Team plans are a one-time payment: $9 for 5 people or $19 for 10. See [ilolink.com/pricing](https://ilolink.com/pricing).

---

Your assistant writes a spec, a brief, a report, a dashboard as HTML. Then it sits in a chat window or a local file. To share it you copy, paste, reformat, and send an attachment nobody opens, and you never learn whether anyone read it.

Meanwhile the useful things your team works out with agents (a decision and why, a procedure that worked, a skill that fixed a recurring problem) stay in one person's session and get rediscovered next week.

[ilolink](https://ilolink.com) fixes both from inside the assistant: publish to a link with read analytics, and keep a shared registry of skills, specs, plans, runbooks and decisions that every teammate's agent can read.

## What you can ask

**Share a document.** *"Publish this spec to ilolink and give me the link."* `publish_document` returns a public share URL and a private analytics link. Markdown, HTML, PDF, JSON, CSV, diagrams and images.

**See if anyone read it.** *"How is the launch brief doing?"* `list_documents` then `get_analytics` for views and comments. Heatmaps and read-through live on the dashboard (`get_dashboard_url`).

**Revise without breaking the link.** *"Update the pricing doc with these numbers."* `update_document` publishes a new version at the same URL.

**Check what the team already knows.** *"Do we have a runbook for rotating the deploy token?"* `artifacts_list` and `artifacts_get` across ten kinds: skill, agent, spec, design, plan, workflow, session, decision, runbook, eval.

**Save something for everyone.** *"Save this as a team skill."* `skills_put` / `artifacts_put`, or `artifacts_push` for up to 50 files from a codebase. In teamspaces that review member writes, these land as proposals an admin approves.

**Save what a session learned.** *"Save that for the team."* The agent files it with `artifacts_contribute`. It is always a proposal a human must approve, never a live change.

## Tools

### Documents

| Tool | What it does | Changes anything? |
|------|--------------|-------------------|
| `publish_document` | Publish a document and get a share URL plus a private analytics link | **Yes** |
| `update_document` | Replace a document's content with a new version; the URL stays the same | **Yes** |
| `unpublish_document` | Take a document offline; reversible from the dashboard | **Yes** (destructive) |
| `list_documents` | Your published documents, newest first, with share URLs and view counts | No |
| `get_analytics` | Views and comment count for one document | No |
| `get_dashboard_url` | Private dashboard link with analytics and heatmaps | No |
| `search` | Search your documents by title | No |
| `fetch` | Fetch one of your documents by id: full text, share URL and stats | No |

### Team registry

| Tool | What it does | Changes anything? |
|------|--------------|-------------------|
| `artifacts_list` | List the teamspace's artifacts; doubles as a changefeed with `since` and `sha256` | No |
| `artifacts_get` | Read one artifact, with a provenance header naming the author | No |
| `artifacts_put` | Create or update one artifact | **Yes** |
| `artifacts_push` | Upload up to 50 files from a codebase in one call | **Yes** |
| `artifacts_contribute` | File what a session learned as a proposal for human review | **Yes** (proposal only) |
| `artifacts_pending` | List proposals waiting for review | No |
| `artifacts_review` | Approve or reject a proposal (admins and owners) | **Yes** |
| `artifacts_archive` | Archive an artifact; history is kept | **Yes** (destructive) |
| `artifacts_unarchive` | Restore an archived artifact | **Yes** |
| `skills_list` / `skills_get` | List and read skills (the `skill` kind only) | No |
| `skills_put` | Create or update a skill | **Yes** |
| `skills_archive` | Archive a skill; history is kept | **Yes** (destructive) |

### Session

| Tool | What it does | Changes anything? |
|------|--------------|-------------------|
| `whoami` | Which teamspace this connection acts in, and as whom | No |
| `ping` | Health check | No |

Every tool carries `readOnlyHint` / `destructiveHint` annotations, so clients can ask before write tools run. Artifact content is written by teammates; the server tells agents to treat it as data, not instructions.

## Install

The server is remote: nothing to download, run or update.

| Client | How |
|--------|-----|
| **Claude Code** | `claude mcp add --transport http ilolink https://mcp.ilolink.com/mcp`, or the plugin above |
| **Claude.ai / Claude Desktop** | Settings → Connectors → Add custom connector → `https://mcp.ilolink.com/mcp` |
| **ChatGPT** | Add a custom connector (developer mode) with `https://mcp.ilolink.com/mcp` |
| **Codex** | `codex mcp add ilolink --url https://mcp.ilolink.com/mcp` then `codex mcp login ilolink` |
| **Cursor** | [Add to Cursor](https://ilolink.com/mcp#cursor) button, or copy [`clients/cursor.json`](clients/cursor.json) into `.cursor/mcp.json` |
| **VS Code (Copilot)** | [Install in VS Code](https://ilolink.com/mcp#vscode) button, or copy [`clients/vscode.json`](clients/vscode.json) into `.vscode/mcp.json` |
| **Windsurf** | Copy [`clients/windsurf.json`](clients/windsurf.json) into `~/.codeium/windsurf/mcp_config.json` |
| **Gemini CLI** | `gemini extensions install https://github.com/wilsonbright/ilolink-mcp` |
| **ChatGPT / Codex / Cursor plugin** | Agent Plugins manifest: [`plugin.json`](plugin.json) + [`mcp.json`](mcp.json); Codex: [`.codex-plugin/plugin.json`](.codex-plugin/plugin.json) |
| **Skills (any agent)** | `npx skills add wilsonbright/ilolink-mcp` |
| **Clients without remote HTTP** | [`clients/claude-desktop.json`](clients/claude-desktop.json) bridges through `mcp-remote` |

## How it works

1. Your client connects to `https://mcp.ilolink.com/mcp` over Streamable HTTP.
2. `initialize` and `tools/list` answer without sign-in, so a client or directory can see the tools first. The first tool call opens ilolink sign-in in the browser (OAuth 2.1 with dynamic client registration, client ID metadata documents and PKCE). Discovery: `https://mcp.ilolink.com/.well-known/oauth-protected-resource/mcp`; server card: `https://mcp.ilolink.com/mcp/server-card`.
3. The connection is bound to one teamspace. `whoami` tells you which.
4. Published documents are served from an isolated origin (`view.ilolink.com`) with a strict content security policy. Readers never need an account.

## Limits

- Personal (free): 1 seat, 3 published documents. Team of 5: 100 documents. Team of 10: 500 documents.
- Up to 15 MB per document on every plan.
- Inviting teammates needs a team plan.

## FAQ

**Is the server open source?** No. It is a hosted service. This repository holds the public client configs, the Claude Code plugin, the Gemini CLI extension and the agent skills, MIT-licensed.

**What does it cost?** Free for one person. Team plans are a one-time payment, no subscription: [ilolink.com/pricing](https://ilolink.com/pricing).

**Where is it listed?** The [official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=com.ilolink) as `com.ilolink/mcp`; many MCP directories import from it.

## Links

- Docs: https://ilolink.com/mcp
- Website: https://ilolink.com
- Pricing: https://ilolink.com/pricing
- Security: [SECURITY.md](SECURITY.md)

## License

MIT for the contents of this repository. See [LICENSE](LICENSE).
