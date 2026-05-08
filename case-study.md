# Case Study — Real Estate Email Automation

> One real workflow showing how all 7 layers compose into shipped output.
> Sanitized — no customer data, but the methodology is exactly how I built the production system.

---

## The problem

Realtors lose deals from slow email response. Manual triage of 50-200 inbound leads/day takes 2-3 hours and still misses hot leads.

**Goal:** an AI agent that reads email, classifies leads, drafts replies, and pushes Telegram approval queues — deployable per customer in 15-20 minutes.

---

## Mapping the 7 layers to this build

### Layer 1 — Memory (user + project)

User memory (`~/.claude/CLAUDE.md`) already carried my identity, default conventions (kebab-case, conventional commits, file-size limits), and the lazy-load map pointing to brand voice + compliance docs. Project memory (`<project>/CLAUDE.md`) anchored the tech stack (Python 3.11, Postgres 17 + pgvector, IMAP, SMTP, Telegram), critical paths (`customer.yaml.example`, `scripts/deploy-customer.py`, `migrations/`), and naming patterns (`customer_<slug>.yaml`).

The agent never had to be re-told any of this. It was already context.

### Layer 2 — Rules

Global rules (`~/.claude/rules/core.md`, `development-rules.md`) enforced: no fake data or mocks, run compile/typecheck after edits, conventional commits without AI references, work-context paths over CWD when subagents touched another project. These are constitution-level — they applied to every agent spawned during the build.

### Layer 3 — Skills catalog

Skills carried repeated workflow knowledge so I never re-explained:

- `/cook` re-grounded the agent against current state before each phase
- `/find-skills database` surfaced the `databases` skill, suggesting correct Postgres migration patterns
- `/ck:plan` produced the seven phase files with consistent structure
- `/ship` later packaged the repo for public release

### Layer 4 — Specialized agents

The `planner` agent designed 7 phases from a 5-line task description:

```
phase-01-customer-yaml-schema.md
phase-02-mustache-rendering.md
phase-03-postgres-migrations.md
phase-04-imap-poller.md
phase-05-claude-classification.md
phase-06-telegram-bot-buttons.md
phase-07-launchd-service.md
```

Three `researcher` agents ran in parallel — Telegram approval-button patterns, pgvector latency for short emails, launchd retry semantics on macOS. The `fullstack-developer` built each phase sequentially. The `code-reviewer` caught a race condition in the IMAP poller, a missing index on `lead_classifications`, and a Telegram callback that didn't handle button-spam. The `tester` built and ran smoke tests covering Postgres reachability, IMAP/SMTP auth, Telegram webhook, and Claude CLI live. The `git-manager` committed clean history (conventional commits, scoped per phase, no force-pushes). The `docs-manager` later split the README into a recruiter-friendly version and an `OPERATOR.md` deployment manual.

Every agent handed off through files, not chat. No context bleed.

### Layer 5 — MCP fleet

I never opened a browser tab during this work. Everything happened in Claude Code:

- **GitHub MCP** — created the repo, pushed code, opened issues
- **Supabase MCP** — tested the Postgres schema before writing migrations
- **Vercel MCP** — deployed the marketing landing page in parallel with the backend build
- **Perplexity MCP** — verified Telegram Bot API behavior the agent wasn't sure about

### Layer 6 — Hooks

- `dev-rules-reminder` injected dev rules at session start so the agent always re-read them on a new prompt
- `descriptive-name` nudged kebab-case for new Python files
- `post-edit-simplify-reminder` suggested `code-simplifier` after a 200-line edit
- `cook-after-plan-reminder` reminded me to invoke `/cook` after the planner finished
- `privacy-block` ensured no customer config field was ever sent to a non-allowlisted destination

I didn't have to remember any of these — they fired automatically.

### Layer 7 — Parallel work

The build spanned multiple days, sometimes interrupted mid-phase. Continuity came from a CK skill that wrote in-flight state at session end and read it at session start (no hook required — domain logic lives in skills, see [`hooks.md`](./hooks.md) for the skill-vs-hook split). When I needed to test a risky migration without polluting the main branch, a throwaway worktree on a feature branch let me try, fail, and delete without consequence.

---

## Result

- **15-20 minute deploy** per new customer
- **Production-quality** error handling and rollback
- **240-line operator playbook** documented separately
- **Sanitized public README** explaining the system without leaking customer data

The system works because every layer pulled its weight. No single layer was magic — they composed.

---

## What this looks like in practice

If you watched my screen, most of the time you would see:

1. Me typing 1-2 sentences to Claude Code
2. The agent reading files, asking sub-agents for help, writing code
3. Hooks firing in the background, nudging conventions
4. Skills loading workflows I'd already encoded
5. Files appearing in the repo, committed cleanly

Very little of it looks like "chatting with an AI." It looks like supervising a competent team that has read every internal doc.

---

## Reproducing this

Every layer is documented:

- Layer 1 Memory → [`memory.md`](./memory.md)
- Layer 2 Rules → covered briefly in [`memory.md`](./memory.md)
- Layer 3 Skills → [`skills.md`](./skills.md)
- Layer 4 Agents → [`agents.md`](./agents.md)
- Layer 5 MCP → [`mcp.md`](./mcp.md)
- Layer 6 Hooks → [`hooks.md`](./hooks.md)
- Layer 7 Parallel → [`parallel.md`](./parallel.md)

The only proprietary piece is the **customer.yaml** schema and the production deploy. Methodology travels.
