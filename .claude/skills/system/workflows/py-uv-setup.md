## Purpose

Use `uv` to initialize python project (package) structure.

## Steps

All commands should be run with shell.

1. Run `uv` to check existence. If not, message the user that `uv` is required and stop.
2. Run `uv init` to initialize project.
3. Edit `pyproject.toml` to setup repository mirrors (see below).
4. Run `uv add --dev ruff`, `uv add --dev mypy` to add development tools.
5. Edit `pyproject.toml` to setup linter configuration (see below).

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
[[tool.ruff.lint]]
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

[[tool.ruff.format]]
quote-style = "double"
indent-style = "space"
```

### What if: procedure failure

If the procedure above didn't work out. Do not try to resolve issues on your own. Message the user that the py-setup-uv workflow failed and then stop.
