---
id: D-0027
title: 'D25: The typer scaffold ships errors, groups and one emit'
kind: adr
status: approved
tasks:
- M-0008
- T-0028
- T-0029
- T-0030
- T-0033
- T-0037
created_at: '2026-11-30T22:16:31Z'
updated_at: '2026-12-01T21:33:19Z'
---

Decided 2026-12-01, from what taskplan and tlc each built for themselves.

Three things the two real projects wrote independently go into the typer template. Each is a task.

**`errors.py`, and exit 3.** The scaffold ships one module with the exit codes (`OK`, `FAILURE`,
`USAGE`, `PARTIAL`) and a `CliError(message, hint, exit_code)`. A command raises; `main` reports
through `print_error` and returns the code. taskplan wrote exactly this ("a command never picks an
exit code itself"); tlc, without it, declares `RUNTIME_FAILURE = 1` in five modules, exit 2 under
two names, and the same failure helper twice; the template's own references repeat the constant in
three files. Exit 3 is a partial failure: stdout holds the part that succeeded. No project uses it
yet (taskplan's 3 means "nothing to return", and stays its own), but the template's `status.py`
exits 1 with data on stdout, against `output.md`'s "on the error path stdout stays empty". With 3
for some-failed and 1 for all-failed, both hold. The base's `python-cli` skill gains the row.

**Command groups.** `SKILL.md` says "never as a nested `typer.Typer`"; `reference/typer.md`
describes groups; taskplan has six and tlc three. Sanctioned: one module per group exposing
`<group>_app`, added in `cli.py` with `app.add_typer`, its commands registered by reference. A
`commands/` package, as taskplan has, is the project's choice once the modules are many.

**One `emit`.** `output.py` gains the single switch between the table and the machine formats, so
a command passes its data and a table builder. tlc repeats that branch fourteen times. A renderer
that outgrows its command module moves to `render_<area>.py`, tlc's naming; a `render/` package is
again the project's choice. No separate reference file: `about.py` is the model.

Not decided here: a reference for writing commands (dry-run, `--yes`, plan, report). None of the
three projects has one; it waits for gdt's module as the model.
