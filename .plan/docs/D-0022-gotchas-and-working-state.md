---
id: D-0022
title: Gotchas and working state
kind: note
status: approved
tasks: []
created_at: '2026-11-22T21:45:04Z'
updated_at: '2026-11-22T21:45:05Z'
---

What a fresh session would otherwise relearn, carried over from the old `TODO.md` on 2026-11-23.
Each line was hit at least once. The rules themselves are in `CLAUDE.md`; the decisions are the
ADRs D-0001 on.

## The three repos and the projects

- **Base**: this repo. Its suite generates the base alone and runs that project's gate (about
  fifteen seconds warm). Finish with
  `uv run python template/tools/finish_branch.py --no-tests "<type(scope): summary>"`.
- **CLI**: `../python-template-cli-typer`, seeded from this repo's history by plain clone, so every
  old hash survives. Its suite (about 48 tests) generates through the CLI template with the base
  layered on; `BASE_TEMPLATE_DIR` names a base checkout, and without it the tests use the base on
  GitHub. It has no `tools/` and no hooks of its own, by decision, and no `.claude/`: the base's
  hooks skip a file in a sibling repo (`owning_repo` in `hook_payload.py`), so edits there are
  ungated until commit. Its `CLAUDE.md` is not loaded for an added directory: read it first.
- **The canary**: `GrndZero101/python-canary-cli-typer`, public, at `a88e454` (2026-12-01). Answers:
  the CLI at `1a3e94f`, the base at `ca76f7a`; `ci: github`, kept Linux only by the author. Package
  `python_canary_cli_typer`, script `tdf-cli`. Its history was rewritten on 2026-10-15, so canary
  hashes from before then exist nowhere. **Drive it from a session started in its own directory**:
  hooks and skills load from the session's project. Rehearse an update on a scratch clone
  (`_src_path` edited, `copier update --trust --defaults --vcs-ref <branch>`); it predicts the real
  one exactly.
- **The base's canary**: `GrndZero101/python-canary-base`, public, generated 2026-12-13 (T-0013)
  from the base alone at `4a7faeb`, `python_version` 3.15 (D26), `ci: github`. No package and no
  `[build-system]`; its content is `scripts/pypi_latest.py`, from the uv-script skill's first spec
  run. Same rule: drive it from a session started in its own directory.
- **gdt**: the first real project, on Windows native. Its field reports are in gdt's memory,
  `template-findings.md`; findings 1–21 are acted on. Findings come back as template fixes made from
  a session here, never as edits to gdt's base-owned files.
- A repo can lose its git shims (the canary and the CLI repo both have). The `SessionStart` doctor
  reports it; `prek install -t pre-commit -t commit-msg -t pre-merge-commit` restores them.

## Pushing and CI

- Each repo's CI checks the other out (`base/` there, `cli/` here) and ignores that directory in
  `.gitignore`: copier reads an untracked nested repository as a submodule with no `.gitmodules`.
- The CLI repo's CI uses the base's GitHub `main`, so push the base first when a CLI change depends
  on it. A change that must land in both at once fails the base's CI whichever goes first: push the
  CLI half straight after, then `gh run rerun <id> --failed` the base's run.
- Windows CI is opt-in (`gh workflow run ci.yml --ref <branch> -f windows=true`). Warm times on
  2026-10-16 with the CLI suite: Ubuntu 1m26, macOS 4m10, Windows 14m23. `ubuntu-latest` is Ubuntu
  26.04 and has passed (2026-11-22).
- Why Windows CI is slow (T-0004, 2026-12-02): the runner itself. A process spawn costs 3 to 30
  times Linux's (`git status` 28 ms against 1 ms, `uv run python` 61 against 20) and 2,000 small
  files take 833 ms on `C:` against 60 ms. Nothing in the suite causes that. The one fixable part:
  the uv cache is on `D:` and pytest's tmp on `C:`, so uv cannot hardlink and copies every package;
  `--basetemp` on `runner.temp` (`D:`) cut each suite by a fifth, now in `ci.yml`. Defender's
  real-time scan is already off on the runners. Suite times then: Windows base 2m05, CLI 4m42;
  Linux 15 s and 32 s.
- Two clones worked from the same `main` for a week (2026-11-23 to 12-01), unpushed on one side:
  both stores minted T-0025 to T-0027 for different tasks, and one re-queued T-0003, already done.
  Push at every checkpoint, and `git fetch` before `tp next`. To reconcile, merge on a branch, take
  the pushed side's `.plan/*.jsonl` and `TODO.md`, and replay the other through `tp` under new ids.
- Running two generation suites at once has failed a test that passed alone. Run suites one at a
  time before reading a failure as real.
- Finish the CLI repo with `BASE_TEMPLATE_DIR` set, even when the base is already merged: without
  it the commit's suite clones the base from GitHub in every xdist worker, and one clone failed
  `test_the_licence_follows_the_answers` with git's "unable to update local ref" (2026-12-02).

## copier

- The operation variable is `_copier_operation`; `_copier_conf.operation` renders undefined, which
  silently disables every task. Every `_task` is guarded with
  `when: "{{ _copier_operation == 'copy' }}"`, or an update re-runs them.
- **copier exits 0 on a conflict**, writing markers; read `git diff --name-only --diff-filter=U`.
- `copier update` deletes every file the old render had and the new one lacks, with no check for
  local edits (`_remove_old_files`). Renaming the package re-renders `src/<package>/` at the new
  path: the canary's `cli.py` silently lost a command's registration.
- **A project's local fix, once upstreamed, merges back as a silent duplicate, not a conflict**
  (gdt's finding 17): both versions survived the three-way merge, and only ruff's F811 caught it.
- On `copy`, copier reads last answers from `-a`, else `.copier-answers.yml`, never the template's
  `_answers_file` (`Worker.subproject`). So the base's layered copy sees the use case's answers,
  and a settings file never overrides them.
- An unknown `--data` key is ignored, so arguments after `--` in `bootstrap.sh update` reach both
  layers. Under `--defaults` a new question takes its default: pass `-d <key>=<value>`.
- On Windows, from a shell that is not a real console, copier's prompts raise
  `NoConsoleScreenBufferError`: use `--defaults`. copier's settings are at
  `%LOCALAPPDATA%\copier\settings.yml`.
- Harmless noise: `DirtyLocalWarning` from a local template, a base update's `MissingFileWarning`
  for `.copier-answers.yml`, and "Make sure Git >= 2.24 is installed" beside git 2.56.
- An agent may run `--trust` (auto mode allowed it, 2026-10-17); the tasks are copy-only, so an
  update runs none of them.

## git, uv and the hooks

- **Never `git commit --all` where a hook runs git elsewhere.** It hands hooks a temporary
  `GIT_INDEX_FILE`, which every git they start inherits; the generation suite's projects then fail
  with `invalid object`. Both repos' `tests/conftest.py` drop git's repo-local variables in
  `pytest_configure`, from `os.environ` and plumbum's `local.env`. Stage by name.
- `uv run --script` exports `VIRTUAL_ENV` for the script's own environment; strip it before running
  uv in a project, or every uv there warns.
- A directory moved on disk leaves `.venv` pointing at the old path (`Failed to spawn: pytest`):
  `rm -rf .venv && uv sync`.
- `uv tool install` leaves an installed tool at its version: use `uv tool install --upgrade`. An
  editable install keeps its old `--version` until `--reinstall`.
- Decided against (2026-10-04): a `PostToolUse` hook on `Bash`, and a per-session stop-gate
  checkpoint. Bash writes skip the edit-time gate by design; the stop gate and `finish_branch.py`
  are the backstop.

## Linters and tests

- ruff at py314 rewrites `except (A, B):` to `except A, B:`, a syntax error at a 3.12 floor. Code
  that must survive `ruff --fix` at every floor uses one `except` per type.
- A rule added to `ruff-base.toml`'s `ignore` turns every `# noqa: <rule>` shipped under it into
  RUF100, which `--fix` strips and so fails the gate. The base's suite never sees the CLI's
  references: run the CLI suite before merging a ruff change (T-0025 broke `status.py` that way).
- `pytest.raises(match=)` is a regex: `re.escape` a Windows path's `repr()`.
- rumdl 0.3.5 added MD076; both repos use `reflow = true`, and `prek run rumdl-fmt --all-files`
  rewraps. Under the CLI layer reflow rewraps files `rumdl check` passes, so shipped markdown is
  wrapped in the template itself.
- Windows runners check out with `core.autocrlf=true`, as users' Git for Windows does; nothing broke
  on CRLF, and `.gitattributes` sets `eol=lf` anyway.

## Windows native

- From PowerShell, `bash` is WSL's: set `TP_VERIFY_SHELL` (D18). Claude Code's Bash tool is Git
  Bash.
- typer's PowerShell completion line in `$PROFILE` works only with its `Remove-Item Env:`.
- Walked on 2026-10-18 from `powershell.exe`: generation, the gate, the tests, `git switch` and
  `bootstrap.py doctor` all worked. Walked on 2026-11-23 (T-0005), in Windows Terminal: `uv run
  bootstrap.py setup` writing `%LOCALAPPDATA%\copier\settings.yml` and its replace prompt,
  copier's interactive prompts both directly and through `bootstrap.py new` (stdout sent to stderr
  does not trip prompt_toolkit), and `install.ps1` into a scratch `UV_INSTALL_DIR`, whose uv can
  `self update`. Still not walked: a machine with no git, and the installer's PATH change.
- DebugMCP walked on 2026-11-23 (T-0006): the `cmd /c` registration, both adapters through `uv`,
  and `debug_module.py` all work, driven by a headless `claude -p`. Register from PowerShell:
  Git Bash rewrites `/c` to `C:/` (write `//c` there). New MCP tools appear only after a restart,
  so a session drives `debugmcp serve --stdio` over JSON-RPC itself, or runs `claude -p`.
- The hooks run in real interactive sessions on Windows: gdt's field reports came from them, and
  its first `copier update` (2026-10-21) proved the gate's pause on conflict markers.
- A commit's generation hook in the CLI repo failed once (2026-12-13, T-0044) in
  `test_a_project_still_passes_its_gate_after_updating`: copier's local `git clone` of that repo
  died with `fatal: hardlink different from source`. The same test had passed minutes before and
  passed on a plain retry of the commit. Retry once; investigate only if it comes back.
- The CLI repo's commit hook generates from `gh:GrndZero101/python-template-base`, through copier's
  mirror of it. After a base push, the next CLI commit failed (2026-12-13, T-0045): its xdist
  workers all ran `git remote update --prune` on the stale mirror at once and lost the ref lock
  (`cannot lock ref 'refs/heads/main'`), 16 errors. A retry passed, since one worker had updated
  the mirror. After pushing the base, expect this once; it is not the change.
