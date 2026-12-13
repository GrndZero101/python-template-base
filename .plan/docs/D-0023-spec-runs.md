---
id: D-0023
title: Spec runs
kind: note
status: approved
tasks:
- M-0004
- T-0010
- T-0038
- T-0039
- T-0047
- T-0048
- T-0049
created_at: '2026-11-22T21:45:05Z'
updated_at: '2026-12-13T01:08:41Z'
---

The benchmark of a model building on the typer scaffold (D2). The procedure is the CLI repo's
`examples/README.md`; the review is driven by `examples/evaluate.md` there. Rerun after any change
to what a skill or the gate tells a model; that is a task. Each finding becomes a task, checked
against the code first.

| Date | Spec | Model | Template | Gate | Tests | `/cost` | Verdict and main findings |
|---|---|---|---|---|---|---|---|
| 2026-10-03 | geo | haiku | `354b24f` | pass | 215 pass | 68 calls, 26k out | Two required tests wrong or missing. Never loaded `python-cli-modern`: hand-rolled `httpx.Client()`, patched httpx in every test, no response model, cause dropped on exit. |
| 2026-10-03 | geo | sonnet | `354b24f` | pass | 212 pass | 9 calls, 10k out | Meets every row. Loaded the skill second, copied `http_client.py`, `MockTransport` throughout. Wrote every file through one heredoc. |
| 2026-10-03 | geo | haiku | `f6c03ff` | pass | pass | 68 calls, 31k out | Close. Found `build_client` through `CLAUDE.md` and copied it. Still never loaded the skill: parsed the response by hand, reported `exc.request.url` instead of the cause. |
| 2026-10-03 | currency | sonnet | `2b06886` | pass | 276 pass | 15 requests, 17.7k out, $0.65 | Meets the spec, every value a `Decimal`. Branched unprompted, `Annotated` throughout. 8 of 11 writes were Bash; validated arguments by hand as `str`; mocked a "missing key" the service answers with a 404; `finish_branch.py` failed twice on a dirty tree. All seven findings acted on. |
| 2026-10-05 | spend | sonnet | `73933c1` | pass | 283 pass | 14 calls, 35k out | Meets the spec. Loaded `python-data` first, unprompted, then `python-cli-modern`; branched first; left the work on its branch and said so. Every write was Bash, so only the stop gate ran. Read columns by name, sidestepping the skill's positional `scan_csv(schema=)` — fixed. Three fix rounds, none template defects: `ty` on `Series.sum()`'s broad return type, `PLR0917`/`PLR0913` on a seven-parameter command (`*` and a commented `noqa`), and a rich title wrapping at 80 columns under a substring assert. |
| 2026-10-05 | logs | sonnet | `15ed246` | pass | pass | 10 calls, 32k out | Meets the spec. Loaded `python-tui` unprompted; branched first; finished with `finish_branch.py`. Every write was Bash. Logic outside the app, `.tcss` styles, letters typed in search tested not to fire bindings. Patched its own `run_screen` seam in the command tests — beyond `CLAUDE.md`'s one sanctioned patch, and it said so. Fixed: `run_screen` is in the reference and named beside `build_client`. |
| 2026-12-02 | currency | sonnet | `54d469b`, base `2965835` | pass | 375 pass | 26 turns, 22.5k out, $0.74 | Meets every row and every required test. Run headless (`claude -p`, permissions bypassed, on Windows native), so nothing was approved or answered by hand. Loaded the skill first; used the validated-argument recipe for all three values; copied `build_client`; provoked the 404 and 422 live; `parse_float=Decimal` on the body. Branched first, never committed: the harness's "commit only when asked" won, so `finish_branch.py` went unmeasured. Three edit-time blocks and one stop block, each fixed in a turn. Findings: the recipe's own `Decimal(0)` default crashes a `str` parser, its help-name claim is false, and its `prek run --all-files` skips new files (T-0038); the escape hatch's `# noqa: <id>` draws a ruff warning (T-0039). |
| 2026-12-13 | pypi-latest (uv script, base alone) | opus 5.5 | base `4a7faeb` at 3.15 | pass | 243 pass | 26 turns, 17.3k out, $1.12 | The first run on the base alone (T-0013), in `python-canary-base`, headless with `acceptEdits` and a Bash allow-list; the prompt asked for a script, not the skill. Loaded `python-uv-script` first; branched; copied the reference and swapped pyyaml for httpx with `uv add --script`/`--dev`; `build_client` with a `MockTransport` in tests; provoked the 404 live; committed, not merged, as asked. Two edit-time blocks, each a `CLAUDE.md` line the gate contradicts (T-0047); httpx's INFO request log broke its own stderr test, and the skill has no way to hand `main` a client (T-0048); dangling pointers in a base-alone project (T-0049). Merged as the canary's `c1eb5cd`. |

What the runs taught: the skill's content works and its discovery is weak below sonnet; sonnet
writes through Bash as a habit, so the backstops matter more than the edit-time gate; and specs and
API docs are unreliable about failures, so the recipe says to provoke each one live. A specific,
greppable name in `CLAUDE.md` (`build_client`) steered haiku where a docstring pointer did not.
Convention messages that name the reference file to copy reached haiku, which never loaded the
skill on its own. A recipe's example is copied as written, so it must run as written: the
2026-12-02 rerun's one crash came from the validated-argument recipe's own default. A headless run
(`claude -p`) costs about the same as one by hand, and never finishes the branch unless the prompt
says to. In a freshly generated project it is untrusted: Claude Code ignores the project's
`permissions.allow` (so pass `--allowedTools`), but the hooks still run, and `stream-json` records
none of the `PostToolUse` feedback, so the model's own words are the only trace of a block.
