---
name: feedback-commit-all
description: "In the Wezterm repo, uncommitted hunks in wezterm.lua that I didn't write get committed too, in their own units, and pushed when he asks"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 8d3fe39e-937d-4d9c-bae1-c1851ec5dcac
  modified: 2026-12-11T21:27:53.204Z
---

On 2026-12-11 wezterm.lua held work that had never been committed: 21 CLAUDE_SEATS rows going back to
11-22, the --agent Proactive style and the first Tabgha rows. All of it was live and none was in git. I
committed only my own unit and he said "commit all".

**Why:** the live file is the truth he runs on. If a hunk sits uncommitted for weeks it is unrecorded, and
that doesn't mean it's disputed.

**How to apply:** run `git status` in ~/.config/wezterm before starting. Commit leftovers as their own
units, separate from the task's. `git add -p` is unavailable here (no interactive), so stage part of
the file this way: build the staged version in scratchpad, prove it with ls-fonts, then run
`git hash-object -w` and `git update-index --cacheinfo 100644,<blob>,wezterm.lua`. Push when he asks.
