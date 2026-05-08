# MCP Fleet

> The Model Context Protocol turns Claude Code into a tool-using engineering agent. I run 10+ MCP servers as daily tools.

---

## Why a fleet, not a single MCP

One MCP gives you one tool. Ten well-chosen MCPs let the agent traverse a real engineering workflow without leaving the CLI:

- Read a Vercel deploy log
- Query a Supabase database
- Inspect a GitHub PR
- Search the web with citations
- Render a Mermaid diagram
- Drive a browser to a live site
- Read clipboard, control native macOS apps

Each MCP is a deliberate choice, not collected like Pokémon. Adding an MCP costs context tokens forever — every tool definition is loaded into the system prompt.

---

## My current daily-driver fleet

| MCP | Use case | Frequency |
|---|---|---|
| **GitHub** | Search code, list PRs, manage issues, push files | Daily |
| **Vercel** | Deploy, list deployments, read build logs, manage envs | Daily |
| **Cloudflare** | Workers, D1, R2, KV, Hyperdrive | Weekly |
| **Supabase** | Query DBs, apply migrations, inspect schemas | Daily |
| **Perplexity** | Web search with citations + reasoning models | Daily |
| **Desktop Commander** | File system + process control | Daily |
| **Claude Preview** | Local browser preview with screenshots | Weekly |
| **Computer Use** | Native macOS app control | Occasional |
| **Claude in Chrome** | Browser automation that respects auth state | Weekly |
| **Read & Send iMessage** | Cross-device messaging from agent | Occasional |
| **Scheduled Tasks** | Cron-like recurring agent runs | Weekly |

Plus several domain-specific ones (CMS, social-media schedulers, etc.) loaded only when working in their domain.

---

## How I evaluate an MCP

A new MCP earns a slot only if it answers **yes** to all four:

1. Does it solve a problem I hit ≥ weekly?
2. Is the tool surface small (≤ 20 tools)?
3. Does it have stable auth that survives a restart?
4. Would I miss it if it broke tomorrow?

If any answer is "no", I skip it — or load it on demand only.

---

## Loading strategy

Not every MCP needs to be loaded at session start. Two patterns:

### Always-loaded (the daily fleet)
GitHub, Vercel, Perplexity, Desktop Commander, Supabase. These pay rent every session.

### On-demand (deferred)
Computer Use, Chrome MCP, Cloudflare. Loaded via tool search when the task calls for them.

The deferred-tools pattern is critical — it lets me keep the active surface tight without losing reach.

---

## Auth & secrets

- **Never** put secrets in `~/.claude.json` or any committed file.
- Use OS keychain or a dedicated secrets manager (Docker MCP keychain, 1Password, etc.).
- Rotate any secret an agent has touched if you suspect compromise.

---

## Anti-patterns I avoid

- **The everything fleet.** Adding MCPs "in case I need them" balloons the system prompt and slows every turn.
- **Tool name collisions.** Two MCPs both expose `query()` — I rename or scope so the agent never has to guess.
- **Stateful tools without idempotency.** A tool that double-bills if called twice is a footgun. Wrap or replace.
- **MCPs that need a UI to authenticate.** They break unattended runs. Prefer headless OAuth or API keys.

---

## Adding a new MCP — checklist

1. Read the server's full tool list. Reject if >30 tools or vague descriptions.
2. Test the auth flow on a throwaway account first.
3. Add to user config; restart Claude Code.
4. Run 3 representative queries; confirm latency and correctness.
5. Document the use case in this fleet table.
6. After 1 week of light use, decide: promote to always-loaded, demote to deferred, or remove.
