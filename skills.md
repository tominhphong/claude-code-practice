# Skills Catalog

> 86 skills installed today. A skill is a reusable workflow file the agent invokes via `/find-skills <keyword>`.
> Skills compound: every workflow I run twice becomes a skill the third time.

---

## What a skill is

A skill is a directory in `~/.claude/skills/<name>/` with:

```
<name>/
├── SKILL.md      # description, when-to-use, examples, instructions
├── scripts/      # optional: helper scripts (Python, shell, JS)
├── refs/         # optional: reference docs the skill loads on demand
└── templates/    # optional: file templates the skill produces
```

The agent invokes a skill when the user's request matches the skill's `description` field. The skill loads its own context, runs its workflow, and exits clean.

---

## Catalog by domain

### Engineering workflow

`bootstrap` · `cook` · `ck-plan` · `ck-debug` · `ck-loop` · `ck-predict` · `ck-scenario` · `ck-security` · `code-review` · `fix` · `init` · `review` · `security-review` · `simplify` · `ship` · `test` · `worktree`

### Research & analysis

`research` · `ask` · `brainstorm` · `scout` · `sequential-thinking` · `problem-solving` · `retro` · `watzup`

### Frontend & design

`frontend-development` · `frontend-design` · `ui-styling` · `ui-ux-pro-max` · `web-design-guidelines` · `web-frameworks` · `tanstack` · `remotion` · `threejs` · `shader` · `stitch` · `design`

### Backend & data

`backend-development` · `databases` · `better-auth` · `payment-integration` · `mcp-builder`

### DevOps & deployment

`deploy` · `devops` · `docker-secrets` · `repomix`

### AI multimodal & content

`ai-multimodal` · `ai-artist` · `algorithmic-art` · `canvas-design` · `media-processing` · `copywriting` · `mintlify`

### Project & team operations

`project-management` · `project-organization` · `kanban` · `plans-kanban` · `team` · `git`

### Documentation

`docs` · `docs-seeker` · `llms` · `journal` · `markdown-novel-viewer`

### Mobile & cross-platform

`mobile-development` · `chrome-devtools` · `agent-browser` · `web-testing`

### Vendor-specific (loaded on demand)

`vercel:*` (16 skills) · `anthropic-skills:*` (12 skills) · `shopify` · `claude-api`

### Meta — skills about skills

`find-skills` · `skill-creator` · `mcp-management` · `use-mcp` · `context-engineering` · `update-config` · `keybindings-help` · `coding-level` · `template-skill`

---

## Anatomy of a useful skill

A skill earns a slot only if it has all of these:

1. **One clear trigger.** "When user asks about X, do Y." Vague skills never get invoked.
2. **A small surface.** Skills that try to do everything become skills that do nothing well.
3. **Idempotent steps.** Running it twice is safe.
4. **A definition of done.** A binary check — shipped or not.
5. **No proprietary assumptions.** Skills should work for any project of that type.

---

## Skill creation workflow

When I notice the same workflow repeating:

1. Run the workflow manually one more time, noting the steps.
2. Use the `skill-creator` skill (yes, it's a skill that creates skills) to draft a `SKILL.md`.
3. Test the new skill on a different problem in the same domain.
4. If it generalizes, commit. If it's project-specific, demote to a project-level skill.
5. After 1 month, audit: did it get used? Delete if unused.

---

## Anti-patterns I avoid

- **The note-taking skill.** A skill that just dumps reminders is memory in disguise. Use memory.
- **The big-bang skill.** A 500-line `SKILL.md` that does 12 things. Split.
- **The trigger-less skill.** Description so vague the agent never calls it. Rewrite the description with one concrete user phrase.
- **The vendor lock-in skill.** A skill that only works against one company's API in one situation — those are scripts, not skills.

---

## Skills as a learning artifact

Beyond automation, the skills folder is a **map of what I've actually learned to do well**. When I open `~/.claude/skills/` and see 86 entries, each one represents a workflow I've shipped at least twice. That map is more honest than a CV.
