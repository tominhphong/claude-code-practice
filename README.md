# Claude Code Practice

> How I operate Claude Code as a daily-driver engineering tool — not a chat sidebar.
> Methodology, conventions, and patterns from running production AI workflows for real-estate operations.

By **[Phong To](https://tominhphong.com)** — AI Workflow Engineer · DFW, Texas

![Claude Code](https://img.shields.io/badge/Claude_Code-CLI_daily_driver-D97757)
![Skills](https://img.shields.io/badge/Custom_skills-86-38BDF8)
![Agents](https://img.shields.io/badge/Specialized_agents-15-A855F7)
![MCP](https://img.shields.io/badge/MCP_servers-10%2B-22C55E)

---

## Why this repo exists

Most "AI users" mean **chatting in a tab**. That ceiling is low — chat amnesia, no tooling integration, no reproducibility, no orchestration.

This repo documents the practice I've built running Claude Code as the primary interface for real engineering work: shipping production systems, coordinating multi-step work, and keeping context across sessions and projects.

The goal: **show methodology, not magic**. Anyone can replicate this — it's mostly conventions + a few small files in `~/.claude/`.

---

## The system at a glance

```mermaid
flowchart TB
    subgraph LAYERS [Operating Layers]
        direction TB
        L1[1. Memory<br/>user · project · session · agent]
        L2[2. Rules<br/>core.md · development-rules.md]
        L3[3. Skills catalog<br/>86 reusable workflows]
        L4[4. Specialized agents<br/>15 role-typed sub-agents]
        L5[5. MCP fleet<br/>10+ external integrations]
        L6[6. Hooks<br/>automated reminders + guardrails]
        L7[7. Parallel work<br/>git worktrees · multi-session]
    end

    USER[Operator<br/>= me] --> CLI[Claude Code CLI]
    CLI --> LAYERS
    LAYERS --> SHIP[🚢 Production output]
```

Each layer is documented in its own file. Read in any order — they're independent except where noted.

---

## Layer guides

| # | Layer | File | What it covers |
|---|---|---|---|
| 1 | Memory architecture | [`memory.md`](./memory.md) | User / project / session / agent memory hierarchy |
| 2 | MCP fleet | [`mcp.md`](./mcp.md) | The 10+ MCP servers I run as daily tools |
| 3 | Specialized agents | [`agents.md`](./agents.md) | 15 role-typed agents and how I chain them |
| 4 | Skills catalog | [`skills.md`](./skills.md) | 86 skills organized by domain |
| 5 | Hooks & automation | [`hooks.md`](./hooks.md) | Pre/post-tool hooks that enforce conventions |
| 6 | Parallel work | [`parallel.md`](./parallel.md) | Git worktrees + multi-session orchestration |
| 7 | Case study | [`case-study.md`](./case-study.md) | One real workflow end-to-end |

---

## Core principles

1. **Artifacts > philosophy.** Every methodology decision must produce a checkable artifact (a skill file, a memory entry, a hook, a commit).
2. **Conventions over context.** Memory + rules carry conventions so I don't re-explain my preferences each session.
3. **Sub-agents are role-typed, not generic.** A "researcher" agent and a "reviewer" agent have different prompts, tools, and limits — and they hand off via files, not chat.
4. **Skills are reusable.** If I do something twice, the third time becomes a skill. 86 skills today; the catalog grows weekly.
5. **Hooks enforce the loop.** Reminders, guardrails, and post-edit checks live in hooks so the practice survives my forgetfulness.
6. **One worktree per concern.** Parallel work needs filesystem isolation, not just branch isolation.
7. **Source of truth lives in markdown.** Memory, rules, skills, and case studies are all `.md` files in version control or `~/.claude/`. No black boxes.

---

## What this is NOT

- ❌ A Claude Code tutorial — read [official docs](https://docs.claude.com/en/docs/claude-code) for that.
- ❌ A list of prompts — prompts without tooling are just chat with extra steps.
- ❌ Proprietary work or customer data — every example here is sanitized or generic.
- ❌ A finished system — methodology evolves; expect frequent updates.

---

## License

MIT — copy, adapt, share. If something here saves you time, [let me know](mailto:phongrealtortx@gmail.com) — I want to know what landed.

---

Built with [Claude Code](https://claude.com/claude-code) by [Phong To](https://tominhphong.com).
