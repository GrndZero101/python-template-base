# python-template-base

A [copier](https://copier.readthedocs.io/) template for Python projects built around one idea:
every rule in the generated `CLAUDE.md` exists so a human (or an AI agent) can stop the program and
inspect it. Structure, debuggability and portability rules are mechanically enforced by lint config
and a `prek` gate — not just documented and hoped for.

Generated projects get: the rule set, a `PreToolUse` guard that refuses edits to `main`, a
`PostToolUse` gate that lints on every save, a `Stop` gate that re-checks every changed file and
runs the tests before a turn can end, `ruff`/`ty`/`rumdl`/`prek` configured, a custom checker
for the conventions no linter covers, and the shared Claude Code skills.

## Quickstart

Once per machine: git, uv, and copier and prek as uv tools. Then one command makes a project with
the git repo, the venv and the hooks already wired. Generation makes the project's first commit, so
git needs your name and email first, if it has none: `git config --global user.name "..."`, and
the same for `user.email`.

### Linux, macOS or WSL

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh     # then open a new shell, so uv is on PATH
uv tool install --upgrade copier     # installs it, or upgrades one already there
uv tool install --upgrade prek
copier copy --trust gh:GrndZero101/python-template-cli-typer my-project     # answer the prompts
cd my-project
```

### Windows (PowerShell)

```powershell
winget install --id Git.Git -e      # git, if you have none
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
# open a new terminal, so uv is on PATH
uv tool install --upgrade copier     # installs it, or upgrades one already there
uv tool install --upgrade prek
copier copy --trust gh:GrndZero101/python-template-cli-typer my-project     # answer the prompts
cd my-project
```

While it generates, copier prints `conflict pyproject.toml` and then `skip pyproject.toml`. That is
expected: the base's fallback `pyproject.toml` gives way to the use case's, which is already there.

### Then, on either

Check the project and start work:

```bash
prek run --all-files --skip no-commit-to-branch   # should be all green
uv run pytest
git switch -c feat/first-thing                    # never work on main
```

CI generates projects and runs their gate and tests on Windows. The Windows steps above, copier's
prompts included, have been walked on Windows native, but not on a machine starting with no git.

## Prerequisites

`uv` at its latest, installed by
[the standalone installer](https://docs.astral.sh/uv/getting-started/installation/), so that
`uv self update` works; then copier and prek as uv tools. From a clone of this repo, the setup
helper does all of it. The shim is a POSIX `sh` script, for Linux, macOS and WSL. On Windows
native, the script behind the shim runs on its own, from PowerShell in a clone, once uv is
installed as the Quickstart does: `uv run bootstrap.py setup`, and the same for `doctor` and `new`.

```bash
sh bootstrap.sh setup           # install or upgrade copier and prek, write copier's settings
sh bootstrap.sh doctor          # report what is installed and configured; change nothing
```

With no `uv` it offers to install the latest (`--yes`, before the command, agrees in advance), and
on every run it updates the one it finds with `uv self update`. A Homebrew or pip `uv` cannot
update itself, so it stops and says how to move to the standalone install. The template pins no
`uv`: it is tested against the latest, weekly on CI as well as on every push, and a generated
project's session-start hook says when its `uv` is behind.

`setup` is safe to rerun: it upgrades what it installed before. It writes copier's settings file
with your `git config` name and email as the default author answers, offering your GitHub noreply
address instead when `gh` is logged in (`setup --noreply` takes it without asking). It never
replaces an existing settings file without showing the diff and asking, and it ends with the
`doctor` report.

---

## Path A — start a new project from this template

The template is two layers: the **base** (this repo: the hooks, the gate, `CLAUDE.md`, the shared
skills) and a **use case** layered on it.
[python-template-cli-typer](https://github.com/GrndZero101/python-template-cli-typer) is the typer
CLI, and copying it applies the base to the same directory. For a CLI, start there; its README
covers the questions it adds and the scaffold it ships:

```bash
copier copy --trust gh:GrndZero101/python-template-cli-typer my-project     # answer the prompts
cd my-project
```

From a clone of this repo, `sh bootstrap.sh new my-project` runs that same copy once `doctor`
passes, refuses a directory that already has something in it, and prints the project's path, so
`cd "$(sh bootstrap.sh new my-project)"` works. Anything after `--` goes to `copier copy` as is:
`sh bootstrap.sh new my-project -- --vcs-ref <commit>`.

The base also works alone, for a prototype or a repo adopting the guards:

```bash
copier copy --trust gh:GrndZero101/python-template-base my-project
```

`--trust` is required because the template declares `_tasks` — the ones that run `git init`,
`uv sync` and install the shims. Without it copier exits 4 with "Template uses potentially unsafe
feature: tasks".

**From an agent session**, `--trust` may be refused: Claude Code's auto mode can block it, even
once you approve it, because it lets a fetched template run commands. Render without the tasks,
then run them yourself, in `copier.yml`'s order. An agent cannot answer copier's prompts, so it
passes `--defaults` and gives each answer with `-d`:

```bash
copier copy --skip-tasks --defaults -d project_name="My Project" \
    gh:GrndZero101/python-template-base my-project
cd my-project
git init -b main
uv sync
git add -A
git commit -m "chore: generate project from python-template-base"
prek install -t pre-commit -t commit-msg -t pre-merge-commit
```

This covers the base alone. A use case applies the base through a task of its own, which
`--skip-tasks` skips too, so it takes two calls: the
[CLI template's README](https://github.com/GrndZero101/python-template-cli-typer#path-a--start-a-new-project-from-this-template)
gives them.

That is the whole setup. Generation already ran `git init -b main`, `uv sync`, the initial commit,
and all three `prek` shims. Verify and start work:

```bash
prek run --all-files --skip no-commit-to-branch   # should be all green
uv run pytest
git switch -c feat/first-thing                    # never work on main
```

On its own the base asks for: project name, author name and email, minimum Python version (3.12
to 3.15), licence (MIT, Apache-2.0 or Proprietary), the name on its copyright line, and CI
(`none` or `github`). Under a use case it asks none of these: it reads the use case's answers
instead.

**CI** defaults to `none`, which ships nothing, so a project on GitLab or with no CI is free to add
its own. `github` ships one `.github/workflows/ci.yml` that runs `prek run --all-files` and
`uv run pytest` on pushes to `main` and on pull requests, on Linux only: on a private repository
macOS and Windows minutes cost more, so they are commented in. To change the answer later, pass it
to both layers' updates, `-d ci=github`; a layer given no answer keeps the one it recorded.

**Answer your name and email once.** Copier reads a personal settings file and offers its
`defaults` as the default answer to any question of the same name, in every template. It lives at
`~/.config/copier/settings.yml` on Linux, `~/Library/Application Support/copier/settings.yml`
on macOS and `%LOCALAPPDATA%\copier\settings.yml` on Windows, or wherever `COPIER_SETTINGS_PATH`
says. To fill it from your git identity, if you have none yet (on macOS, use that path instead):

```bash
mkdir -p ~/.config/copier
cat > ~/.config/copier/settings.yml <<EOF
defaults:
  author_name: "$(git config user.name)"
  author_email: "$(git config user.email)"
EOF
```

On Windows, in PowerShell:

```powershell
$dir = "$env:LOCALAPPDATA\copier"
New-Item -ItemType Directory -Force $dir | Out-Null
$yaml = @"
defaults:
  author_name: "$(git config user.name)"
  author_email: "$(git config user.email)"
"@
[IO.File]::WriteAllText("$dir\settings.yml", $yaml)    # UTF-8 without a BOM, in any PowerShell
```

You are still asked; the file only changes what Enter accepts. An update keeps the answers you
recorded and ignores it. For an email that stays private, use GitHub's noreply address,
`<id>+<username>@users.noreply.github.com`, shown under Settings > Emails.

It ships no source. `src/` and the tests beyond `tools/tests` are yours to write. Its
`pyproject.toml` is a fallback, written only where the directory has none: copier never overwrites
an existing one. A repo adopting the guards therefore keeps its own `pyproject.toml`, and needs the
fallback's `[tool.*]` sections copied into it by hand — without them ruff misses the base's rules,
and the hooks' own tests never run.

**The fallback builds nothing**, so uv does not install the project into its venv, and a package
under `src/` does not import, not even from `tests/`. With the first package, add a build backend
to `pyproject.toml`, then `uv sync`; uv_build expects `src/<project_name in snake_case>/`:

```toml
[build-system]
requires = ["uv_build>=0.13.0,<0.14.0"]
build-backend = "uv_build"
```

The fallback leaves it out because a project with no package then fails `uv sync`: uv_build
finds no module to build.

**Documents already in the repo are not checked on the way in.** Generation's first commit takes
whatever the directory holds before the shims exist, so the first `finish_branch.py` is the first
gate they meet, and markdown written to other rules fails it. `rumdl fmt` fixes most of it, long
lines included: the shipped settings rewrap a paragraph that holds a line over 100 characters
(MD013). Nothing rewrites a bold line used as a heading (MD036): change those to headings by hand.
To fix the rest in one go on the first branch, rather than as each file is next touched:

```bash
prek run rumdl-fmt --all-files
```

**Permissions of the project's own** — a front end's package manager, `docker compose` — go in
`.claude/settings.json` beside the base's. The base owns that file, but `copier update` merges it
three ways, so added lines survive an update. It conflicts only where the template changed the
lines next to them, and the gate's `check json` catches markers left in it. Claude Code reads no
other tracked file for a project's permissions; `.claude/settings.local.json` is untracked, so
each machine would repeat them. On Windows, give each `Bash(...)` rule a `PowerShell(...)` twin, as
the base's do: a Bash rule never covers the PowerShell tool.

### Keeping it in sync with the template

A project records one source per layer, each in its own answers file, and each layer updates
separately, touching only its own files:

| Layer | Answers file | Command |
|---|---|---|
| The base | `.copier-answers.base.yml` | `copier update --trust -a .copier-answers.base.yml` |
| The use case | `.copier-answers.yml` | `copier update --trust` |

A project generated from the base alone has only the first. Under a use case, run both, the base
first: the use case is written against the base, so a use-case change that needs a base change
then never lands ahead of it. Each update needs a clean tree, so commit between them:

```bash
git status --short                    # must be clean; copier refuses otherwise
git switch -c chore/template-update   # branch first; main takes no direct commits

copier update --trust -a .copier-answers.base.yml   # the base: a three-way merge into the tree
# resolve conflicts, if any (below)
uv sync                               # before any check; see below
git diff                              # review; nothing is committed for you
git add -A                            # -A, not -a: the template may have added files
git commit -m "chore(template): update python-template-base to <commit>"

copier update --trust                 # the use case
# resolve, sync, review and commit as above, naming python-template-cli-typer

uv run python tools/finish_branch.py "chore(template): update from the templates"
```

`<commit>` is the `_commit` value copier just wrote to that layer's answers file.
`finish_branch.py` squashes the branch, runs the gate and the tests, and merges it into `main`.

From a clone of this repo, `sh bootstrap.sh update my-project` runs that flow: it upgrades copier
and prek as `setup` does, then updates each layer the project has, the base first, committed on
`chore/template-update`. A layer with nothing new is
reported as current, and when no layer changes it makes no branch. It stops at a conflict, or at a
commit the project's hooks refuse, leaves the changes in place, and prints how to carry on: resolve,
commit, rerun the same command, which finds the finished layer current and moves on. It ends with
a report of each layer on stdout and the command to finish the branch; `--finish` runs that too,
after which `main` has the update. Anything after `--` goes to every `copier update`:
`sh bootstrap.sh update my-project -- --defaults`.

**`--trust` runs nothing on an update.** It lets a template run its `_tasks`, and copier asks for
it whenever a template declares any, exiting 4 without it. Every task here is guarded to run on
`copy` only, so an update runs none of them. An agent can run the update too, but it cannot answer
copier's prompts: give it `--defaults`, with new questions answered explicitly (below). Run it in a
terminal of your own when you want copier to ask.

**`uv sync` before any check.** A dependency the template dropped stays installed in `.venv` until
you sync. `ty` then still resolves an import that `pyproject.toml` no longer provides, and the gate
passes code that a fresh clone fails. `httpx` once did exactly that.

**New questions.** Interactively, `copier update` re-asks every question, using your recorded answer
as the default. Add `--skip-answered` (`-A`) to be asked only the ones you have not yet answered,
which means the questions the template has added since your last update. Under `--defaults`, a new
question silently takes the template's default, and that can be wrong. When `script_name` was
added, `--defaults` recorded the name derived from the package rather than the command the project
already had, and the update proposed renaming it in every file that carried it. For a
non-interactive update, answer new questions explicitly with
`--defaults --data script_name=my-cli`. Afterwards, `git diff .copier-answers.yml` shows any new
key, and each one is a question that was just answered for you.

**Conflicts.** Updates are a three-way merge: your edits survive wherever they don't overlap the
template's. Where they do, copier writes git-style inline markers: the project's version opens with
`<<<<<<< before updating`, and the new template render closes with `>>>>>>> after updating`. Copier
also records the file as unmerged, so `git status` lists it under *Unmerged paths* and the
usual tools work: `git checkout --ours <file>` keeps the project's version, `git checkout --theirs
<file>` takes the new template render, and `git add <file>` marks the file resolved. Taking a side
replaces the whole file, though, not just the conflicted hunks, so `--theirs` also drops any
project-only lines *outside* the markers. Use it only on a file you never meant to diverge;
otherwise resolve hunk by hunk.

While any file still holds markers, the edit-time gate pauses. A save lists the conflicted files
instead of reporting syntax errors from each one. `check-merge-conflict` blocks the commit if any
markers remain.

**An update that adds a rule fails your code, not the template's.** The first was the docstring
rule (2026-12-02): every public function documents itself in `Args:`, `Returns:` or `Yields:`, and
`Raises:` sections. Files the template owns arrive already converted. What fails is the project's
own modules, including any file once copied from a skill's reference. The stop gate checks only
the files a branch changed, so the update commits themselves pass it, but `finish_branch.py` gates
every file: the update cannot merge until the whole project is converted. Convert on the update's
branch, after its commits, and finish with `--keep-commits` so the update and the conversion stay
separate commits:

```bash
prek run --all-files                  # lists every finding; fix, rerun until clean
git commit -am "docs: add google docstring sections"
uv run python tools/finish_branch.py --keep-commits "chore(template): update from the templates"
```

- `missing-args-section`, `missing-returns-section` and `missing-yields-section` come from
  `tools/check_conventions.py`: add the section. ruff's `D417` and `DOC` rules then check that the
  sections match the code, and `DOC501` asks for `Raises:` on every documented function that raises.
- **A typer command** needs no sections; its docstring is its `--help`. One that raises directly
  still trips `DOC501`: put `# noqa: DOC501` after its docstring's closing quotes, the only place
  ruff reads it.
- **Private helpers are not wholly exempt.** `DOC201` fires on one that returns a value unless its
  docstring starts with "Return": rephrasing is enough, no section needed. `DOC501` fires on one
  that raises and has a multi-line docstring.

**Narrowing the rule while you convert does not get the branch merged.** ruff's half can be
switched off per file with `[tool.ruff.lint.extend-per-file-ignores]` in `pyproject.toml`, never
`per-file-ignores`, which would replace the base's lists. The conventions half cannot: it has only
a per-line `# noqa`, and its hook's `exclude` is in `.pre-commit-config.yaml`, which the base owns,
so an exclusion there conflicts on the next update. Convert in one branch instead. The work is
mechanical and splits well: to convert the templates, sonnet subagents took three to five files
each, checking them with `prek run --files`, about a minute a group. On Windows, check their
output's line endings: scripts they wrote left CRLF.

To pin a version, or to move deliberately, pass a commit. The templates have no release tags yet;
once they do, `copier update` moves to the latest tag rather than the newest commit.

```bash
copier copy --trust --vcs-ref <commit> gh:GrndZero101/python-template-base my-project
copier update --trust -a .copier-answers.base.yml --vcs-ref <commit>
```

Do not delete either answers file — `copier update` reads it to know what you answered.

---

## Path B — work on the template itself

```bash
git clone https://github.com/GrndZero101/python-template-base
cd python-template-base
uv sync
prek install -t pre-commit -t commit-msg -t pre-merge-commit
```

All three shims are required. `prek install` alone wires only `pre-commit`, which silently skips
the commit-message check and breaks `--no-ff` merges into `main`.

```bash
git switch -c feat/whatever    # never edit on main; a hook enforces it
```

Edit under `template/`, then:

```bash
uv run pytest                   # generate the base alone, run its gate and suite
prek run --all-files            # the whole gate, generation test included
```

The base layered under a use case is checked by the use case's own suite. To run it against your
working tree, clone python-template-cli-typer beside this repo:

```bash
cd ../python-template-cli-typer
uv sync
BASE_TEMPLATE_DIR=../python-template-base uv run pytest
```

To look at real output rather than an assertion, generate through the CLI use case with the base
pointed at your tree:

```bash
copier copy --trust --defaults -d project_name=Scratch -d package_name=scratch \
  -d base_template="$PWD" ../python-template-cli-typer /tmp/scratch
```

**The template cannot be linted or run where it sits** — it holds Jinja and has no
`pyproject.toml`. The generation tests are the only thing that verifies it, which is why they are
wired into the gate.
See [CLAUDE.md](CLAUDE.md) for why, and for the branching and merge rules.

## Layout

- **`template/`** — the base layer: everything every generated project receives.
- **`copier.yml`** — the base's questions, exclusions and bootstrap tasks.
- **`tests/test_template.py`** — generates the base alone and runs its gate. The only local check
  on the template; CI also runs the CLI repo's suite against it.
- **`bootstrap.sh`, `bootstrap.py`** — the setup helper: a POSIX `sh` shim that makes sure of
  a standalone `uv` and updates it, then a uv script with the commands. Tested in `tests/`.
- **`.pre-commit-config.yaml`** — the gate for this repository.
- **`.plan/`** — outstanding work on this repo, the CLI template and the canary, tracked with
  the author's `tp`; decisions are ADRs under `.plan/docs/`.
- **`TODO.md`** — `tp`'s board of that work, generated.

## License

[MIT](LICENSE)
