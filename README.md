# pocus

The minimal TUI productivity suite.

pocus is a terminal-first productivity tool being built in Python by
[Anurag Vallur](https://github.com/argval), an AI/ML Engineer based in Bengaluru.

## Status

Early development. The project skeleton is in place — package layout,
dependencies and entry point — and the productivity tools themselves are
being built on top of it. Right now the entry point simply prints a greeting:

```text
Hello from pocus!
```

## Tech stack

- **Python 3.14+** (`requires-python = ">=3.14"` in `pyproject.toml`)
- **[Rich](https://github.com/Textualize/rich)** — terminal rendering
- **[Typer](https://typer.tiangolo.com/)** — command-line interface
- **[uv](https://docs.astral.sh/uv/)** — dependency and environment management
  (`uv.lock` is committed)

## Getting started

Clone the repository and sync the environment with uv:

```bash
git clone https://github.com/argval/pocus.git
cd pocus
uv sync
```

Then run the entry point:

```bash
uv run python main.py
```

## Project structure

```text
pocus/
├── main.py          # Entry point
├── core/            # Core logic
├── ui/              # Terminal UI
├── tools/           # Individual productivity tools
├── pyproject.toml   # Project metadata and dependencies
└── uv.lock          # Locked dependency versions
```

## Licence

Released under the [MIT Licence](LICENSE).
