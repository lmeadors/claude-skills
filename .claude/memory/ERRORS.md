# ERRORS.md

Log of skill defects and runtime failures for this repo, so they aren't silently rediscovered/refixed.

Add an entry when:
- A skill run fails or produces wrong output because of bad input, an edge case, or unexpected data — note what happened and how it was resolved.
- A defect is found in a SKILL.md's own instructions/logic (not a one-off bad input) — note what was wrong and the fix (or link to the commit that fixed it).

Format:

```
## YYYY-MM-DD — <plugin/skill name>
**What happened:** ...
**Cause:** ...
**Fix/resolution:** ...
```

Newest entries at the top.

## 2026-12-17 — repo-bootstrap/project-setup
**What happened:** running the skill in gitty, step 5 couldn't invoke `claude-code-setup:claude-automation-recommender` — the `claude-code-setup` plugin wasn't installed.
**Cause:** step 5 called a skill from a separate plugin (official `claude-plugins-official` marketplace) with no check that it's installed and no fallback.
**Fix/resolution:** step 5 now checks the skill is available; if not, it offers to install the plugin, use the recommender's SKILL.md from the marketplace clone once, or skip. Bumped repo-bootstrap to 1.1.0.
