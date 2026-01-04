# Copilot Instructions: uv-Learn (concise)

## What this file is

- Fast-start playbook for AI/humans; defer deep detail to [uv-integration-guide.md](../uv-integration-guide.md).

## Big rules (role separation)

- Conda: only Python version + system libs in `anaconda-project.yml`.
- uv: all PyPI deps via `pyproject.toml` + `uv.lock`; do not mix `conda install` with `uv pip install` for the same package if possible.
- use conda envs for isolation, uv for Python package management.

## Default workflows

- New/fresh env: `uv venv && uv sync` (uses `uv.lock`).
- Add/remove deps: `uv add <pkg>` / `uv remove <pkg>` (updates `pyproject.toml` + `uv.lock`).
- Run code/tests: `uv run python app.py` / `uv run pytest`.
- Server (Anaconda Enterprise): `anaconda-project prepare` → `anaconda-project run setup` (calls `uv pip install -e .`).

## Files to touch/commit

- Commit: `pyproject.toml`, `uv.lock`.
- Ignore: `.venv/`, `.uv-cache/`, `__pycache__/`, `*.pyc`.

## Patterns to follow

- Use dependency groups in `pyproject.toml` (`[project.optional-dependencies] dev/docs/etc`).
- Prefer Project Mode (`uv sync` with `uv.lock`) over ad-hoc pip mode.
- Cross-platform: one `uv.lock` for Windows + Linux; CI should use `uv sync --frozen`.

## Common pitfalls

- Lock drift: always commit `uv.lock`; fail CI with `uv sync --frozen` if mismatched.
- Conda conflicts: keep conda deps minimal; system libs live in `anaconda-project.yml` only.

## When editing docs

- Add new workflows/troubleshooting to [uv-integration-guide.md](../uv-integration-guide.md).
- Keep this file short and actionable; link to the guide for detail.
