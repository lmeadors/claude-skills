---
name: project-setup
description: Check for CLAUDE.md in the current git repo root and initialize the project if it is missing, then recommend Claude Code automations. Use when starting work in a new project, or when the user says "set up this project", "initialize this project", or "check project setup".
---

# Project Setup

Check the current git repo for CLAUDE.md and set it up if missing, then analyze the codebase for automation opportunities and produce a prioritized proposal.

## Steps

1. Find the git repo root by running: `git rev-parse --show-toplevel`
2. Check whether `CLAUDE.md` exists at that root path.
3. If CLAUDE.md does NOT exist:
   - Tell the user it is missing and that you are initializing it now.
   - Run the `/init` skill to create CLAUDE.md.
   - After `/init` completes, review the result with the user and incorporate any feedback before moving on.
4. If CLAUDE.md already exists:
   - Tell the user it already exists and show the path.
   - Ask if they want to re-run initialization or skip to automations.
5. Run the `claude-code-setup:claude-automation-recommender` skill to analyze the codebase. It comes from a separate plugin (`claude-code-setup` in the official `claude-plugins-official` marketplace), so check first that it appears in your available skills list.
   - If it's available, run it.
   - If it isn't, tell the user the `claude-code-setup` plugin isn't installed and ask which they prefer:
     - **Install it** (recommended): `/plugin install claude-code-setup@claude-plugins-official`, then `/reload-plugins`, then run the skill.
     - **Use it once without installing**: if `~/.claude/plugins/marketplaces/claude-plugins-official/plugins/claude-code-setup/skills/claude-automation-recommender/SKILL.md` exists, read it (and the `references/` files beside it) and follow its instructions.
     - **Stop here**: skip the automation proposal.
   - Don't improvise the analysis without the recommender's instructions.
6. After the recommender completes, create a file named `proposed-claude-changes.md` at the repo root containing:
   - A bullet list summary of all proposed changes at the top.
   - Each recommendation as a titled section below, with effort, benefit, and enough detail to implement later.
   - Sections sorted by value (benefit relative to effort), highest first.
   - Do not implement any of the recommendations; this file is a proposal only.
