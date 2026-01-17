## Purpose

Manage `Makefile` of the project to establish project automation.

## Steps

Follow steps below exactly. If the procedure above didn't work out. Do not try to resolve issues on your own. Message the user that workflow errored and stop.

1. Discover project development tools (see below).
2. Check existence of `Makefile` under project root.
3. Summarize what additional `make` targets are useful, and ask user to confirm your plan (see below).
4. Verify correctness of the Makefile update and write to disk. Do NOT modify existing `Makefile` content.
5. Run shell `make` commands to verify that the targets do call the respective tools. Note that for errors unrelated to the `Makefile` itself (for example, unit test failed, syntax check failed, failed build due to code errors, etc.), you should ignore those. The last command must be `make clean`.

### Discover project development tools

Check `pyproject.toml` and look for section:

```toml
[dependency-groups]
dev = [
    <LIST OF DEV TOOLS>
]
```

### `make` targets

Below are a list of targets. If the respective development tools are available, the target should be added. If tools are not discovered, do NOT install tool NOR adding the respective targets.

Use `uv run ...` or `uv run -m ...` for development tools. For general tools such as `rm`, directly use them.

- `build`: Check existence of `[build-system]` in `pyproject.toml`.
- `test`: Check the `pytest` development tool.
- `lint` and `format`: Check `ruff` development tool.
- `type-check`: Check `mypy` development tool.
- `clean`: This should be added for all projects, see below.

#### clean target

`clean` should remove typical temporary files including python compile cache, Ruff cache, pytest cache, mypy cache, test result files.
