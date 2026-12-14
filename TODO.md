# Plan board — python-template-base

> 59 tasks · 31 done · 0 doing · 8 blocked

## M-0001 Faster suites for local loops (4/4) — done

- [x] T-0002 Check the CLI suite is safe to run under pytest-xdist — done 2026-11-22
- [x] T-0003 Run the CLI repo's suite on pytest-xdist, timed against the 9 minutes — done 2026-12-01, bc1cf83
- [x] T-0004 Find out why Windows CI takes ten times Linux's time — done 2026-12-02, cba7e21
- [x] T-0024 Share one default generation across the CLI suite's read-only tests — done 2026-12-01, 5af9931

## M-0002 Windows native: the first real project's untried paths (3/3) — done

- [x] T-0005 Walk the setup's untried parts on Windows native — done 2026-12-12, cf53e4b
- [x] T-0006 DebugMCP on Windows native — done 2026-12-01, a1d4bbe
- [x] T-0034 Keep copier's questions to one terminal line — done 2026-12-12

## M-0003 Brownfield adoption: what issue #1's web app shows (0/3)

- [ ] T-0007 Support a second test suite in the gate and finish_branch.py — blocked: Waiting for issue #1's web app to show it in use; unblock when it does.
- [ ] T-0008 PLR0913 against FastAPI handlers with several dependencies — blocked: Waiting for issue #1's web app to show it in use; unblock when it does.
- [ ] T-0009 Gate only changed files in a brownfield repo — blocked: Waiting for a brownfield repo's legacy code to fail the gate on main (D15: no machinery before then).

## M-0004 Spec runs and skill wording (4/8)

- [x] T-0010 Rerun the spec runs to measure the fixes since the currency run — done 2026-12-02, 96f889b
- [ ] T-0011 Skill lines from the spend run, on a second occurrence — blocked: Waiting for a second occurrence in a spec run; act on each item only then.
- [ ] T-0012 Declare each setting once — blocked: Waiting for a spec run that shows a model fumbling 'Recipe: add a setting'.
- [x] T-0038 Fix the validated-argument recipe's traps the currency rerun hit — done 2026-12-02, 98421e6
- [x] T-0039 Give check_conventions an opt-out marker that ruff does not warn about — done 2026-12-12
- [x] T-0047 Make CLAUDE.md's exception and docstring rules agree with the gate — done 2026-12-13
- [ ] T-0048 Cover API calls in the uv-script skill: the client into main, httpx's request log
- [ ] T-0049 Make a base-alone project point only at what the base ships

## M-0005 More layers: the base's canary and cli-stdlib (ask first) (1/3)

- [x] T-0013 Create python-canary-base to exercise the uv-script skill — done 2026-12-13
- [ ] T-0014 Seed python-template-cli-stdlib
- [ ] T-0015 Review whether the base's _external_data defaults earn their place

## M-0006 Releases and updates (phase 8's rest; ask first) (3/7)

- [ ] T-0016 Cut v0.1.0 in both template repos — blocked: D5 is open: stay untagged until the canary settles; the author decides when.
- [ ] T-0017 Per-release update notes — waiting on T-0016
- [ ] T-0018 Run the setup helper piped from the web, at a tag — waiting on T-0016
- [ ] T-0019 Automate the dependency floors' updates
- [x] T-0044 Raise every dependency floor and lock in both template repos to the latest releases — done 2026-12-12
- [x] T-0045 Decide whether Python 3.15 becomes the default python_version — done 2026-12-12
- [x] T-0046 Update the canary to the upgraded floors and the 3.15 default — done 2026-12-12

## M-0007 Later (0/4)

- [ ] T-0020 gitlab as a ci choice
- [ ] T-0021 A seal command for downstream projects
- [ ] T-0022 Verify the Textual console by hand
- [ ] T-0023 The DebugMCP VS Code extension — blocked: Deferred by the author's choice.

## M-0008 Template improvements from the 2026-12-01 downstream review (8/9)

- [x] T-0025 Ignore PERF401 and PERF403 — done 2026-11-30, ec6c9bb
- [x] T-0026 Import tests with --import-mode=importlib in generated projects — done 2026-11-30, bf34f2f
- [x] T-0027 Run a generated project's tests in parallel by default — done 2026-11-30, 86c3892
- [x] T-0028 Ship errors.py in the typer scaffold, with exit 3 for a partial failure — done 2026-12-01, 580b0ee
- [x] T-0029 Sanction command groups in the typer skill — done 2026-12-01, 6bb0839
- [x] T-0030 One emit in output.py for the table-or-machine-format switch — done 2026-12-01, 48bf64d
- [x] T-0031 Google docstrings with required sections, in both templates — done 2026-12-02, 7acf019
- [x] T-0032 Update the canary and write the docstring migration recipe — done 2026-12-02, bc2b474
- [ ] T-0033 A copyable reference for a command that writes: dry-run, --yes, plan, report — blocked: Waiting for the author to bring gdt's write-flow module as the model (deferred 2026-12-01).

## M-0009 Inbox (1/1)

- [x] T-0050 Decode the gate's subprocess output as UTF-8, so a Windows run shows its findings — done 2026-12-14

## Other tasks

- [x] T-0001 Move the three repos' work from TODO.md into tp — done 2026-11-22
- [x] ~~T-0035 Ship the 75%-of-physical-cores xdist hook to generated projects, switched off~~ — cancelled
- [x] ~~T-0036 Time the 75% xdist hook in the CLI suite against -n auto's 1m37~~ — cancelled
- [ ] T-0037 Port the canary's weather command to CliError
- [x] T-0040 Update the canary to pick up the validated-argument recipe fix — done 2026-12-12, 54ef790
- [x] T-0041 Tell the agent the hooks are off when Claude starts outside the repo root — done 2026-12-12
- [x] T-0042 Rename the rule names ruff 0.17 changed in the CLI template — done 2026-12-12, 4f111e5
- [x] T-0043 Count prek 0.6's config-registered git hooks as installed in session_doctor — done 2026-12-12

## Blockers

- T-0007: Waiting for issue #1's web app to show it in use; unblock when it does.
- T-0008: Waiting for issue #1's web app to show it in use; unblock when it does.
- T-0009: Waiting for a brownfield repo's legacy code to fail the gate on main (D15: no machinery before then).
- T-0011: Waiting for a second occurrence in a spec run; act on each item only then.
- T-0012: Waiting for a spec run that shows a model fumbling 'Recipe: add a setting'.
- T-0016: D5 is open: stay untagged until the canary settles; the author decides when.
- T-0023: Deferred by the author's choice.
- T-0033: Waiting for the author to bring gdt's write-flow module as the model (deferred 2026-12-01).
