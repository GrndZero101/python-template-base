---
id: D-0026
title: 'D24: PERF401 and PERF403 are off'
kind: adr
status: approved
tasks:
- M-0008
- T-0025
created_at: '2026-11-30T22:16:31Z'
updated_at: '2026-11-30T22:17:39Z'
---

Decided 2026-12-01.

`manual-list-comprehension` (`PERF401`) and `manual-dict-comprehension` (`PERF403`) are ignored in
`ruff-base.toml` and at the root. The rest of `PERF` stays.

Both rules rewrite a `for` loop that appends into a comprehension. `CLAUDE.md` asks for the
opposite where there is logic worth inspecting: "a breakpoint on a comprehension chain has nothing
to hover over". Neither rule has a safe fix, so the gate blocks and the model converts the loop by
hand. No block is on record: taskplan's gate log and all three projects' suppressions show none.
The reason is the contradiction between the linter and the rule, not friction.

Comprehensions already written stay; the conventions check still refuses one with two `for`s.
