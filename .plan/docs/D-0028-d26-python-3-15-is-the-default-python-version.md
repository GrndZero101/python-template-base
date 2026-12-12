---
id: D-0028
title: 'D26: Python 3.15 is the default python_version'
kind: adr
status: approved
tasks:
- T-0045
- T-0046
created_at: '2026-12-12T22:39:44Z'
updated_at: '2026-12-12T23:15:32Z'
---

## D26: Python 3.15 is the default python_version

Decided 2026-12-13 (T-0045), at the author's request, after T-0044 raised every floor.

**Decision.** `python_version` defaults to 3.15 in both `copier.yml` files (the base's through its
`_external_data` fallback). Both roots move with it: `requires-python = ">=3.15"`, ruff
`target-version = "py315"`, and the suites' answer sets, which generate at the default. The choices
stay 3.12 to 3.15, so 3.12 remains the tested floor and 3.15 the tested ceiling. The setup helper's
header (`bootstrap.py`) and the `python-uv-script` skill's example follow, since the root's ruff
now lints at py315 and the example should match what a new project gets.

**Evidence, gathered 2026-12-13 on Windows native.**

- CPython 3.15.0 final shipped 2026-10-09; 3.15.3 is current (2026-12-08). uv 0.13.15 has managed
  builds of every 3.15 patch release, and both roots' venvs already ran on 3.15.2.
- Every dependency the templates and skills name installs on 3.15 from a wheel: cp315 wheels for
  pydantic-core, pyyaml, debugpy, coverage (C tracer present) and markupsafe, cp315t too where
  compiled; abi3 wheels for psutil (cp37) and polars-runtime-32 (cp311); pure Python for typer,
  rich, loguru, pydantic-settings, textual and polars itself. ruff and ty ship as binaries.
- debugpy 1.8.22 imports and listens on 3.15.2; polars 2.2.0 computes; textual imports.
- The CLI suite's ceiling test generates a project at 3.15 through the CLI template and runs its
  whole gate (ruff at py315 and ty at 3.15 included) and its tests: it passed with T-0044's floors,
  and both suites pass with 3.15 as the default.

**Why yes.** It is the newest stable release with three patch releases behind it and nothing in
the stack lagging. For CLI tools it brings explicit lazy imports (PEP 810), which cut start-up time,
and UTF-8 mode by default (PEP 686), which backs the portability rule on Windows.

**The cost, and who pays it.** Only a newly generated project that keeps the default: its
`requires-python` is `>=3.15`, so it does not install on a 3.14 interpreter outside uv. uv, the way
these tools are installed and run, fetches 3.15 itself. `copier update` keeps a project's recorded
answer, so the canary and every existing project stay where they are, and 3.12 to 3.14 remain one
answer away.
