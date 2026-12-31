# my_project

<brief project description>

## Using this template

Open your coding agent and say "set up this repo from the template" — it will handle everything automatically. Alternatively, follow the steps below:

1. Replace `my_project` throughout `README.md`, `AGENTS.md`, and `pyproject.toml`, and rename the `my_project/` directory
2. Replace `<brief project description>` in `README.md`, `AGENTS.md`, and `pyproject.toml`

## Setup

Install uv:
```shell
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Install dependencies and activate:
```shell
uv sync && source .venv/bin/activate
```

Wire up pre-commit hooks:
```shell
pre-commit install
```

Ruff and pytest are enforced by CI on push and PRs to main:

| Task | Command |
|------|---------|
| Run tests | `uv run pytest` |
| Lint | `uv run ruff check .` |
| Format | `uv run ruff format .` |
