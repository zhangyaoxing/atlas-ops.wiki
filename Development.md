# Development

_Part of the atlas-ops wiki._

[Home](Home) | [Getting Started](Getting-Started) | [Index](Index-Command) | [Search](Search-Command) | [Trigger](Trigger-Command) | [Development](Development)

## Logging

Logs use the standard-library `logging` module with
`rich.logging.RichHandler`; Rich is a direct project dependency. Logs go to stderr
while stdout is reserved for command results, so redirection keeps the two streams
separate. Rich colorizes output when the terminal supports it and honors `NO_COLOR`
(`NO_COLOR=1` disables colors).

All logs are in English and default to INFO level. Typical output:

```text
12:00:00 INFO     Found cluster cluster0 (64f1…) by name in project Project Atlas (…)
         INFO     Found 2 connection string(s) for cluster cluster0
         INFO       1. standard: "mongodb://…"
         INFO       2. standard_srv: "mongodb+srv://…"
         INFO     Selected connection string standard_srv: "mongodb+srv://…"
```

Cluster and project names are green, connection-string labels are cyan, and
connection strings themselves are wrapped in double quotes.

## VS Code debugging

The repository ships with a `.vscode/` configuration. After opening the project in
VS Code:

1. Install the recommended extensions (Python, Python Debugger, Pylance, Ruff)
2. Select `${workspaceFolder}/.venv/bin/python` as the interpreter (`settings.json`
   already sets this as the default)
3. Choose a configuration under Run and Debug:

- `index: interactive (env / prompts)`: uses `examples/indexes`; project/cluster come
  from `.env` or environment variables, and are prompted for in the integrated
  terminal when missing
- `index: directory + project + cluster`: prompts for directory, project ID, and
  cluster; blank project/cluster values fall back to environment variables or
  interactive prompts
- `pytest: current file`: debug the currently open test file
- `version` / `help`

All configurations use the integrated terminal (`console: integratedTerminal`), so
interactive CLI prompts work normally. Set breakpoints directly under
`src/atlas_ops/`; `justMyCode: true` is the default. To step into `pyatlassdk`,
set it to `false`.

`.env` is loaded by the program itself, so no extra `envFile` configuration is needed
for debugging.

## Development

```bash
uv run pytest        # run tests
uv run ruff check .  # lint
uv run ruff format . # format
```

To activate the virtual environment manually the first time:

```bash
source .venv/bin/activate
```

## Project structure

```text
.
├── pyproject.toml                    # project metadata, dependencies, tool config
├── uv.lock                           # locked dependency versions
├── .python-version                   # pins Python 3.10
├── pyrightconfig.json                # Pyright/Pylance configuration
├── .env.example                      # environment variable template (copy to .env)
├── .vscode/                          # VS Code debug, test, and format config
├── .github/
│   └── workflows/
│       └── ci.yml                    # GitHub Actions CI
├── LICENSE                           # project license
├── examples/indexes/                 # sample index definitions
│   ├── exampleDB.example.json
│   ├── sample_mflix.movies.json
│   ├── sample_mflix.sessions.json
│   ├── sample_mflix.theaters.json
│   └── sample_mflix.users.json
├── src/
│   └── atlas_ops/
│       ├── __init__.py               # version
│       ├── __main__.py               # python -m atlas_ops entry point
│       ├── cli.py                    # Typer app, version, command registration
│       ├── commands/
│       │   ├── __init__.py
│       │   ├── index.py              # index command and its helpers
│       │   ├── search.py             # search command and its helpers
│       │   └── trigger.py            # trigger command and its helpers
│       ├── atlas.py                  # credentials, cluster lookup, connection strings
│       ├── env.py                    # .env loading (search upward, do not override)
│       ├── filenames.py              # safe JSON export filenames
│       ├── index/
│       │   ├── __init__.py
│       │   ├── create.py             # batched createIndexes
│       │   ├── definitions.py        # load and validate index definition JSON
│       │   ├── drop.py               # dropIndexes for undeclared indexes
│       │   ├── export.py             # export index definitions by namespace
│       │   ├── mongo.py              # MongoDB connection, auth URI, namespace checks
│       │   └── plan.py               # index/option comparison and extra-index detection
│       ├── search/
│       │   ├── __init__.py
│       │   ├── apply.py              # create/update/delete search indexes
│       │   ├── definitions.py        # load local search definition files
│       │   ├── export.py             # export Atlas Search index definitions
│       │   ├── plan.py               # compare local and remote search indexes
│       │   └── remote.py             # fetch cluster-wide search indexes
│       ├── trigger/
│       │   ├── __init__.py
│       │   ├── definitions.py        # load local trigger definition files
│       │   ├── export.py             # export App Services trigger definitions
│       │   └── sync.py               # create/update/delete triggers and functions
│       ├── references.py             # project/cluster option and env resolution
│       ├── ui.py                     # prompts, warnings, confirmation, Markdown tables
│       ├── log.py                    # logging config (RichHandler, stderr)
│       ├── utils.py                  # terminal yellow/green/red helpers
│       └── errors.py                 # user-facing error types
└── tests/
    ├── conftest.py                   # isolate working directory from a real .env
    ├── index/
    │   ├── test_create.py            # createIndexes grouping and command tests
    │   ├── test_definitions.py       # definition validation tests
    │   ├── test_drop.py              # dropIndexes command tests
    │   ├── test_export.py            # index export and filename tests
    │   ├── test_mongo.py             # MongoDB URI and namespace tests
    │   └── test_plan.py              # index/option comparison tests
    ├── search/
    │   └── test_search_export.py     # Atlas Search export tests
    ├── trigger/
    │   ├── test_trigger_export.py    # App Services trigger export tests
    │   └── test_trigger_sync.py      # trigger/function sync tests
    ├── test_cli.py                   # end-to-end CLI tests
    ├── test_atlas.py                 # Atlas helper tests
    ├── test_env.py                   # .env loading tests
    └── test_log.py                   # color/logging configuration tests
```

## Dependencies

`pyatlassdk` is installed from PyPI (`pyatlassdk>=0.1.0`), so no local checkout or
`[tool.uv.sources]` override is required. `uv sync` installs it together with the
other dependencies.

## Adding a new command

Add a command in `src/atlas_ops/cli.py`:

```python
@app.command()
def hello(name: str = typer.Argument(..., help="Name to greet.")) -> None:
    """Say hello."""
    typer.echo(f"Hello, {name}!")
```

Command groups (sub-applications) work like this:

```python
users_app = typer.Typer(help="Manage users.", no_args_is_help=True)
app.add_typer(users_app, name="users")


@users_app.command("list")
def list_users() -> None: ...
```

After adding an entry point, invoke it with `uv run atlas-ops hello World`; no
reinstall is needed while the package is installed in editable mode.
