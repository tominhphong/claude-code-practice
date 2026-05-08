# Case Study — Real Estate Email Automation

> One real workflow showing how every layer composes into shipped output.
> Sanitized — no customer data, but the methodology is exactly how I built the production system.

---

## The problem

Realtors lose deals from slow email response. Manual triage of 50-200 inbound leads/day takes 2-3 hours and still misses hot leads.

**Goal:** an AI agent that reads email, classifies leads, drafts replies, and pushes Telegram approval queues — deployable per customer in 15-20 minutes.

---

## Layer-by-layer execution

### 1. User memory primed the agent

`~/.claude/CLAUDE.md` already contained:

- Identity (DFW-based AI Workflow Engineer building real-estate tools)
- Default conventions (kebab-case, conventional commits, code <200 lines per file)
- Lazy-load map pointing to brand voice + compliance docs

The agent didn't need to be told any of this — it was already context.

### 2. Project memory anchored the work

In the project's `CLAUDE.md`:

- Tech stack: Python 3.11, Postgres 17 + pgvector, IMAP, SMTP, Telegram bot
- Critical paths: `customer.yaml.example`, `scripts/deploy-customer.py`, `migrations/`
- Naming: customer configs use `customer_<slug>.yaml` pattern

The agent wrote new files matching these conventions automatically.

### 3. The `planner` agent designed phases

I invoked the planner with a 5-line task description. It returned a plan with 7 phases:

```
phase-01-customer-yaml-schema.md
phase-02-mustache-rendering.md
phase-03-postgres-migrations.md
phase-04-imap-poller.md
phase-05-claude-classification.md
phase-06-telegram-bot-buttons.md
phase-07-launchd-service.md
```

Each phase had context links, deliverables, step-by-step checklist, definition of done.

### 4. Researchers ran in parallel

I spawned three researcher agents simultaneously:

- One investigating Telegram Bot API approval-button patterns
- One investigating pgvector semantic-search performance for short emails
- One investigating launchd retry semantics on macOS

Each returned a focused report. The planner consolidated the findings into Phase 04-07 details.

### 5. The `fullstack-developer` agent built phases sequentially

For each phase, the developer agent:

- Read the phase file
- Read the relevant existing source files
- Wrote the new code
- Returned a status with files modified

I never re-explained the project context. The agent already had it.

### 6. Skills handled repeated workflows

- `/cook` ran before each phase implementation (skill that re-grounds the agent against current state)
- `/find-skills database` surfaced the `databases` skill, which suggested correct migration patterns
- `/ck:plan` was the original planner skill that produced the phase files
- `/ship` packaged the eventual repo for public release

Each skill contained the workflow knowledge so I didn't have to re-explain it.

### 7. The MCP fleet kept me in the CLI

- **GitHub MCP** — created the repo, pushed code, opened issues
- **Supabase MCP** — tested the Postgres schema before writing migrations
- **Vercel MCP** — deployed the marketing landing page in parallel
- **Perplexity MCP** — verified Telegram Bot API behavior I wasn't sure about

I never opened a browser tab during this work. Everything happened in Claude Code.

### 8. Hooks enforced quality

- `dev-rules-reminder` injected the dev rules at session start
- `descriptive-name` nudged kebab-case for new Python files
- `post-edit-simplify-reminder` suggested running `code-simplifier` after a 200-line edit
- `cook-after-plan-reminder` reminded me to invoke `/cook` after the planner finished

I didn't have to remember any of these — they fired automatically.

### 9. The `code-reviewer` agent caught what I missed

After implementation, the reviewer found:

- A race condition in the IMAP poller (two pollers could double-process)
- A missing index on the `lead_classifications` table
- A Telegram callback that didn't handle button-spam gracefully

I fixed each in a follow-up phase. Without an adversarial reviewer agent, these ship to production.

### 10. The `tester` agent ran end-to-end smoke tests

Smoke tests covered: Postgres reachable, IMAP auth, SMTP relay, Telegram webhook, Claude CLI live. Each ran as part of the deploy script. The tester agent built these and verified they fail correctly when misconfigured.

### 11. The `git-manager` agent committed clean history

Conventional commits, scoped per phase, no AI references in messages, no force-pushes. Lint ran before commit; tests ran before push.

### 12. The `docs-manager` agent kept the README aligned

Once the system worked, the docs-manager rewrote the README for the recruiter audience and preserved the operator manual as `OPERATOR.md`. Both files reflected the actual code.

### 13. Session state survived breaks

I worked on this across multiple days, sometimes interrupted mid-phase. Each `SessionEnd` hook wrote the in-flight state. Each `SessionStart` read it. I never lost a thread.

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

Every layer in this case study is available to anyone:

- Memory architecture → see [`memory.md`](./memory.md)
- MCP fleet → see [`mcp.md`](./mcp.md)
- Specialized agents → see [`agents.md`](./agents.md)
- Skill catalog → see [`skills.md`](./skills.md)
- Hooks → see [`hooks.md`](./hooks.md)
- Worktrees + multi-session → see [`parallel.md`](./parallel.md)

The only proprietary piece is the **customer.yaml** schema and the production deploy. Methodology travels.
