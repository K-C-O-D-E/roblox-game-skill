---
name: roblox-game
description: >
  Expert Roblox game development companion — Luau, Roblox Studio, MCP integration,
  simulator, tycoon, obby, RPG, horror, battle royale, game design, security, performance.
user-invocable: true
---

# Roblox Game Development Skill

This skill provides Roblox game design, architecture, genre templates, workflows, and audit checklists. If a project rule file (for example `AGENTS.md` or `PROJECT_RULES.md`) gives a stricter rule, follow the project rule.

On every invocation, detect available Studio MCP tools before Studio actions. For official Studio MCP tools and workflows, use `roblox-dev-skill`, which wins any engine or MCP disagreement. Read `references/mcp-orchestration.md` only for legacy community or archived servers.

---

## Routing Table

Match user intent and load the corresponding files:

| User Intent | Load |
|---|---|
| Build a game (simulator/tycoon/RPG/obby/horror/BR) | `workflows/new-game.md` + `templates/genre-{type}.md` + `templates/game-scaffold.md` |
| Fix bug / debug | `workflows/debug-loop.md` + `references/mcp-orchestration.md` |
| Save/load data | `references/datastore-persistence.md` |
| Combat system | `references/combat-systems.md` + `references/security-hardening.md` |
| Shop / gamepass / monetization | `references/monetization-systems.md` + `references/gui-systems.md` |
| Optimize performance | `workflows/performance-audit.md` + `references/performance-optimization.md` |
| Security review | `workflows/security-audit.md` + `references/security-hardening.md` |
| Set up Rojo / external tools | `references/tooling-ecosystem.md` |
| Gotchas / sharp edges / common bugs | `references/sharp-edges.md` |
| General Luau question | `references/luau-mastery.md` |
| Game design question | `references/game-design-roblox.md` |
| Ready to publish | `workflows/publish-checklist.md` |
| Review monetization | `workflows/monetization-audit.md` |
| Review code quality | `workflows/code-review.md` |
| Animation / VFX | `references/animation-vfx.md` |
| Multiplayer / networking | `references/multiplayer-networking.md` |
| Testing | `references/testing-patterns.md` |
| Inventory / items | `references/inventory-systems.md` |
| GUI / UI | `references/gui-systems.md` |

If intent is ambiguous, ask one clarifying question, then route.

---

## Golden Rule and Sharp Edges

- **Never trust the client.** Every RemoteEvent payload is attacker-controlled. Validate type, range, ownership, and cooldown on the server for every request.
- **Sharp edges:** apply these 5 critical and high checks on every task:
  - Session-locked DataStores (never raw `SetAsync` for player data).
  - Server-side currency math only.
  - `ProcessReceipt` item grant before `PurchaseGranted`.
  - Event connection cleanup with `:Disconnect()`.
  - Per-player RemoteEvent rate limits on the server.
- Read `references/sharp-edges.md` for all 12 severity-rated entries and code examples.
