# Specialized Agents & Orchestration

> 15 role-typed sub-agents, each with its own prompt, tool budget, and handoff protocol.
> Agents are not generic — they are role specialists called for specific work.

---

## Why role-typed agents

A single "do everything" agent has three problems:

1. **Context bleed** — research findings pollute implementation reasoning.
2. **Wrong tool budget** — researchers need web search; coders need file edits. Mixing wastes context.
3. **No specialization** — a code reviewer thinks differently than a planner. Same prompt = same biases.

Specialized agents solve all three. Each agent has a focused role, a tailored tool set, and clear input/output contracts.

---

## My agent roster

| Agent | Role | Primary tools | Output |
|---|---|---|---|
| **planner** | Plan architecture before implementation | Read, Web search | `plans/<phase>.md` files |
| **researcher** | Investigate technical questions | Web search, web fetch | Research report `.md` |
| **brainstormer** | Debate trade-offs, brutal honesty | Read, web | Trade-off report `.md` |
| **fullstack-developer** | Execute implementation phases | Edit, Write, Bash | Working code |
| **code-reviewer** | Review with adversarial rigor | Read, Grep, Bash | Review report `.md` |
| **code-simplifier** | Reduce code without changing behavior | Edit, MultiEdit | Diff |
| **tester** | Run + fix tests, coverage analysis | Bash, Edit | Test report |
| **debugger** | Root-cause analysis before fixes | Bash, Read, Grep | Diagnosis `.md` |
| **docs-manager** | Keep docs synced with code | Edit, Write | Updated `docs/` |
| **git-manager** | Stage, commit, push with conventions | Bash | Clean commits |
| **journal-writer** | Capture significant difficulties + reflections | Write | Journal entry |
| **mcp-manager** | MCP discovery + filtering | Bash | MCP config |
| **project-manager** | Track progress, update plans | Read, Edit | Status report |
| **ui-ux-designer** | Design interfaces with research | Web, Edit | Design + code |
| **scout (Explore)** | Fast read-only code search | Glob, Grep, Read | Findings |

---

## Orchestration patterns

### Pattern 1 — Sequential chain (feature implementation)

```
planner → researcher (×N parallel) → fullstack-developer → tester → code-reviewer → docs-manager → git-manager
```

Each agent fully completes before the next starts. Outputs flow as files, not chat history. The main session orchestrates; agents do focused work.

### Pattern 2 — Parallel fan-out (research)

```
                    ┌→ researcher (auth)
planner ─→ scout ─→ ├→ researcher (database)
                    └→ researcher (UI)
                                └→ planner (synthesize)
```

When multiple investigation threads are independent, spawn researchers in parallel. The planner consolidates.

### Pattern 3 — Adversarial review

```
fullstack-developer → code-reviewer → fullstack-developer → tester → code-reviewer
```

Two passes through the reviewer. First pass catches obvious issues; second pass after tests catches integration problems.

### Pattern 4 — Debug loop

```
debugger (find root cause) → fullstack-developer (fix) → tester (verify) → debugger (re-verify if fail)
```

Never let the implementer also be the debugger — bias confirmation kills accuracy.

---

## Handoff protocol

Agents communicate **through files**, not chat. Each agent returns:

```
Status: DONE | DONE_WITH_CONCERNS | BLOCKED | NEEDS_CONTEXT
Summary: [1-2 sentences]
Files created/modified: [paths]
Concerns: [if applicable]
```

The orchestrator reads the files; the next agent reads the same files. No context bleed, no telephone game.

---

## Context isolation rules

When spawning an agent, I never pass full session history. The prompt contains only:

1. **Task** — what to do, in 1-3 sentences
2. **Files to read** — explicit paths, not "look at the codebase"
3. **Files to modify** — explicit paths, not "find the right file"
4. **Acceptance criteria** — how the agent knows it's done
5. **Constraints** — anything off-limits

This keeps agents fast and prevents the "I'll fix everything I notice" anti-pattern.

---

## When NOT to spawn an agent

- The task takes less than 5 tool calls — just do it inline.
- The task needs the conversation's nuance — agents don't have context.
- I'm in exploratory mode and don't know what I want yet — agents need a clear goal.

The default is **inline**. Agents are for predictable, well-scoped, parallelizable work.
