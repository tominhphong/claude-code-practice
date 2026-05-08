# Parallel Work

> Real engineering rarely happens one task at a time. Worktrees + multi-session let me run independent work without conflict.

---

## The problem with single-branch single-session

Two scenarios that ruin a day:

1. **Mid-feature, urgent fix needed.** Stash, switch branches, fix, switch back, unstash, lose mental context.
2. **Multiple parallel investigations.** Three research threads, all needing fresh context. One session pollutes them all.

Both are filesystem-and-process problems, not Claude problems. The fix is git worktrees.

---

## Git worktrees in 60 seconds

```bash
# Create a separate working directory for a branch
git worktree add ../myproject-feature-x feature-x

# Now I have:
#   ~/Projects/myproject/            (main branch)
#   ~/Projects/myproject-feature-x/  (feature-x branch)
# Both share the same .git repo. No clone needed.

# When done:
git worktree remove ../myproject-feature-x
```

Two independent working directories, one repo, zero stash.

---

## How I structure parallel work

### Pattern 1 — One worktree per feature

For non-trivial features, I open a new worktree and a new Claude Code session in that directory. The session inherits the worktree's project memory, sees only its files, and never accidentally touches the main branch.

### Pattern 2 — Worktree per agent in a multi-agent team

When I run a team of agents (researcher, builder, reviewer), each agent gets its own worktree. File ownership is enforced by directory. No two agents can edit the same file at once because they don't even see each other's files.

### Pattern 3 — Worktree for risky experiments

Before a destructive refactor, a worktree on a throwaway branch lets me test the agent's plan without polluting main. If it works, cherry-pick. If it fails, delete the worktree.

---

## Multi-session orchestration

I commonly run 2-4 Claude Code sessions in parallel. Each session has:

- Its own working directory (worktree or separate repo)
- Its own conversation history
- Its own active skills/agents
- Shared user-level memory

The main coordination point is **the file system**. Sessions write status files; I read them; I instruct the next move.

For more formal coordination, the `team` skill spins up a structured multi-session team with named teammates, file-ownership boundaries, and a chat protocol.

---

## When parallel work hurts

- **Tasks share files.** Two sessions editing the same file = merge conflict. Parallel only works when ownership is clean.
- **The orchestrator is overloaded.** If my brain is the bottleneck, parallel sessions just multiply my context-switching cost. Sometimes serial is faster.
- **The work is exploratory.** Parallel investigations split attention. For "I don't know what I want yet", do one thing at a time.

---

## Synchronizing across devices

I work across 3 machines (workstation, laptop, mini). Worktrees + git push keep state portable, but the truly cross-device synchronization point is a **shared workspace folder** on a NAS:

```
~/Shared Workspace/
├── findings.md      # What I've discovered across devices
├── progress.md      # What I've shipped (with hostname tag per entry)
├── task_plan.md     # What I'm working on
└── brand.md         # Domain-specific conventions
```

Every session reads these on start. Every completed task appends to `progress.md` with a `[hostname]` tag so I know which device shipped what.

This is a small thing that makes a big difference: continuity is the foundation of compounding output.

---

## Cleanup discipline

Worktrees rot if not pruned. I run a weekly check:

```bash
git worktree list                    # See all active worktrees
git worktree prune                   # Remove deleted ones from registry
```

If a worktree has been untouched for 14 days, I close it out: merge, abandon, or formally pause.
