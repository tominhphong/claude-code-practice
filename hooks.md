# Hooks & Automation

> Hooks turn conventions into guardrails. They run automatically — I can't forget them.

---

## What hooks are

A hook is a script that runs at a specific lifecycle event in Claude Code:

- `SessionStart` — when a new session opens
- `SessionEnd` — when a session closes
- `UserPromptSubmit` — when I send a message
- `PreToolUse` — before any tool call
- `PostToolUse` — after a tool call completes

Hooks are configured in `~/.claude/settings.json` and live in `~/.claude/hooks/`.

---

## Why hooks matter

Three reasons hooks beat memory or rules for enforcement:

1. **Hooks fire automatically.** No relying on the agent to "remember" the rule.
2. **Hooks fire deterministically.** Same input → same effect, every time.
3. **Hooks survive context-window pressure.** When the agent compacts, rules can drift; hooks don't.

If a convention is critical, encode it as a hook.

> Note: `SessionStart` / `SessionEnd` lifecycle handling (env injection, in-flight state capture) is done by a **skill** in my setup, not a hook. Hooks here cover convention reminders, naming nudges, and privacy guardrails only. The split between skill-based vs hook-based automation depends on whether the action needs domain logic (skill) or fast deterministic check (hook).

---

## My active hooks

### Convention reminders

| Hook | Event | Purpose |
|---|---|---|
| `dev-rules-reminder` | UserPromptSubmit | Remind agent to read development rules before non-trivial tasks |
| `descriptive-name` | PreToolUse (Write) | Nudge toward descriptive kebab-case file names |
| `cook-after-plan-reminder` | PostToolUse (plan files) | Remind to invoke `/cook` after a plan is written |
| `post-edit-simplify-reminder` | PostToolUse (Edit) | Suggest running `code-simplifier` after large edits |
| `plan-format-kanban` | PostToolUse | Re-render plans in kanban format for visual review |

### Privacy & safety

| Hook | Event | Purpose |
|---|---|---|
| `privacy-block` | PreToolUse | Block any tool call attempting to send PII to non-allowlisted destinations |

---

## Hook design principles

### 1. Hooks should be fast (<100ms)

A hook running on every prompt that takes 500ms makes the whole interface feel laggy. Profile and optimize, or move the work elsewhere.

### 2. Hooks should be additive, not blocking

Most hooks should *suggest*, not *block*. The exception: privacy/security hooks, which must hard-block.

### 3. Hooks should be debuggable

Every hook logs to `~/.claude/hooks/logs/`. When a hook misbehaves, I can see exactly what fired and why.

### 4. Hooks should compose

Multiple hooks can fire on the same event. Each hook reads the event, makes its decision, returns. No coordination logic between hooks.

---

## Example: the `descriptive-name` hook

When the agent calls `Write` to create a new file, this hook checks the path:

```javascript
// Pseudocode
function preToolUse(tool, params) {
  if (tool !== "Write") return;
  const filename = path.basename(params.file_path);
  if (isCodeFile(filename) && !isKebabCase(filename)) {
    return {
      additionalContext: "Naming guidance: prefer kebab-case for code files."
    };
  }
}
```

The agent sees the additional context and adjusts. If it's a markdown file, no nudge fires.

This is **soft enforcement** — the agent can still override. But the nudge is automatic and consistent.

---

## What I don't put in hooks

- **Domain logic.** Hooks are for conventions, not business rules. Put domain rules in skills or memory.
- **Heavy computation.** A hook that calls an LLM is an anti-pattern.
- **State changes.** Hooks should observe + suggest, not mutate user data.

---

## Bootstrapping a new hook

1. Identify a convention I keep forgetting (signal: I write the same correction multiple times).
2. Decide: nudge or block? (Default: nudge.)
3. Write the hook in `~/.claude/hooks/<name>.cjs` (Node) or `<name>.sh` (shell).
4. Register in `settings.json` with the lifecycle event.
5. Test by triggering the event manually.
6. Watch for two weeks. If it fires too often or never fires, tune or delete.
