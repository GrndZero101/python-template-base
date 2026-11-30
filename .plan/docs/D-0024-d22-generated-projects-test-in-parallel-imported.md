---
id: D-0024
title: 'D22: Generated projects test in parallel, imported by importlib'
kind: adr
status: approved
tasks:
- M-0008
- T-0026
- T-0027
- T-0032
created_at: '2026-11-30T22:16:30Z'
updated_at: '2026-11-30T22:17:38Z'
---

Decided 2026-12-01, from the review of taskplan, tlc and the canary.

A generated project runs its tests in parallel: `pytest-xdist[psutil]` in the dev group and
`-n auto --dist worksteal` in `addopts`, with `--import-mode=importlib` beside them. This reverses
T-0003's "left out on purpose" for generated projects; the CLI repo's own suite is still T-0003.

Why parallel: taskplan added xdist itself (`02b145a`), 50 s to 13 s on 16 cores, and the stop gate
pays the suite at every turn's end. To keep the debugger working it had to edit three base-owned
files, `tools/debug_pytest.py`, `.vscode/launch.json` and the `python-debug` skill: the drift the
base exists to prevent. T-0003's objections are answered by what taskplan runs: the launcher and
the VS Code launches pass `-n 0`, since xdist workers are processes no debugger attaches to, and
psutil makes `auto` count physical cores, since SMT threads measured slower. Worker startup on a
small suite is still unmeasured: the task measures a fresh scaffold serial against parallel, on
Linux and Windows, and keeps the default only if the small suite loses under about two seconds.

Measured 2026-12-01 (T-0027's notes), a fresh CLI scaffold of 281 tests, wall clock: on Linux with
12 cores, 1.6 s serial and 1.45 s parallel; on GitHub's 2-core runners, Linux 2.05 s against 2.0 s
and Windows 16.5 s against 12.5 s. Parallel never loses, and wins most on Windows, so `-n auto
--dist worksteal` ships on.

Why importlib: not speed. Under the default `prepend` mode with no `__init__.py`, two test files
may not share a basename, and the base ships ten in `tools/tests/` (`test_gate.py`,
`test_stop_gate.py`, ...) that a project's `tests/` therefore cannot use; taskplan has
`src/taskplan/gate.py`. importlib also leaves `sys.path` alone. `pythonpath = ["tools", "."]`
stays, so `from tests.<area>.support import ...` still resolves. A generation test proves both
before the option ships; if it fails, importlib is dropped and this ADR amended.
