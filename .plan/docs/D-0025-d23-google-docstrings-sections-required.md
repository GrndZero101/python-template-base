---
id: D-0025
title: 'D23: Google docstrings, sections required'
kind: adr
status: approved
tasks:
- M-0008
- T-0031
- T-0032
created_at: '2026-11-30T22:16:31Z'
updated_at: '2026-11-30T22:17:39Z'
---

Decided 2026-12-01 by the author, who chose "sections required" over "format only".

Docstrings are Google style, and a public function documents its parameters, return value and
exceptions in `Args:`, `Returns:` and `Raises:` sections. Private `_helper` functions and tests
are outside the rule. A typer command is exempt: its docstring is its `--help` text, and its
parameters are documented by `help=`.

Why: sections give documentation generators (mkdocstrings, Sphinx's napoleon, pdoc) parameter,
return and exception tables where prose gives them a summary, and `Raises:` tells a caller what to
catch without reading the body. The gain is in developer docs: a CLI's user-facing reference comes
from typer's `help=` strings.

How it is enforced (ruff 0.17.6, probed 2026-12-01):

- `[lint.pydocstyle] convention = "google"` in `ruff-base.toml`. It drops `D401`, which is
  re-selected by code: every docstring today is imperative.
- `D417` only completes an `Args:` section that exists. ruff has no rule that demands one, so
  `tools/check_conventions.py` gains a rule for a public function with parameters and no `Args:`.
- The preview rules `DOC102`, `DOC201`, `DOC202`, `DOC402`, `DOC403`, `DOC501` and `DOC502`,
  selected by code. `DOC501` fires on every documented function that raises.
- **`Returns:` is demanded everywhere** (the author, 2026-12-01). `DOC201` skips a docstring that
  starts with "Return", which most here do, and the Google guide allows that omission. The author
  chose uniformity over it: a doc generator then renders a "Returns" row for every function, not
  for some. So the conventions rule also flags a public function that returns a value and has no
  `Returns:`, whatever its first word. A `Returns:` section then repeats a "Return ..." summary;
  that duplication is accepted. `Yields:` on a generator follows the same rule, by the same
  reasoning: the author confirmed it on 2026-12-02. `DOC402` skips a "Yield ..." summary as
  `DOC201` skips "Return ...". A generator that yields only `None`, a context manager, needs no
  `Yields:`; nor does a property need `Returns:`, matching ruff.
- **A typer command** is known by its shape: it returns `None`, and takes `ctx: typer.Context`
  first or declares a `typer.Option` or `typer.Argument`. Probed on 2026-12-02: all 86 commands in
  the CLI template, taskplan, tlc and the canary take a `Context` first; the TUI reference's
  `browse_command` takes none, hence the second form. The six public helpers that take a `Context`
  first (`global_options`, `runtime`, `qualify_subject`) all return a value.
- **`DOC501` and commands** (the author, 2026-12-02): ruff cannot tell a command apart, and click's
  `` trick fails (`D301`, and `DOC501` still fires). A command that raises directly takes
  `# noqa: DOC501 - a command's docstring is its --help` after its docstring's closing quotes, the
  only place ruff reads it. Downstream that is 18 of taskplan's commands, 11 of tlc's and 1 of the
  canary's.
- The root's `bootstrap.py` follows the rule too: the root's `conventions` hook already ran on it,
  and the root's ruff settings carry the same convention and `DOC` rules.

What it costs, counted on 2026-12-01: 0 of 1,137 functions downstream have a section today. Public
functions with parameters and no `Args:`: taskplan 410 (56 of them commands), tlc 215 (24), the
canary 30 (1), the CLI template's `src/` and references 43 (6). About 350 rewrites in taskplan and
190 in tlc, an estimated 15 to 18% more lines in `src/`, paid again in tokens on every re-read.
Public functions that return a value, each now needing `Returns:`: taskplan 354, tlc 187, the
canary 23, the CLI template 30; most are the same functions, so the rewrite count barely moves and
the line count grows by about three per function beyond that estimate.
That one-off is each project's own branch after its update; the recipe is a task.

The base and the CLI template land together: the base's rules gate the CLI layer's code in every
generated project. The `D101` `D102` `D103` row in `template/CLAUDE.md` is corrected with it: the
whole `D` family has been selected all along.
