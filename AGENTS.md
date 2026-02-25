# Whisper - Live Streaming Audio

## Cursor Cloud specific instructions

This is a greenfield Python project (Python 3.12) for live streaming audio. The `.gitignore` is Python-template based.

### Current state

The repository currently contains no application code, no dependency files (`requirements.txt`, `pyproject.toml`, etc.), and no tests. As the project grows, update this section and the update script accordingly.

### Development environment

- **Python**: 3.12.3 (system-provided, `/usr/bin/python3`)
- **Virtual environment**: `.venv/` in the workspace root (created via `python3 -m venv .venv`). The `python3.12-venv` apt package must be installed first.
- **Activate**: `source .venv/bin/activate`
- **Linter**: `ruff check .` (installed in the venv)
- **Tests**: `pytest` (installed in the venv)
- **No application to start** until source code is added. When an application entry point is created, document the run command here.

### Gotchas

- The VM may not have `python3.12-venv` installed by default; the update script handles this via apt.
- `.venv/` is listed in `.gitignore`, so it will not be committed.
