---
description: Initialize a project to track memory and errors in-repo (.claude/memory/MEMORY.md, .claude/memory/ERRORS.md) instead of Claude Code's home-directory auto-memory system. Use when the user asks to set up project-based/project-local/project-specific memory, wants memory and error tracking committed to the repo, or wants to bootstrap MEMORY.md/ERRORS.md for a project.
---

# Project Memory Skill

Set up a project so that durable facts, feedback, and error history are tracked in files inside the repo instead of Claude Code's home-directory auto-memory system (`~/.claude/projects/.../memory/`). This keeps that history version-controlled alongside the code.

Files live in `.claude/memory/` (not the repo root), next to the project's other Claude Code config.

## Steps

### 1. Preflight checks

- **Gitignore:** run `git check-ignore -v .claude/memory/MEMORY.md`. If it prints a match, `.claude/` (or part of it) is ignored and the memory files would never be committed. Tell the user which rule matches and ask how to proceed (e.g. add `!.claude/memory/` to `.gitignore`) before continuing.
- **Legacy layout:** if `MEMORY.md` and/or `ERRORS.md` exist at the repo root (older version of this skill), don't create new empty files alongside them. Ask the user whether to move them with `git mv MEMORY.md .claude/memory/MEMORY.md` (and the same for `ERRORS.md`). If they agree, move them and update any references to the old paths in the project's `CLAUDE.md`. If they decline, stop and leave the project as-is.

### 2. Create `.claude/memory/MEMORY.md`

Skip this step if the file already exists — don't overwrite existing content.

```markdown
# MEMORY.md

Project-local memory for this repo. This replaces the global `~/.claude/.../memory/` store for work done here — write durable facts, feedback, and context to this file (not the home-directory memory system) so they travel with the repo.

Keep entries short. Group under the headings below; add a heading if a new category is needed. For feedback/project entries, include a brief **Why:** so future readers can judge whether it still applies.

## User

## Feedback

## Project

## Reference
```

### 3. Create `.claude/memory/ERRORS.md`

Skip this step if the file already exists.

```markdown
# ERRORS.md

Log of skill defects and runtime failures for this repo, so they aren't silently rediscovered/refixed.

Add an entry when:
- A skill run fails or produces wrong output because of bad input, an edge case, or unexpected data — note what happened and how it was resolved.
- A defect is found in a SKILL.md's own instructions/logic (not a one-off bad input) — note what was wrong and the fix (or link to the commit that fixed it).

Format:

\```
## YYYY-MM-DD — <plugin/skill name>
**What happened:** ...
**Cause:** ...
**Fix/resolution:** ...
\```

Newest entries at the top.
```

### 4. Wire up the project's `CLAUDE.md`

- If the project has a `CLAUDE.md`, add this section (skip if a section covering the same thing already exists; if one exists but points at root-level `MEMORY.md`/`ERRORS.md`, update its paths):

  ```markdown
  ## Memory & error tracking

  This repo tracks its own memory and error log in-repo instead of the global `~/.claude/.../memory/` auto-memory system:
  - `.claude/memory/MEMORY.md` — durable facts about the user, feedback on working style, project context, and references. Write here instead of the home-directory memory store when working in this repo.
  - `.claude/memory/ERRORS.md` — defects found in skills/code and notable runtime failures, so they aren't silently rediscovered.

  @.claude/memory/MEMORY.md
  ```

  The `@.claude/memory/MEMORY.md` line imports the memory file into context at session start, so Claude sees it without having to decide to read it. `ERRORS.md` is intentionally not imported — it's only relevant when a skill fails or is being fixed, and a growing log would cost context every session. If an existing section lacks the import line, add it.

- If the project has no `CLAUDE.md`, create one containing only that section. Mention to the user that `/init` can be run separately to fill in the rest of the file (build/test commands, architecture).

### 5. Check the user's global `~/.claude/CLAUDE.md`

The project files only take effect if the user's global instructions tell Claude to prefer them. Read `~/.claude/CLAUDE.md` and check whether it already has a rule like:

```markdown
## Memory
- If the current project has `.claude/memory/MEMORY.md` and/or `.claude/memory/ERRORS.md` (or, in older projects, `MEMORY.md`/`ERRORS.md` at the repo root), use those instead of the home-directory auto-memory system for that project.
- Only fall back to the home-directory memory system for projects that don't have these files.
```

A rule that only mentions the repo root does not cover the `.claude/memory/` location — treat it as needing an update.

If an equivalent rule is missing or outdated, this is a global, cross-project file — ask the user before editing it. If they agree, add or update the section (don't duplicate if similar text already exists).

### 6. Confirm

Summarize what was created/changed: whether files were moved from the legacy root layout, which of `.claude/memory/MEMORY.md`, `.claude/memory/ERRORS.md`, project `CLAUDE.md` were added vs. already present, any gitignore issue found, and whether the global `CLAUDE.md` rule was added, updated, already present, or skipped.
