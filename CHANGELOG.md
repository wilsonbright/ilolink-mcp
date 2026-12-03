# Changelog

## 1.0.2 (2026-12-03)

- Skills `ilolink-contribute` and `ilolink-skill-registry` now offer to save team knowledge and file only after the user agrees, matching the server's instructions.
- Added `.cursor-plugin/plugin.json`.

## 1.0.1 (2026-12-03)

- The server answers `initialize` and `tools/list` without sign-in; every tool call still requires it (lazy authentication). Each tool declares `securitySchemes: oauth2` for ChatGPT.
- Server card at `https://mcp.ilolink.com/mcp/server-card` (SEP-2127), listed in `https://ilolink.com/.well-known/ai-catalog.json`.
- Server instructions no longer tell agents to act without being asked; `artifacts_contribute` is offered, not filed unprompted.
- Added Agent Plugins manifests (`plugin.json`, `mcp.json`), a Codex manifest (`.codex-plugin/plugin.json`) and `AGENTS.md`.

## 1.0.0 (2026-12-01)

- First public listing of the hosted ilolink MCP server at `https://mcp.ilolink.com/mcp`.
- 23 tools for publishing documents and for the team artifact registry (skills, agents, specs, designs, plans, workflows, sessions, decisions, runbooks, evals).
- Client configs, Claude Code plugin, Gemini CLI extension and three agent skills.
