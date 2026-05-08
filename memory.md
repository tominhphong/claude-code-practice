# Memory Architecture

> Four-tier memory hierarchy. Without this, every session starts from zero.

---

## The hierarchy

```
1. User memory      ~/.claude/CLAUDE.md           applies to ALL projects
2. Project memory   <project>/CLAUDE.md            applies to one project
3. Session state    <project>/.claude/session.md   resumes mid-thread context
4. Agent memory     <agent>.memory.md              persistent per-agent learning
```

Each tier has a different write cadence and a different audience.

---

## Tier 1 — User memory (`~/.claude/CLAUDE.md`)

**Audience:** every Claude Code session I run, in any project.

**Contents:**
- Identity (name, location, work-auth, contact)
- Default conventions (file naming, commit style, language preferences)
- Always-on safety rails (ops I never do without explicit approval)
- Lazy-load map (where to find domain-specific rules when I need them)

**Write cadence:** monthly at most. This is the constitution — change carefully.

**Example skeleton:**

```markdown
# CLAUDE.md — Personal master, minimal

## 1. Session startup
- Read findings.md / progress.md before any task.
- Run `/find-skills <keyword>` before EVERY task.

## 2. Safety rails (DO NOT do without explicit approval)
- git push --force, git reset --hard, git clean -f
- Skip hooks (--no-verify)
- Install new MCP servers
- Financial actions on my behalf

## 3. Lazy-load map
| Need | Command |
|---|---|
| Brand voice | cat ~/Workspace/brand.md |
| Compliance | cat ~/Workspace/compliance.md |
```

**Anti-pattern:** dumping every rule here. Master must stay <100 lines or it stops being read.

---

## Tier 2 — Project memory (`<project>/CLAUDE.md`)

**Audience:** sessions working on one specific project.

**Contents:**
- Project-specific conventions that override or extend the user master
- Critical paths (where docs live, where plans live, where reports go)
- Tech stack summary (so the agent doesn't re-detect it every session)
- Naming patterns specific to this project

**Write cadence:** when the project's conventions evolve.

**Anti-pattern:** repeating user-level rules. Project memory should be a *delta* against the user master, not a duplicate.

---

## Tier 3 — Session state

**Problem:** A session ends mid-task. Next session, the agent needs to know what was in flight.

**Solution:** Hooks write a session-state file at `SessionEnd` and read it at `SessionStart`.

```markdown
## Session State
<!-- Generated: ISO timestamp -->
## What worked (verified)
- ...
## What's left
- ...
## Key files modified
- ...
```

**Why this matters:** continuity across days, machines, and computers. I work across 3 devices — session state is the synchronization point.

---

## Tier 4 — Agent memory (`<agent>.memory.md`)

**Audience:** one specialized sub-agent, persisting across the agent's invocations.

**Contents:**
- Things the agent learned that should survive its current run
- Calibration corrections from previous sessions ("user prefers X over Y")
- Domain knowledge specific to that agent's role

**Write cadence:** the agent itself appends, after each invocation.

**Example use:** my `zernio-expert` agent maintains its own memory of Zernio API quirks it has discovered. New sessions inherit that knowledge automatically.

---

## How the tiers compose

When a session starts, the agent has access to all four tiers in order:

1. User master sets defaults
2. Project memory overrides for this project
3. Session state restores in-flight work
4. Agent memory hydrates specialized knowledge when that agent is invoked

The agent doesn't choose — the file system + hooks compose the context automatically.

---

## What I learned the hard way

- **Memory is debt.** Every line costs context-window tokens forever. Trim ruthlessly.
- **Index, don't dump.** Master memory should be an index pointing to detailed files, not the details themselves.
- **One source of truth per fact.** If "my email is X" is in three files, two will be wrong eventually.
- **Memory is for conventions, not instructions.** Don't write tasks in memory — write them in plan files.
