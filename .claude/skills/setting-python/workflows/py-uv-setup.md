## Purpose

Use `uv` to initialize python project (package) structure.

## Steps

Follow steps below exactly. If the procedure above didn't work out. Do not try to resolve issues on your own. Message the user that workflow errored and stop.

1. Run shell `uv` to check existence. If not, message the user that `uv` is required and stop.
2. Run shell `uv init` to initialize project.
3. Edit file `pyproject.toml` to setup repository mirrors (see below).
4. Run shell two times (one command at a time) `uv add --dev ruff`, `uv add --dev mypy` to add development tools.
5. Edit file `pyproject.toml` to setup linter configuration (see below).
6. Edit file `CLAUDE.md` to add uv-specific instructions (see below).

### Repository mirrors

Add the following sections to `pyproject.toml`:

```toml
[[tool.uv.index]]
name = "aliyun"
url = "http://mirrors.aliyun.com/pypi/simple/"
```

### Linter configuration

Add the following sections to `pyproject.toml`:

```toml
[tool.ruff.lint]
select = [
    "E",   # pycodestyle errors
    "W",   # pycodestyle warnings
    "F",   # pyflakes
    "I",   # isort
    "B",   # flake8-bugbear
    "C4",  # flake8-comprehensions
    "UP",  # pyupgrade
]
ignore = [
    "E501",  # line too long (handled by formatter)
    "B008",  # do not perform function calls in argument defaults
    "C901",  # too complex
]

[tool.ruff.format]
quote-style = "double"
indent-style = "space"
```

### CLAUDE.md uv-specific content

If the following is not in `./CLAUDE.md` or there is no `./CLAUDE.md`, Edit file and add to the end:

```md
**Note**
When running python and commands configured by uv (typical: pytest, ruff), always use `uv run ...`.
```
